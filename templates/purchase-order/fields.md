# Purchase order fields

Fictional sample only. Do not connect an ERP.

| Field | Source | Notes |
|---|---|---|
| po_number | sample JSON | PO-2026-0142 |
| requester | sample JSON | Person asking for the purchase |
| supplier_name | sample JSON | Harbor Analytics GmbH |
| issue_date | sample JSON | 27 November 2026 |
| currency | sample JSON | EUR |
| line_items | sample JSON | description, quantity, unit_price |
| line_amount | calculated | quantity times unit_price |
| total | calculated | sum of line amounts |
| approval_status | sample JSON | pending or approved |
