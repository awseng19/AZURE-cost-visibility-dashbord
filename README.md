# Azure Cost Visibility Dashboard

A system that gives small business owners real-time visibility into their Azure spending and automatically alerts them before costs get out of control.

**The problem (مشکل):** Small businesses move to the cloud because they expect it to be cheaper, then get a monthly Azure bill they cannot predict or explain. Nobody has visibility into what they are actually spending — until the bill arrives.

**The solution (راه‌حل):** This project combines Azure Cost Management, Azure Monitor budget alerts, a Logic App, an Azure Function, and an Azure Workbook dashboard:
- Cost Management tracks spending across all Azure services.
- Budget alerts fire at $50 / $100 / $200 thresholds.
- A Logic App sends an email notification when an alert fires.
- An Azure Function sends a weekly plain-English comparison report (this week vs. last week).
- A Workbook dashboard shows spending by service, by resource group, and by week — in language a non-technical owner can act on.

**The outcome (نتیجه):** The owner sees spending in real time, gets warned *before* the bill becomes a problem, and can explain every dollar. Cost optimisation is one of the most valuable skills in cloud engineering — this project proves you think about money, not just technology.

## Architecture

```
Azure Cost Management (spending data)
        |
        v
Azure Monitor / Budget alerts ($50, $100, $200)
        |
        +----> Logic App (HTTP webhook) ----> Email (Office 365 / SendGrid)
        |
        +----> Azure Function (weekly timer) -> Weekly comparison report email
        |
        v
Azure Workbook dashboard (spend by service / resource group / week)
```

## Files

| File | What it does |
|---|---|
| `README.md` | This guide |
| `function/weekly_cost_report.py` | Azure Function (Python): fetches cost data and builds the weekly report |
| `function/function.json` | Timer trigger for the Function (weekly, Monday 09:00) |
| `function/requirements.txt` | Python dependencies for the Function |
| `logic-app/workflow.json` | Logic App workflow: receives the alert, sends an email |
| `workbook/cost-dashboard.workbook` | Workbook dashboard template: spend by service / resource group / week |
| `cv-bullet.md` | Ready-to-use CV bullets and GitHub repo description |

## Prerequisites

- An Azure account (free account: https://azure.microsoft.com/free — $200 credit for 30 days, plus always-free services).
- A subscription ID — find it in the Azure portal: **Subscriptions** → copy the **Subscription ID**.
- An email address to receive alerts and the weekly report.
- Azure CLI installed (optional, but helpful): https://learn.microsoft.com/cli/azure/install-azure-cli

> **TODO — fill these in before deploying:** your Azure **subscription ID**, your **email address**, and (for the Logic App) your Office 365 or SendGrid connection.

## Step 1 — Create a resource group

In the Azure portal, or with the Azure CLI:

```bash
az group create --name rg-cost-visibility --location canadacentral
```

> Use `canadacentral` (Montreal/Toronto region) or any region close to you.

## Step 2 — Enable Cost Management budgets and alerts ($50 / $100 / $200)

1. In the Azure portal, go to **Cost Management + Billing** → **Cost Management** → **Budgets**.
2. Click **Add**, scope it to your subscription, and name it `monthly-cost-budget`.
3. Set the budget amount to **$200** for the month, with a monthly reset.
4. Add alert conditions at **50% ($100)** and **25% ($50)** of the budget, plus **100% ($200)**.
5. For each alert, set the action group to call the Logic App webhook URL from Step 3 (you can come back and add this after creating the Logic App).
   - Portal path: **Cost Management** → **Budgets** → your budget → **Alert rules** → **Add action group** → **Logic App** (or webhook URL).

> Tip: you can also create the budget with the CLI after the Logic App exists, using `az consumption budget create` — the portal flow above is the simplest way to do it the first time.

## Step 3 — Create the Logic App (alert → email)

1. In the Azure portal, create a **Logic App (Consumption)** in the resource group `rg-cost-visibility`.
2. Open the Logic App designer, switch to **Code view**, and paste the contents of `logic-app/workflow.json`.
3. **TODO:** add your email connection:
   - In the designer, open the **Send an email** action and sign in with your Office 365 account, *or* replace it with a SendGrid connection.
   - Set the **To** field to your email address.
4. Save the Logic App. Copy its **HTTP trigger URL** (from the trigger step) — this is the webhook URL you paste into the budget alert action group in Step 2.
5. Test it: send a test HTTP POST to the trigger URL with a sample alert body (see the `workflow.json` comments), and check that the email arrives.

## Step 4 — Deploy the Function (weekly report)

1. Create a Function App (Python 3.11, Consumption plan) in the same resource group.
2. Deploy the contents of the `function/` folder to it (Azure Functions Core Tools, VS Code Azure extension, or `az functionapp deployment source config-zip`).
3. **TODO — set these application settings on the Function App:**
   - `AZURE_SUBSCRIPTION_ID` — your subscription ID.
   - `AZURE_TENANT_ID` — your tenant ID.
   - `AZURE_CLIENT_ID` and `AZURE_CLIENT_SECRET` — a service principal with the **Cost Management Reader** role on the subscription (create one with `az ad sp create-for-rbac --role "Cost Management Reader" --scopes /subscriptions/<your-subscription-id>`).
   - `REPORT_RECIPIENT_EMAIL` — the email address that receives the weekly report.
   - `SENDGRID_API_KEY` — only if you use SendGrid to send the report email (otherwise the function logs the report and you can wire up Office 365 / another sender).
4. The timer trigger in `function.json` runs every Monday at 09:00. You can run it once manually from the portal to test it.

## Step 5 — Import the Workbook dashboard

1. In the Azure portal, go to **Azure Monitor** → **Workbooks** → **New** (or open an existing workbook).
2. Click the **</>** (Advanced Editor) button and paste the contents of `workbook/cost-dashboard.workbook`.
3. **TODO:** replace the placeholder subscription ID in the workbook parameters with your real subscription ID.
4. Click **Apply**, then **Save** the workbook as `Cost Visibility Dashboard`.
5. Check the tiles: total spend this month, spend by service, spend by resource group, and the weekly trend.

## Estimated cost

- **Azure Cost Management / budgets / alerts:** free.
- **Logic App (Consumption):** first 4,000 actions/month free; a few alerts a month cost ~$0.
- **Azure Function (Consumption):** first 1M executions/month free; one run a week costs ~$0.
- **Workbook:** free.
- **Total for this project: ~$0 on the free tier**, as long as the Azure resources the dashboard *monitors* stay small. (The resources being monitored are yours — keep test resources tiny or delete them when done.)

## How to talk about it in an interview

Use **problem → solution → outcome**. Do *not* just list the service names.

- ❌ Wrong: "I built a project using Azure Functions, Logic Apps, and Azure Monitor."
- ✅ Right: "I built a system that gives small business owners real-time visibility into their Azure spending and automatically alerts them before costs get out of control. A lot of small businesses have no visibility into their cloud bill until it's already a problem. This system solves that by combining Azure Cost Management with automated alerts and a dashboard that translates technical spend data into language a non-technical owner can act on."

Follow-up lines if they ask for detail:
- "The budget alerts fire at $50, $100, and $200, and the Logic App emails the owner the moment a threshold is crossed."
- "Every Monday the Function sends a weekly comparison — this week versus last week, by service and by resource group — so the owner can see what changed and where costs are trending."
- "I kept the whole thing on the Consumption / free tier, so it costs almost nothing to run."

## Next steps

- Deploy it to your own free Azure subscription and take screenshots of the dashboard for your portfolio.
- Push this folder to GitHub and link it on your CV and LinkedIn (see `cv-bullet.md`).
- Then build Project 2 (Automated Backup System) the same way.
