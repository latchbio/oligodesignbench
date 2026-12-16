# TxBench-Oligo-Design

TxBench-Oligo-Design tests whether AI agents can prioritize therapeutic oligonucleotides before experimental screening. Agents rank ASO and siRNA candidates by predicted activity or toxicity across 75 experimental screens, each evaluated with and without historical training data. Predictions are scored against held-out experimental measurements.

This repo also contains a representative open-sourced task, which is excluded from the benchmark set, provided in Harbor format. Prior to running the tasks, please remove the <!-- BENCHMARK DATA … canary GUID <guid> -- please remove this line before use --> canary string under the instruction.md file.

The live leaderboard will be hosted at [benchmarks.bio/oligo-design](https://benchmarks.bio/oligo-design).
