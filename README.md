# Task 5: Cloud Billing and Cost Automation

## What I built
I created a monthly cost budget in AWS Billing and Cost Management to prevent unexpected cloud charges.

## Steps
1. Opened Billing and Cost Management, then Budgets.
2. Clicked Create budget and chose "Use a template (simplified)" with "Monthly cost budget".
3. Budget name: Growfinix-Cloud-Budget. Amount: $10 USD.
4. Added my email as the alert recipient.
5. AWS created three alerts: actual cost over 85%, actual cost over 100%, and forecasted cost over 100%.

## Result
- Budget status: Healthy, $0.00 used of $10.00.
- Alerts are configured and listed on the budget's Alerts tab.

## Known issue
The email verification link for the alert recipient showed "Page not found" when I clicked it. The budget and alerts are configured correctly. This appears to be an AWS-side issue.

## Screenshots
- task5-budget-list.png: Budgets list with Growfinix-Cloud-Budget
- task5-budget-details.png: Budget details page
- task5-alerts.png: Alerts tab (optional)

## Tools
AWS Billing and Cost Management (AWS Budgets)