# Shield

Shield is a shared private pool for **ETH and USDG** on Robinhood Chain. Deposit, and your funds become a private
balance that only your Shield key can read. From there you can send privately, swap privately or withdraw to any wallet.

[Open Shield →](https://calyx.markets/rwa/shield)

## Use it

1. **Connect and unlock.** Sign once to unlock your Shield key. It is derived from that signature in your browser and never leaves it. Any browser with the same wallet rebuilds the same balance from the chain.
2. **Deposit** ETH or USDG. The deposit is public; what you do after it is not.
3. **Send** to another Shield address (it starts with `calyx1`). Sender, recipient and amount stay private.
4. **Swap** between ETH and USDG. Your order joins the current 10-minute batch, and the output lands in your private balance after it settles.
5. **Withdraw** to any address, as ETH or USDG.

## Tips for the most privacy

- Withdraw to a fresh wallet.
- Wait between deposit and withdrawal, and avoid withdrawing the exact amount you deposited.
- The more people use the pool, the larger the crowd you hide in.

## Contracts

| Contract | Address | Role |
| --- | --- | --- |
| **CalyxShieldPool** | [`0xf0017CBE8E6D4D760d3E9D923C4CD36823d9306a`](https://robinhoodchain.blockscout.com/address/0xf0017CBE8E6D4D760d3E9D923C4CD36823d9306a) | Holds every note, verifies proofs, runs batches and payouts |
| **CalyxShieldExecutor** | [`0x6597d59ee34C44895669d23eff5189F7317f1664`](https://robinhoodchain.blockscout.com/address/0x6597d59ee34C44895669d23eff5189F7317f1664) | Swaps a batch remainder once on Uniswap v4 and hands it straight back |
| **JoinSplitVerifier** | [`0x19C00CBe332Cf5e5e598131910347ab45417d572`](https://robinhoodchain.blockscout.com/address/0x19C00CBe332Cf5e5e598131910347ab45417d572) | Groth16 verifier from the Calyx ceremony key |
