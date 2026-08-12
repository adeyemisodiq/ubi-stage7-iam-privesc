# Cost & Safety Guardrails

**Evidence marker:** UBI-A7-6F02F4C4536A
**Range ID:** ubi-a76f02f4
**Account:** 111122223333 (dedicated lab account, region us-east-1)

## Root account security
- Root user secured with MFA (authenticator app) immediately after account creation.
- No root access keys were ever created. All programmatic access used a dedicated IAM user (`lab-admin`, AdministratorAccess) with CLI-only credentials.

## Budget configuration
- **Budget:** "My Monthly Cost Budget" — Cost budget, Monthly, recurring, $5.00 fixed amount, scope: all AWS services.
- **Alert #1:** Actual costs > 60% ($3.00) → email notification.
- **Alert #2:** Actual costs > 80% ($4.00) → email notification **and** automated IAM deny action.
- **Automated deny action:** IAM policy action attached to Alert #2. Trigger: automatic (no manual approval required). Effect: attaches an explicit `Deny: * on *` policy (`BudgetExceededDenyAll`) to the `lab-admin` user if the $4 threshold is exceeded, executed via a dedicated execution role (`BudgetsActionDenyRole`, trusted principal `budgets.amazonaws.com`).
- Screenshot evidence: `cost-guardrail-budget-summary.png` (budget detail page showing $5.00 amount, Healthy status, "Actions: Standby (1)").

## CloudTrail
- Trail `ubi-a76f02f4-trail` created and logging enabled **before** range deployment (logging started 2026-08-08T08:31:26Z; range created 2026-08-08T09:07:49Z).
- Data-event logging for `AWS::Lambda::Function` (all read/write) added mid-assessment to capture function-level activity.

## Actual cost incurred
All resources used (IAM roles/policies, one small S3 bucket, one S3 object, two small Lambda functions during testing) fall within AWS free-tier allowances. No charges were incurred against the $5 budget; the deny action was never triggered.

## Teardown
Range destroyed via `terraform destroy` within the same UTC day as deployment, well inside the 4-hour SLA (created 09:07:49Z, destroyed ~11:19:00Z, elapsed ~2h11m). See `destroy-proof.txt` and `residual-checks.json` for full verification.
