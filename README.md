# abc-record

A public, dated record of predictions made before a proof was released.

<!-- layers:begin -->
## Where this fits

A pattern for making predictions that cannot be backdated: each attempt is sealed by its hash before the answer is public, the hashes are rolled into a Merkle root, and the root is timestamped in Bitcoin. When the answer is released, anyone can check that a published record was written before it.
<!-- layers:end -->

On 2026-12-07 proofs of a strong form of the abc conjecture were announced, with only the Lean statements released. Before any proof or route becomes public, AI models are asked how they would prove the statement, under several controlled conditions. Each attempt is sealed: its full record stays private until the proof is released, and only its hash is published here.

## What is here

One directory per batch, `batches/<date>-<name>/`, holding:

- `ids.txt`: the SHA-256 of every attempt record in the batch, one per line, sorted.
- `root.txt`: the Merkle root of those ids (SHA-256, pairwise, a lone last node carried up unchanged).
- `root.txt.ots`: an OpenTimestamps proof of `root.txt`, anchored in Bitcoin, so the root cannot be backdated.
- `header.json`: what was run, without the responses: the models and their documented training cutoffs, the arms, the seeds, and the hashes of the prompt template, the statement and each arm's context.

## How to check it

When the proof is released, the attempt records are published. Anyone can then hash each record and find it in `ids.txt`, recompute the Merkle root, and verify the timestamp with `ots verify root.txt.ots`. A record that matches was written before the timestamp.

## What it is for

It tests whether a model given the right ingredients reaches for the route the real proof takes, measured against models given no context or a distractor of the same length. The scoring rule was fixed before any attempt, and the result is reported whichever way it falls.

Nothing in this repository is a claim about the proof itself.
