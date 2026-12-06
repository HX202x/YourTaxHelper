# YourTaxHelper

[![CI checks](https://github.com/HX202x/YourTaxHelper/actions/workflows/xrechnung.yml/badge.svg?branch=main&event=push)](https://github.com/HX202x/YourTaxHelper/actions/workflows/xrechnung.yml)

[Deutsch](README.md) · **English**

YourTaxHelper is a German-language full-stack application for in-house tax teams reviewing incoming electronic invoices. It uses React and TypeScript, Django, PostgreSQL, and optional AI-assisted expense categorization.

## What the demo shows

| Entry point | Username | Demo password |
| --- | --- | --- |
| [YourTaxHelper](https://yourtaxhelper-demo.onrender.com/) | `taxstaff` | `gTYqmgk3OikFDDGv9CrGvW5Zh9iB7YfHN9cxcUEBi5Y=` |

Open the fictional invoices with an invited account. The review page shows the original invoice, the extracted fields, a suggested expense category, and results from selected invoice field checks. The preloaded category suggestion is labeled as simulated.

The [sample invoice](taxapp/fixtures/xrechnung-demo-2026-002.xml) uses UBL 2.1 with the XRechnung 3.0 profile. It represents an annual software license and includes the service period, net amount, VAT, and gross amount.

## How it works

- **Invoice intake.** Django parses selected UBL and CII fields and reads the embedded XML in ZUGFeRD PDFs. The database stores the original file bytes, their SHA-256 checksum, and the extracted data.
- **RAG utilization.** RAG retrieves relevant internal policies from invoice line items. Gemini suggests an expense category and cites supporting invoice evidence and the policy used.
- **AI assistance.** With a server-side `GEMINI_API_KEY`, Gemini 3.0 Flash-Lite (`gemini-3.0-flash-lite`) receives short line-item descriptions and suggests an internal expense category with a German explanation and supporting text.
- **Tax review.** Django checks selected invoice fields relevant to section 14(4) of the German VAT Act (`§ 14 Abs. 4 UStG`). The reviewer records the decision alongside the most recent category suggestion. The implemented checks cover preliminary review.
