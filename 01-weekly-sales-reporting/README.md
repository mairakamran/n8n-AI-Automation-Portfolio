# 01 - Weekly Sales Reporting Automation

## 📌 Project Overview

This project automates the weekly sales reporting process for an Analytics Manager at ABCorp using n8n.

The goal is to reduce repetitive manual work, minimize calculation errors, and make sales reporting more efficient.

## 🏢 Business Problem

The Analytics Manager manually collects sales data from a legacy data warehouse and performs several tasks every Monday:

- Calculates the total value of Booked orders.
- Announces the Booked sales total in the company Discord.
- Creates a table of Processing orders for Sales Managers to review.

This manual process is time-consuming and prone to human error.

## 💡 Automation Solution

I built an n8n workflow that automates the reporting process.

The workflow:

1. Retrieves sales order data through an API.
2. Separates orders based on their status.
3. Calculates the total value of Booked orders using JavaScript.
4. Sends the Booked sales summary to Discord.
5. Creates a table containing Processing orders for Sales Managers.

## 🛠️ Tools & Technologies

- n8n
- JavaScript
- API Integration
- Discord
- JSON Data Processing

## 📚 Skills Demonstrated

- Workflow design
- Data processing
- JavaScript calculations
- Conditional logic
- API integration
- Automated reporting
- Discord integration

## 🎯 Outcome

Successfully automated the weekly sales reporting process, reducing the need for manual calculations and repetitive reporting tasks.

## 📂 Project Files

- `workflow.json` - Exported n8n workflow.
- `screenshots/` - Workflow screenshots.

## 📝 Project Type

Beginner learning project built as part of my n8n automation learning journey.
