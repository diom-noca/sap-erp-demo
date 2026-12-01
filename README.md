# SAP: update an order status and download the record

The [SAP integration](https://noca.ai/integrations/sap/) connects Noca to SAP orders. This demo is a public page with three fictional orders. It does not sign in to a live SAP account.

## What the demo does

The list has three fictional orders for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record.

[Open the live SAP ERP demo](https://app.noca.ai/s/5bPVp3e).

## Flow

```mermaid
flowchart LR
  list[SAP order list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. [Open the live demo](https://app.noca.ai/s/5bPVp3e).
2. Change an order status and download the updated record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=sap-erp-demo).

## Build with the real integration

[Copy the connected SAP ERP workflow prompt](demo/integration-prompt.md) to look up a sales order using a read-only test OData connection.

## The exact prompt for the sample app

```text
Create a public page that shows a SAP order list. Prefill three fictional orders for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live SAP account. No login.
```

## How it works

The prompt asks for the order list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the SAP API. A real SAP connection can replace the records after the page works.

## FAQ

### Where is the live demo?

Open the live SAP ERP demo at https://app.noca.ai/s/5bPVp3e. It shows fictional orders and does not connect to a live SAP account.

### Does this demo connect to a live SAP account?

No. It uses three fictional orders so the demo does not need a paid SAP account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated order record. A dialog with only Done is not enough for this demo.

### Can I run SAP actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real SAP connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a SAP token into this repo.

### Why is there no SAP API script?

A local script would not show the Noca SAP integration. The published page is the demo. A live account can replace the sample orders later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows SAP orders and statuses, using fictional data.

## Related Noca products

- [SAP Integration](https://noca.ai/integrations/sap/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
