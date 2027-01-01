# Olist E-Commerce Delivery & Review Analysis (SQL + Python)

## Goal
Analyze ~100k real Brazilian e-commerce orders to measure late-delivery rates, their impact on customer review scores, and the worst-affected states.

## Tools
- SQL (`sqlite3`: `JOIN`, `LEFT JOIN`, `WHERE`, `GROUP BY`, `SUM`)
- Python (`pandas`, `matplotlib`, `kagglehub`)

## Key Findings
- **Late orders %:** 6.77% (6,534 / 96,470 delivered orders)
- **Avg review (On Time vs. Late):** 4.29 (median 5.0) vs. 2.27 (median 1.0)
- **Worst states (min 200 orders):** AL (21.41%), MA (17.43%), SE (15.22%) — plus **RJ** at 12.11% across **12,350 orders** (huge volume impact)
- **Delay buckets:** On Time (4.29) → 1–3d late (3.29) → 4–7d late (2.10) → 8–14d late (1.67) → 15+d late (1.72)

## Recommendation
Prioritize carrier/logistics improvements in the highest late-rate states and proactively notify customers before delays pass 3 days.

## Limitation
Analysis covers delivered orders only; cancelled/in-transit orders and seller-side causes (stock vs. shipping) are not separated.
