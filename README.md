# Build a fictional services agreement page

[Contract automation](https://noca.ai/solutions/contract-automation/) is the Noca solution this demo belongs to. This repository holds a short prompt for a public page with fictional data. It does not connect to a live system.

## What the demo does

The page shows a services agreement between Northwind Labs and Harbor Analytics GmbH, dated 27 November 2026. It shows a legal review status and a signature line. The Download button saves the PDF. It does not sign in to a CRM.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  page[Public page] --> change[Change the legal review status]
  change --> file[Download agreement PDF]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change the legal review status and download the agreement PDF.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=contract-automation-demo).

## The exact prompt

```text
Create a public contract page. Prefill a services agreement between Northwind Labs and Harbor Analytics GmbH, dated 27 November 2026. Show a legal review status, a signature line, and a Download button for the PDF. No login and no CRM.
```

## How it works

The prompt asks for the page and the fictional records. Noca builds the page. This repository stores the prompt and the product links. It does not call an outside API. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live CRM?

No. Harbor Analytics GmbH, Northwind Labs, and Maya Cohen are fictional. Do not add a live CRM connection to this sample.

### What should happen when the legal review status changes?

The page should download an updated agreement PDF. A dialog with only Done is not enough for this demo.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, once a real connection exists. Do not paste a workspace URL into this repo.

### Why is there no local script?

A local script would not show the Noca solution. The published page is the demo.

### How is this different from the e-signature demo?

The e-signature demo is a mutual NDA page. This demo is a services agreement, with a legal review status before the signature line.

## Related Noca products

- [Contract automation](https://noca.ai/solutions/contract-automation/)
- [E-Signature](https://noca.ai/e-signature/)
- [Document Generation](https://noca.ai/document-generation/)
- [AI Form Builder](https://noca.ai/ai-form-builder/)
- Solution: [Contract automation](https://noca.ai/solutions/contract-automation/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs DocuSign](https://noca.ai/compare/noca-vs-docusign/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
