# Experimental protocol and controls

## Method

A top view marks the occupied cells. Every occupied cell supports a contiguous stack of one, two or three voxels. Read those heights in row-major order. For a footprint with three occupied columns, the sequence `[2,1,3]` identifies one complete structure. This representation is bijective under the benchmark’s gravity constraint. Each method uses the same height alphabet. The adapter applies the Qwen ChatML template and conditions on the actual top view and the partially generated list.

At prefix p, let l(h) be Qwen’s raw next-digit log probability, and C(p,h) the number of completed proposals in this run that traversed child h of p. Sample from

```text
s(p) = 1 + (max_h l(h) - min_h l(h)) / log(2)
q(h | p, history) = softmax_h [ l(h) - strength * s(p) * log(1 + C(p,h)) ]
```

The scale calibrates the exploration penalty to local model confidence. At strength 1, one visit carries enough penalty to overcome the full observed logit spread if the competing child is unvisited. The logarithm makes subsequent visits have diminishing influence. All permitted choices retain positive probability. Counters update only after the complete proposal and reset for each mask, seed and method. The policy consumes observed counts and model scores. It never queries the list of missing solutions. With a hash table, per-run state grows with the number of distinct prefix edges visited.

This project contributes the **spread-calibrated, prefix-conditional count rule and its controlled evaluation**. Count-based exploration and diverse sequence decoding have a substantial prior literature. Exact sampling without replacement can guarantee distinct sequences, and explicit enumeration reaches 100% in this small Cartesian space. [Bellemare et al.](https://proceedings.neurips.cc/paper_files/paper/2016/hash/afda332245e2af431fb7b672a68b659d-Abstract.html) · [Kool et al.](https://proceedings.mlr.press/v97/kool19a.html)

## Results

Mean recovery over all footprints at each difficulty, averaged over seeds 101 through 120. The proposal budget per view and seed equals the number of legal solutions. All five methods have 100% validity by construction. Under this budget, uniqueness and recovery have the same numerical value.

| Occupied columns | Views | Draw budget | Qwen sampling | Voxel-count strata | Marginal counts | Prefix counts | Uniform IID |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 9 | 3 | 58.33% | **100.00%** | 87.78% | 87.78% | 71.48% |
| 2 | 36 | 9 | 37.15% | 71.19% | 64.81% | **82.67%** | 65.14% |
| 3 | 84 | 27 | 19.73% | 44.19% | 45.78% | **79.66%** | 63.91% |

On three-column views, prefix counts gained **59.93 percentage points** over Qwen sampling, with a paired 95% bootstrap interval of **[59.70, 60.18]**. The bootstrap resamples 20 whole seed panels, retaining all 84 views and both decoders within each panel. It quantifies sampling-seed variability conditional on this fixed family and checkpoint. Prefix counts gained 33.88 points over position-only counts. On one-column views each total voxel count determines one solution, which explains the stratified control’s perfect recovery.

* **Qwen sampling** renormalizes Qwen’s next-token scores onto heights 1–3 at every column. Earlier proposals do not enter the prompt.
* **Voxel-count strata** adapts the paper’s complexity baseline. A dynamic program computes the exact histogram of total heights. Draws are allocated proportionally and randomly ordered, with a hard mask enforcing feasibility of the remaining sum. The original paper uses textual complexity prompts.
* **Marginal counts** uses the identical calibrated penalty but pools visits by column position. All earlier tuples with any prefix contribute to the same position counter.
* **Prefix counts** keeps a separate distribution of visits for each preceding sequence of heights.
* **Uniform IID** samples heights independently with equal probability and no LLM. For 27 equally likely structures in 27 draws, expected recovery is 1 − (26/27)^27 ≈ 63.90%.

The study measures the coverage of the **model plus decoder**. The specialized grammar supplies validity. The frozen weights receive no training. The experiment covers the voxel task, and claims about the other two HypoSpace domains or other checkpoints require further experiments. The main protocol changes the output format and context relative to the official layer-text runner. The paper’s published model scores use their own generation protocol.

### Additional controls

A separate ablation on the same 84 three-column views gave 30.83% recovery when the count multiplier was fixed at one. Setting all model scores to zero and applying the same prefix policy gave 74.83%. The latter also sets the score-spread term to zero. Its 4.83-point gap to the full method measures the joint effect of model preferences and the calibration they induce. [Ablation results](results/ablation.json)

Keeping Qwen’s measured score spread to set the penalty, while flattening its preference among heights, raised recovery further to **94.37%** on the three-column task. This control shows that the coverage objective benefits from a strong repeat penalty and that Qwen’s ordering of otherwise legal choices can concentrate the samples. The benchmark’s uniform treatment of all legal structures makes this a favorable setting for flattening.

We also tested the original layer-text prompt with the same Qwen checkpoint, the upstream ten-structure history and scorer, and no retries. Across six preselected three-column masks, 161 of 162 replies parsed and zero reproduced the observed projection. Uniqueness was 67.90%. Fifteen replies reached the 192-token limit. On those same six masks the constrained baseline averaged 25.93% recovery and prefix counts averaged 79.32%. The raw-format run used one seed panel and a different output-token budget. The matched main table above isolates the decoder change. [Raw replies](results/raw-control/responses.jsonl) · [Sampling protocol](results/raw-control/protocol.json) · [Official scores](results/raw-control/summary.json)

## Verify the upstream evaluator

To verify the representation and scores independently, install the pinned upstream evaluator’s Python dependencies and run the audit. It imports the original generator, text parser, structure canonicalizer and evaluation code. All 2,619 distinct voxel completions are checked.

```sh
git clone https://github.com/CTT-Pavilion/_HypoSpace.git ../_HypoSpace
git -C ../_HypoSpace checkout c69e9318577b34b5b896996571aefd4ba6053f58
python -m pip install numpy scipy PyYAML requests networkx
python tools/verify_upstream.py --upstream ../_HypoSpace --traces results/reference/traces.jsonl.gz --out runs-audit.json
python tools/raw_control.py --upstream ../_HypoSpace --out results/raw-control --replay
python tools/ablate.py
```

Benchmark credit goes to Tingting Chen and coauthors, ICML 2026. [Paper and citation](https://proceedings.mlr.press/v306/chen26bz.html) · [Pinned upstream benchmark](https://github.com/CTT-Pavilion/_HypoSpace/tree/c69e9318577b34b5b896996571aefd4ba6053f58)
