```mermaid
flowchart TD
    A[STEP 1: TRADINGVIEW CHART<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Price data updates in real-time<br/>• Pine Script calculates 4 indicators:<br/>  - RSI, EMA Crossover, MACD, Bollinger Bands<br/>• Checks if ALL 4 conditions align<br/>• Signal generated: buy_signal OR sell_signal] 
    -->|Signal Detected| B[STEP 2: PINE SCRIPT ALERT<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• alert() function called<br/>• Creates JSON payload:<br/>  {"signal": "buy", "symbol": "BTCUSDT",<br/>   "price": 50000, "time": "..."}<br/>• barstate.isconfirmed prevents duplicates<br/>• TradingView sends HTTP POST to webhook URL]
    
    B -->|JSON Payload| C[STEP 3: NGROK TUNNEL<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Receives POST request from TradingView<br/>• Forwards to localhost:5000/webhook<br/>• Makes local server accessible from internet<br/>• Handles HTTPS to HTTP conversion]
    
    C -->|HTTP POST Request| D[STEP 4: PYTHON WEBHOOK SERVER<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Flask receives POST at /webhook endpoint<br/>• Parses data: JSON/form/raw text formats<br/>• Extracts: signal, symbol, price<br/>• Validates signal: must be 'buy' or 'sell'<br/>• Checks account balance:<br/>  - BUY: USDT balance >= quantity × price<br/>  - SELL: BTC balance >= quantity<br/>• Fetches market price if not provided]
    
    D -->|Valid Signal & Sufficient Balance| E[STEP 5: BINANCE TESTNET API<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Connects using API keys from .env<br/>• Places market order:<br/>  - BUY: client.create_order(<br/>      symbol, SIDE_BUY, ORDER_TYPE_MARKET, qty)<br/>  - SELL: client.create_order(<br/>      symbol, SIDE_SELL, ORDER_TYPE_MARKET, qty)<br/>• Returns order confirmation:<br/>  - order_id, executed quantity, price<br/>• Handles BinanceAPIException errors]
    
    E -->|Order Confirmation| F[STEP 6: TRADE EXECUTION & STORAGE<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Order executed successfully on testnet<br/>• Save to trade_history.csv:<br/>  timestamp, signal, symbol, price,<br/>  order_id, status, quantity, error<br/>• Log to trading_bot.log:<br/>  - Trade details, execution status<br/>• Update web dashboard in real-time<br/>• Return JSON response to TradingView]
    
    D -->|Invalid Signal| G[ERROR HANDLING<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Returns HTTP 400<br/>• Error message: "Invalid signal: X.<br/>  Must be 'buy' or 'sell'"<br/>• Saves to CSV with error status<br/>• Logs error to trading_bot.log]
    
    D -->|Insufficient Balance| H[ERROR HANDLING<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Catches exception<br/>• Error: "Insufficient balance"<br/>• Saves to CSV with error status<br/>• Returns HTTP 500 with error details]
    
    E -->|API Error| I[ERROR HANDLING<br/>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━<br/>• Catches BinanceAPIException<br/>• Logs detailed error message<br/>• Saves to CSV with error status<br/>• Returns HTTP 500 with error details]
    
    style A fill:#e1f5ff,stroke:#0066cc,stroke-width:3px
    style B fill:#fff4e1,stroke:#cc6600,stroke-width:3px
    style C fill:#f0e1ff,stroke:#6600cc,stroke-width:3px
    style D fill:#e1ffe1,stroke:#00cc00,stroke-width:3px
    style E fill:#ffe1e1,stroke:#cc0000,stroke-width:3px
    style F fill:#e1ffe1,stroke:#00cc00,stroke-width:3px
    style G fill:#ffcccc,stroke:#cc0000,stroke-width:2px
    style H fill:#ffcccc,stroke:#cc0000,stroke-width:2px
    style I fill:#ffcccc,stroke:#cc0000,stroke-width:2px
```
