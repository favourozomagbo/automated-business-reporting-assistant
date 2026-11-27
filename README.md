 # Automated Business Reporting Assistant

An AI-powered business reporting automation system built with Make.com and Google Gemini. The system processes sales data, generates business performance reports, saves reporting results to Google Sheets, and distributes notifications through Gmail and Slack.

# Project Overview

The Automated Business Reporting Assistant helps businesses simplify their reporting process by transforming raw sales records into structured business performance reports.

Using workflow automation and AI integration, the system collects sales information, processes key business metrics, generates business summaries and recommendations, and automatically distributes the resulting reports.

# Problem Statement

Preparing business performance reports manually can be time-consuming and requires reviewing sales records, calculating revenue, tracking orders, and interpreting business performance.

This project demonstrates how AI and workflow automation can reduce repetitive reporting tasks and make business information easier to access.

## Objectives

- Automate the collection and processing of sales data.
- Calculate important business performance metrics.
- Use AI to generate business summaries and recommendations.
- Store generated reports in Google Sheets.
- Distribute reports through Gmail and Slack.

# Tools and Technologies

- Make.com: Workflow automation and integration.
- Google Gemini AI: AI-powered business analysis and report generation.
- Google Sheets: Sales data management and report storage.
- Gmail: Automated email report delivery.
- Slack: Business reporting notifications.
- JSON: Structured data processing.

## Workflow Architecture

The automation follows this sequence:

1. Google Sheets retrieves sales records using Search Rows.
2. Numeric Aggregator processes numerical sales information.
3. Google Sheets retrieves relevant order records.
4. Text Aggregator combines information for AI processing.
5. Google Gemini AI generates business performance insights.
6. JSON parses the AI-generated response.
7. Google Sheets stores the generated report.
8. Gmail delivers the business performance report.
9. Slack sends a notification containing key business figures.

# Key Features

- Automated sales data retrieval.
- Revenue and order aggregation.
- AI-generated business summaries.
- Business recommendations and insights.
- Automated report storage.
- Email report distribution.
- Slack notifications.
- Scheduled workflow configuration.

# Sample Business Performance Report

The system generated the following sample report dated October 26, 2026.

| Performance Metric | Result |
|---|---:|
| Total Revenue | ₦2,910,000 |
| Completed Orders | 6 |
| Items Sold | 16 |
| Pending Orders | 1 |
| Pending Revenue | ₦500,000 |
| Cancelled Orders | 1 |
| Cancelled Revenue | ₦250,000 |

# AI-Generated Business Insights

The AI-generated summary highlighted the business's revenue performance, completed orders, pending revenue, and cancelled orders.

It also provided recommendations, including:

- Prioritising the conversion of pending orders.
- Investigating cancelled orders to reduce potential revenue losses.
- Developing strategies to increase order volume and average order value.

# Project Screenshots

The screenshots folder contains visual documentation of the automation workflow and its outputs.

- `workflow.png` - Complete Make.com automation workflow.
- `sales-data.png` - Source sales records in Google Sheets.
- `business-report.png` - Generated business report spreadsheet.
- `ai-insights.png` - AI-generated business summary and recommendations.
- `email-report.png` - Automated Gmail report.
- `slack-notification.png` - Slack business report notification.
- `slack-report-metrics.png` - Business performance figures delivered through Slack.

# Skills Demonstrated

- AI integration.
- Workflow automation.
- API and application integration concepts.
- Data aggregation and processing.
- JSON parsing.
- Prompt engineering.
- Business reporting.
- Automation workflow design.

## Learning Outcomes

Through this project, I gained practical experience in integrating AI into business workflows, processing sales information, generating automated reports, and distributing business insights across multiple communication platforms.

I also developed a better understanding of workflow structure, data handling, and the importance of designing efficient automation systems.

# Future Improvements

- Improve workflow efficiency and reduce unnecessary operations.
- Introduce more advanced reporting and data visualisation.
- Improve numerical formatting in generated reports.
- Expand reporting capabilities with additional business metrics.

# Author

**Favour Chinonyerem Ozomagbo**

AI Automation Specialist | Full-Stack Developer

GitHub: https://github.com/favourozomagbo

LinkedIn: https://www.linkedin.com/in/favour-chinonyeremnora
