<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./header-dark.svg">
  <img alt="Elias Varga, proving pipeline at Basalt Labs. An 8-point NTT butterfly with every path into output A5 highlighted." src="./header-light.svg" width="100%">
</picture>

I work on the proving pipeline at Basalt Labs. Before that I wrote indexers and broke a few testnets. Mostly Rust these days, with some TypeScript when something has to talk to a node.

The part I care about sits between the prover and the chain: how fast the field arithmetic runs, what a batch costs to post, and which small details let someone forge a proof.

| Repo | What it is | The interesting part |
| --- | --- | --- |
| [goldilocks](https://github.com/eliasbasalt/goldilocks) | Field arithmetic over p = 2^64 - 2^32 + 1 and a radix-2 NTT. Rust, no dependencies. | A 128-bit product reduces with two subtractions, because 2^64 is 2^32 - 1 mod p. |
| [merkle-rs](https://github.com/eliasbasalt/merkle-rs) | Binary SHA-256 Merkle tree with inclusion proofs. | Domain-separated leaves and no odd-node duplication, so it doesn't fall for CVE-2012-2459. |
| [calldata-pack](https://github.com/eliasbasalt/calldata-pack) | Gas accounting and packing for rollup batch data. TypeScript, no dependencies. | Prices calldata under the EIP-7623 floor and packs EIP-4844 blobs at 31 bytes per field element. |

Lately: batch inversion to keep field inversions out of hot loops, and measuring what the same batch costs as calldata versus blobs.

Issues and PRs on any of these are welcome.
