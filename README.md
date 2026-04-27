 built this project because I kept seeing the same operational headache in pharmacy work: no one really sees the inventory data until something goes wrong — a stockout, an expired batch, a cash flow surprise.

The goal was to build a BI solution that makes those problems visible before they happen.

What I actually did:

Designed a Star Schema data model with one fact table (Sales_Data) and two dimension tables (Products_Dim, Inventory_Status), choosing a One-to-Many relationship for sales and One-to-One for inventory to keep queries clean and fast.

Wrote DAX measures to calculate Revenue, COGS, Profit Margins, and Total Inventory Value — including a "Near Expiry Count" using CALCULATE filtered to a 90-day window.

Built a dual-page dashboard: an Executive Overview for financial trends and a dedicated Inventory page with a color-coded Reorder Action List that flags low-stock items automatically.

Applied a teal-and-gold color palette and minimized visual noise to make it usable in a real management meeting, not just a portfolio screenshot.
Skills: Power BI · Data Modeling · DAX · Visualization · Advanced Microsoft Excel · Data Structuring
