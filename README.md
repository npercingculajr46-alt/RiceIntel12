# RiceWise
Capstone 1 prototype — Lawrence C. Resomadero, Agusan del Sur State University.
All bundled records are synthetic. Do not interpret results as local research findings.
## Deploy
Extract the ZIP, upload all files to a GitHub repository (including the optional .streamlit folder), then visit https://share.streamlit.io and select the repository, main branch and app.py. Locally: pip install -r requirements.txt; streamlit run app.py.
Regression uses historical lagged sales, calendar and retailer/product identifiers, chronological testing and a weekly lag baseline. Forecasting uses weekly seasonal exponential smoothing and a fixed-origin holdout. Inventory estimates assume no inbound orders. The app is read-only and uses bundled data; it is not a live inventory transaction system.

## GitHub repository layout
Upload the extracted contents (not the ZIP file) to the root of the repository. Keep all CSV files beside app.py and analytics.py, and put config.toml inside .streamlit/.

Suggested repository name: ricewise-market-intelligence
Branch: main
Main file path: app.py

On https://share.streamlit.io, select Create app, then the option for an existing app. Choose your GitHub repository, main branch and app.py. Set an optional available app subdomain, then deploy. If Streamlit says the repository or file does not exist, confirm that your GitHub account is connected, the branch exists, and app.py is present at the repository root with exactly that filename.

For local use:
```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```
