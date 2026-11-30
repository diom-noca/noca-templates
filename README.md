# Eight Noca templates with prompts and sample files

This repository is the Noca templates collection. It matches the [templates](https://noca.ai/templates/) on noca.ai. Each folder has a prompt, a field spec, fictional JSON, and a sample PDF.

## What the demo does

Eight folders are included: invoice, purchase order, NDA, leave request, vendor onboarding, employee onboarding, expense report, and sales quote. Each sample uses fictional names. None of them connects to an ERP, a CRM, or an HR system.

The invoice folder has a live page at https://app.noca.ai/s/AyiKwzF. The purchase-order folder has a live page at https://app.noca.ai/s/yMUOEjn. The other folders do not have a public view URL yet.

## Flow

```mermaid
flowchart LR
  prompt[Folder prompt] --> spec[Field spec]
  spec --> json[Fictional JSON]
  json --> pdf[Sample PDF]
```

## Quick start

1. Open a folder under `templates/`.
2. Read `prompt.md`, `fields.md`, and `sample.json`.
3. Open `output/sample.pdf`.
4. Paste that folder prompt into Noca if you want a published page.
5. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=noca-templates).

## The exact prompt

```text
This repository has no single build prompt. Each folder under templates/ has its own prompt.md.
```

## Templates

| Folder | Site page | Prompt |
|---|---|---|
| [invoice](templates/invoice/) | [Invoice template](https://noca.ai/templates/invoice-template/) | [Open](https://app.noca.ai/s/AyiKwzF). Seller Northwind Labs, customer Harbor Analytics GmbH, two lines, calculated totals |
| [purchase-order](templates/purchase-order/) | [Purchase order form](https://noca.ai/templates/purchase-order-form/) | [Open](https://app.noca.ai/s/yMUOEjn). Requester Maya Cohen, supplier Harbor Analytics GmbH, approval status |
| [nda](templates/nda/) | [NDA template](https://noca.ai/templates/nda-template/) | Mutual NDA, Northwind Labs and Harbor Analytics GmbH |
| [leave-request](templates/leave-request/) | [Leave request form](https://noca.ai/templates/leave-request-form/) | Maya Cohen, annual leave, coverage by Sam Lee |
| [vendor-onboarding](templates/vendor-onboarding/) | [Vendor onboarding form](https://noca.ai/templates/vendor-onboarding-form/) | Supplier Harbor Analytics GmbH, document status, approval status |
| [employee-onboarding](templates/employee-onboarding/) | [Employee onboarding form](https://noca.ai/templates/employee-onboarding-form/) | Maya Cohen, start date, role, laptop |
| [expense-report](templates/expense-report/) | [Expense report form](https://noca.ai/templates/expense-report-form/) | Maya Cohen, two lines, receipt placeholder, policy check |
| [sales-quote](templates/sales-quote/) | [Sales quote template](https://noca.ai/templates/sales-quote-template/) | Northwind Labs quote for Harbor Analytics GmbH, discount approval |

## How it works

Each folder is independent. The sample PDF is generated from that folder's JSON so you can see the fields without Noca. It is not a file downloaded from a Noca workspace. When you publish a page from one prompt, add that view URL to the folder README.

## FAQ

### What is in this repository?

Eight template folders: invoice, purchase order, NDA, leave request, vendor onboarding, employee onboarding, expense report, and sales quote. Each has a prompt, a field spec, fictional JSON, and a sample PDF.

### Why not copy the noca.ai template page?

Each folder adds a prompt, a field spec, fictional JSON, and a sample PDF for the matching template page. It does not repeat the page text.

### Do the samples connect to an ERP or HR system?

No. The companies and the employee are fictional. Do not add a live NetSuite, SAP, or HR connection to these sample files.

### How do I build one in Noca?

Open the folder prompt.md and paste it into Noca. Publish the page only after you confirm the names are still fictional.

### Why is there one repo instead of four?

A separate repository for each template would be too thin. These eight folders stay in this one repository.

### Why is there no MCP URL?

A Noca MCP URL is private to one workspace. These folders contain prompts and sample files only.

## Related Noca products

- [Templates](https://noca.ai/templates/)
- [Document Generation](https://noca.ai/document-generation/)
- [E-Signature](https://noca.ai/e-signature/)
- [AI Form Builder](https://noca.ai/ai-form-builder/)
- Solution: [Invoice automation](https://noca.ai/solutions/invoice-automation/)
- Customer story: [Rashi Foundation](https://noca.ai/customers/rashi-foundation/)
- Comparison: [Noca vs PandaDoc](https://noca.ai/compare/noca-vs-pandadoc/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
