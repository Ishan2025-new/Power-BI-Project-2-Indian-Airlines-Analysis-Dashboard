# ✈️ Indian Airlines Analysis Dashboard

## 📌 Project Overview

The **Indian Airlines Analysis Dashboard** is an interactive Power BI project designed to analyze and visualize the operational and business performance of major Indian airlines.

The dashboard provides insights into flight operations, passenger traffic, seat capacity, revenue, operating costs, estimated profit, fuel efficiency, carbon emissions, and customer satisfaction.

It covers five major Indian airlines:

- Air India
- IndiGo
- SpiceJet
- Akasa Air
- Star Air

The project uses interactive filters, KPI cards, charts, and airport-level tables to make airline performance analysis easier and more effective.

## 🎯 Project Objectives

- Analyze flight distribution across different airlines.
- Monitor passenger traffic and seat capacity.
- Compare airline revenue, operating costs, and estimated profits.
- Understand monthly passenger trends.
- Evaluate customer satisfaction across airlines.
- Analyze fuel efficiency and CO₂ emissions.
- Identify major origin and destination airports.
- Provide an interactive platform for airline performance comparison.

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **Microsoft Excel** – Dataset storage and data preparation.
- **DAX** – KPI calculations and analytical measures.
- **Data Visualization** – Interactive charts, tables, and KPI cards.

## 📂 Project Files

| File | Description |
|---|---|
| `Dashboard (30-11-2026).pbix` | Power BI dashboard file |
| `Indian_Airlines_Dataset.xlsx` | Source dataset |
| `Dashboard.jpg` | Dashboard overview screenshot |
| `Route and City Analysis.jpg` | Airport and route analysis screenshot |
| `Images/` | Image Icon and Logos |

## Screenshots

1. Indian Airlines Performance Dashboard

This dashboard provides an overview of airline performance, including total flights, passenger capacity, revenue, estimated profit, customer ratings, and monthly passenger trends.

![Dashboard](Dashboard.jpg)

2. Airport, Route & City Analysis

This dashboard provides detailed insights into origin and destination airports, city-wise flight distribution, and airport-level flight counts.

![Route and City Analysis](Route_and_City_Analysis.jpg)

## 📊 Dataset Description

The Excel dataset contains two worksheets:

### 1. Flight_Data

Contains 40,000 flight records covering the period from 2023 to 2025.

Important columns include:

- Flight_ID
- Flight_Number
- Date
- Airline
- Airline_Code
- Aircraft_ID
- Aircraft_Model
- Aircraft_Type
- Seat_Capacity
- Origin_Airport
- Origin_Airport_Name
- Origin_City
- Destination_Airport
- Destination_Airport_Name
- Destination_City
- Route
- Distance_km
- Scheduled_Departure
- Actual_Departure
- Flight_Duration_Min
- Departure_Delay_Min
- Arrival_Delay_Min
- On_Time_Flag
- Cancelled_Flag
- Passengers
- Load_Factor_Pct
- Average_Ticket_Fare_INR
- Revenue_INR
- Fuel_Used_Litres_Est
- Fuel_Efficiency_L_per_100km_Est
- CO2_Emissions_Tonnes_Est
- Customer_Rating
- Customer_Complaints
- Baggage_Issues
- Operating_Cost_INR_Est
- Estimated_Profit_INR

### 2. Aircraft_Images

Contains airline and aircraft information, including:

- Airline
- Airline_Code
- Aircraft_Display_Name
- Aircraft_Image_URL

This worksheet supports the aircraft image presentation in the dashboard.

## 📈 Dashboard Features

### 1. Interactive Filters

The dashboard provides interactive filtering options:

- Month filters (January–December).
- Year filters (2023–2026).
- Airline filters (Air India, Akasa Air, IndiGo, SpiceJet, and Star Air).

These filters help users explore airline performance across different time periods and airlines.

### 2. Key Performance Indicators (KPIs)

The dashboard displays six major KPI cards:

| KPI | Displayed Value |
|---|---:|
| Total Flights | 40K |
| Seat Capacity | 7M |
| Total Passengers | 6M |
| Fuel Efficiency | 2.66 |
| Average Flight Duration | 182.24 |
| CO₂ Per Passenger | 68.43 |

### 3. Flight Distribution by Airline

A doughnut chart illustrates the distribution of flights across the five airlines.

The displayed distribution is:

- IndiGo – 40.19%
- Air India – 23.03%
- SpiceJet – 17.81%
- Akasa Air – 12.04%
- Star Air – 6.94%

### 4. Average Customer Rating

A horizontal bar chart compares customer ratings across airlines.

It helps identify differences in customer satisfaction.

### 5. Revenue, Operating Cost & Estimated Profit

A clustered column chart compares three financial indicators:

- Revenue
- Estimated Profit
- Operating Cost

The visualization helps compare the financial performance of different airlines.

### 6. Monthly Passenger Trend

A line chart presents passenger traffic from January to December.

It helps identify monthly variations, passenger growth patterns, and seasonal trends.

### 7. Airport & City Analysis

The second dashboard view focuses on origin and destination airport analysis.

It includes two interactive tables:

**Origin Airport Analysis**
- Origin Airport Name
- Origin City
- Flight Count

**Destination Airport Analysis**
- Destination Airport Name
- Destination City
- Flight Count

Both tables provide airport-level flight counts and include total records for comparison.

## 🚀 How to Use the Project

1. Download or clone this project repository.
2. Open `Dashboard (30-11-2026).pbix` using Power BI Desktop.
3. If required, update the Excel data source path.
4. Refresh the dataset in Power BI.
5. Use the month and year filters to explore flight trends.
6. Select individual airlines to compare their performance.
7. Explore the charts to understand financial and operational performance.
8. Navigate to the airport analysis view to examine origin and destination airport statistics.

## 💡 Key Insights

The dashboard helps users explore:

- IndiGo's contribution to the overall flight distribution.
- Differences in customer ratings among airlines.
- Financial performance and estimated profitability.
- Monthly passenger traffic patterns.
- Airport-wise origin and destination flight activity.
- Operational efficiency and environmental indicators.

## 🎯 Business Applications

This dashboard can be useful for:

- Airline performance monitoring.
- Aviation industry analysis.
- Passenger traffic analysis.
- Financial performance evaluation.
- Airport operations analysis.
- Business intelligence and decision-making.

## 👨‍💻 Project Type

**Domain:** Airline Industry

**Project Category:** Data Analytics & Business Intelligence

**Primary Tool:** Microsoft Power BI

**Dataset Format:** Microsoft Excel (.xlsx)

## Author

Rudrashis Chowdhury

---

⭐ If you find this project useful, consider giving this repository a star!

**Indian Airlines Analysis Dashboard – Transforming Airline Data into Meaningful Business Insights.**
