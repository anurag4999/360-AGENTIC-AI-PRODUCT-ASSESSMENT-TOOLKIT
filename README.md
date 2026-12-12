# 360° Agentic AI Product Assessment Toolkit

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

A practical Excel-based framework for assessing enterprise Agentic AI products across technical, product, regulatory, and sustainability dimensions.

The toolkit evaluates **291 Level-2 sub-capabilities** organized into **48 Level-1 capabilities** and **4 pillars**. It uses a maturity scoring model with an automated executive scorecard and sample recommendations.

## What Is Included

- **291 diagnostic questions** across 48 capabilities
- **Five-level maturity scale** from 0 to 4
- **N/A handling** for capabilities that do not apply
- **Automatic roll-up scores** for capabilities, pillars, and the overall assessment
- **Evidence fields** for architecture diagrams, compliance artifacts, dashboards, and supporting documentation
- **Executive scorecard** with pillar and capability breakdowns
- **Strategic recommendations** based on the included worked example

## Four Assessment Pillars

| Pillar | Focus | Level-1 capabilities | Level-2 sub-capabilities |
|---|---|---:|---:|
| 1. Technical | Platform and engineering | 12 | 81 |
| 2. Product & Business | Value, economics, and adoption | 12 | 70 |
| 3. Regulation | Obligations, evidence, and assurance | 12 | 70 |
| 4. Sustainability | Efficiency, footprint, and green governance | 12 | 70 |

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `ReadMe & Attribution` | Project, author, attribution, and workbook information |
| `How to Use Guide` | Assessment process and scoring model |
| `Pillar 1 - Technical` | Technical and platform engineering assessment |
| `Pillar 2 - Product & Business` | Product, commercial, and adoption assessment |
| `Pillar 3 - Regulation` | Governance, compliance, and audit assessment |
| `Pillar 4 - Sustainability` | Efficiency, carbon, and green governance assessment |
| `Executive Scorecard` | Dynamic overall, pillar, and capability roll-ups |
| `Recommendations` | Prioritized sample architecture and governance actions |

## Getting Started

1. Download [`Agentic_AI_360_Product_Assessment_Toolkit.xlsx`](Agentic_AI_360_Product_Assessment_Toolkit.xlsx).
2. Open it in Microsoft Excel or another spreadsheet application that supports Excel data validation and formulas.
3. Review the `How to Use Guide` worksheet.
4. Work through the four pillar worksheets.
5. In each assessment row, select a maturity level from the **Selected Response** drop-down.
6. Use the evidence column to record supporting artifacts and notes.
7. Review the `Executive Scorecard` for the overall and pillar-level results.
8. Use `Recommendations` as an example roadmap, not as a substitute for your own risk and strategy assessment.

> The included values use a sample system: **Enterprise Customer Ticket Router Agent**. Review or replace those selections before assessing a real product.

## Maturity Scale

| Rating | Label | Score |
|---:|---|---:|
| 0 | Not Implemented | 0% |
| 1 | Basic / Ad-Hoc | 25% |
| 2 | Defined / Standard | 50% |
| 3 | Managed / Advanced | 75% |
| 4 | Leading / Autonomous | 100% |

## Scoring Model

1. Each sub-capability is converted to a percentage from `(rating / 4)`.
2. N/A selections are excluded from the applicable denominator.
3. A Level-1 capability score is the average of its applicable sub-capabilities.
4. A pillar score is the average of all applicable Level-1 capability scores.
5. The overall 360° maturity score is the average of the four pillar scores.

This dynamic calculation prevents an assessment from being penalized for capabilities that are not relevant to the product architecture.

## Requirements

- Microsoft Excel or a compatible spreadsheet application
- Macros are not required
- Excel drop-down selections and formulas are required for the interactive assessment

## Author

**Anurag Nandan**  
ORCID: [0009-0009-0346-8796](https://orcid.org/0009-0009-0346-8796)

This project is an independent research artifact developed outside employer scope for open academic and practitioner evaluation.

## License

This repository is dedicated to the public domain under the [Creative Commons CC0 1.0 Universal license](LICENSE).
