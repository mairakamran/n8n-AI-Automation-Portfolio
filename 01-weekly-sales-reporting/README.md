# 01 - Weekly Sales Reporting Automation

> Built while completing the **official n8n Level 1 course**. It's the course's certification project, done and documented as part of my n8n learning journey.

![Workflow overview](screenshots/workflow_ss.png)

## 📌 Overview

This n8n workflow automates the weekly sales reporting process for an Analytics Manager at the (fictional) company ABCorp. It removes repetitive manual work and the risk of calculation errors.

## 🏢 Business Problem

Every Monday, the Analytics Manager pulls sales data from a legacy data warehouse and by hand:

1. Calculates the total value of **Booked** orders.
2. Announces that total in the company Discord.
3. Builds a table of **Processing** orders for Sales Managers to review.

This takes time and leads to mistakes.

## 💡 Solution: how the workflow runs

| Step | Node | What it does |
|------|------|--------------|
| 1 | `TriggerMondays9am` | Runs automatically every Monday at 09:00 (a manual trigger is also included for testing) |
| 2 | `GetDataFromWarehouse` | Fetches sales orders from the warehouse API (HTTP Request + header auth) |
| 3 | `CheckOrderStatus` | Splits orders: *Processing* orders (for employee "Mario", per the course brief) go one way, everything else goes the other |
| 4 | `SetProcessingData` → `UpsertOrders` | Keeps `orderID` + `employeeName` and upserts them into an n8n Data Table |
| 5 | `CalculateBookedOrders` | JavaScript Code node that counts the booked orders and adds up their value |
| 6 | `Discord` | Posts the weekly summary to a Discord channel through a webhook |

## 📸 Results

**Discord announcement**

![Discord message](screenshots/discord_ss.png)

**Processing orders table**

![Processing orders table](screenshots/processingorderstable_ss.png)

## 🛠️ Tools & Skills

n8n · JavaScript · REST API / HTTP Request · Header authentication · Conditional logic (IF) · n8n Data Tables · Discord webhooks · Scheduling

## ▶️ How to use it

1. In n8n, go to **Workflows → Import from File** and choose `workflow.json`.
2. Open **GetDataFromWarehouse**, create your own *Header Auth* credential, and replace `YOUR_ASSESSMENT_ID` with your own value.
3. Open **Discord** and add your own Discord webhook credential.
4. Create a Data Table called `processingOrders` with the columns `orderID` (number) and `employeeName` (string), and select it in **UpsertOrders**.
5. Click **Execute workflow** to test, then activate the workflow so it runs every Monday.

## 🎯 Outcome

The full weekly reporting routine now runs with no manual work: no calculations, no copy-pasting, no forgotten announcements.
