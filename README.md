# 🍎 Financial Supply Chain Ripple Analysis

An exploratory financial data analysis project investigating whether Apple's 2018 stock-price shock was reflected across related upstream companies and how those movements evolved relative to the broader technology sector. The full pipeline is containerized with **Docker Compose** (PostgreSQL + JupyterLab) for one-command reproducibility.

The project combines **Python time-series analysis, PostgreSQL data management, SQL validation, financial EDA, correlation analysis, lead-lag analysis, relative performance analysis, volume analysis, and post-event recovery analysis**.

---

## Dataset
The dataset, covering the period from 2017 to early 2020, was extracted using the Yahoo Finance API. It includes assets such as Apple, as well as its supply chain partners, Corning and Qualcomm. Additionally, an ETF called XLK was included for broader market evaluation. This dataset has been uploaded to Kaggle.

**Kaggle Link for Dataset:** [Kaggle Dataset](https://www.kaggle.com/datasets/huzaifakhan200/apple-2018-supply-chain-financial-data)

## Kaggle Notebook
**Kaggle Link for Notebook:** [Kaggle Notebook](https://www.kaggle.com/code/huzaifakhan200/apple-ripple-effect-eda-algorithmic-contagion)

---

## Project Overview

In late 2018, Apple experienced a sharp deterioration in market sentiment amid concerns surrounding iPhone demand, pricing, and the company's outlook.

This project explores whether Apple's 2018 stock-price shock was mirrored by related upstream companies within its ecosystem. It conducts a focused case study on Apple and two associated companies to examine how stock price movements evolved in relation to the broader technology sector. The analysis investigates whether these relationships were synchronous, lagged, or primarily influenced by general market conditions.

The project showcases a comprehensive workflow design that includes:
- **Data Engineering:** Ingestion, PostgreSQL, and SQL validation
- **Time-Series Analysis:** Examination of returns, correlation, lead-lag relationships, and relative performance
- **Analytical Communication:** Clear differentiation between observations and interpretations, along with a transparent discussion of limitations.

---

## Research Questions

The analysis is designed around five questions:

1. **Did Apple and the selected upstream companies decline around the same period?**
2. **Did the price movement appear to propagate with a measurable lag?**
3. **How did the relationships between the companies change during the 2018 crisis period?**
4. **Was the decline specific to Apple's ecosystem, or was it part of a broader technology-sector selloff?**
5. **How did the companies behave during the subsequent recovery?**

---

## Assets & Analytical Roles

| Ticker | Company / Asset | Role in Analysis |
|:---:|---|---|
| **AAPL** | Apple | Focal company |
| **QCOM** | Qualcomm | Upstream semiconductor relationship |
| **GLW** | Corning | Upstream component relationship |
| **XLK** | Technology Select Sector SPDR Fund | Sector benchmark |

### Why XLK?

XLK provides a reference point for distinguishing company- or ecosystem-specific movements from broader technology-sector weakness.

It is **not treated as an independent control**, because Apple itself is a constituent of the ETF.

---

## Analytical Approach

- **SQL for data management and validation**
- **Python for statistical analysis and visualization**
- **Domain context for interpretation**

---

## Data Engineering & Architecture

The project uses a small but deliberate data pipeline rather than relying entirely on a single notebook.

### Data ingestion

Historical OHLCV market data for AAPL, QCOM, GLW, and XLK is retrieved through the `yfinance` API.

The repository includes a dedicated ingestion script:

```text
scripts/
└── Fetch_Data.py
```

### PostgreSQL layer

The financial data is structured and validated through PostgreSQL.

```text
sql/
├── schema.sql
├── load_csv.sql
└── data_validation.sql
```

The SQL layer keeps database design, loading, and validation separate from the analytical notebook.

### Data validation

Validation includes checks for:

- duplicate observations
- missing values
- expected ticker coverage
- date integrity
- OHLC relationships
- valid market observations

---

### Containerized setup

The entire pipeline runs inside a two-container Docker Compose stack:

- **`ripple-db` (`postgres:18`)** — stores and validates the database tables, persisted in a named Docker volume (`pgdata` → `/var/lib/postgresql`). Host port 5433 maps to container port 5432 to avoid conflicting with a local PostgreSQL installation.
- **`ripple-app` (`ubuntu:24.04`)** — runs Python 3, yfinance, SQLAlchemy, and JupyterLab, waiting on ripple-db's pg_isready healthcheck before starting.

Inside Docker, `ripple-app` reaches PostgreSQL over Compose's internal network using hostname db and port 5432. Local folders (`./data`, `./scripts`, `./sql`, `./notebooks`) are bind-mounted into the containers so code and CSV updates apply immediately without rebuilding.

## Data Transformation & Derived Metrics

The raw market data is preserved separately from derived analytical data.

For time-series comparison, the dataset is reshaped into wide-format price matrices using Pandas:

```python
price_df = market_df.pivot(
    index="trade_date",
    columns="ticker",
    values="adj_close"
)
```

Trading volume is maintained separately so that price and activity analysis remain conceptually distinct.

Daily returns are calculated from adjusted closing prices:

```python
daily_returns = price_df.pct_change().dropna()
```

Adjusted close is used for return analysis so that corporate actions such as splits and dividends are incorporated into the price series.

---

## Analysis Performed

### 1. Long-Run Market Context
The project first examines the broader 2017–2020 period to establish normal-period behavior, the 2018 decline, and post-event recovery.

### 2. Crisis-Period Analysis
The Q4 2018 cumulative performance in the notebook is approximately:

| Asset | Q4 2018 Cumulative Change |
|---|---:|
| **AAPL** | **−35.17%** |
| **XLK** | **−23.54%** |
| **GLW** | **−20.27%** |

This establishes that Apple experienced a substantially larger decline than both Corning and the broader technology benchmark.

### 3. Correlation Regime Analysis
The notebook finds a substantial increase in short-term co-movement between AAPL and GLW during Q4 2018:

| Relationship | Jan–Sep 2018 | Q4 2018 |
|---|---:|---:|
| **AAPL ↔ XLK** | ~0.76 | ~0.90 |
| **AAPL ↔ GLW** | ~0.39 | ~0.78 |

The conclusion is that the market relationship between Apple and Corning became substantially stronger during the crisis period—not that correlation by itself identifies the causal mechanism.

### 4. Lead-Lag Analysis
Cross-correlations are calculated across shifted return series to test whether one asset systematically moves before the other.

The strongest relationship occurs around **lag 0**, suggesting predominantly contemporaneous movement rather than a clear multi-day delayed response.

### 5. Relative Performance
Each company is compared with XLK to distinguish sector-wide weakness from materially different company-level performance.

### 6. Trading Volume
Trading volume is examined alongside price movements to identify periods of unusually high market activity. Volume is treated as evidence of activity, not as direct identification of institutional or algorithmic traders.

### 7. Post-Event Recovery
The project continues into Q1 2019 to examine whether the relationships persisted or weakened as new company-specific information entered the market.

---
## Key Visual Findings

### Q4 2018: The Drawdown

The crisis window shows Apple falling substantially more than both Corning and the technology-sector benchmark.

![Q4 2018 Drawdown Analysis](figures/q4_drawdown.png)

*Q4 2018 cumulative performance for AAPL, GLW, and XLK. The vertical marker denotes the November 1 event used in the notebook.*

### Correlation Shift

The relationship between Apple and Corning strengthened markedly during the crisis period.

![Correlation Shift](figures/correlation_shift.png)

*Pairwise return correlations across the normal and crisis regimes. AAPL–GLW increases from approximately 0.39 to 0.78.*

### Lead-Lag Analysis

The strongest AAPL–GLW relationship occurs around lag 0, with no clear multi-day lead/lag pattern dominating the Q4 window.

![Lead Lag Cross Correlation](figures/lead_lag.png)

*Cross-correlation between AAPL and GLW daily returns for lags −5 through +5.*

### Post-Crisis Recovery

The analysis continues into Q1 2019 to examine whether the assets continued moving together or began to separate during recovery.

![Post-Crisis Recovery](figures/recovery_q1_2019.png)

*Q1 2019 cumulative returns for AAPL, GLW, and XLK, with the January 29 earnings marker shown in the notebook.*

---

## Key Findings

### 1. Apple experienced a materially larger decline than the technology benchmark
AAPL fell approximately **35.17%** during the identified Q4 2018 crisis window, compared with approximately **23.54% for XLK**.

### 2. Apple and Corning became much more closely synchronized
AAPL–GLW correlation increased from approximately **0.39 before the crisis window to 0.78 during Q4 2018**.

### 3. The observed relationship was predominantly contemporaneous
Lead-lag analysis does not show a strong multi-day delayed response in which Apple's returns consistently precede Corning's returns.

### 4. Sector-wide weakness explains part—but not all—of the movement
XLK also declined sharply. The result should therefore be interpreted as a combination of broad technology weakness, Apple-specific pressure, and company-specific factors rather than a single isolated causal chain.

### 5. Market repricing and operating exposure are not the same thing
A diversified supplier's stock-price decline should not automatically be interpreted as a proportional decline in its underlying business. The project uses relative performance and recovery behavior to examine this distinction.

### 6. Qualitative business context matters
The analysis also highlights how changing supplier relationships can materially affect interpretation. Quantitative models can misclassify relationships when the underlying business context changes during the event window.

---## Technologies

### Programming & Analysis
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Database & SQL
- PostgreSQL 18
- SQLAlchemy
- psycopg[binary]
- SQL

### Infrastructure & Environment
- Docker & Docker Compose
- JupyterLab

### Financial Data
- yfinance
- Historical OHLCV market data

---

## Repository Structure

```text
Financial-Supply-Chain-Ripple-Analysis/
│
├── data/
│   └── raw/
│       ├── assets.csv          
│       └── market_data.csv
│
├── figures/
│   ├── q4_drawdown.png
│   ├── correlation_shift.png
│   ├── lead_lag.png
│   └── recovery_q1_2019.png
│
├── notebooks/
│   └── Ripple_Effect_Analysis.ipynb
│
├── scripts/
│   └── Fetch_Data.py
│
├── sql/
│   ├── schema.sql
│   ├── load_csv.sql
│   └── data_validation.sql
│
├── .dockerignore
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── LICENSE
├── requirements.txt
└── README.md
```

---

## Reproducibility

## Quick Start (Docker Compose)

Run the full pipeline (data ingestion, PostgreSQL loading/validation, and JupyterLab) without installing Python or PostgreSQL locally.

### Prerequisites
- [Docker](https://docs.docker.com/get-docker/) with the Compose plugin (`docker compose`)
- Git
- Internet access (needed to pull images or fetch fresh market data)

### 1. Clone the repository
```bash
git clone [https://github.com/huzaifa-khan-AiMl/Financial-Supply-Chain-Ripple-Analysis.git](https://github.com/huzaifa-khan-AiMl/Financial-Supply-Chain-Ripple-Analysis.git)
cd Financial-Supply-Chain-Ripple-Analysis
```

### 2. Build and start the stack
```bash
docker compose up -d --wait
```
This pulls `postgres:18`, builds the `ripple-app` image, starts both containers in the background, and waits until `ripple-db` passes its `pg_isready` healthcheck.

Confirm both services are healthy:
```bash
docker compose ps
```

### 3. Fetch raw market data *(optional since CSVs already exist in `data/raw/`)*
```bash
docker compose exec app python3 scripts/Fetch_Data.py
```
> Re-running `Fetch_Data.py` updates CSVs on disk in `data/raw/`, which is bind-mounted into both containers. Existing rows inside PostgreSQL stay unchanged until you reload the tables.

### 4. Create tables, load CSVs, and run SQL validation
```bash
docker compose exec db psql -U ripple_user -d ripple_db -f /sql/schema.sql
docker compose exec db psql -U ripple_user -d ripple_db -f /sql/load_csv.sql
docker compose exec db psql -U ripple_user -d ripple_db -f /sql/data_validation.sql
```
*(If connecting from a host GUI tool like DBeaver or pgAdmin, use host `localhost`, port `5433`, database `ripple_db`, user `ripple_user`, password `ripple_pass`.)*

### 5. Open JupyterLab and run the analysis
Print the login URL and access token from `ripple-app`:
```bash
docker compose logs app
```
Copy the `http://127.0.0.1:8888/lab?token=...` URL into your browser, open `notebooks/Ripple_Effect_Analysis.ipynb`, and run the cells.

The data-loading cell connects to PostgreSQL automatically via the `DB_*` environment variables injected by Compose and prints:
```text
Loaded from PostgreSQL database (ripple_db on db)
```
If PostgreSQL is unavailable (for example, when running the notebook standalone outside Docker), it automatically falls back to reading the CSV files in `data/raw/`.

### Stopping & resetting
- **Stop containers while keeping your database intact:**
  ```bash
  docker compose down
  ```
- **Wipe the PostgreSQL volume and start completely fresh:**
  ```bash
  docker compose down -v
  ```

This structure keeps ingestion, storage, validation, visualization, and analysis from becoming a single monolithic notebook.

---

## Limitations

### Focused supply-chain sample
The analysis examines only a small subset of Apple's broader ecosystem and should not be interpreted as a representation of Apple's entire supply chain.

---

Status: Completed exploratory analysis. Can serve as a foundation for future event-study or factor-model work.
