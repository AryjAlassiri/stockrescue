# StockRescue 📦

**An AI agent that helps multi-branch retailers decide what to transfer, order or discount every morning.**

وكيل ذكي يساعد أصحاب المتاجر متعددة الفروع على معرفة ما سينفد وما هو راكد، ويقترح الإجراء المناسب كل صباح.

🔗 **Live demo:** https://stockrescue-hypersall.streamlit.app/

## The problem

A retailer with several branches often orders a product from the supplier while another branch already has too much of it.

## What it does

- Forecasts demand for the next 7 days for every product in every branch
- Flags products that are about to run out, overstocked or idle
- Suggests transfers between branches, supplier orders, or discounts
- Writes a short daily report in Arabic
- Keeps the decision with the store owner: nothing is applied without approval

## Screenshots

**Home: daily report and suggestions**

![Home screen](docs/home.png)

**Stock status by branch**

![Status table](docs/status-table.png)

**Product view: 7-day forecast**

![Product page](docs/product.png)

## How it works

`Data → Forecast → Inventory analysis → Suggestions → AI agent → Streamlit app`

All numbers are calculated in code. The agent reads them through tool calls and writes the report, which is then checked. If it fails, a template report is shown instead.

**Tools:** Python, Streamlit, Chronos-Bolt (zero-shot forecasting), Groq (`openai/gpt-oss-120b`)

## Results

| Forecast (7 days ahead) | WAPE (lower is better) |
|---|---|
| 28-day moving average | 29.7% |
| Chronos-Bolt | **25.6%** |

Measured on synthetic data; not yet tested with real store owners.

## Data

The data is **synthetic**: it is based on the Retail Store Inventory Forecasting Dataset from Kaggle, with simulated stock levels, realistic sales levels and prices, and weekly and payday patterns. It covers 5 branches and 20 products of a fictional store, "Hyper Sall". Results on real store data may differ.

## Project structure

| File | Purpose |
|---|---|
| `app.py` | Streamlit interface |
| `agent.py` | AI agent and daily report |
| `forecast.py`, `forecasts.csv` | Demand forecasts |
| `inventory.py` | Stock status |
| `suggestions.py` | Transfer, order and discount suggestions |
| `simulate.py` | Approvals and their effect on stock |
| `data.csv` | Sales and stock data |

## Run locally

Requires Python 3.12 or newer.

```bash
pip install -r requirements.txt
streamlit run app.py
```

For the AI-written report, add your own key to `.streamlit/secrets.toml` (never commit this file):

```toml
GROQ_API_KEY = "your_key_here"
```

Without a key, the app shows the template report.

## Team

- [Layan Almashhour](https://github.com/LayanAlmashhourCodes)
- [Aryj Alassiri](https://github.com/AryjAlassiri)
- [Sara Mohammed](https://github.com/sara-mohamedQ)
- [Lina Alnami](https://github.com/linaalnami)

Built during the **Nmkkn AI Hackathon**. Thank you to Nmkkn and our mentors.
