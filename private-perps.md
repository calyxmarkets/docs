# Private Perps

Perpetual futures on US stocks and Ethereum, settled in USDG, that work like any perps app, except that nobody can see
your position. Size, direction, leverage, entry, liquidation price, limit price, take-profit, stop-loss and PnL stay
encrypted. Only each batch's totals are public.

[Open Private Perps →](https://calyx.markets/rwa/private-perps)

## Use it

1. **Unlock your private account.** Your wallet signs a message and your private key is derived from it in this
   browser (the same key as Shield). No transaction is sent and nothing is stored on a server.
2. **Deposit USDG.** A normal transaction from your wallet: the wallet, the amount and the time are public.
3. **Open a position.** Pick a market, Long or Short, Market or Limit, your collateral and leverage, and optionally a
   take-profit and a stop-loss. Your browser builds a Groth16 proof that spends your notes without saying which, and a
   relayer sends the order, so your wallet does not appear.
4. **Wait for the batch.** Orders are sealed in short batches and open together at the Chainlink price taken after the
   batch ends: no slippage, nothing to front-run. A limit order waits until the price reaches it; you can cancel it.
5. **Close.** At the next batch, or let your take-profit / stop-loss close it by itself. The payout is a new private
   note. **Withdraw** to any wallet; a fresh wallet keeps the withdrawal unlinked from your deposit.

## Markets

| Market | Max leverage | Open / close fee | Maintenance margin |
| --- | --- | --- | --- |
| ETH | 25x | 0.06 % | 1 % |
| NVDA, TSLA, AAPL | 10x | 0.08 % | 2 % |
| SPY, QQQ | 15x | 0.06 % | 1.5 % |

Stock markets settle only on a Chainlink price published after your order's batch, so you never trade at a price
someone already knows has moved. Stock orders can therefore wait for the next oracle update.

## What is private and what is public

| | Public | Private |
| --- | --- | --- |
| Deposit | wallet, amount | |
| Order | that an order was placed in a market | side, size, collateral, leverage, limit, TP/SL, who |
| Batch | price, funding, totals (open interest moved, fees, payouts) | which order is whose |
| Position | a hash in the tree | everything in it |
| Close | that some position of a market asked to close | which one, its PnL, the payout |
| Liquidation | that the position at a given leaf was liquidated | its owner, size and direction |
| Withdrawal | recipient, amount | which deposit it came from |

A batch with a single order reveals that order's totals: privacy grows with the number of traders per batch.

## How it stays honest

- **Every result is proven.** Each batch is one zero-knowledge proof checked on chain: the price, the funding, every
  fee, every payout and every new position are fixed by the circuit. A settler cannot pay a wrong amount, open at a
  wrong price or liquidate a healthy position.
- **No public liquidation levels.** A liquidation needs a proof that the position's value is below maintenance.
- **Winners can always be paid.** Profit is capped at the position size, and the liquidity vault must hold the full size
  of every open position.
- **The operator.** It reads orders so it can put them in batch proofs and watch for liquidations. It cannot move funds
  or change a result. If it stops, anyone can settle your orders six hours after their batch, and withdrawals, closes
  and liquidations can never be paused.
- **Recovery.** Every order and close carries a memo encrypted to your own key, so your positions and payouts are
  rebuilt from the chain and your wallet signature on any device.

## Fees

- Open and close: 0.06 % or 0.08 % of the position size (see the table), to the liquidity vault.
- 0.10 USDG per close, liquidation or take-profit / stop-loss, to whoever settles it.
- Relayer: 0.25 USDG per order and per withdrawal, taken from your notes.
- Funding: continuous, paid by the heavier side of each market.

## Liquidity vault

Anyone can add USDG to the vault, which is the counterparty to every position. It earns the open and close fees,
funding from the heavier side and the collateral of losing positions, and pays winners. Vault deposits are public.
Removing liquidity is limited to what open positions do not reserve.

## Contracts on Robinhood Chain (4663)

| Contract | Address |
| --- | --- |
| CalyxPrivatePerps | [`0x740297941f1efc0c102D62a9beb01576F73D80E6`](https://robinhoodchain.blockscout.com/address/0x740297941f1efc0c102D62a9beb01576F73D80E6) |
| PerpBatchVerifier (Groth16) | [`0x225f1E3191629d82FdA612a9431e285dAB995A68`](https://robinhoodchain.blockscout.com/address/0x225f1E3191629d82FdA612a9431e285dAB995A68) |
| PerpCloseVerifier (Groth16) | [`0xbC22520df7049E3A48cC4F8619213f2630922713`](https://robinhoodchain.blockscout.com/address/0xbC22520df7049E3A48cC4F8619213f2630922713) |

Source, circuits and the proving-key ceremony: [calyxmarkets/contracts](https://github.com/calyxmarkets/contracts).
Check the bytecode yourself: [calyxmarkets/verify](https://github.com/calyxmarkets/verify).

Leverage can lose all of your collateral. The contracts are not upgradeable and have not been audited.
