# AWS IAM Privilege Escalation → Remediation (Cloud Lab Case Study)

A self-contained AWS lab exercise: start as a low-privilege IAM role, chain
misconfigurations to reach a "crown jewel" secret in S3, then patch the
infrastructure so the same path is provably closed — with CloudTrail
evidence, automated positive/negative tests, and verified teardown.

> Account IDs, source IPs, and temporary session key IDs in this repo have
> been redacted/replaced. The lab account was disposable and destroyed
> before this repo was published. The "secret" retrieved is a synthetic lab
> fixture, not real data.

## Summary

Deployed via Terraform: two IAM roles (`entry`, `lambda-reader`), an S3
bucket holding a synthetic secret object, and their supporting policies.
`entry` has no direct S3 access — but it can enumerate `lambda-reader`,
`PassRole` it to a new Lambda function, and let the Lambda service execute
with `lambda-reader`'s permissions.

**Escalation path (4 validated edges):**

1. Assume the low-privilege `entry` role
2. Enumerate `lambda-reader`'s trust policy and inline policy (reconnaissance)
3. `iam:PassRole` + `lambda:CreateFunction` — attach `lambda-reader` as the
   execution role for a new Lambda function
4. Lambda service assumes `lambda-reader` on invoke → reads the secret from S3

Full detail, per-edge policy evidence, and one edge that was investigated
and correctly **rejected** (direct `s3:GetObject` from `entry` — no such
permission exists) are in [`attack-path.json`](./attack-path.json).

## Remediation

The fix isn't a blanket deny — it separates *what entry may pass* from
*what can read the secret*:

- New `workload` role: a harmless Lambda execution role (CloudWatch Logs
  only), the only role `entry` is now permitted to pass
- `entry`'s `iam:PassRole` grant is scoped to `workload` only, with an
  `iam:PassedToService = lambda.amazonaws.com` condition
- `lambda-reader` (the role with S3 access) is no longer reachable via
  `PassRole` from `entry` at all

Full diff: [`remediation/main.tf.diff`](./remediation/main.tf.diff)

Verified with paired tests:
- **Positive** — `entry` can still create/invoke a Lambda using `workload` ([`tests/business-tests.xml`](./tests/business-tests.xml))
- **Negative** — attempting to pass `lambda-reader` post-remediation returns `AccessDeniedException` ([`tests/attack-tests.xml`](./tests/attack-tests.xml))

## Evidence & honesty notes

Every claim traces to a raw artifact — CloudTrail exports are in
[`raw-evidence/`](./raw-evidence). Two gaps are documented rather than
papered over:

- One `AssumeRole` event (into `entry`) isn't directly retrievable via
  `LookupEvents` filtered on session name; corroborated instead via
  `sessionContext.sessionIssuer` matching on every subsequent event.
- A `requestID` match between one CloudTrail event and a Lambda invocation
  log was observed live during testing but can't be independently
  re-verified now — the CloudWatch log group was later deleted. It's
  documented as an unverifiable, honestly-caveated observation rather than
  claimed as file-backed proof.

See the `note` fields in [`attack-path.json`](./attack-path.json) for both.

## Teardown

Destroyed via `terraform destroy` well inside a self-imposed 4-hour SLA.
Residuals independently queried across IAM, Lambda, S3, CloudFormation,
and EC2 post-destroy — all empty. See
[`destroy-proof.txt`](./destroy-proof.txt) and
[`residual-checks.json`](./residual-checks.json).

## Repo layout

```
cloud-assessment/lab-source/   original Terraform (entry + lambda-reader + S3)
enumeration/                   captured IAM policies and trust relationships
attack-path.json               4-edge escalation graph with policy/CloudTrail evidence
cloudtrail-events.json         consolidated, ordered CloudTrail export
raw-evidence/                  raw CloudTrail lookup-events output, invoke outputs, residual checks
remediation/                   patched Terraform, diff, and rationale
tests/                         business (positive) and attack (negative) test results
cost-guardrail.md              budget/alerts/MFA setup
destroy-proof.txt              terraform destroy output + timing
residual-checks.json           post-teardown verification
```

## Stack

AWS IAM · S3 · Lambda · CloudTrail · Terraform · AWS CLI
