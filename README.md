# Inadian-Airlines-Analysis-Dashboad
Interactive Power BI dashboard analysing 40,000 Indian airline flights (2023-2026): passengers, revenue, profit, customer ratings, fuel efficiency &amp; CO₂ across IndiGo, Air India, SpiceJet, Akasa Air and Star Air.
<div align="center">
✈️ Indian Airlines Analysis Dashboard
Performance • Passengers • Revenue • Ratings
An interactive Power BI dashboard analysing 40,000 flights of India's five major airlines (Jan 2023 – Oct 2026).
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0A5599?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
<img src="images/dashboard-full.jpg" alt="Indian Airlines Analysis Dashboard" width="100%">
</div>
---
📑 Table of Contents
Project Overview
Dashboard Screenshots
Key KPIs
Airline-wise Summary
Key Insights
Business Questions Answered
Dataset
Tools & Skills
Repository Structure
How to Use
Author
---
📌 Project Overview
The objective of this project is to transform raw airline data into meaningful business insights using Power BI. The dashboard evaluates operational, financial and customer-related metrics across IndiGo, Air India, SpiceJet, Akasa Air and Star Air, helping to:
Compare airline contributions in traffic, revenue and profit
Track passenger movement and seasonal demand
Evaluate customer satisfaction, fuel efficiency and cost structure
Support data-driven business planning and decision-making
🖼️ Dashboard Screenshots
1. Full Dashboard
![Full Dashboard](images/dashboard-full.jpg)
2. Power BI Desktop View (with interactive slicers)
![Power BI View](images/dashboard-powerbi-view.png)
Dashboard Components
Component	Visual Type	Purpose
KPI Cards	Card	Flights, seats, passengers, fuel efficiency, duration, CO₂
Month / Year / Airline Slicers	Slicer	Interactive filtering of the entire dashboard
Flight Distribution by Airline	Donut chart	Share of flights per airline
Average Customer Rating by Airline	Bar chart	Customer satisfaction comparison
Revenue, Operating Cost & Profit	Clustered column	Financial performance by airline
Monthly Passenger Trend	Line chart	Seasonal demand pattern
📊 Key KPIs
✈️ Total Flights	💺 Seat Capacity	👥 Total Passengers	⛽ Fuel Efficiency	⏱️ Avg Flight Duration	🍃 CO₂ per Passenger
~40K	~7M	~6M	2.66	182.24 min	68.43
🏢 Airline-wise Summary
Airline	Flights	Passengers	Revenue (₹ bn)	Est. Profit (₹ bn)	Avg Rating
IndiGo	16,075	1.99M	10.3	4.5	4.07
Air India	9,210	1.89M	15.2	11.7	4.15
SpiceJet	7,122	0.84M	4.2	1.3	3.62
Akasa Air	4,816	0.75M	3.4	1.5	3.96
Star Air	2,777	0.14M	0.6	-0.6	3.84
🔍 Key Insights
IndiGo dominates traffic: ~40% of all flights (16.08K) and the highest passenger count (~2M).
Air India is the most profitable: highest revenue (~₹15bn) and profit (~₹11.7bn), despite fewer flights than IndiGo.
Customer satisfaction: Air India (4.15) and IndiGo (4.07) lead; SpiceJet (3.62) is the lowest rated.
Star Air is the only airline with a negative estimated profit.
Seasonality: passenger traffic peaks in April–May (~0.66–0.67M) and dips to its lowest in November (~0.32M).
❓ Business Questions Answered
Which airline dominates overall passenger traffic?
How many flights does each airline operate?
How do customer ratings vary across airlines?
What are the revenue and profit contributions of each airline?
How do operating costs compare across airlines?
During which months does passenger traffic peak?
How efficiently is seat capacity utilised?
What is the fuel efficiency across airlines?
Which airports record the highest departure traffic?
Which airports receive the highest arrival traffic?
🗂️ Dataset
File: `data/Indian_Airlines_Dataset.xlsx`
Sheet	Rows	Description
`Flight_Data`	40,000	Flight-level data with 38 columns
`Aircraft_Images`	5	Aircraft image URLs used in the dashboard
Column groups in `Flight_Data`:
Category	Columns
Flight	Flight_ID, Flight_Number, Date, Airline, Airline_Code
Aircraft	Aircraft_ID, Aircraft_Model, Aircraft_Type, Seat_Capacity
Route	Origin/Destination Airport, City, Region, Route, Distance_km
Timing	Scheduled/Actual_Departure, Flight_Duration_Min, Departure/Arrival_Delay_Min, On_Time_Flag, Cancelled_Flag
Passengers	Passengers, Load_Factor_Pct, Average_Ticket_Fare_INR
Finance	Revenue_INR, Operating_Cost_INR_Est, Estimated_Profit_INR
Efficiency	Fuel_Used_Litres_Est, Fuel_Efficiency_L_per_100km_Est, CO2_Emissions_Tonnes_Est
Experience	Customer_Rating, Customer_Complaints, Baggage_Issues
🧰 Tools & Skills
Power BI Desktop – data modelling, DAX measures, visuals, slicers
Microsoft Excel – data source
PowerPoint – project presentation
Skills: Data Cleaning · Data Modelling · DAX · Data Visualization · Business Insights
📁 Repository Structure
```
Indian-Airlines-Analysis-Dashboard/
├── dashboard/
│   └── Indian_Airlines_Analysis_Dashboard.pbix
├── data/
│   └── Indian_Airlines_Dataset.xlsx
├── presentation/
│   └── Indian_Airlines_Project_Presentation.pptx
├── images/
│   ├── dashboard-full.jpg
│   └── dashboard-powerbi-view.png
├── .gitignore
├── LICENSE
└── README.md
```
🚀 How to Use
Clone the repository
```bash
   git clone https://github.com/<your-username>/Indian-Airlines-Analysis-Dashboard.git
   ```
Open `dashboard/Indian_Airlines_Analysis_Dashboard.pbix` in Power BI Desktop (free from Microsoft).
If a data source error appears: Home → Transform data → Data source settings → Change Source, then select `data/Indian_Airlines_Dataset.xlsx`.
Use the Month, Year and Airline slicers to explore the data.
👤 Author
Your Name
LinkedIn · GitHub
📄 License
This project is licensed under the MIT License.
---
<div align="center">⭐ If you found this project useful, please give it a star! ⭐</div>
