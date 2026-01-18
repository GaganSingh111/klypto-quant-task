## Project Assumptions

1. 5-minute data is used to capture intraday market movement.
2. Risk-free interest rate is assumed as 6.5%.
3. Transaction costs and slippage are ignored.
4. Futures data uses the current month contract with rollover handling.
5. Options Greeks are calculated using the Black-Scholes model.
6. ATM strike is calculated using spot price.
7. Machine learning is used only to filter trades.
8. Market regimes are interpreted after training.
