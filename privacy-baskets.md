
# Privacy Baskets

Own a basket of tokenized assets without the public learning which wallet bought which basket, when, or how much.
Your wallet is only seen adding USDG to one shared vault and receiving USDG or ETH from it, at an address you choose.

[Open Privacy Baskets →](https://calyx.markets/rwa/privacy-baskets)

## Use it

1. **Open your hidden balance.** Your wallet signs a message and your private key is derived from it in this browser. No transaction is sent and nothing is stored on a server.
2. **Add USDG.** A normal transaction from your wallet: the wallet, the amount and the time are public.
3. **Buy or sell.** Every order is one fixed lot: 25 USDG for a buy, 0.2 unit for a sell. Your browser builds a PLONK proof that you own enough, and a relayer sends the order, so your wallet does not appear.
4. **Wait for the batch.** A batch settles once 10 minutes have passed and it holds at least 5 orders. Buys and sells net at the Chainlink price; only the difference is swapped, within a 1 % bound. If a batch cannot settle within 24 hours, every lot is refunded.
5. **Withdraw** USDG, or ETH bought with it, to any address, or to another network through a one-time deposit address.

## Baskets at launch

| Basket | Address | Recipe (weights in %) |
| --- | --- | --- |
| **CTECH** · Big Tech | [`0x9Fe2305d8FE785a25a0eD9e8166E3E8600eCECCc`](https://robinhoodchain.blockscout.com/address/0x9Fe2305d8FE785a25a0eD9e8166E3E8600eCECCc) | AAPL 25 · NVDA 25 · MSFT 20 · GOOGL 15 · AMZN 15 |
| **CCORE** · US Core | [`0x89B07869349359234f9FdA6981382Fc736257B7d`](https://robinhoodchain.blockscout.com/address/0x89B07869349359234f9FdA6981382Fc736257B7d) | SPY 60 · QQQ 40 |
| **CCHIP** · AI Chips | [`0x2E596F7625fFA3cCe7923da0013DA47860011AA6`](https://robinhoodchain.blockscout.com/address/0x2E596F7625fFA3cCe7923da0013DA47860011AA6) | NVDA 40 · AMD 30 · TSM 30 |
| **CCRYP** · Crypto Stocks | [`0x9a286b5936b5f987dFFdfA787951aa9AFe051464`](https://robinhoodchain.blockscout.com/address/0x9a286b5936b5f987dFFdfA787951aa9AFe051464) | COIN 50 · MSTR 50 |
| **CSAFE** · Safe Haven | [`0x00008406a79422289811CFFE9173697244d9CaC5`](https://robinhoodchain.blockscout.com/address/0x00008406a79422289811CFFE9173697244d9CaC5) | GLD 40 · SGOV 40 · SLV 20 |
| **CDISR** · Disruptors | [`0x43Bc4e2841109aB5465827d92707502464638360`](https://robinhoodchain.blockscout.com/address/0x43Bc4e2841109aB5465827d92707502464638360) | TSLA 35 · PLTR 35 · META 30 |

## Create your own

- Pick 1 to 10 listed assets and give each a whole-number weight of at least 5 %, adding up to 100 %.
- One unit is worth 100 USD at creation; each weight becomes a fixed amount at that moment's Chainlink price. The recipe never changes.
- Creating costs 50 USDG, paid to the Calyx treasury. It is a public transaction from your wallet; trading in the basket afterwards is as private as in any other.
- Only listed assets can be used, each with the Chainlink feed set for it, so no basket brings its own token or price.

## What is private and what is public

| | Stays private | Visible on chain |
| --- | --- | --- |
| **Deposit** | What you do with it afterwards | Your wallet, the amount, the time |
| **Order** | Which wallet placed it, which notes paid for it | That an order of one lot joined the batch |
| **Batch** | Who is behind each order | How many buys and sells, the clearing price |
| **Withdraw** | Which deposit it came from | Recipient, amount, time |

Limits worth knowing: a deposit and a withdrawal of similar amounts close in time can be linked; early batches have few
orders to hide among; the relayer sees the IP address of each request (a VPN or Tor hides it); a viewing key shows your
whole history to whoever holds it.

## Costs

- 0.10 % of each settled batch's value, in USDG, to the treasury.
- A relayer fee in USDG per order or withdrawal, shown before you confirm. It covers the relayer's gas.

## Safety

- Not upgradeable. Nobody can move notes, escrowed orders or owed claims.
- The guardian can pause new deposits and orders only; withdrawals, settlement and refunds keep working.
- PLONK has a universal setup: the proving key is rebuilt from the circuit and the public Perpetual Powers of Tau, and every file is checked against a fixed sha256 before use.

## Contracts

| Contract | Address | Role |
| --- | --- | --- |
| **PrivacyVault** | [`0x1ABbEE31Ab1BC08E7BaD28D805B826003922B450`](https://robinhoodchain.blockscout.com/address/0x1ABbEE31Ab1BC08E7BaD28D805B826003922B450) | One shared vault: notes, proofs, batches, claims and withdrawals |
| **PrivacyBasketFactory** | [`0xFda8E993281894D0DF6237C601768e472fd9FA80`](https://robinhoodchain.blockscout.com/address/0xFda8E993281894D0DF6237C601768e472fd9FA80) | Creates baskets and registers them with the vault |
| **SpendPlonkVerifier** | [`0xE1730F1d857d13C982Ec7d9d50cBb1700296d3d6`](https://robinhoodchain.blockscout.com/address/0xE1730F1d857d13C982Ec7d9d50cBb1700296d3d6) | PLONK verifier for the spend circuit |
| **PublicBasketCreator** | [`0x1Af1e94aB31A03AfC4513e464EC30D89e9A09bA8`](https://robinhoodchain.blockscout.com/address/0x1Af1e94aB31A03AfC4513e464EC30D89e9A09bA8) | Lets anyone create a basket from listed assets |
| **CalyxFeeSink** | [`0xfc054cB816Ea53939A66d3213076ea6de776862C`](https://robinhoodchain.blockscout.com/address/0xfc054cB816Ea53939A66d3213076ea6de776862C) | Receives the 0.10 % protocol fee for the treasury |
