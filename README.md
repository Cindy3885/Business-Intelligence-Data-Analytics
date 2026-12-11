
# Business Intelligence & Data Analytics

An interactive business intelligence project demonstrating how small-business data can be transformed into meaningful performance insights to support operational and management decisions.

The project combines an interactive analytics dashboard with an AI-powered Business Intelligence Analyst that interprets business data, identifies potential risks and generates management recommendations.

## Live Dashboard

[**Open the Interactive Business Intelligence Dashboard**](https://cindy3885.github.io/Business-Intelligence-Data-Analytics/)

Hosted using GitHub Pages.

## Project Overview

This project uses a fictional wholesale and supplies business dataset to demonstrate practical business intelligence, data preparation, reporting, analytics and AI-assisted management decision support.

It brings together four business datasets to provide a consolidated view of business performance.

The dashboard processes the data, calculates key performance indicators and visualises business activity. An integrated AI Business Analyst, powered by GroqCloud, provides an additional analytical layer by interpreting the prepared figures and generating contextual business observations.

The project demonstrates how structured business data can be transformed into actionable information for management and operational decision-making.

## Dashboard Features

The interactive dashboard includes:

- Executive KPI overview
- Total sales revenue
- Gross profit and profit margin
- Units sold
- Customer enquiry volume
- Enquiry conversion rate
- Total invoice value
- Outstanding invoice balances
- Monthly revenue and gross profit trends
- Revenue comparisons by product
- Customer enquiry outcome analysis
- Invoice payment status analysis
- Product profitability table
- Automatically calculated management insights
- Interactive monthly reporting filter
- Responsive layout for desktop and mobile screens

## AI Business Intelligence Analyst

<badge>Implemented and operational</badge>

The dashboard includes an AI-powered Business Intelligence Analyst using **GroqCloud** for AI analysis.

The AI component allows users to ask business-related questions and receive analytical responses based on the prepared business datasets.

Rather than simply displaying predefined observations, the AI interprets the supplied figures, explains potential business implications and suggests areas requiring management attention.

### AI Analysis Capabilities

The AI Business Analyst can generate:

- Business performance summaries
- Sales performance explanations
- Revenue and profitability analysis
- Product performance observations
- Customer enquiry and conversion analysis
- Invoice collection and outstanding balance analysis
- Identification of unusual figures and potential anomalies
- Identification of possible operational and financial risks
- Management observations
- Prioritised recommendations and suggested actions
- Answers to natural-language business questions

### Interactive Business Questions

Users can ask questions such as:

- Which area of the business requires the most attention?
- Analyse December's business performance.
- What are the three most important actions management should take next month?
- Identify unusual movements or anomalies in the business data.
- Which products contribute the most revenue and gross profit?
- What potential risks could affect cash flow?
- Where are customer enquiries being lost in the sales process?

### Period-Specific AI Analysis

The AI receives prepared business figures based on the dashboard's selected reporting period.

This allows users to investigate individual months as well as the overall reporting period.

For example, selecting December allows the AI to examine December's sales, profitability, customer enquiries and invoice activity.

### AI Analysis Architecture

The AI integration uses the following architecture:

| Component | Purpose |
|---|---|
| HTML, CSS and JavaScript dashboard | User interface and data processing |
| CSV datasets | Source business information |
| GroqCloud | AI-powered business analysis |
| Cloudflare Worker | Secure intermediary between the dashboard and GroqCloud |
| Groq API | Processes analytical requests and generates responses |
| GitHub Pages | Hosts the interactive dashboard |

The browser sends the prepared business data and the user's question to a Cloudflare Worker.

The Worker communicates with the Groq API and returns the generated analysis to the dashboard.

The Groq API key is stored as a Cloudflare Worker secret rather than being exposed in the public HTML or GitHub repository.

### AI Analysis and Automatic Management Insights

The project contains two separate insight mechanisms:

**1. Automatic Management Insights**

JavaScript calculates predefined observations directly from the business datasets.

**2. AI Business Analyst**

GroqCloud interprets the prepared business figures, responds to natural-language questions, identifies potential issues and produces management recommendations.

Together, these features demonstrate the difference between rule-based reporting and AI-assisted business analysis.

## Excel Data Preparation

Excel was used to work with and review the business datasets before using them in the interactive dashboard.

The following screenshots document the Excel spreadsheet work completed as part of the project.

### Excel Screenshots

![Excel Screenshot 1](1.png)

![Excel Screenshot 2](2.png)

![Excel Screenshot 3](3.png)

![Excel Screenshot 4](4.png)

## Dataset

The project uses four CSV datasets containing fictional business records.

| Dataset | Description |
|---|---|
| `sales_transactions.csv` | Sales transactions, quantities, revenue, costs and gross profit |
| `customer_enquiries.csv` | Customer enquiries, lead sources, estimated values and conversion outcomes |
| `invoices.csv` | Invoice values, payments, outstanding balances and payment statuses |
| `products.csv` | Product names, categories, selling prices and unit costs |

**Reporting period:** January–December 2025  
**Currency:** South African rand (ZAR)

The dashboard loads and processes the datasets directly in the browser.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Excel | Spreadsheet-based data preparation and review |
| HTML5 | Dashboard structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Data processing, calculations and interactivity |
| Chart.js | Interactive data visualisations |
| CSV | Structured business datasets |
| GroqCloud | AI-powered business analysis |
| Groq API | AI response generation |
| Cloudflare Workers | Secure API intermediary and backend processing |
| GitHub | Version control and project documentation |
| GitHub Pages | Dashboard hosting |

## Business Intelligence & Analysis

### 1. Sales Performance

- Total revenue analysis
- Monthly sales trends
- Sales volume analysis
- Gross profit calculations
- Product revenue comparisons
- Average transaction value

### 2. Customer Enquiry Analysis

- Enquiry volumes
- Lead outcomes
- Conversion rates
- Customer acquisition insights
- Potential sales opportunities
- Sales pipeline observations

### 3. Financial Performance

- Invoice values
- Payments received
- Outstanding balances
- Overdue invoice exposure
- Gross profit margins
- Product-level profitability

### 4. Management Reporting

The dashboard automatically calculates key performance indicators and generates observations from the available business data.

These insights help highlight revenue performance, profitability, product performance, customer conversion and outstanding payment concerns.

### 5. AI-Assisted Business Analysis

The integrated AI Business Analyst adds a conversational analytical layer to the dashboard.

It can interpret business performance, investigate potential anomalies, explain financial and operational observations and suggest practical management actions.

The AI analysis is generated from the prepared dataset supplied with each request. Its observations are intended to support management review rather than replace accounting verification or professional business judgement.

## Skills Demonstrated

- Business intelligence and reporting
- Excel-based data preparation
- Data organisation and validation
- CSV data handling
- Business performance analysis
- Revenue and profitability calculations
- Customer enquiry and conversion analysis
- Financial reporting
- KPI development
- Data visualisation
- Interactive dashboard development
- JavaScript data processing
- Responsive web design
- AI-assisted business analysis
- Natural-language AI interaction
- AI API integration
- Backend API communication
- Cloudflare Worker configuration
- API key and secret management
- GitHub version control
- Digital reporting solutions

## Project Structure

```text
Business-Intelligence-Data-Analytics/
│
├── index.html
├── README.md
│
├── customer_enquiries.csv
├── invoices.csv
├── products.csv
├── sales_transactions.csv
│
├── 1.png
├── 2.png
├── 3.png
└── 4.png
```

The Cloudflare Worker is deployed separately and is not stored in the public repository.

## Deployment

The interactive dashboard is hosted using GitHub Pages.

**Repository:**  
[Business Intelligence & Data Analytics – GitHub Repository](https://github.com/Cindy3885/Business-Intelligence-Data-Analytics)

**Live Dashboard:**  
[Open Interactive Dashboard](https://cindy3885.github.io/Business-Intelligence-Data-Analytics/)

The dashboard loads the CSV datasets directly from the repository and processes the records in the browser.

AI analysis requests are sent to the separately hosted Cloudflare Worker, which communicates securely with GroqCloud.

## Project Status

| Component | Status |
|---|---|
| Fictional business datasets | Complete |
| Excel data preparation screenshots | Documented |
| Interactive HTML dashboard | Implemented |
| KPI calculations | Implemented |
| Chart visualisations | Implemented |
| Monthly reporting filter | Implemented |
| Automatic management insights | Implemented |
| AI Business Intelligence Analyst | Implemented |
| GroqCloud API integration | Operational |
| Cloudflare Worker backend | Deployed |
| Natural-language business questions | Operational |
| AI-generated management recommendations | Operational |
| GitHub Pages deployment | Configured |

## Data Disclaimer

All business names, customers, transactions and financial figures are fictional and are used solely for portfolio demonstration purposes.

AI-generated observations and recommendations are based on the supplied demonstration data and should be independently verified before being used for real business decisions.

---

**Created by Cindy Swigelaar**

*Independent Business Operations & Digital Solutions Portfolio*
