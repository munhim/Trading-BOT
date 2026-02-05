```mermaid
flowchart LR
    A[TradingView<br/>Pine Script Strategy] -->|JSON Alert| B[Webhook Server<br/>Flask/Python]
    B -->|API Request| C[Binance Testnet<br/>Exchange API]
    C -->|Order Confirmation| B
    B -->|Save Trade| D[CSV Storage<br/>trade_history.csv]
    B -->|Log Activity| E[Log File<br/>trading_bot.log]
    B -->|Update Dashboard| F[Web Dashboard<br/>Real-time Monitoring]
    
    style A fill:#e1f5ff,stroke:#0066cc,stroke-width:3px
    style B fill:#e1ffe1,stroke:#00cc00,stroke-width:3px
    style C fill:#ffe1e1,stroke:#cc0000,stroke-width:3px
    style D fill:#fff4e1,stroke:#cc6600,stroke-width:2px
    style E fill:#fff4e1,stroke:#cc6600,stroke-width:2px
    style F fill:#f0e1ff,stroke:#6600cc,stroke-width:2px
```

