Gemini said
To complement your abstract, here are the Algorithm and Dataset sections tailored for a Stock Market Analysis Dashboard. These sections provide the technical "under the hood" details required for a project report or research paper.

1. Algorithm
The system operates on a modular algorithmic structure that transforms raw financial data into visual intelligence.

Step-by-Step Procedure
Initialization: The user provides a stock ticker (e.g., AAPL, TSLA) and a desired time frame.

Data Acquisition: The system calls the API (yfinance/Alpha Vantage) to fetch historical Open-High-Low-Close-Volume (OHLCV) data.

Data Preprocessing: Handle missing values via interpolation and convert timestamps into a standardized UTC format.

Feature Engineering: Calculate technical indicators (RSI, Moving Averages) using vectorized mathematical operations.

Signal Generation: Apply logic to identify "Overbought" or "Oversold" conditions based on indicator thresholds.

Rendering: Map the processed data frames to interactive Plotly objects for the frontend UI.

Logic or Method Used
The core logic relies on Time-Series Analysis. We use Vectorized Computation (via Pandas) to calculate rolling windows. For example, a Simple Moving Average (SMA) is calculated as:

SMA= 
n
∑ 
i=1
n
​
 P 
i
​
 
​
 
Where P 
i
​
  is the price at day i and n is the window period (e.g., 50 days).

Model or Technique Applied
Statistical Modeling: Linear Regression is applied to the price data to display "Trend Lines" and determine the general trajectory of the stock.

Volatility Modeling: Standard Deviation and Bollinger Bands are used to measure market sentiment and price dispersion.

NLP Sentiment Scoring: VADER (Valence Aware Dictionary and sEntiment Reasoner) is used to score financial news headlines between -1 (Bearish) and +1 (Bullish).

2. Dataset
The accuracy of the dashboard depends on high-fidelity, timestamped financial records.

Source of Data
Primary Source: Yahoo Finance API (yfinance) for historical equity prices.

Secondary Source: NewsAPI or RSS feeds for real-time market news sentiment.

Number of Records/Samples
Historical Depth: Typically 5 to 10 years of daily historical data per ticker.

Sample Size: For a 5-year daily chart, the dataset contains approximately 1,260 rows per stock (based on ~252 trading days per year).

Features or Attributes (Columns)
The dataset consists of a multivariate time-series with the following columns:
| Feature | Type | Description |
| :--- | :--- | :--- |
| Date | Datetime | The specific trading day (Index). |
| Open | Float | Price at which the stock started trading. |
| High/Low | Float | The maximum and minimum price reached during the day. |
| Close | Float | The final trading price of the day. |
| Adj Close | Float | Price adjusted for dividends and stock splits. |
| Volume | Integer | The total number of shares traded. |

Training and Testing Data Split
While the dashboard is primarily descriptive (visualization), for any predictive modules (like Price Forecasting):

Training Set: 80% of historical data (earliest records).

Testing Set: 20% of historical data (most recent records to validate model accuracy).

Method: Time-Series Split (No shuffling allowed, to maintain temporal order).

Data Format or Types
Format: Structured data stored in JSON (from API) and converted to Pandas DataFrames (in-memory).

Types: Numerical (Float64), Temporal (Datetime64), and Categorical (Ticker Symbols).
