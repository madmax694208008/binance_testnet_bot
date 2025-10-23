# Simplified Binance Futures Testnet Bot (USDT-M)

Includes:
- MARKET and LIMIT orders (CLI)
- Stop-Limit helper
- TWAP execution strategy (bonus)
- ExchangeInfo-based validation (lot/step/price filters)
- Structured logging to `bot.log`

Usage (examples):
1) Install requirements:
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt

2) Run market order:
   python -m src.binance_bot market --symbol BTCUSDT --side BUY --quantity 0.001 --api_key <KEY> --api_secret <SECRET>

3) Run a TWAP execution (splits quantity into N slices over duration):
   python -m src.binance_bot twap --symbol BTCUSDT --side BUY --quantity 0.01 --slices 5 --duration 60 --api_key <KEY> --api_secret <SECRET>

Notes:
- Use Testnet base URL: https://testnet.binancefuture.com
- Make sure your Testnet API key is enabled for trading.
- This project uses REST requests and signs them locally. It does not place real mainnet orders unless `testnet=False`.
