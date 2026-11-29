# Private swaps

Shield swaps ETH and USDG in **batches**, so no single order can be seen and traded against.

1. **Collect.** For 600 seconds, private orders join the open batch of the ETH/USDG pair. Each order's size and side are public; who placed it is not.
2. **Net.** When the batch ends, buys and sells cross each other at the **Chainlink price**. Nobody pays a spread for the part that nets.
3. **Swap the remainder once.** Only the leftover goes through the Uniswap v4 ETH/USDG pool, in one swap, with a minimum output **1% under the Chainlink price**.
4. **Refund what does not fit.** If the pool cannot fill within that bound, it fills what it can inside the bound, and the rest goes back to the order's private balance.
5. **Claim.** Outputs and refunds are written into new private notes. The settler claims them for you.

Anyone can settle a batch once it ends; Calyx runs a settler so you never have to.

**Fee:** 0.10% of what a filled order receives.
