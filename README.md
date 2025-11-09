# Sales-Performance-Dashboard-E-commerce

📊 Chocolate Shipments Analysis — Power BI Dashboard
📁 Project Overview

This project analyzes chocolate product shipments across various geographic regions.
The goal is to provide actionable insights into:

Total shipment amount & units shipped

Shipment trends over time

Comparison of delivered vs cancelled shipments

Performance breakdown by Supplier (SPID), Product (PID), and Geography (GID)

The dashboard is built using Power BI Desktop and connected to an Excel dataset.

🗂️ Dataset Details

Source file: sample-chocolate-shipments-data-all-Apr-2025.xlsx

Column Name	Description
ShipmentID	Unique identifier for each shipment
SPID	Supplier ID
PID	Product ID
GID	Geography ID (region of shipment)
Shipdate	Date of shipment
Amount	Total shipment value (₹ / $ / etc.)
Boxes	Number of boxes shipped
Order_Status	Current status of shipment (Delivered / Cancelled / Pending)
📈 Dashboard Features

✅ Key Metrics Cards

Total Shipment Amount

Total Boxes Shipped

No. of Shipments

Delivery Success %

✅ Interactive Visuals

Shipment trend over months

Supplier-wise shipment performance

Product-wise revenue distribution

Region heatmap (GID)

Delivered vs Cancelled order comparison

✅ Filters / Slicers

Date Range

Supplier

Product

Shipment Status

💡 Insights Derived

Some examples of insights this dashboard helps discover:

Which supplier contributes the highest revenue?

What months have peak shipping volume?

Which products have the highest cancellation rates?

Which region has the highest demand?

🛠️ Tech Stack
Tool	Purpose
Power BI Desktop (.pbix)	Data modelling & dashboard development
Excel (.xlsx)	Data source
DAX	Measures & calculated fields
📦 Files in this Repository
File	Description
powerbi-report.pbix	Main Power BI dashboard file
sample-chocolate-shipments-data-all-Apr-2025.xlsx	Dataset used for the dashboard
README.md	Project documentation
▶️ How to Use

Download the repository or clone it:

git clone <repo-link>


Open the .pbix file using Power BI Desktop.

View, interact, and apply filters on the dashboard.

🔮 Future Enhancements

Tracking shipment delivery SLA performance

Forecasting shipments with Power BI AI visual

Adding product names and supplier names mapping tables

✍️ Author

Krishna Vamsi Bommireddy
Power BI / Data Analytics | SQL | Data Visualization
