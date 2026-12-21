# 📊 Uber Ride Analysis Dashboard

An interactive Power BI dashboard that analyses Uber booking performance, revenue, ride distance, customer activity, and vehicle-type performance.

## Project Objective

To transform ride booking data into meaningful insights about operations and customer behaviour, and support data-driven decision-making.

## Dashboard Overview

A single-page report with KPI cards, booking status charts, a route table, and a period filter.

**KPI cards:** Total Bookings, Total Revenue (INR), Total Distance (KM), Lost Bookings

**Visuals:**
- Completed, Incomplete, and Cancelled Bookings by vehicle type (donut charts)
- Customer-wise ride activity (bar chart)
- Monthly Distance trend (line chart)
- Distance by Vehicle Type (bar chart)
- Top Routes table showing pickup location, drop location, and distance

**Filter:** Period selection

## Data Model

- **Bookings:** booking ID, customer ID, vehicle type, booking status, month, distance (KM)
- **Top Routes:** pickup location, drop location, total distance, total revenue (INR)
- **Vehicle Summary:** completed, incomplete, and lost bookings by vehicle type
- **Period selection:** a selector table for filtering by time period

## Business Questions Answered

- How many bookings are completed, cancelled, or incomplete?
- How much revenue do the bookings generate?
- Which vehicle types perform best?
- Which customers are the most active?
- Which pickup-to-drop routes are the most popular?
- How does ride distance change month to month?

## Tools Used

- **SQL:** data cleaning and preparation
- **Power BI:** data modelling and visualisation
- **DAX:** calculated measures and KPIs

## Skills Demonstrated

- Data Cleaning and Transformation
- Data Modelling
- DAX Measures and KPI Analysis
- Dashboard Development
- Data Visualisation
- Business Intelligence

## How to Open

1. Download `Uber.pbix` from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).

## Author

**Mohammed Thameem TD** | Data Analyst
📧 mohammedthameemtd@gmail.com
📍 Kasaragod, Kerala, India

**Areas of Interest:** Data Analytics | Business Intelligence | Power BI | SQL
