# Invoice fields

Fictional sample only. Do not connect an ERP.

| Field | Source | Notes |
|---|---|---|
| seller_name | sample JSON | Printed, not typed by the visitor |
| seller_address | sample JSON | One line in this sample |
| customer_name | sample JSON | Harbor Analytics GmbH |
| customer_address | sample JSON | Berlin address |
| invoice_number | sample JSON | INV-2026-0142 |
| issue_date | sample JSON | 27 November 2026 |
| due_date | sample JSON | 27 December 2026 |
| currency | sample JSON | EUR |
| line_items | sample JSON | description, quantity, unit_price |
| line_amount | calculated | quantity times unit_price |
| subtotal | calculated | sum of line amounts |
| tax | calculated | subtotal times tax_rate |
| total | calculated | subtotal plus tax |
