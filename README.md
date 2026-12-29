# NekoNook

**KLWIC Business Analytics Hackathon**  
Theme: Empowering MSMEs through Data-Driven Intelligence

## Basic Details

**Team Name:** Codestorm

**Team Members:**
- Dhina Jobby - ASIET
- Malavika A - ASIET

**Hosted Project Link (if available):** [Link]

## Project Description
 NekoNook Intelligence is a web dashboard that helps a small business make decisions from its own data instead of guesswork. It is demonstrated on a Japanese-style gaming café, using 180 days of synthetic booking, sales, inventory and feedback data.

## Problem Statement
Small businesses collect data but rarely have the tools or skills to analyse it, so pricing, stock and marketing decisions are often made on intuition.

## Proposed Solution
We propose NekoNook Intelligence, an AI-enabled analytics dashboard that turns an MSME's everyday business records into clear decisions. The prototype uses synthetic data from a gaming café.
The solution works in four steps:

Collect: bookings, sales, inventory, operations and feedback data are read from an Excel file.
Analyse: Python measures revenue, profit, room use, peak hours, stock levels and customer behaviour.
Predict: a regression model forecasts revenue and booking demand for up to 30 days, and k-means clustering groups customers.
Recommend: the dashboard suggests actions, such as pausing excess stock orders, filling quiet weekdays and winning back inactive customers.

## Key Features
- Overview: revenue, profit, bookings, monthly trends, room performance and popular games.
- Demand forecasting: predicts revenue and booked room-hours for the next 7, 14 or 30 days.
- Peak-time analysis: shows busy and quiet slots by day and start time.
- Inventory: tracks stock cover and margins, and suggests when to order or pause.
- Customer insights: groups customers by visits, spending and recency, and summarises feedback.
- Advisor: gives recommendations and a what-if tool for testing weekday discounts.

## Technical Details
- **Languages:** Python, HTML, CSS, JavaScript
- **Frameworks and Libraries:** pandas, NumPy, scikit-learn, openpyxl, Google Fonts. No front-end framework is used, and charts are drawn with SVG and CSS.
- **Database and Tools:** [Database and tools used]

### System Architecture
Excel dataset
      ↓
build.py (cleaning, analysis, forecasting, clustering)
      ↓
Results as JSON, inserted into template.html
      ↓
index.html (interactive dashboard in the browser)

## Data Analytics and AI
- **Dataset:** [Data used and its source; mention if synthetic.]
- **Data Analysis:** [How the data is processed and analysed.]
- **AI and Forecasting:** [Models or methods used and how results were tested.]
- **Insights and Recommendations:** [Key findings and actionable recommendations generated.]

## Business Impact
[How does the solution help MSMEs improve decision-making, reduce costs or increase profitability? Briefly explain its feasibility and scalability.]

## Installation and Setup

### Installation
```bash
[Installation commands]
```

### Run
```bash
[Run commands]
```

[Include any required configuration or sample data instructions. Do not include secrets or API keys.]

## Screenshots

![Dashboard](screenshots/dashboard.png)
[Brief description of the dashboard.]

![Key Feature](screenshots/feature.png)
[Brief description of the feature.]

## Project Demo
[Demo video link, if available.]

## Team Contributions
- [Member name]: [Contribution]
- [Member name]: [Contribution]

---
Built at the KLWIC Business Analytics Hackathon.
