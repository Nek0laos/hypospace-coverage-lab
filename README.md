# HypoSpace Coverage Lab

How many distinct 3D structures can a language model recover from a single top view? On the HypoSpace voxel reconstruction task, three occupied cells admit 27 legal structures. Given 27 draws per view, a frozen Qwen2.5-3B recovered **19.73%** of them with constrained sampling. Tracking the model’s previous choices at each prefix raised mean recovery to **79.66%** across all 84 such views and 20 paired seeds.

[Interactive demo](https://nek0laos.github.io/hypospace-coverage-lab/) · [10-minute presentation](https://nek0laos.github.io/hypospace-coverage-lab/talk.html) · [Experimental protocol](EXPERIMENTS.md) · [HypoSpace paper](https://proceedings.mlr.press/v306/chen26bz.html)

## Method

Read the occupied cells in row order and let the model choose a stack height of 1, 2 or 3 at each cell. After a complete draw, the decoder records the edges it followed. For example, after drawing `[2, 1, 3]`, a later draw beginning with `[2, 1]` receives a penalty for choosing 3 again. The same height after a different prefix has its own count.

The penalty grows with the logarithm of the visit count. Its scale depends on the spread of the model’s three next-height scores at the current prefix. Every legal choice remains available, and the model weights stay frozen. [Decoder implementation](decoder.py) · [Update rule and controls](EXPERIMENTS.md#method)

## Results

Recovery is the fraction of legal structures found at least once. Each draw budget equals the number of legal structures for that top view. Both Qwen methods use the same grammar, model scores and budget. The uniform baseline draws each height independently with equal probability.

| Occupied cells | Top views | Draws per view and seed | Qwen sampling | Uniform sampling | Qwen + prefix counts |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 9 | 3 | 58.33% | 71.48% | 87.78% |
| 2 | 36 | 9 | 37.15% | 65.14% | 82.67% |
| 3 | 84 | 27 | 19.73% | 63.91% | 79.66% |

For three occupied cells, the paired gain was **59.93 percentage points** (95% bootstrap interval across seeds, 59.70–60.18). An ablation that gave all three heights equal preference while keeping the model’s score spread for the penalty reached **94.37%**. This small, enumerable task rewards exploration, and the height grammar guarantees validity. These figures describe this checkpoint on the voxel task. [Full comparison and ablations](EXPERIMENTS.md#results)

## Run the archived experiment

From the repository root, use Python 3.10 or later. The archive replay, terminal debugger and local dashboard use the Python standard library.

```sh
python lab.py replay
python lab.py inspect --mask 001010100 --method prefix --seed 101 --step 12
python lab.py serve
```

Open the [local dashboard](http://127.0.0.1:8765/) to replay the draws alongside the coverage curves. For an interactive trace, run `python lab.py shell` and use `next`, `back`, or `goto 12` to inspect the model scores, visit counts and sampling probabilities.

## Reproduce with Qwen

With Ollama running locally, collect the scores and repeat the evaluation. The reference run used `qwen2.5:3b` (Q4_K_M), Ollama 0.31.2 and seeds 101–120.

```sh
ollama pull qwen2.5:3b
python lab.py run --model qwen2.5:3b --levels 1 2 3 --seed 101 --seeds 20 --out runs/full
python lab.py replay --run runs/full
```

The archive includes the checkpoint digest, measured next-token scores and every sampled sequence. Replaying it reproduces the draws without downloading the model. [Reference archive](results/reference/) · [Upstream evaluator checks](results/upstream-check.json)

The benchmark and evaluation metrics are from Chen et al., *HypoSpace*, ICML 2026. [Paper](https://proceedings.mlr.press/v306/chen26bz.html) · [Benchmark code at the evaluated revision](https://github.com/CTT-Pavilion/_HypoSpace/tree/c69e9318577b34b5b896996571aefd4ba6053f58)
