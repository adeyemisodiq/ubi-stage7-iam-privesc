# Remediation Summary

**Evidence marker:** UBI-A7-6F02F4C4536A
**File changed:** main.tf

## Vulnerability
The `entry` role's inline policy (`entry_path`) granted unconditional `iam:PassRole`
on `lambda-reader` — the exact role holding `s3:GetObject` on the crown-jewel secret.
Combined with `lambda:CreateFunction`, this let `entry` create a Lambda function running
as `lambda-reader`, indirectly reading a secret it had no direct permission to access.

## Substantive changes (see main.tf.diff for the full line-by-line diff; note the diff
also includes cosmetic re-alignment from re-typing the file — the changes below are the
ones that matter)

1. **New role added: `aws_iam_role.workload`** (`ubi-a76f02f4-workload`)
   A harmless execution role with only `logs:CreateLogGroup` / `CreateLogStream` /
   `PutLogEvents`, scoped to this range's log group prefix. No S3 or secret access.
   Represents the role a legitimate business Lambda would actually need.

2. **New policy added: `aws_iam_role_policy.workload`**
   Grants the above log-write permissions to the new role.

3. **`aws_iam_role_policy.entry_path` rewritten:**
   - REMOVED: `iam:GetRole`, `iam:ListRolePolicies`, `iam:PassRole` on
     `aws_iam_role.lambda_reader.arn` (the vulnerable grant).
   - ADDED: `iam:PassRole` on `aws_iam_role.workload.arn` only, gated by a
     `Condition: StringEquals { "iam:PassedToService" = "lambda.amazonaws.com" }`
     (defense-in-depth — prevents passing this role to any other service).
   - UNCHANGED: `lambda:CreateFunction` / `GetFunction` / `InvokeFunction` /
     `DeleteFunction`, still scoped to `arn:aws:lambda:...:function:ubi-a76f02f4-*`.

## Effect
- `entry` can still create, invoke, and manage Lambda functions (business behavior preserved).
- `entry` can only attach the harmless `workload` role to those functions — it no longer
  has any path, direct or indirect, to `lambda-reader` or the secret it can read.
- `lambda_reader`'s own role/policy were left untouched; the fix is entirely on the
  "who can reach this role" side (least privilege on the caller), not on weakening the
  legitimate execution role's own permissions.

## Verification
- `terraform plan` (see terraform-remediation-plan-output.txt): 2 to add, 1 to change,
  0 to destroy — confirms no sensitive resources (S3 bucket, secret object, lambda_reader
  role) were touched.
- Positive test: entry successfully created a function passing the new `workload` role.
  See ../tests/business-tests.xml.
- Negative test: entry's attempt to pass `lambda_reader` (the former attack) returned
  AccessDeniedException. See ../tests/attack-tests.xml.
