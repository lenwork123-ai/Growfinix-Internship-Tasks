# Task 2: Identity & Access Management (IAM) Architecture

## What I built
Three IAM user groups for a mock company, following the principle of least privilege:
- Developers: EC2 access (AmazonEC2FullAccess), so they can start servers.
- Billing: billing access (Billing policy), so they can view invoices.
- Auditors: read-only access across services (ReadOnlyAccess).

## Steps
1. Signed in to the AWS console as an IAM admin user (not root).
2. Opened IAM and created the group Developers with AmazonEC2FullAccess.
3. Created the group Billing with the Billing policy.
4. Created the group Auditors with ReadOnlyAccess.

## Result
All three groups appear in the IAM User groups list, each with its own policy.

## Screenshots
- task2-groups.png: IAM User groups list

## Tools
AWS IAM