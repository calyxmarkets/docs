# Safety

- **Not upgradeable.** The pool's code cannot be changed after deployment.
- **No custody.** No admin, guardian or relayer can move a note. Only a valid proof can.
- **Never paused where it matters.** A guardian can pause deposits and new orders in an emergency. Withdrawals, sends, settlement and claims can never be paused.
- **Oracle guards.** Prices come from Chainlink. A stale or invalid answer stops settlement instead of filling at a bad number.
- **Bounded swaps.** A batch remainder fills only within 1% of the oracle price, or refunds.
- **Own proving key.** The Groth16 key comes from Calyx's own phase-2 ceremony on the Perpetual Powers of Tau, closed with a public beacon. The transcript is in the contracts repository.
- **Tested.** Unit, fuzz (10,000 runs), invariant, real-proof and mainnet-fork tests.
- **Reproducible.** The `verify` repository proves the chain runs exactly the published source.

Found something? Report it privately at https://calyx.markets/security.
