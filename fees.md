# Fees

## Shield

| Fee | Amount | Paid to |
| --- | --- | --- |
| Swap | 0.10% of what a filled order receives | Calyx treasury |
| Relayer | Quoted per action before you confirm, taken from the note | The relayer, for the gas it pays |
| Deposit | Network gas only | Robinhood Chain |
| Send, withdraw | Relayer fee only | The relayer |

The swap fee is fixed in the contract at deployment. The contract caps it at 0.50%.

## Private Perps

| Fee | Amount | Paid to |
| --- | --- | --- |
| Open, close | 0.06 % (ETH, SPY, QQQ) or 0.08 % (NVDA, TSLA, AAPL) of the position size | The liquidity vault |
| Execution | 0.10 USDG per close, liquidation or take-profit / stop-loss | Whoever settles it |
| Relayer | 0.25 USDG per order and per withdrawal, taken from your notes | The relayer, for the gas it pays |
| Funding | Continuous, set by the long/short imbalance | Paid by the heavier side |
| Deposit | Network gas only | Robinhood Chain |

The contract caps open and close fees at 0.50 % and the execution fee at 5 USDG.
