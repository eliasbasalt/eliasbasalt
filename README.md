### Elias Varga

I work on the proving pipeline at Basalt Labs. Before that I wrote indexers and broke a few testnets. Mostly Rust these days, with some TypeScript when something has to talk to a node.

The part I care about sits between the prover and the chain: how fast the field arithmetic runs, what a batch costs to post, and which small details let someone forge a proof.

#### Repos

- [goldilocks](https://github.com/eliasbasalt/goldilocks): arithmetic over p = 2^64 - 2^32 + 1 and a radix-2 NTT, with no dependencies. I wrote it to see where the time goes in a prover's FFT step. It's tested against a u128 reference and isn't vectorised yet.
- [merkle-rs](https://github.com/eliasbasalt/merkle-rs): a binary SHA-256 Merkle tree with inclusion proofs. Leaves and inner nodes get different hash prefixes, and an odd node at the end of a level is carried up rather than paired with itself, so it doesn't fall for CVE-2012-2459.
- [calldata-pack](https://github.com/eliasbasalt/calldata-pack): gas accounting and packing for rollup batch data. It prices calldata under EIP-7623, compresses runs of zero bytes, and lays data out in EIP-4844 blobs. TypeScript, no dependencies.

#### Lately

Cutting field inversions out of hot loops, mostly with batch inversion. Also measuring what the same batch costs as calldata versus blobs now that the EIP-7623 floor is live.

Issues and PRs on any of these are welcome.
