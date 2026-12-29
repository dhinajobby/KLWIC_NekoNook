# NekoNook

**KLWIC Business Analytics Hackathon**  
Theme: Empowering MSMEs through Data-Driven Intelligence

## Basic Details

**Team Name:** Codestorm

**Team Members:**
- Dhina Jobby - Adi Shankara institute of engineering and technology
- Malavika A - Adi Shankara institute of engineering and technology

**Hosted Project Link (if available):** [[Link]](https://dhinajobby.github.io/KLWIC_NekoNook/)

## Project Description
 NekoNook Intelligence is a web dashboard that helps a small business make decisions from its own data instead of guesswork. It is demonstrated on a Japanese-style gaming café, using 180 days of synthetic booking, sales, inventory and feedback data.

## Problem Statement
Small businesses collect data but rarely have the tools or skills to analyse it, so pricing, stock and marketing decisions are often made on intuition.

## Proposed Solution
We propose NekoNook Intelligence, an AI-enabled analytics dashboard that turns an MSME's everyday business records into clear decisions. The prototype uses synthetic data from a gaming café.
The solution works in four steps:

- Collect: bookings, sales, inventory, operations and feedback data are read from an Excel file.
- Analyse: Python measures revenue, profit, room use, peak hours, stock levels and customer behaviour.
- Predict: a regression model forecasts revenue and booking demand for up to 30 days, and k-means clustering groups customers.
- Recommend: the dashboard suggests actions, such as pausing excess stock orders, filling quiet weekdays and winning back inactive customers.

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
- **Database and Tools:** none

### System Architecture
Excel dataset
      ↓
build.py (cleaning, analysis, forecasting, clustering)
      ↓
Results as JSON, inserted into template.html
      ↓
index.html (interactive dashboard in the browser)

## Data Analytics and AI
- **Dataset:** A synthetic dataset of the gaming cafe nekonook covering 180 days (1 July to 27 December 2026). It includes bookings, customers, rooms, games, snack sales, inventory, operations and feedback, with no real customer records.
- **Data Analysis:** Python (pandas, NumPy) processes the Excel data to measure revenue, profit, room use, peak hours, game popularity, stock levels and customer behaviour. The results are built into an interactive web dashboard.
- **AI and Forecasting:** Linear regression on trend and day of week forecasts revenue and booking demand, and k-means clustering groups customers. Tested on the last 28 days, held out from training, the forecast error (WAPE) was 10.3% for total revenue, 12.5% for room revenue and 7.4% for booked room-hours. All beat a repeat-last-week baseline.
- **Insights and Recommendations:** Snacks are heavily overstocked, so pause reorders. Room use is about 34% on weekdays against 49% on weekends, so trial weekday offers. Send comeback offers to 22 inactive customers, and test reminders and deposits to reduce the 204 cancellations and no-shows.

## Business Impact
NekoNook Intelligence helps MSME owners replace guesswork with evidence by bringing sales, demand, inventory and customer insights into one dashboard.

- Better decisions: forecasts and peak-time analysis help owners plan staff, stock and offers in advance.
- Lower costs: stock-cover tracking shows overstocked items, so less money is tied up in inventory.
- Higher profitability: weekday offers, comeback campaigns and fewer no-shows could increase revenue. These gains have not yet been tested in a real business.
- Feasibility: it uses free, open-source tools and static hosting, with no server or database to maintain.
- Scalability: the same approach can be adapted to cafés, salons, shops and other MSMEs. This needs changes to match each business's data, and larger deployments would need a database and automatic data updates. feasibility and scalability.]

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
<img width="1900" height="919" alt="image" src="https://github.com/user-attachments/assets/d4c5d7dc-be1b-4bbb-b2f2-a55353c44093" />

The NekoNook Intelligence dashboard shows revenue, profit, bookings, monthly trends, room performance and popular games in one place, with tabs for forecasts, inventory, customers and recommendations.
<img width="1902" height="912" alt="image" src="https://github.com/user-attachments/assets/0ae9fd60-5f39-43a1-931a-7baabc912c82" />

Demand forecasting predicts revenue and booked room-hours for the next 7, 14 or 30 days, helping owners plan staff, stock and offers in advance.

## Project Demo
[Demo video link, if available.]

## Team Contributions
- Dhina: Set up Github repo, ran and tested the code, publish website
- Malavika: acquired and rewieved dataset, and wrote the project documentation

---
Built at the KLWIC Business Analytics Hackathon.
