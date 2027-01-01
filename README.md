# Olist E-Commerce Delivery & Review Analysis (SQL + Python)

## Goal
Analyze ~100k real Brazilian e-commerce orders to measure late-delivery rates, their impact on customer review scores, and the worst-affected states.

## Tools
- SQL (`sqlite3`: `JOIN`, `LEFT JOIN`, `WHERE`, `GROUP BY`, `SUM`)
- Python (`pandas`, `matplotlib`, `kagglehub`)

## Key Findings
- **Late orders %:** (from Step 3)
- **Avg review (On Time vs. Late):** (from Step 3)
- **Worst states (min 200 orders):** (from Step 4)
- **Delay buckets (1–3d, 4–7d, 8–14d, 15+d):** (from Step 5)

## Recommendation
Prioritize carrier/logistics improvements in the highest late-rate states and proactively notify customers before delays pass 3 days.

## Limitation
Analysis covers delivered orders only; cancelled/in-transit orders and seller-side causes (stock vs. shipping) are not separated.
