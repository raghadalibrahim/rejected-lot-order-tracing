# Rejected Lot Order Tracing

Find orders linked to a lot that failed quality inspection. This manual n8n workflow reads three Google Sheets tabs and separates units still awaiting warehouse review from units already shipped. It does not change orders or stop shipments.

![Rejected Lot Order Tracing Workflow](1.png)

> The screenshot shows the original Arabic workflow. The downloadable version uses English node names, spreadsheet headers, status values and messages.

## Try a partially shipped order

Create three tabs in one Google spreadsheet. Paste each tab-separated example into A1 of the matching tab. Format identifiers as plain text to preserve leading zeros.

### Quality Incidents

~~~tsv
Incident ID	SKU	Lot ID	Quality Decision	Reason	Inspection Reference	Quality Owner
INC-1	SKU-1	LOT-5	Rejected	Color mismatch	QC-5	Hala
~~~

### Lot Allocations

~~~tsv
Allocation ID	SKU	Lot ID	Order ID	Order Line	Quantity	Allocation Status	Warehouse Owner
AL-1	SKU-1	LOT-5	ORD-1	L1	10	Allocated	Sara
~~~

### Shipment Lines

~~~tsv
Shipment Line ID	Allocation ID	SKU	Lot ID	Quantity	Shipment Status	Shipment Reference	Shipping Owner
SH-1	AL-1	SKU-1	LOT-5	3	Shipped	SHIP-2	Layan
~~~

## Run the trace

1. Import workflow.json into n8n. In **Incident Settings**, set spreadsheetId to the ID between /d/ and /edit in the spreadsheet URL. Use INC-1 for incidentId.
2. Connect Google Sheets OAuth in **Read Quality and Logistics Records**.
3. Run manually and open **Affected Orders Report**.

Expect **affected_orders** for ORD-1. Of the ten units allocated, three shipped under SHIP-2 and seven remain for warehouse review. Change Shipped to Scheduled and run again. All ten units now remain for review because a scheduled shipment has not left the warehouse.

## Prepare real records

- Use one Rejected incident record with an inspection reference and owner. Match both SKU and Lot ID across tabs.
- Use unique allocation IDs and shipment line IDs. Split shipments across separate lines for each allocation. Use whole quantities in the same unit throughout.
- Allocation status must be Allocated or Cancelled. Shipment status must be Shipped, Scheduled or Cancelled.

## Interpret the report

Review impacts for order lines, quantities, shipment references and responsible staff. The ordersFound field counts distinct orders.

An **incomplete_trace** means the list is partial. Inspect reviews and ambiguous records for missing links, duplicate IDs or conflicting quantities. A **no_matches_in_export** result applies only to the supplied data. Check that all three exports are complete and cover the same period before making shipping decisions.
