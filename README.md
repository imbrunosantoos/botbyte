<div align="center">

<img src="logo.jpeg" alt="Bot.byte logo" width="160" />

# ⚡ Bot.byte — Crypto Arbitrage Terminal

**A real-time crypto arbitrage scanner & profit simulator across multiple exchanges.**

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Hackathon](https://img.shields.io/badge/BugsByte%2026-Hackathon-00FFA3)

</div>

---

## 📖 About

**Bot.byte** is a live crypto-arbitrage terminal that continuously pulls **BTC** prices
from several exchanges, compares them in real time, and simulates simultaneous
buy/sell orders to estimate the **net profit** of an arbitrage operation — accounting
for real exchange fees and the live Bitcoin network (mempool) cost.

> 🏆 Built during the **BugsByte 26 hackathon** at the **University of Minho** by
> **Team Chill**.
>
> 💚 This is also my **very first coding project** — my first real experience writing
> software. It is far from perfect, but I'm proud of how far it came in a hackathon
> weekend, and it's where my journey as a developer started.

## 📸 Screenshots

**Live dashboard** — multi-exchange scanner, KPIs, order history and performance charts:

![Dashboard](docs/img/dashboard.png)

**Opportunity signal** — when the spread beats your target, Bot.byte flags the trade
(buy/sell venues + estimated profit):

![Opportunity signal](docs/img/signal.png)

## ✨ Features

- 📡 **Live multi-exchange scanner** — Uphold, Binance, Coinbase and KuCoin, updated in real time.
- 🧮 **Net profit calculation** — factors in real per-exchange trading fees **and** the
  live Bitcoin network fee fetched from [mempool.space](https://mempool.space).
- 🎯 **Configurable strategy** — set your investment amount and minimum target spread.
- 🧪 **Demo mode** — zero out network fees to simulate best-case scenarios.
- 💾 **Persistent history** — every detected opportunity is stored in a local SQLite database.
- 📈 **Interactive charts** — cumulative performance and volume distribution with Plotly.

## 🛠 Tech Stack

| Layer        | Technology                              |
| ------------ | --------------------------------------- |
| UI / App     | Streamlit                               |
| Data         | pandas, SQLite                          |
| Charts       | Plotly                                  |
| APIs / HTTP  | requests, kucoin-python, mempool.space  |
| Language     | Python 3.9+                             |

## 🧩 How It Works

```
services.py  ──►  logic.py            ──►  database.py   ──►  main.py
fetch prices      calcular_arbitragem      SQLite history     Streamlit UI
& network fee     (net P&L w/ fees)        (read / write)     + live loop
```

1. **`services.py`** — `PriceFetcher` queries each exchange API; `get_real_network_fee()`
   pulls the current Bitcoin transfer cost from mempool.space.
2. **`logic.py`** — `calcular_arbitragem()` finds the cheapest buy venue and the most
   expensive sell venue, then computes the **net** profit after all fees.
3. **`database.py`** — profitable opportunities are persisted to SQLite (`arbitragem.db`).
4. **`main.py`** — the Streamlit dashboard renders the scanner, KPIs, signal card,
   history table and charts on a live refresh loop.

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/imbrunosantoos/hackathon.git
cd hackathon

# 2. (Recommended) create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run main.py
```

Then open the URL shown in your terminal (usually `http://localhost:8501`).

## 📁 Project Structure

```
hackathon/
├── main.py            # Streamlit dashboard + live refresh loop
├── logic.py           # Arbitrage engine (net profit calculation)
├── services.py        # Exchange & network-fee API clients
├── database.py        # SQLite persistence layer
├── requirements.txt   # Python dependencies
├── logo.jpeg          # Project logo
└── docs/img/          # Screenshots used in this README
```

## ⚠️ Disclaimer

Bot.byte is an **educational simulation** built for a hackathon. It **does not place
real trades**, hold funds, or connect to any account. The figures shown are estimates
based on public market data and **do not constitute financial advice**. Real arbitrage
involves latency, slippage, withdrawal limits and risks that this project does not model.

## 👤 Author & Acknowledgements

Made with 💚 by **Team Chill** at the **BugsByte 26 hackathon**, University of Minho:

- **Arthur Deboni**
- **Bruno Santos**
- **Deivid Souza**
- **Mossi Grath**

*Thanks to BugsByte and Universidade do Minho for hosting the event — and for being the
spark behind my first project as a developer.*
