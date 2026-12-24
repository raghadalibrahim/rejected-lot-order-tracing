# Security and data handling

- Store Google Sheets credentials in n8n. Prefer read-only access to the required spreadsheet.
- All three ranges are read before filtering. Restrict access to execution history containing staff names, inspection findings and order references.
- Use synthetic records for demonstrations. Remove pinned data, spreadsheet IDs and private details before sharing exports or screenshots.
- Verify the original inspection and shipment evidence before acting on a report.
