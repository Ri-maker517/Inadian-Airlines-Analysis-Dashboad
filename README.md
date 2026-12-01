# ✈️ Indian Airlines Analysis Dashboard

An interactive **Power BI** dashboard that analyses operational, financial and customer-experience performance of five major Indian airlines — **IndiGo, Air India, SpiceJet, Akasa Air and Star Air** — across **40,000 flights (Jan 2023 – Oct 2026)**.

![Dashboard Preview](images/dashboard-full.jpg)

---

## 📌 Project Objective

Transform raw airline data into business insights to:

- Compare airline contributions in traffic, revenue and profit
- Track passenger movement and seasonal demand
- Evaluate customer satisfaction, fuel efficiency and cost structure
- Support data-driven business planning and decision-making

## 📊 Key KPIs

| KPI | Value |
|---|---|
| Total Flights | ~40K |
| Seat Capacity | ~7M |
| Total Passengers | ~6M |
| Fuel Efficiency | 2.66 |
| Avg Flight Duration | 182.24 min |
| CO₂ per Passenger | 68.43 |

## 🔍 Key Insights

- **IndiGo** operates the most flights (**16.08K, ~40%** of total), followed by Air India (23%) and SpiceJet (18%).
- **Air India** leads in revenue (~₹15bn) and profit (~₹12bn); **IndiGo** is second (~₹10bn revenue, ~₹4bn profit).
- **Customer ratings:** Air India and IndiGo (4.1) lead, while **SpiceJet (3.6)** is lowest.
- **Star Air** is the only airline with a negative estimated profit (~ -₹1bn).
- **Seasonality:** passenger traffic peaks in **April–May (~0.66–0.67M)** and dips to its lowest in **November (~0.32M)**, with another low in September (~0.35M).

## 🖼️ Screenshots

### Full Dashboard
![Full Dashboard](images/dashboard-full.jpg)

### Power BI Desktop View (interactive slicers)
![Power BI View](images/dashboard-powerbi-view.png)

## 🛠️ Dashboard Features

- **KPI cards** – flights, seats, passengers, fuel efficiency, duration, CO₂
- **Slicers** – filter by Month, Year and Airline
- **Flight Distribution by Airline** – donut chart
- **Average Customer Rating by Airline** – bar chart
- **Revenue, Operating Cost & Estimated Profit by Airline** – clustered column chart
- **Monthly Passenger Trend** – line chart

## ❓ Business Questions Answered

1. Which airline dominates overall passenger traffic?
2. How many flights does each airline operate?
3. How do customer ratings vary across airlines?
4. What are the revenue and profit contributions of each airline?
5. How do operating costs compare across airlines?
6. During which months does passenger traffic peak?
7. How efficiently is seat capacity utilised?
8. What is the fuel efficiency across airlines?
9. Which airports record the highest departure traffic?
10. Which airports receive the highest arrival traffic?

## 🗂️ Dataset

File: [`data/Indian_Airlines_Dataset.xlsx`](data/Indian_Airlines_Dataset.xlsx)

| Sheet | Rows | Description |
|---|---|---|
| `Flight_Data` | 40,000 | Flight-level data, 38 columns |
| `Aircraft_Images` | 5 | Airline aircraft image URLs used in the dashboard |

**Main column groups in `Flight_Data`:**

| Category | Columns |
|---|---|
| Flight | Flight_ID, Flight_Number, Date, Airline, Airline_Code |
| Aircraft | Aircraft_ID, Aircraft_Model, Aircraft_Type, Seat_Capacity |
| Route | Origin/Destination Airport, City, Region, Route, Distance_km |
| Timing | Scheduled/Actual_Departure, Flight_Duration_Min, Departure/Arrival_Delay_Min, On_Time_Flag, Cancelled_Flag |
| Passengers | Passengers, Load_Factor_Pct, Average_Ticket_Fare_INR |
| Finance | Revenue_INR, Operating_Cost_INR_Est, Estimated_Profit_INR |
| Efficiency | Fuel_Used_Litres_Est, Fuel_Efficiency_L_per_100km_Est, CO2_Emissions_Tonnes_Est |
| Experience | Customer_Rating, Customer_Complaints, Baggage_Issues |

## 🧰 Tools & Skills

- **Power BI Desktop** – data modelling, DAX measures, visuals, slicers
- **Microsoft Excel** – data source
- **PowerPoint** – project presentation
- Skills: Data Cleaning · Data Modelling · DAX · Data Visualization · Business Insights

## 📁 Repository Structure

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

## 🚀 How to Use

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/Indian-Airlines-Analysis-Dashboard.git
   ```
2. Open `dashboard/Indian_Airlines_Analysis_Dashboard.pbix` in **Power BI Desktop** (free download from Microsoft).
3. If Power BI shows a data source error: **Home → Transform data → Data source settings → Change Source**, then point it to `data/Indian_Airlines_Dataset.xlsx`.
4. Use the Month, Year and Airline slicers to explore the data.

## 👤 Author

**Your Name**
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---
⭐ If you found this project useful, please give it a star!
