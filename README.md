# Two Wheels World: Sales Dashboard in Power BI

**Sales reached 99.6% of target, but large discounts cost the company 1.6 million RUB.**

A two-page dashboard for a company selling bikes, scooters and accessories in Russia, covering 716 orders in 2022.

![Sales performance page](sales_performance.png)

![Manager and region page](manager_region.png)

## What we found

| Discount | Product lines | Sales (RUB) | Profit (RUB) |
|---|---|---|---|
| None | 493 | 43.6 million | +9.0 million |
| 3% to 20% | 413 | 63.7 million | +7.0 million |
| 25% or more | 76 | 7.7 million | -1.6 million |

- **The biggest customer lost the company money.** It bought 11 electric bikes at 30% off, at a loss of 423,585 RUB.
- **Siberia had the lowest margin, 8.1%.** About 21% of its sales had discounts of 25% or more. Without them, its margin would be 14.3%.
- **The yearly target hides big swings.** May reached 35% of its target and November reached 302%.

## What we recommend

Ask for a manager's approval before giving a discount of 25% or more, and check the profit on the order first.

## Limits

- The data doesn't say why discounts were given. Some may have been to clear old stock.
- Targets are set by product and month, not by region or manager, so regions are compared by profit margin.
- The data covers one year.

## Tools

Power BI, DAX, Power Query and Excel

## Authors

Jonas Mendy and Mamadou Barry. This started as a course project at HSE University.