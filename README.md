# Cold Chain Control Tower

One screen to watch the cold chain for fruit exports: which containers are at risk, how much cargo value is at stake, and which carriers deliver late. Covers 260 containers shipped to 8 countries in 2025.

**Live dashboard:** https://bhagyashri-pawar0029.github.io/cold-chain-control-tower/

![Dashboard overview](screenshots/01-overview.png)

## Questions it answers
- How many containers are high risk, and what is the cargo worth?
- Where in the journey are the risky containers?
- Which carriers have the most late deliveries?
- Which products drift furthest above their set temperature?

## What I did in Power BI
- **Power Query:** set data types, trimmed text, removed duplicates, added `Temp_Excursion_C`, `Delivery_Status` and `Breach_Status`.
- **DAX:** Total Containers, High Risk Containers, Cargo Value, High Risk Value, On-Time %, Breach %, Avg Delay Days, Avg Hours Out Of Range, High Risk %, Alert Text.
- **Visuals:** KPI cards, risk donut, journey-stage chart, carrier scorecard, high-risk watchlist.

![Power Query steps](screenshots/02-power-query-steps.png)

## Rules used
- **High risk** = 3 or more temperature breaches, or a delay of more than 4 days (this comes from the data).
- **Late** = arrived at least 1 day after the ETA.
- **Temperature breach** = the container logged one or more breaches.

## Live tracking
The page reads `data/cold_chain.csv` when it opens and every 60 seconds. Edit the CSV on GitHub and the dashboard updates after GitHub Pages rebuilds (1-2 minutes).

## Key insights
1. 45 of 260 containers (17.3%) are high risk, with Rs 7.33 lakh of cargo at stake. Most of them are at the pack-house (11) and pre-cooling (9) stages.
2. CMA CGM has the lowest on-time rate (36.4%), against 43.5% for Mahindra Logistics, the best carrier.
3. Sea containers are high risk more often (18.6%) than air (12.0%). Bananas drift furthest above their set temperature, by 4.6 C on average.

## Data note
Synthetic practice dataset, not real shipment data. Some combinations are not realistic (for example, a courier company handling a sea container).

## Tools
Power BI, Power Query, DAX, HTML, JavaScript, Chart.js, GitHub Pages. The web page was built with AI assistance (Claude).

**Author:** Bhagyashri Satish Pawar, B.Voc. Agri Business Management
