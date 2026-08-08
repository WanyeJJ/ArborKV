# ArborKV: Structure-Aware KV Cache Management for Scaling Tree-based LLM Reasoning

Yeqiu Chen · Ziyan Liu · Zhenxin Huang · Runquan Gui · Hong Wang · Lei Liu

ICML 2026

[Paper](./ArborKV.pdf) · [Citation](#citation)

## 📰 News

- May 2026: ArborKV was accepted to ICML 2026.
- Coming soon: We will release the ArborKV implementation code.

## 🔍 Introduction

Tree-structured LLM reasoning expands multiple candidate thought trajectories
and repeatedly switches between branches. Retaining the complete key-value
(KV) cache for every partial trajectory quickly exhausts device memory and
restricts the depth and width of the search.

ArborKV is a structure-aware KV-cache management framework for tree-based LLM
reasoning. It treats a reasoning step as a thought block and aligns cache
retention with the topology and dynamics of the search tree. Active branches
and their ancestors receive strong protection, while inactive subtrees are
compressed but remain recoverable when search backtracks.

## ⚙️ Method

ArborKV combines four components:

- **Multi-Signal Value Estimation (MSVE):** estimates the utility of each
  thought block from search value, generation confidence, and accumulated
  attention.
- **Tree-Aware Eviction (TAE):** allocates retention budgets according to both
  semantic value and topological proximity to the active search frontier.
- **Token-extractive retention:** preserves global sinks, recent block tails,
  and attention heavy hitters without modifying model weights.
- **Lazy rehydration:** restores an evicted block with a prefill pass only when
  the branch becomes active again.

## 📊 Results

Across Tree-of-Thoughts-style reasoning benchmarks, ArborKV reduces peak KV
memory by up to approximately **4×** while preserving near-full-retention
reasoning accuracy. Under a fixed device-memory budget, the saved memory
enables larger search configurations that full KV retention cannot complete.

## Citation

```bibtex
@inproceedings{chen2026arborkv,
  title={ArborKV: Structure-Aware KV Cache Management for Scaling Tree-based LLM Reasoning},
  author={Chen, Yeqiu and Liu, Ziyan and Huang, Zhenxin and Gui, Runquan and Wang, Hong and Liu, Lei},
  booktitle={Proceedings of the 43rd International Conference on Machine Learning},
  year={2026}
}
```

## Contact

For questions or discussion, please contact Lei Liu at
[liulei13@ustc.edu.cn](mailto:liulei13@ustc.edu.cn).
