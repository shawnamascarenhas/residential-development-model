# Residential Development and Residual Land Valuation Model

## Step 1: Fixed project brief

### Development case

The model will assess the acquisition, planning, construction, financing and unit-by-unit sale of a fictional urban residential development in a major UK regional city. The case is synthetic and is intended for portfolio demonstration; it does not represent a live development proposal or investment recommendation.

The model must answer two questions:

1. Is the proposed development financially viable at the assumed land price?
2. What is the maximum land price the developer can pay while achieving the required return?

### Project definition

| Item | Fixed specification |
|---|---|
| Development type | Urban, mid-rise, build-to-sell residential scheme |
| Market | Major UK regional city |
| Site type | Brownfield urban infill site |
| Ownership | Freehold acquisition with vacant possession |
| Site area | 0.75 hectares / 7,500 sqm |
| Buildings | Two residential blocks |
| Residential units | 120 |
| Gross internal area | 10,000 sqm |
| Net saleable residential area | 8,050 sqm |
| Net-to-gross efficiency | 80.5% |
| Parking | 60 spaces |
| Currency | GBP |
| Reporting units | GBP thousands, except per-sqm and per-unit amounts |
| Forecast frequency | Monthly |

### Initial unit mix

| Unit type | Units | Average area | Total saleable area | Initial price assumption | Initial gross sales value |
|---|---:|---:|---:|---:|---:|
| Studio | 15 | 40 sqm | 600 sqm | GBP 8,000/sqm | GBP 4.800m |
| One-bedroom | 40 | 55 sqm | 2,200 sqm | GBP 7,800/sqm | GBP 17.160m |
| Two-bedroom | 50 | 75 sqm | 3,750 sqm | GBP 7,500/sqm | GBP 28.125m |
| Three-bedroom | 15 | 100 sqm | 1,500 sqm | GBP 7,200/sqm | GBP 10.800m |
| **Total** | **120** | — | **8,050 sqm** | **GBP 7,563/sqm weighted average** | **GBP 60.885m** |

The unit mix and prices are initial underwriting assumptions. They will remain visibly labelled as synthetic until supported or replaced by documented market evidence.

### Development programme

| Milestone | Fixed base-case specification |
|---|---|
| Site acquisition | 1 January 2027 |
| Planning, design and mobilisation | January 2027 to September 2027 |
| Construction commencement | 1 October 2027 |
| Construction period | 24 months |
| Sales launch | 1 April 2028 |
| Practical completion | 30 September 2029 |
| Final unit sale target | 30 June 2030 |
| Base forecast end | 30 June 2030 |
| Detailed forecast length | 42 months |

All timing will be driven by dates and monthly phase flags. Delay scenarios must automatically move construction expenditure, practical completion, unit handovers, final sales, interest and debt repayment.

### Initial cost assumptions

| Item | Initial base-case assumption |
|---|---:|
| Land asking price | GBP 10.000m |
| Base building cost | GBP 2,600 per sqm of gross internal area |
| Base building cost before other works | GBP 26.000m |
| Professional fees | 10.0% of eligible hard costs |
| Construction contingency | 5.0% of eligible hard costs |
| Sales and marketing costs | 2.0% of gross sales value |

Transfer tax, legal fees, planning obligations, demolition, external works, infrastructure, finance fees and non-recoverable taxes will be entered separately. No cost should be treated as included in another line unless the model states this explicitly.

### Revenue recognition and sales convention

Revenue will be constructed from the unit schedule rather than from a single aggregate GDV assumption. The model will separately track:

- Units available, contracted, completed and remaining.
- Contract deposits and completion receipts.
- Selling-price growth by unit type.
- Sales incentives, commissions and cancellation assumptions.
- Pre-sales before practical completion and final cash receipts at handover.

Gross development value will equal the sum of unit-level selling prices. Cash revenue will be recognised when deposits and completion proceeds are received, not merely when a reservation occurs.

### Initial financing perimeter

| Item | Fixed initial specification |
|---|---|
| Debt type | One senior development facility |
| Funding structure | Equity-first, followed by senior debt |
| Maximum loan-to-cost | 65.0% of eligible development cost |
| Maximum loan-to-GDV | 55.0% of gross development value |
| Interest convention | Monthly interest capitalised during development |
| Initial all-in interest assumption | 7.0% per annum |
| Arrangement fee | 1.5% of committed facility |
| Sales repayment | 100% of net sales proceeds until debt is repaid |
| Loan maturity | 30 June 2030 |

Maximum debt will be the lower of the LTC and LTGDV constraints. The model will calculate monthly debt draws, capitalised interest, fees, sales repayments, peak debt and maturity headroom. Any funding requirement above the available facility must be met by additional equity.

### Return and residual land conventions

The model will calculate:

- Development profit before and after finance.
- Profit on cost and profit on GDV.
- Monthly project XIRR from unlevered development cash flows.
- Monthly equity XIRR and equity multiple after financing.
- Peak equity, peak debt and the dates on which they occur.
- Residual land value based on a target profit on cost.
- Indicative finance-adjusted residual land value using the active finance-cost ratio.

Initial hurdle rates are:

| Measure | Initial target |
|---|---:|
| Developer profit on cost | 20.0% |
| Equity IRR | 20.0% |
| Minimum equity multiple | 1.50x |

The primary residual land valuation will estimate the maximum land price consistent with the 20.0% target profit on cost. The workbook will show a residual before finance and an indicative finance-adjusted residual using the active ratio of finance cost to pre-finance development cost. Land transfer tax and legal costs will respond to the residual land price. The finance allowance is not a circular goal-seek solution, so an actual transaction appraisal should re-run debt and interest at the proposed land price.

### Scenario perimeter

The finished model contains Upside, Base, Downside and Stress scenarios. The integrated scenario selector varies:

- Unit selling prices.
- Construction costs.
- Construction and completion delays.
- Interest rates.

Sales absorption, incentives and other operating assumptions remain separately editable but are not varied by the four integrated cases in the first version. The scenario system uses deterministic assumptions. Probabilistic simulation remains outside the first version.

### Explicit exclusions

The first version will not model:

- Corporation tax or investor-level income tax.
- Detailed VAT recovery and payment timing.
- Affordable-housing cross-subsidy.
- Multiple construction phases or land parcels.
- Multiple debt tranches, mezzanine debt or refinancing.
- Build-to-rent stabilisation and investment sale valuation.
- Joint-venture promote or distribution waterfalls.
- Monte Carlo simulation.
- Individual unit records; units will initially be grouped by type.

These exclusions keep the first version focused on development timing, construction finance, unit sales and residual land valuation.

### Completion criterion for Step 1

Step 1 is complete when the project scope, physical programme, measurement units, dates, financing perimeter, return conventions and exclusions above are treated as the controlling specification for every later schedule. Market-dependent inputs may change when evidence is gathered, but changes must be recorded in the assumptions log and propagated consistently through the model.

### Status after Step 1

- Project definition: fixed.
- Unit mix and areas: fixed for the first model version.
- Timeline and monthly frequency: fixed.
- Revenue, cost, debt and return conventions: fixed.
- Market prices, construction costs and financing terms: provisional synthetic assumptions requiring evidence or sensitivity testing.

