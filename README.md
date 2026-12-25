# MINI-PPROJECT-EXCEL-AND-POWER-BI-FINAL
Built an interactive three-page Power BI Desktop report from the shopping_trends dataset.
Data Cleaning & Modeling
• Imported shopping_trends in Power Query, fixed the mistakes and errors.
• Added Age Group (18–24 through 65+), Season Order, and Size Order calculated columns, setting Sort by column for Season and Size.
• Created core DAX measures: [Total Revenue], [Total Customers], [Avg Purchase], [Avg Rating], [Subscriber Rate] (27.0%), [Discount Rate] (43.0%), and [Preferred Payment Match %].
Three-Page Dashboard Setup
Each page uses a synced top bar with four Dropdown slicers (Category, Season, Gender, and Subscription Status)
• Sales Overview: Four Card KPIs, a Season × Gender Line chart, a Category Pie chart, and a descending Category → Item Purchased Clustered bar chart with drill-down.
• Customer Profile: An Age Group × Gender Clustered column chart, a Subscription Status Donut chart, a Top 10 Location Clustered bar chart, and a Compact-layout Matrix (Category → Size → Color).
• Checkout & Promo: A single-row Card strip with accent bars, a Payment Method Clustered bar chart, a Frequency of Purchases × Discount Applied 100% stacked bar chart, and a Shipping Type Line and clustered column chart.
