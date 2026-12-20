# RCM Denial Analytics

An analysis of healthcare claim denials in revenue cycle management (RCM), built on a synthetic claims dataset of 120,000 claims (2021 to mid-2024).

## What's inside
- **dashboard.html**: interactive report with five pages (Overview, KPI Essentials, Operations, Quality, Denials) and filters by year, payer and specialty.
- **story.html**: auto-playing data story in eight scenes.
- **index.html**: landing page linking to both.

## Key findings
- 33,664 of 120,000 claims were denied (28.1%), representing $74.1M.
- Only about 43.8% of denied dollars ($32.5M) is estimated recoverable, so about $41.6M is lost.
- Operational errors (missing prior auth, eligibility, duplicates, timely filing, coding, bundling) account for about 74% of the loss ($30.8M).
- Missing prior authorization is the largest operational cause: 70.9% of claims were denied when auth was missing versus 21.2% when obtained.
- Duplicate and timely-filing denials lost $10.7M with no estimated recovery.

## Method notes
- Denial rate on the Denials and KPI pages uses final (non-pending) claims, which gives 30.2%.
- Loss is denied amount minus the dataset's estimated recovery.
- Days in A/R and aging are estimates: the data has no payment dates or balances.
- The data is synthetic (Kaggle), so all figures are illustrative.

## Run locally
Open `index.html` in a browser. Fonts and charts load from public CDNs, so an internet connection is needed.
