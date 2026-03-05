# Crypto Price Tracker

## Description
The application allows users to track different crypto prices, view price changes over time, and save interesting coins to a personal watchlist.

⸻

## Main Features

1. Stock Search
Users can enter a company name or crypto symbol (e.g., BTC), and the application displays information about that stock.

2. Current Price and Basic Information
The application shows:
	•	current coin price
	•	daily price change
	•	percentage change
	•	company name

3. Price Chart
The Vue frontend displays a chart showing the coin price movement over time (for example the last few days or weeks).

4. Watchlist (Favorite Coins)
Users can add coins to their watchlist and see them in a single overview page.

5. Price History Storage
The backend can optionally store coin prices in a database to show statistics or trends later.

⸻

Technical Architecture

Frontend (Vue)
	•	Coin search interface
	•	watchlist view
	•	price charts
	•	API requests to the backend

Backend (Python – e.g., FastAPI or Flask)
	•	fetch coin data from an external API
	•	process the data
	•	store the user’s watchlist in the database
	•	provide REST API endpoints

Database (PostgreSQL)
	•	users
	•	watchlist
	•	stored price history (optional)

⸻

Example API Endpoints
	•	GET /coin/{symbol} – returns current coin information
	•	GET /coin/{symbol}/history – returns data for the price chart
	•	POST /watchlist – adds a stock to the watchlist
	•	GET /watchlist – returns the user’s watchlist

⸻

Possible Technologies

Backend
	•	Python
	•	FastAPI or Flask
	•	coin data API (e.g., CoinGecko or Coinmarketcap)

Frontend
	•	Vue
	•	Chart.js or ECharts for charts
