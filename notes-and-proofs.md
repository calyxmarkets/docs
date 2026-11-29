# Notes and proofs

## Notes

Every balance in Shield is a **note**: an amount of one asset that belongs to one key. The pool stores only its
commitment, `Poseidon(npk, asset, amount)`, as a leaf in a single Merkle tree (depth 32) shared by every asset. Nothing
in a leaf shows who owns it, what asset it holds or how much.

Each note is also published encrypted (114 bytes) so that its owner, and only its owner, can find it again by scanning
the tree.

## Keys

Your Shield key is derived in the browser from a signature of your wallet (HKDF). It has two parts:

- a **spending key**, which makes proofs and spends notes;
- a **viewing key**, which decrypts your notes. It can be shared to give someone read-only access.

Your Shield address (`calyx1…`) is what others use to send to you.

## The JoinSplit proof

Every spend is one Groth16 proof over the JoinSplit(32) circuit. It shows, without revealing which notes:

- two input notes exist in a recent root of the tree (the last 1,000 are accepted);
- you own them;
- their **nullifiers** are computed correctly, so each note can be spent only once;
- two new output notes balance with the inputs plus any public amount;
- the proof is bound, through `extHash`, to its recipient, relayer, fee and ciphertexts, so nobody can redirect it.

Proofs are made in your browser with the Calyx ceremony key and checked on chain by `JoinSplitVerifier`.
