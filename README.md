# CoinTrader
📈 CoinTrader – Statistical Arbitrage Pair Trading System  Using Cointegration to Identify Profitable Stock Pairs within NIFTY 50


📌 Project Overview

CoinTrader is a pair-trading strategy model built using Python that identifies cointegrated stock pairs from the NIFTY 50 universe.
It applies the Engle–Granger Cointegration Test to detect long-term equilibrium relationships between stock prices — enabling mean-reversion–based trading decisions.

This project automates:
✔ Data extraction
✔ Sector-wise grouping
✔ Pair formation & testing
✔ Backtesting performance visualization

🚀 Key Features

Fetches live sector & stock data from Wikipedia + Yahoo Finance

Groups stocks by sectors before analysis

Performs cointegration tests on all unique in-sector pairs

Selects only statistically significant pairs (p-value < 0.05)

Identifies Top 3 strongest pairs per sector

Cleans missing data (drop + forward/backward fill strategy)

Generates plots for spreads & performance analysis

🧠 Technologies Used
Category	Tools / Libraries
Programming	Python
Data Handling	Pandas, NumPy
Statistical Testing	statsmodels (Engle–Granger Test)
Data Source	yfinance
Visualization	Matplotlib
📂 Project Structure
CoinTrader/
│── cointrader.ipynb        # Main notebook
│── requirements.txt        # Dependencies
│── results/                # Output screenshots/plots
│── README.md               # You're reading this!

⚙️ How It Works

1️⃣ Load NIFTY 50 ticker symbols from Wikipedia
2️⃣ Append “.NS” → Fetch from Yahoo Finance
3️⃣ Fetch sectors for each stock & group
4️⃣ Download historical price data
5️⃣ Run cointegration test for each stock pair
6️⃣ Select + rank top 3 pairs per sector
7️⃣ Visualize results

📊 Example Output
Sector: Financial Services
✓ Pair: HDFCBANK.NS & ICICIBANK.NS → p-value: 0.0031  
✓ Pair: KOTAKBANK.NS & AXISBANK.NS → p-value: 0.0078  
✓ Pair: BAJAJFINSV.NS & BAJFINANCE.NS → p-value: 0.0145 



📈 Insights / Results

Market sectors with high economic interdependence show highest cointegration

Helps identify low-risk pair trading opportunities

Serves as a base model that can be extended to live trading in the future

🔥 Future Improvements

Add z-score trading signals

Implement stop-loss and position-sizing strategy

Deploy using Streamlit / Flask

Automate using live price data (WebSocket/API)

🤝 Contribution

Contributions, suggestions, and forks are welcome!
If you'd like to collaborate, feel free to reach out 😊

🧑‍💻 Author

👤 Nishtha Parashar
📬 Email: nishthaparashar12@gmail.com

🔗 Portfolio: www.linkedin.com/in/nishtha-parashar
