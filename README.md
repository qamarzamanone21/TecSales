# TEC Report (private)

Sales, PO received, enquiry tracker, follow-ups, market potential and forecast, monthly or quarterly.

## Use
1. Download this repository (Code > Download ZIP), unzip, open `index.html` in Chrome or Edge.
2. Click **Download template**, or use your own sheets.
3. Click **Load Excel files** and select all files together.
4. **Print / PDF** saves the current view. **Export clean Excel** gives one standard workbook.

Your Excel data is read inside the browser and is not uploaded. Internet is needed to load the Excel library.

## Sheet rules
- Sheet or file name contains: Sales / Invoice, PO, Enquiry / Inquiry, Follow, or Market / Potential.
- Headers: Date, Client, Ref, System, Value, Status, Owner, Probability, NextDate. Client is required.
- Text dates are read as day/month/year. Quarters are calendar quarters (Q1 = Jan to Mar).

## Private GitHub
Create a repository, choose **Private**, then **Add file > Upload files**. Never upload business Excel files.
Do not turn on GitHub Pages: the published site can be public even when the repository is private.

## Power BI (free Desktop)
Export the clean Excel, then use `powerbi/queries.pq` and `powerbi/measures.dax`. Build visuals from those measures.
Online sharing in Power BI needs a paid licence; do not use "Publish to web" for company data.
