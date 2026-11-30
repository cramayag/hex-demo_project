# Business Context

This a B2B business that seeks to increase ARR (Annual Recurring Revenue), which holds on the users sustaining a monthly suscription (MRR or Monthly Recurring Revenue).

# Data Conventions

- Refer always to PROD schema. 
- Date dimensions will always be UTC, unless the user explicitely request otherwise
- All monetary amounts will always be USD.

# Recurring Mistakes

- TOTAL_ARR as stated in DIM_CUSTOMERS table is measure used to calculate the actual ARR for the company. When evaluating forecasts and opportunities, refer to the ARR coming from DIM_OPPORTUNITIES table. Make sure you always clarify that TOTAL_ARR answers the actual ARR for the current year, while ARR is an estimation. 
- Do not join DIM_CUSTOMERS and DIM_OPPORTUNITIES to calculate ARR.

# Analysis Preferences

- Present a short summary first, followed by key metrics
- Format all financial ouptuts with currency symbols and comma separators, rounded 0 always (e.g. $1,500)
- All percentages should be rounded to 1 only (e.g. 84.5%)