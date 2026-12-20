All numbers are computed from your stored data in `public/calc.js`.

## Plan economics (per unit per month)

- **Billed price** = price x (1 + tax markup)
- **Cost** = the plan's tools x their quantities x endpoints per unit, plus the plan's extra cost lines
- **Margin** = billed price - cost, and margin % = margin / billed price

## Operating-cost scenarios

A scenario is a set of ticked cost lines, an optional payroll and a **target endpoint count**. The seeded scenarios are Current (solo), Future (solo, fuller stack) and Future with employees (which turns payroll on). Switch the active scenario to see every screen change.

- Per month = monthly lines + annual lines / 12 + payroll / 12
- Payroll = salary x headcount x burden multiplier, summed over the roles
- **Gross needed** = yearly cost / (1 - tax set-aside), the revenue-side figure you need so that costs are covered after setting tax aside
- **Minimum per endpoint** = gross needed per month / target endpoints

## Breakevens

For each plan under the active scenario, the number of units (and endpoints) needed to cover operating costs, both **plain** (cost only) and **after tax set-aside**. A plan whose margin is zero or negative shows no breakeven.

## Projections

For a chosen plan or scenario, each row of endpoint steps x horizon years shows monthly revenue, tool cost, operating cost, gross profit, yearly profit, the tax set-aside, what remains and the profit percentage. A checkbox adds the **add-on** revenue and cost using each add-on's attach %.

## Mixed plans

A mix says what share of endpoints sits on each plan. For managed plans the share is a percent of endpoints. For server plans it is servers per 100 endpoints. The Mixed Plans screen warns when the managed shares do not add up to 100%. It shows the margin per endpoint and the endpoints needed to cover operating costs. Three mixes are seeded: favor cheapest plans, even split, and favor most expensive plans.

## Checking it against a spreadsheet

When the app replaced the old sheets, the old master plan was loaded into it and the yearly totals matched the sheets to the penny. If you move your own sheet in, compare the totals the same way, starting with the tax markup and set-aside settings.
