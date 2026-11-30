# Residential Development and Residual Land Valuation Model

## Step 2: Model conventions

This document establishes the modelling rules that will govern the workbook. Later schedules must follow these conventions unless a change is recorded explicitly in the model change log.

## 1. Model basis

| Convention | Selected treatment |
|---|---|
| Model type | Monthly residential development appraisal |
| Currency | GBP |
| Presentation units | GBP thousands unless stated otherwise |
| Area units | Square metres |
| Price units | GBP per sqm and GBP per unit |
| Forecast type | Nominal cash flow |
| Tax basis | Before corporation and investor-level tax |
| Scenario method | Deterministic Upside, Base, Downside and Stress cases |
| Calculation basis | Actual calendar dates with monthly forecast columns |
| Return method | XIRR using actual cash-flow dates |

The workbook will not mix GBP and GBP thousands within a calculation schedule. Any output displayed in GBP millions will be converted only at the presentation layer.

## 2. Date and period convention

### Core dates

- Model start date: 31 December 2026.
- Site acquisition cash flow: 1 January 2027.
- First monthly forecast date: 31 January 2027.
- Base-case practical completion: 30 September 2029.
- Base-case final sale and loan maturity: 30 June 2030.
- Base forecast: 42 monthly periods, January 2027 through June 2030.

### Monthly columns

Each forecast column represents the month ending on the displayed date. The timeline will contain:

- Period number.
- Month-end date.
- Calendar month and year.
- Days in month.
- Development phase flags.

The next monthly date will be calculated as:

```excel
=EOMONTH(Previous_Month,1)
```

The first forecast date will be:

```excel
=EOMONTH(Model_Start_Date,1)
```

### Cash-flow timing

| Cash flow | Timing treatment |
|---|---|
| Land purchase price | Acquisition date |
| Land acquisition costs | Acquisition month unless a specific date is given |
| Planning and design costs | Monthly during the planning period |
| Construction expenditure | Monthly according to the selected cost curve |
| Professional fees | Monthly according to a separate fee curve |
| Sales deposits | Month received |
| Completion proceeds | Month of unit handover |
| Sales commissions | Same month as the associated sales receipt |
| Debt drawdown | Month in which the funding requirement arises |
| Interest | Monthly on the applicable average debt balance |
| Debt repayment | Same month as the applicable sales receipt |
| Equity contribution | Month in which funding is required |
| Equity distribution | Month in which cash becomes distributable |

Project cash flows must not be shifted to annual periods for IRR calculations.

## 3. Sign convention

The workbook will use an economic cash-flow sign convention.

| Item | Sign |
|---|---:|
| Revenue and sales receipts | Positive |
| Debt drawdowns | Positive |
| Equity contributions received by the project | Positive in sources-and-uses schedules |
| Land and development costs | Negative |
| Interest and financing fees | Negative |
| Debt repayments | Negative |
| Distributions paid by the project | Negative in project funding schedules |

Investor-facing equity cash flows use the investor perspective:

| Equity cash flow | Investor sign |
|---|---:|
| Equity contribution | Negative |
| Equity distribution | Positive |

This deliberate difference must occur only at the interface between the project funding schedule and the equity return schedule.

## 4. Revenue convention

Gross development value will be calculated from unit type, unit count, average area and selling price per sqm. It will not be entered as an independent hard-coded total.

```excel
Unit_Price = Average_Unit_Area * Selling_Price_per_sqm
```

```excel
Unit_Type_GDV = Unit_Count * Unit_Price
```

The model will distinguish:

- Unit contracts or exchanges.
- Deposits received.
- Completed unit handovers.
- Final completion receipts.
- Remaining inventory.

A contract does not create a full cash receipt. Cash revenue will be recorded only when a deposit or completion payment becomes available to the project.

Sales incentives and commissions will be shown separately from gross receipts so that gross price assumptions remain visible.

## 5. Cost and inflation convention

Development costs will be modelled before finance and separated into:

- Land and acquisition costs.
- Hard construction costs.
- Professional and consultant fees.
- Planning and statutory costs.
- Contingency.
- Marketing and selling costs.
- Other project costs.

The model will use nominal cash flows. Base cost estimates will be stated at a defined base date and inflated to their expenditure month where applicable.

```excel
Monthly_Inflation_Rate = (1 + Annual_Inflation_Rate)^(1/12) - 1
```

```excel
Inflated_Cost = Base_Cost * (1 + Monthly_Inflation_Rate)^Months_From_Base_Date
```

No cost may receive both an already-inflated estimate and modelled inflation. Each cost line will contain an inflation-applicability flag.

Contingency will be applied only to explicitly eligible costs. Land, transaction tax, sales commission, interest and financing fees will not receive construction contingency.

## 6. Project and financing separation

The model will maintain two distinct cash-flow views.

### Unlevered project cash flow

Includes:

- Sales receipts.
- Land and acquisition costs.
- Construction and professional costs.
- Planning, marketing and selling costs.
- Other non-financing development costs.

Excludes:

- Debt drawdowns and repayments.
- Interest and lender fees.
- Equity contributions and distributions.

### Levered equity cash flow

Includes:

- Equity contributions.
- Cash distributions after project costs and debt service.

The separation prevents financing from changing the reported underlying development economics.

## 7. Development debt convention

The initial model will contain one senior facility. Maximum debt will equal the lower of the LTC and LTGDV constraints:

```excel
Maximum_Debt = MIN(
    LTC_Limit * Eligible_Development_Cost,
    LTGDV_Limit * Gross_Development_Value
)
```

The base case will use equity-first funding. Debt may be drawn only after the required initial equity has been invested and only for eligible costs.

Interest will be capitalised and calculated monthly using an average-balance method. The precise formula will be designed to avoid uncontrolled workbook circularity.

```excel
Monthly_Interest_Rate = (1 + Annual_Interest_Rate)^(1/12) - 1
```

Sales proceeds will repay debt before cash is distributed to equity. Debt cannot become negative; repayments will be capped at the outstanding balance.

## 8. Return convention

### Development profit

Profit will be reported both before and after finance. Every output will state whether land and financing costs are included.

```text
Development profit before finance
= GDV - development costs including land but excluding finance
```

```text
Development profit after finance
= GDV - development costs including land and finance
```

### Profit ratios

```excel
Profit_on_Cost = Development_Profit_After_Finance / Total_Cost_Including_Finance
```

```excel
Profit_on_GDV = Development_Profit_After_Finance / GDV
```

### IRRs

- Project XIRR will use unlevered project cash flows.
- Equity XIRR will use investor-perspective equity contributions and distributions.
- XIRR dates will use the actual acquisition date and monthly cash-flow dates.
- IRRs will be annual nominal returns.

### Equity multiple

```excel
Equity_Multiple = Total_Positive_Equity_Distributions / ABS(Total_Equity_Contributions)
```

An IRR will not be displayed as meaningful unless the cash-flow series contains at least one negative and one positive value.

## 9. Residual land value convention

The model will show two profit-on-cost residual values:

1. Residual land value before finance.
2. Indicative residual land value including a finance-cost allowance.

The primary portfolio output is the indicative finance-adjusted residual at the 20.0% target profit on cost. Residual land value means the gross amount available for the land purchase before transfer tax and legal acquisition costs.

The calculation deducts development costs excluding land, applies transfer tax and legal costs to the residual land price, and uses the active ratio of finance cost to pre-finance development cost as an indicative finance allowance. This is not a circular goal-seek solution: debt capacity, interest and equity returns are not re-solved at every residual land price.

The residual calculation is valid when the reconstructed profit on cost equals the target within the selected tolerance.

```text
Absolute modelled return minus target return <= 0.01 percentage points
```

## 10. Scenario convention

The workbook will contain one global scenario selector with exactly four permitted values:

- Upside
- Base
- Downside
- Stress

Scenario selection will update all linked operating assumptions consistently. No schedule may contain an independent local scenario selector.

Scenario-dependent inputs will be stored in a single assumptions table. Base inputs will not be overwritten when another scenario is selected.

Sensitivity tables will be separate from the global scenario system. Sensitivities will vary one or two inputs around the selected case and then restore the selected case after calculation.

## 11. Formula and input convention

### Cell classification

| Cell type | Font colour | Treatment |
|---|---|---|
| Hard-coded input | Blue | User-editable assumption |
| Formula | Black | Calculated in the same worksheet |
| Cross-sheet link | Green | Direct link to another worksheet |
| Warning or failed check | Red | Exception requiring review |
| Heading or label | Black | No calculation content |

### Formula rules

- No unexplained constants inside formulas.
- Important assumptions must be entered once and linked elsewhere.
- Formulas must copy consistently across monthly columns.
- Avoid volatile functions unless essential.
- Avoid hidden hard-coded overrides.
- Use `XLOOKUP`, `INDEX/MATCH`, `SUMIFS`, `MIN`, `MAX`, `IF` and date functions transparently.
- Use `IFERROR` only when the underlying error condition is understood and the fallback is economically correct.
- Never use `IFERROR` merely to conceal a broken formula.
- External workbook links are prohibited in the delivered model.

## 12. Display convention

| Output type | Display format |
|---|---|
| GBP thousands | `#,##0;[Red](#,##0);-` |
| GBP millions | `GBP 0.0m` or equivalent custom format |
| GBP per sqm | `GBP #,##0/sqm` |
| Percentages | `0.0%` |
| IRR | `0.0%` |
| Multiples | `0.00x` |
| Unit counts | `0` |
| Areas | `#,##0 sqm` |
| Dates | `dd-mmm-yyyy` for assumptions; `mmm-yy` for monthly columns |

Negative financial values will use parentheses and red font where appropriate. Zeros will display as dashes in financial schedules.

## 13. Workbook control convention

Every major schedule will contain:

- Worksheet title.
- Purpose statement.
- Units.
- Selected scenario.
- Key date or period range.
- Local reconciliation checks.

The workbook will contain a central checks sheet. Each check will return either `OK` or `ERROR`, supported by a numerical difference where relevant.

The dashboard will display a single overall model status. A failed check must not be hidden by formatting or excluded from the overall status.

## 14. Required directional tests

Before delivery, the model must demonstrate the following relationships:

| Change | Expected result |
|---|---|
| Higher selling prices | Higher profit, IRR and residual land value |
| Higher construction cost | Lower profit, IRR and residual land value |
| Longer construction period | Higher interest and generally lower returns |
| Slower sales absorption | Later debt repayment and lower equity IRR |
| Higher interest rate | Higher finance cost and lower equity return |
| Higher land price | Lower development profit and equity return |
| Lower leverage | Higher peak equity requirement |

A failure of any expected relationship will be treated as a model error until explained.

## 15. Step 2 completion status

The model conventions are now fixed for the first workbook version:

- Monthly nominal GBP cash flows.
- Actual-date XIRRs.
- Explicit economic sign convention.
- Unit-driven revenue.
- Separate unlevered and levered cash flows.
- One senior equity-first development facility.
- Global four-case scenario selector.
- Finance-adjusted profit-on-cost residual as the primary land valuation.
- Consistent formula, display and audit standards.

Any later deviation must be documented before it is implemented.

