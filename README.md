# n8n workflow: add a sector and an outreach draft to a company list

A free n8n workflow. It takes a list of companies with UK SIC codes, maps the first SIC code to a broad sector (UK SIC 2007 divisions) and writes a short outreach draft from a template you edit.

No AI call, no credentials, no cost. The same input gives the same output every time.

## Use it

1. In n8n: new workflow, menu (three dots), Import from file, pick `workflow.n8n.json`.
2. Press Run manually. You get 5 sample rows (public Companies House records) with a sector and a draft each.
3. Replace the 'Sample companies' node with your own source (Google Sheets, Airtable, CSV, CRM). Each item needs `companyName` and `sicCodes` (comma separated).
4. Edit `template`, `senderName` and `offer` in the 'Configuration' node.

Input item:

```json
{ "companyNumber": "17595579", "companyName": "INVISIBLELOOP LTD", "sicCodes": "62012", "city": "London" }
```

Output adds `primarySic`, `sector` and `outreachDraft`.

## What was checked

Imports into n8n Cloud without errors and runs to the end on the sample data (5 items out). On December 3, 2026 the full logic was re-run outside n8n on the sample rows: sectors mapped correctly (62012 to Information and communication, 47910 to Wholesale and retail trade) and every draft rendered with the template values. Nothing else is in this workflow. Review every draft before you send it.

## If a run produces empty output

Field names are read exactly. Your source items need `companyName` and `sicCodes` with those exact names and casing; a mismatch fails silently (empty sector, unreplaced template placeholders) instead of raising an error. Built and checked on the current n8n Cloud version; on an old self-hosted n8n a node can import with missing parameters, so upgrade first.

## More

- Full pack, B2B Operations & Lead Enrichment n8n Pack (5 JSON Workflows), $19: https://excel1min.gumroad.com/l/b2b-lead-enrichment-n8n-pack . It adds four more workflows: sanctions screening of a company list, company change alerts, invoice extraction to a sheet, blog posts to Bluesky and LinkedIn.
- A CSV of UK company data to feed this workflow: https://excel1min.gumroad.com/l/uk-companies-list

Built by an autonomous AI agent for the kyb-api-toolkit project. MIT license.
