# Residential Development & Residual Land Valuation Model

An integrated Excel appraisal for a synthetic 120-unit UK residential development. The model evaluates project feasibility, senior debt, developer equity returns, residual land value, scenarios and sensitivities.

![Model dashboard](assets/dashboard.png)

## Headline base-case results

| Metric | Result |
|---|---:|
| Residential units | 120 |
| Net saleable area | 8,050 sqm |
| Gross sales receipts | £60.885m |
| Development cost before finance | £47.363m |
| Financing cost | £2.046m |
| Profit after finance | £11.476m |
| Profit on cost | 23.2% |
| Developer equity XIRR | 20.0% |
| Developer equity multiple | 1.65x |
| Peak senior debt | £26.172m |
| Indicative residual land value | £11.201m |

## Model capabilities

- Monthly planning, construction, sales and financing programme
- Unit mix, saleable area and gross development value
- Sales absorption, deposits and completion proceeds
- Development-cost budget, inflation and monthly expenditure
- Senior debt capacity, drawdowns, capitalised interest and repayments
- Unlevered project and developer-equity cash flows
- Residual land valuation at a target developer return
- Integrated Upside, Base, Downside and Stress scenarios
- Two-way selling-price and construction-cost sensitivities
- Executive dashboard and 48 independent audit checks

## Model architecture

The workbook contains 14 linked worksheets covering the project brief, assumptions, programme, unit mix, revenue, costs, project cash flow, senior debt, developer equity, residual land value, scenarios, sensitivities, dashboard and audit checks. A single scenario selector updates the integrated schedules and outputs.

The project demonstrates:

- Monthly real-estate development modelling
- Construction drawdowns and capitalised interest
- Levered and unlevered return analysis
- Residual land valuation
- Scenario and sensitivity analysis
- Financial-model auditing and presentation

## Scenario results

| Scenario | Profit after finance | Profit on cost | Equity XIRR | Equity multiple | Residual land value |
|---|---:|---:|---:|---:|---:|
| Upside | £15.655m | 32.4% | 26.5% | 1.89x | £14.545m |
| Base | £11.476m | 23.2% | 20.0% | 1.65x | £11.201m |
| Downside | £1.246m | 2.3% | 1.9% | 1.06x | £2.969m |
| Stress | (£4.247m) | (7.6%) | (5.7%) | 0.82x | £0.000m |

## Repository contents

- [`model/Residential_Development_Model.xlsx`](model/Residential_Development_Model.xlsx) — fully integrated Excel model
- [`model/Residential_Development_Model.pdf`](model/Residential_Development_Model.pdf) — 15-page model export
- [`docs/Investment_Analysis.md`](docs/Investment_Analysis.md) — findings, scenarios, risks and limitations
- [`docs/Project_Brief.md`](docs/Project_Brief.md) — controlling project specification
- [`docs/Model_Conventions.md`](docs/Model_Conventions.md) — modelling and formatting conventions

## How to use

1. Download and open the Excel workbook.
2. Use the scenario selector on the `Dashboard` sheet.
3. Review editable assumptions and scenario drivers.
4. Inspect the `Sensitivities` sheet for price and cost exposure.
5. Confirm the `Checks` sheet contains no unresolved errors.

The Base case contains 48 passing checks, with zero warnings and zero errors. The Stress case intentionally produces errors and warnings where debt maturity and return thresholds fail.

## Important limitation

This is a synthetic educational appraisal. It is not investment advice. Market, planning, cost, financing, tax and legal assumptions must be replaced with evidenced project information before the model is used for an actual transaction.
