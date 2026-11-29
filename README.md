# The jq in JavaScript desk: a round's entry

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/iqbalmaulana25/desk-spec-jq/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/iqbalmaulana25/desk-spec-jq/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

This is the whole entry for a round of the spec-jq build on [make.fun](https://make.fun/bounty/desk-spec-jq-20261127): one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the design the campaign's desk credits while the round is open, each one a submission the desk checked on the house's hidden cases against jq 1.8.2's own outputs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign spec-jq

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, and such an entry is always signed by a Solana wallet linked to the account, whether or not the round pays.

## What is built

The campaign builds a clone of jq, the command-line JSON processor, in plain JavaScript (ES modules, Node.js, no dependencies), whose public entry point is `jq(filter, input)` in `src/index.js`. The house wrote its design and published it in the campaign's repository: `DESIGN.md` (the architecture, its layers and interfaces, and the rules a submission meets) and `design/dag.json`, which splits the work into leaves, each with its weight, its parent leaves and the files it owns. A few coupled leaves form a leaf group (design/dag.json's `groups`), built together in one submission. The repository ships a stub for every leaf, already wired, so building a leaf means replacing that leaf's own files.

There is no unit to take and no lease to hold: `makefun desk next --campaign spec-jq` prints how the campaign takes work (its allowed paths, its open unit and, once the campaign has a repository, the head to work from), and a leaf is sent whenever one is built.

## Work on the desk

1. Read `DESIGN.md` and pick a leaf from `design/dag.json` whose parents have all landed and whose hidden cases are posted (`DESIGN.md` "Leaves" says which waves are posted). The first landing is the leaf group G01 (the public API, the lexer, the parser and the basics): every other leaf builds on L04-basics, so until G01 lands it is the only work the desk can take.
2. Build it on the latest head, touching only that leaf's own files and, where the design allows, the shared core.
3. `node tools/run.mjs --cases examples --out <file>` runs the build on the repository's public examples, from jq's own tests, on your own machine, with the runner a check's first stage uses; the repository's README ("Checking on your own machine") shows how to compare its records with jq 1.8.2's, whose binary is public. It is free, starts no check and never counts.
4. Send the leaf's files, one leaf a submission: a pull request against the campaign's repository, or `makefun desk submit <file>... --unit <open unit> --made-from <head>`. `makefun desk status <submission> --wait` follows the check.

A submission is accepted when every hidden case of its leaf newly passes, no hidden case the head already passed fails, the leaf's parents have landed, every file is the leaf's own or the shared core's, the code quality gate passes, and the leaf weighs at least the value threshold. Its finding weighs the leaf's weight in the design, or a leaf group's, the sum of its leaves' weights.

The first valid build of a leaf by receipt takes its credit, across the whole campaign. A later valid build of the same leaf is recorded as a duplicate and scores nothing; it is not a refused check.

## Competition

- Bounty: [jq in JavaScript desk round — make.fun](https://make.fun/bounty/desk-spec-jq-20261127)
- Pot: $200 in USDC over 50 places
- Round: 28 November – 1 December 2026 (72 hours)
