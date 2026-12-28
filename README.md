# Jellyman Data Lab

A free, responsive synthetic dataset generator for SQL, Tableau, Excel and Python tutorials. No AI, API keys, accounts or backend required. All generation happens locally in the browser.

## Use
1. Choose gaming campaigns, space missions or online education.
2. Set 10–100,000 main-table rows, dates, currency and a repeatable seed.
3. Choose clean data or optional missing values, duplicates, inconsistent categories and outliers.
4. Generate. Preview each table and download its CSV, all tables as JSON, or a tutorial brief with relationships and dictionary.

Focus and difficulty labels add teaching context to the brief; they do not change generation rules. Related-table sizes and schemas are preset. Currency labels do not convert amounts. Challenge issue types may overlap.

## Run locally
Serve this directory with any static server, for example `python3 -m http.server 8080`, then open localhost:8080. Run `node test.cjs` to check generator invariants.

## Deployment
GitHub Pages: deploy from branch `main`, folder `/ (root)`. No build step required.

## Privacy
No network calls, analytics, real customer data or external dependencies. Settings are saved in browser localStorage when available. Dataset output is fictional and simplified for teaching.
