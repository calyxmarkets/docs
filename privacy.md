# Privacy

| | Stays private | Visible on chain |
| --- | --- | --- |
| **Deposit** | What you do with it afterwards | Your wallet, the asset, the amount |
| **Send** | Sender, recipient, amount | That a send happened |
| **Swap** | Which orders are yours, where the output goes | Each batch's order sizes and totals |
| **Withdraw** | Which deposit it came from | Recipient, asset, amount |

## What Shield does not hide

- Your **deposits and withdrawals** are ordinary public transactions.
- **Timing and amounts** can link a withdrawal to a deposit if you withdraw the same amount soon after depositing in a quiet pool.
- Your **wallet** must stay safe: whoever controls it can derive your Shield key.

## The relayer

Sends, swaps and withdrawals are submitted by a relayer, which pays the gas so the receiving wallet needs no ETH and
never touches your deposit wallet. The relayer sees the transaction it submits, exactly like everyone else, and nothing
more. It cannot change the recipient or the amount: both are bound into the proof.
