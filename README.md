# FinanceWise – Financial Literacy Dashboard

A static, public portfolio version of the Databricks AI/BI dashboard.

## Files
- `index.html` – dashboard interface and visualizations
- `data/learners.csv` – learner-level synthetic dataset
- `data/topic_scores.csv` – topic-level synthetic dataset

## Run locally
Use a local web server (for example, VS Code Live Server). Opening `index.html` directly may prevent CSV loading because browsers restrict local file requests.

## Publish with GitHub Pages
1. Create a **public** GitHub repository.
2. Upload `index.html`, the `data` folder, and this README.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the deployment URL shown in the Pages section.

## Notes
This is a static portfolio reproduction, not a live Databricks connection. Charts are powered by Chart.js from a CDN. The page uses the supplied synthetic datasets; do not add confidential or personally identifiable data to a public repository.
