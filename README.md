# Large Language Model Based Long Context Modeling Papers and Blogs

<!--
[![Awesome](https://camo.githubusercontent.com/64f8905651212a80869afbecbf0a9c52a5d1e70beab750dea40a994fa9a9f3c6/68747470733a2f2f617765736f6d652e72652f62616467652e737667)](https://github.com/Xnhyacinth/Awesome-LLM-Long_Context_Modeling) [![License: MIT](https://camo.githubusercontent.com/fd551ba4b042d89480347a0e74e31af63b356b2cac1116c7b80038f41b04a581/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d4d49542d677265656e2e737667)](https://opensource.org/licenses/MIT) -->
<div align="center">
 <p align="center">

<a href="https://arxiv.org/abs/2503.17407">📝 Survey Paper</a> |
<a href="#-papers">📄 Paper List</a> |
<a href="https://xnhyacinth.github.io/projects/Awesome-LCLM/">🏠 Homepage</a> |
<a href="https://www.notion.so/Huanxuan-Liao-s-Blog-6518cf95f0d54858829b042588ff88bb">📚 Notes</a> |
<a href="https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling">⭐ GitHub</a>

 </p>
</div>
<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![LICENSE](https://img.shields.io/github/license/Xnhyacinth/Awesome-LLM-Long-Context-Modeling)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Xnhyacinth/Awesome-LLM-Long-Context-Modeling?color=blue)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/commits/main)
[![Stars](https://img.shields.io/github/stars/Xnhyacinth/Awesome-LLM-Long-Context-Modeling?style=social)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/stargazers)
[![Forks](https://badgen.net/github/forks/Xnhyacinth/Awesome-LLM-Long-Context-Modeling?icon=github)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/forks)
[![Contributors](https://badgen.net/github/contributors/Xnhyacinth/Awesome-LLM-Long-Context-Modeling?icon=github)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/graphs/contributors)
[![Repo Size](https://img.shields.io/github/repo-size/Xnhyacinth/Awesome-LLM-Long-Context-Modeling)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/pulls)
[![arXiv](https://img.shields.io/badge/arXiv-2503.17407-b31b1b.svg)](https://arxiv.org/abs/2503.17407)

</div>

This repository curates papers and blogs on long-context language modeling, covering surveys; efficient attention; KV-cache optimization; recurrent transformers and state-space models; position encoding & length extrapolation; long-context training and mid-training; long-term memory; retrieval-augmented generation; in-context learning; context and model compression; long reasoning (long CoT); long video & image; long-horizon agents; long-text generation; inference acceleration; benchmarks & evaluation; and technical reports.

🔥 Must-read papers for LLM-based Long Context Modeling.

🔥⚡🔥 Thanks for all the great contributors on GitHub!

🚀🤝🚀 I have the privilege of joining [**LCLM-Horizon**] and collaborating with them on providing a very complete and comprehensive scholarly survey \([A Comprehensive Survey on Long Context Language Modeling](https://arxiv.org/abs/2503.17407)\) and repository \([A-Comprehensive-Survey-For-Long-Context-Language-Modeling](https://github.com/LCLM-Horizon/A-Comprehensive-Survey-For-Long-Context-Language-Modeling)\) dedicated to **Long Context Language Modeling**. I look forward to collaborating with them to advance research and deepen understanding in this area!

<!--Thanks to [**LCLM-Horizon**]\([A-Comprehensive-Survey-For-Long-Context-Language-Modeling](https://github.com/LCLM-Horizon/A-Comprehensive-Survey-For-Long-Context-Language-Modeling)\) for providing a very complete and comprehensive scholarly survey \([A Comprehensive Survey on Long Context Language Modeling]()\) of the field of Long Context Language Modeling. I have joined them and we will collaborate to further research and understanding in this area!-->

<details>
<summary><b>Taxonomy at a glance</b></summary>

```mermaid
flowchart LR
  LCLM["Long-Context Modeling"]
  LCLM --> A["Attention & KV Cache"]
  LCLM --> T["Training & Alignment"]
  LCLM --> M["Memory & RAG"]
  LCLM --> C["Compression"]
  LCLM --> R["Reasoning & Generation"]
  LCLM --> V["Multimodal / Video"]
  LCLM --> E["Evaluation & Acceleration"]

  A --> A1["Sparse / Linear / IO-aware Attention"]
  A --> A2["Eviction / Quantization / Offloading"]
  T --> T1["Continual Pretraining / Long-SFT"]
  T --> T2["Adaptation & RL for Long Context"]
  T --> T3["Mid-Training: Data, Recipes & Scaling"]
  M --> M1["Long-Term Memory"]
  M --> M2["RAG / Hybrid Long-Context"]
  C --> C1["Context Compression"]
  C --> C2["Model Compression"]
  R --> R1["Long CoT"]
  R --> R2["Long-Form Text Generation"]
```

</details>

If you find our repository and survey useful for your research, please consider citing the following paper:

```bibtex
@article{liu2025comprehensive,
  title={A Comprehensive Survey on Long Context Language Modeling},
  author={Liu, Jiaheng and Zhu, Dawei and Bai, Zhiqi and He, Yancheng and Liao, Huanxuan and Que, Haoran and Wang, Zekun and Zhang, Chenchen and Zhang, Ge and Zhang, Jiebin and others},
  journal={arXiv preprint arXiv:2503.17407},
  year={2025}
}
```

## Contents

- [📢 News](#-news)
  - [Week Papers](#week-papers)
  - [Month Papers](#month-papers)
- [📜 Papers](#-papers)
  - [1. Survey Papers](papers/01-survey.md)
  - [2. Efficient Attention](papers/02-efficient-attention.md)
  - [3. KV-Cache Optimization](papers/03-kv-cache.md)
  - [4. Recurrent Transformers](papers/04-recurrent-transformers.md)
  - [5. State Space Models & Hybrids](papers/05-state-space-models.md)
  - [6. Position Encoding & Length Extrapolation](papers/06-position-encoding.md)
  - [7. Long-Context Training](papers/07-long-context-training.md)
  - [8. Long-Term Memory](papers/08-long-term-memory.md)
  - [9. Retrieval-Augmented Generation](papers/09-retrieval-augmented-generation.md)
  - [10. In-Context Learning (Many-shot / Long-ICL)](papers/10-in-context-learning.md)
  - [11. Context Compression](papers/11-context-compression.md)
  - [12. Model Compression for Long Context](papers/12-model-compression.md)
  - [13. Long Reasoning (Long CoT)](papers/13-long-reasoning.md)
  - [14. Long Video & Image](papers/14-long-video-image.md)
  - [15. Long-Horizon Agents](papers/15-long-horizon-agents.md)
  - [16. Long-form Text Generation](papers/16-long-form-text-generation.md)
  - [17. Inference Acceleration & Serving](papers/17-inference-acceleration.md)
  - [18. Benchmarks & Evaluation](papers/18-benchmarks.md)
  - [19. Technical Reports (Long-Context Models)](papers/19-technical-reports.md)
  - [20. Blogs & Tutorials](papers/20-blogs.md)
- [Acknowledgements](#acknowledgements)
  - [Contributors](#contributors)
  - [Star History](#star-history)

## 📢 News

### Week Papers

- **[2026.12.29]**
  - Paper: [Read Once, Loop Many: Fast Long-Context Decoding for Looped Language Models](https://arxiv.org/abs/2612.46794) [![GitHub Repo stars](https://img.shields.io/github/stars/ZhixuDu/ROLM)](https://github.com/ZhixuDu/ROLM)

- **[2026.12.22]**
  - Paper: [BridgeChain: Online Bridge-Evidence Recovery for Constant-Budget KV Cache Compression](https://arxiv.org/abs/2612.36074)
  - Paper: [DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone](https://arxiv.org/abs/2612.36106)
  - Paper: [Agentic Optimization for Hardware-Aware Large Language Model Compression](https://arxiv.org/abs/2612.36110)
  - Paper: [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](https://arxiv.org/abs/2612.36145)
  - Paper: [LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](https://arxiv.org/abs/2612.36154)
  - Paper: [Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds](https://arxiv.org/abs/2612.36181)
  - Paper: [EmoLongBench: Evaluating Emotional Support Across Long Conversations](https://arxiv.org/abs/2612.36213) [![GitHub Repo stars](https://img.shields.io/github/stars/DZP-Intelligence/EmoLongBench)](https://github.com/DZP-Intelligence/EmoLongBench)
  - Paper: [BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217)
  - Paper: [LLM-PTP: A Transparent and Adaptive GPU+PIM Co-Design for LLM Inference](https://arxiv.org/abs/2612.36251)
  - Paper: [Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models](https://arxiv.org/abs/2612.36341)
  - Paper: [Code as Memory: Succinct World Modeling for Long-Horizon Video Generation](https://arxiv.org/abs/2612.36366)
  - Paper: [SFFS: Sparse FlashAttention with FP8 Softmax](https://arxiv.org/abs/2612.36450)
  - Paper: [VoxelMem: video generation with 4D voxel control and memory](https://arxiv.org/abs/2612.36479) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://bestzzhang.github.io/VAM/)
  - Paper: [SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving](https://arxiv.org/abs/2612.36498)
  - Paper: [OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning](https://arxiv.org/abs/2612.36580)
  - Paper: [Learning a Spatial Memory Codec for Video World Models](https://arxiv.org/abs/2612.36761) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://aslyansky-m.github.io/spatial-memory-codec/)
  - Paper: [A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents](https://arxiv.org/abs/2612.36782)
  - Paper: [Long-Term Memory as a Database Workload: Foundations, Systems, and Research Frontiers](https://arxiv.org/abs/2612.36815)
  - Paper: [HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval](https://arxiv.org/abs/2612.36907)
  - Paper: [KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances](https://arxiv.org/abs/2612.36911)
  - Paper: [Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes](https://arxiv.org/abs/2612.36934)
  - Paper: [Looping Can Improve LLM Self-Assessment](https://arxiv.org/abs/2612.36998)
  - Paper: [Video2Commentary-Bench: Can MLLMs Generate Clue-Grounded Commentary from Streaming Sports Videos?](https://arxiv.org/abs/2612.37119)
  - Paper: [MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters](https://arxiv.org/abs/2612.37124) [![GitHub Repo stars](https://img.shields.io/github/stars/deeplethe/mag)](https://github.com/deeplethe/mag) [![Static Badge](https://img.shields.io/badge/Model-blue)](https://huggingface.co/DeepLethe/MAG-4B)
  - Paper: [KV Thickets: Task Experts from Random Prefix-Cache Perturbations](https://arxiv.org/abs/2612.37173) [![GitHub Repo stars](https://img.shields.io/github/stars/xxraincandyxx/KV-Thickets)](https://github.com/xxraincandyxx/KV-Thickets)
  - Paper: [HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent](https://arxiv.org/abs/2612.37194)
  - Paper: [Mi:dm K 3.0 Pro: From Intelligence to Action - Efficient AI for Korean Enterprises](https://arxiv.org/abs/2612.37199)
  - Paper: [Recursive Label-Driven Retrieval for Multi-Hop Question Answering](https://arxiv.org/abs/2612.37322) [![GitHub Repo stars](https://img.shields.io/github/stars/mehrshaad/REGLAR)](https://github.com/mehrshaad/REGLAR)
  - Paper: [Info-Store: Multimodal Information Stores for Long Context Compression](https://arxiv.org/abs/2612.37363)
  - Paper: [Beyond the Smoothness-Recall Paradox: Dual-Regime Composable NTK Memory for Long-Context Transformers](https://arxiv.org/abs/2612.37426)
  - Paper: [POT-RAG: Patch-Level Optimal Transport for Retrieval-Augmented Long Video Generation](https://arxiv.org/abs/2612.37429) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://POT-RAG.github.io/POT-RAG/)
  - Paper: [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://www.memoraxai.com/)
  - Paper: [GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing](https://arxiv.org/abs/2612.37542)
  - Paper: [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570) [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/FocalRL)](https://github.com/microsoft/FocalRL)
  - Paper: [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607) [![GitHub Repo stars](https://img.shields.io/github/stars/hungchun0201/attunekv-release)](https://github.com/hungchun0201/attunekv-release)
  - Paper: [DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?](https://arxiv.org/abs/2612.37611)
  - Paper: [PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](https://arxiv.org/abs/2612.37657) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://wu-didi.github.io/PipeKV/)
  - Paper: [FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](https://arxiv.org/abs/2612.37709)

- **[2026.12.21]**
  - Paper: [StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache](https://arxiv.org/abs/2612.35527) [![GitHub Repo stars](https://img.shields.io/github/stars/iPPLab/StrideKV)](https://github.com/iPPLab/StrideKV)
  - Paper: [ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.33760)
  - Paper: [Compressed KV Cache Migration for Low-Latency Edge LLM Handover](https://arxiv.org/abs/2612.33777)
  - Paper: [Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs](https://arxiv.org/abs/2612.33869)
  - Paper: [LiveRefer: Towards Object-Centric Streaming Video Understanding](https://arxiv.org/abs/2612.33881)
  - Paper: [Do RAG pipelines benefit from query-biased snippets?](https://arxiv.org/abs/2612.33889)
  - Paper: [How Inference Changes LLMs from Black Box to White Box: Unified-Memory Prototyping, Zero-Patch vLLM and SGLang Plug-ins, and Cross-Engine Equivalence](https://arxiv.org/abs/2612.33896)
  - Paper: [Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B](https://arxiv.org/abs/2612.33910) [![GitHub Repo stars](https://img.shields.io/github/stars/ai-celeris/vllm-uno)](https://github.com/ai-celeris/vllm-uno)
  - Paper: [BlackHoleMerge: Content-Adaptive Visual Token Compression from Within Document Parsing VLMs](https://arxiv.org/abs/2612.33950)
  - Paper: [Let Tokens Compete Across Frames: Event-Structured Visual Memory Compression for VLN](https://arxiv.org/abs/2612.33969)
  - Paper: [Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents](https://arxiv.org/abs/2612.33999)
  - Paper: [HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing](https://arxiv.org/abs/2612.34002)
  - Paper: [Experience Prompting: In-context Adaptation to Object Physics in Video Models](https://arxiv.org/abs/2612.34022)
  - Paper: [T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory](https://arxiv.org/abs/2612.34037)
  - Paper: [Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents](https://arxiv.org/abs/2612.34056)
  - Paper: [WeaveMem: Scalable Streaming Memory with Interval Dynamics](https://arxiv.org/abs/2612.34096)
  - Paper: [Hierarchical Adaptive Token Offloading for Device-Edge Collaborative LLM Inference with Speculative Decoding](https://arxiv.org/abs/2612.34111)
  - Paper: [WorldState: Scalable Implicit Memory for Interactive Video World Models](https://arxiv.org/abs/2612.34122)
  - Paper: [REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches](https://arxiv.org/abs/2612.34146)
  - Paper: [SOLM: Self-Organizing Lattice Memory for LLM Agents](https://arxiv.org/abs/2612.34169)
  - Paper: [A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark](https://arxiv.org/abs/2612.34231)
  - Paper: [Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students](https://arxiv.org/abs/2612.34239)
  - Paper: [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253) [![GitHub Repo stars](https://img.shields.io/github/stars/asmath472/RepeatMem)](https://github.com/asmath472/RepeatMem)
  - Paper: [LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference](https://arxiv.org/abs/2612.34279) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://huggingface.co/spaces/emfink/LinTreeGemma1B)
  - Paper: [Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents](https://arxiv.org/abs/2612.34363)
  - Paper: [CARVE: Coverage-Aware Reduction of Visual Tokens with Attention Correction for Efficient VLM Inference](https://arxiv.org/abs/2612.34370)
  - Paper: [ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back](https://arxiv.org/abs/2612.34404)
  - Paper: [Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment](https://arxiv.org/abs/2612.34425) [![GitHub Repo stars](https://img.shields.io/github/stars/yfsong00/MemCredit)](https://github.com/yfsong00/MemCredit)
  - Paper: [Detecting Contextual Hallucinations by Pooling and Probing Attention-Head Outputs](https://arxiv.org/abs/2612.34434)
  - Paper: [On the Long-Range Decay of RoPE Inner Products](https://arxiv.org/abs/2612.34444)
  - Paper: [The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning](https://arxiv.org/abs/2612.34553) [![GitHub Repo stars](https://img.shields.io/github/stars/chssong/relevance-trap)](https://github.com/chssong/relevance-trap) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://chssong.github.io/relevance-trap/)
  - Paper: [FolioKV: State-Complete Prefix Reuse for Disaggregated Sparse-Attention Serving](https://arxiv.org/abs/2612.34721)
  - Paper: [Multi-Stage Approximate Top-k Selection with Hardware-Aware Optimizer on Vector Processors](https://arxiv.org/abs/2612.34744)
  - Paper: [Temporal Wave Intelligence: Damped Complex Resonators and Phase-Coherent Attention for Language Models Without Positional Embeddings](https://arxiv.org/abs/2612.34766) [![GitHub Repo stars](https://img.shields.io/github/stars/serious017/twi-lm)](https://github.com/serious017/twi-lm)
  - Paper: [Learning Distance for Short and Long Contexts: Shared Token Coordinates and Query-Key Caps](https://arxiv.org/abs/2612.34777)
  - Paper: [When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.34833)
  - Paper: [Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs](https://arxiv.org/abs/2612.34850)
  - Paper: [Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU](https://arxiv.org/abs/2612.34918)
  - Paper: [Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark?](https://arxiv.org/abs/2612.34986) [![GitHub Repo stars](https://img.shields.io/github/stars/Deepnar/ice)](https://github.com/Deepnar/ice)
  - Paper: [Same Cap, Twice the Tokens: When Published Tables Can and Cannot Certify Cost-Matched Rankings](https://arxiv.org/abs/2612.34992)
  - Paper: [Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution](https://arxiv.org/abs/2612.34997)
  - Paper: [Mixture of Components (MoC): Composable Models and Efficient Serving for Long-Horizon Physical AI Inference](https://arxiv.org/abs/2612.35034)
  - Paper: [Speculative Decoding Already Knows Where Your Model Is Unsure](https://arxiv.org/abs/2612.35041)
  - Paper: [The Depth Tax: How Looped Language Models Spend Recurrence Across Languages](https://arxiv.org/abs/2612.35043)
  - Paper: [Action Error Is Not Consequence: Closed-Loop Memory Allocation for Vision-Language-Action Policies](https://arxiv.org/abs/2612.35054)
  - Paper: [PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents](https://arxiv.org/abs/2612.35059)
  - Paper: [Post-Training Loops Work in Hybrid LLMs](https://arxiv.org/abs/2612.35102)
  - Paper: [Online Retriever Selection from Large Pools under Partial Feedback](https://arxiv.org/abs/2612.35104)
  - Paper: [REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2612.35153) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://theia0001.github.io/rearview/)
  - Paper: [Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187) [![GitHub Repo stars](https://img.shields.io/github/stars/johnhalloran321/sand-steer)](https://github.com/johnhalloran321/sand-steer)
  - Paper: [HoloAgent-1 Technical Report](https://arxiv.org/abs/2612.35204)
  - Paper: [StarInfer: Pooling Memory at Rack Scale for Inference in Large Scale-Up Domains](https://arxiv.org/abs/2612.35240)
  - Paper: [LoopSync: Kinematics-Aligned Retrieval and Zero-Leakage KV Attention for Persistent Video World Models](https://arxiv.org/abs/2612.35269)
  - Paper: [RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling](https://arxiv.org/abs/2612.35420)
  - Paper: [Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable](https://arxiv.org/abs/2612.35423)
  - Paper: [Intellect-4](https://arxiv.org/abs/2612.35428) [![Static Badge](https://img.shields.io/badge/Model-blue)](https://huggingface.co/PrimeIntellect/INTELLECT-4)
  - Paper: [Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models](https://arxiv.org/abs/2612.35462)
  - Paper: [What Matters in Query-Agnostic Visual Token Compression](https://arxiv.org/abs/2612.35508) [![GitHub Repo stars](https://img.shields.io/github/stars/gpavlid/visual-token-compression-study)](https://github.com/gpavlid/visual-token-compression-study)
  - Paper: [OmegaLoop: Towards Scalable Deep Looping in Language Models](https://arxiv.org/abs/2612.35519)
  - Paper: [Atlas: Persistent Spatial Memory for Map-Grounded World Generation](https://arxiv.org/abs/2612.35528) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://odysseyml.github.io/atlas/)
  - Paper: [W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory](https://arxiv.org/abs/2612.35621) [![GitHub Repo stars](https://img.shields.io/github/stars/TLDBN/W4Mem)](https://github.com/TLDBN/W4Mem) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://tldbn.github.io/W4Mem-page/)
  - Paper: [CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents](https://arxiv.org/abs/2612.35695)
  - Paper: [Are We Done with Multi-Hop RAG? An Evidence-Ladder Audit of Five QA Benchmarks](https://arxiv.org/abs/2612.35738)
  - Paper: [DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving](https://arxiv.org/abs/2612.35756)
  - Paper: [Just-in-Time Speculative Decoding](https://arxiv.org/abs/2612.35758)
  - Paper: [H-OPT: Drafting Beyond Verification for Expert Caching in MoE Inference](https://arxiv.org/abs/2612.35846)
  - Paper: [Pace Your Tokens: Efficient Embodied Search in Open-world Indoor Scenes](https://arxiv.org/abs/2612.35894) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://theialab.github.io/pace_your_tokens)
  - Paper: [The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation](https://arxiv.org/abs/2612.35915)
  - Paper: [Duet: Harmonizing Compute and Memory Demands for LLM Decoding](https://arxiv.org/abs/2612.35933)
  - Paper: [When Power Is the Limit: Power-Aware Planning for LLM Training and Serving on AMD Instinct GPUs](https://arxiv.org/abs/2612.35957)

- **[2026.12.20]**
  - Paper: [PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models](https://arxiv.org/abs/2612.32705) [![GitHub Repo stars](https://img.shields.io/github/stars/HySonLab/pathmamba-vlm)](https://github.com/HySonLab/pathmamba-vlm)
  - Paper: [RackRelay: Dynamic, High-Density Multi-LLM Serving on Rack-Scale GPUs](https://arxiv.org/abs/2612.32713)
  - Paper: [Keep What the Answer Needs: Visual Variational Token Compression for Vision-Language Models](https://arxiv.org/abs/2612.32775)
  - Paper: [Energy-Optimal Test-Time Scaling: Latency vs. Power Tradeoffs in Sequential and Parallel Scaling](https://arxiv.org/abs/2612.32885)
  - Paper: [InfiniRUA: Asynchronous Context Compaction for Continuous Robot Use](https://arxiv.org/abs/2612.32891)
  - Paper: [Rethinking Data Generation for Long-Horizon Tool Calling](https://arxiv.org/abs/2612.32892)
  - Paper: [MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates](https://arxiv.org/abs/2612.32931)
  - Paper: [JERA: Judgment-Guided Evidence Routing and Arbitration for Streaming Video Understanding](https://arxiv.org/abs/2612.32950)
  - Paper: [Expanding Language Models: An Alternative Path for Test-Time Scaling](https://arxiv.org/abs/2612.33003)
  - Paper: [AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](https://arxiv.org/abs/2612.33038) [![GitHub Repo stars](https://img.shields.io/github/stars/QCLyu/agentforgetbench)](https://github.com/QCLyu/agentforgetbench)
  - Paper: [Recall Is Not Enough: Two Small-Scale Diagnostics of Unprompted Personal-Memory Use in LLMs](https://arxiv.org/abs/2612.33143)
  - Paper: [Model as Inference Advisor: Leveraging LLM Semantics for Agentic KV Cache Scheduling](https://arxiv.org/abs/2612.33167)
  - Paper: [HALO: Hybrid Attention-Linear Block Diffusion Language Models](https://arxiv.org/abs/2612.33231)
  - Paper: [SSP: Self-Speculative Prefill](https://arxiv.org/abs/2612.33266)
  - Paper: [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](https://arxiv.org/abs/2612.33267)
  - Paper: [Pipelining the Loop Lattice: Exact Block-Speculative Decoding for Looped Language Models](https://arxiv.org/abs/2612.33353)
  - Paper: [ViFlow-KV: Visual-Flow Guided KV Eviction For Multimodal Reasoning](https://arxiv.org/abs/2612.33367) [![GitHub Repo stars](https://img.shields.io/github/stars/xxhhbbbb/ViFlow-KV)](https://github.com/xxhhbbbb/ViFlow-KV)
  - Paper: [Trust-Region On-Policy Sparse Optimization for Pruning Reasoning Language Models](https://arxiv.org/abs/2612.33368) [![GitHub Repo stars](https://img.shields.io/github/stars/LOG-postech/scout)](https://github.com/LOG-postech/scout)
  - Paper: [NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage](https://arxiv.org/abs/2612.33383)
  - Paper: [When Looping Breaks Benign Overfitting: Spectral Sharpening and Statistical Overthinking in Looped Transformers](https://arxiv.org/abs/2612.33405) [![GitHub Repo stars](https://img.shields.io/github/stars/haonan-xiao/looped-overthinking)](https://github.com/haonan-xiao/looped-overthinking)
  - Paper: [CoordFlow: Taming PCIe Contention Collapse via Time-Shared Link Scheduling for LLM Serving](https://arxiv.org/abs/2612.33453)
  - Paper: [FisherQuant: Trajectory-Sensitive Low-Bit Quantization for Reasoning Models](https://arxiv.org/abs/2612.33476)
  - Paper: [Videopus: Parallel Multimodal Evidence Seeking for Long-Horizon Video Understanding](https://arxiv.org/abs/2612.33620) [![GitHub Repo stars](https://img.shields.io/github/stars/cnyvfang/Videopus)](https://github.com/cnyvfang/Videopus)
  - Paper: [Cut Where Tokens Conflict, Keep What Will Be Read:Learned First-Stage KV Compression for Sparse Attention](https://arxiv.org/abs/2612.33628)
  - Paper: [Encode, Mix, then Read: An Adapted Token-Pruning Strategy for Encoder-Free Omnimodal LLMs](https://arxiv.org/abs/2612.33695)
  - Paper: [SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee](https://arxiv.org/abs/2612.33740)

- **[2026.12.19]**
  - Paper: [Abstain When Reasoning Runs Long: Token-Budget Gating and Its Harm-Dependent Limits in Medical Question Answering](https://arxiv.org/abs/2612.31769)
  - Paper: [CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading](https://arxiv.org/abs/2612.31771)
  - Paper: [ORAS: Opportunistic Runahead for Memory-Constrained Agent Serving](https://arxiv.org/abs/2612.31797)
  - Paper: [Optimizing Latency and Mitigating Context Rot in Asynchronous Recursive Language Models](https://arxiv.org/abs/2612.31834)
  - Paper: [Latent-R1: Learning Efficient Hybrid Reasoning with Discrete Latent Codes](https://arxiv.org/abs/2612.31836)
  - Paper: [Portix: Efficient LLM Inference Rescheduling via Progressive KV Cache Migration](https://arxiv.org/abs/2612.31839)
  - Paper: [PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG](https://arxiv.org/abs/2612.31845)
  - Paper: [Loose Bounds Move Bytes: Certifying Quantized KV Cache Reads](https://arxiv.org/abs/2612.31856)
  - Paper: [Characterizing Grouped-Query Attention on Bank-Level Processing-in-Memory](https://arxiv.org/abs/2612.31869)
  - Paper: [MonoKV: A SuperPOD-Native Unified KVCache Pool for Efficient LLM Serving](https://arxiv.org/abs/2612.31925)
  - Paper: [Progressive Spatial-to-Semantic Visual Token Pruning for Efficient VLM Inference](https://arxiv.org/abs/2612.32007)
  - Paper: [Infmem: Unified and Adaptive Memory Management for LLM Inference](https://arxiv.org/abs/2612.32023)
  - Paper: [Lucky Runs or Real Lessons? Evidence-Gated Memory for Self-Improving Multimodal Agents](https://arxiv.org/abs/2612.32088)
  - Paper: [Loop.xpu: Efficient Looped Language Model Inference on Heterogeneous Mobile SoCs](https://arxiv.org/abs/2612.32117)
  - Paper: [ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation](https://arxiv.org/abs/2612.32148) [![GitHub Repo stars](https://img.shields.io/github/stars/FKarl/anchor)](https://github.com/FKarl/anchor)
  - Paper: [ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM](https://arxiv.org/abs/2612.32186)
  - Paper: [MoE-Suika: Reusing Quantized Draft Weights for Lossless MoE Expert Offloading](https://arxiv.org/abs/2612.32217)
  - Paper: [Diagnosing and Repairing Output Degeneration in Video Large Language Models](https://arxiv.org/abs/2612.32359)
  - Paper: [Learning to Scale at Test Time: RL from LLM Feedback Loops](https://arxiv.org/abs/2612.32382)
  - Paper: [Measuring Trust in Persistent AI Memory: Access, Currency, Recall, and Private Memory for Teams of People and Agents](https://arxiv.org/abs/2612.32428) [![GitHub Repo stars](https://img.shields.io/github/stars/Achiral-AI/cognoscenti)](https://github.com/Achiral-AI/cognoscenti)
  - Paper: [RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone](https://arxiv.org/abs/2612.32443)
  - Paper: [Reasoning under a cover text: the "last-loop" memory of a looped transformer can make its chain of thought silent about its computation](https://arxiv.org/abs/2612.32448)
  - Paper: [MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation](https://arxiv.org/abs/2612.32455) [![GitHub Repo stars](https://img.shields.io/github/stars/SII-ljh/MANTA)](https://github.com/SII-ljh/MANTA)
  - Paper: [Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference](https://arxiv.org/abs/2612.32537)
  - Paper: [Beyond Recursion Depth: Understanding and Learning Update Strength in Token-Routed Recursive Transformers](https://arxiv.org/abs/2612.32628)
  - Paper: [Routing the Speculation: Expert-Activation Footprint as a Missing Dimension in MoE Speculative Decoding](https://arxiv.org/abs/2612.32635)
  - Paper: [Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse](https://arxiv.org/abs/2612.32638)
  - Paper: [Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences](https://arxiv.org/abs/2612.32646)
  - Paper: [SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity](https://arxiv.org/abs/2612.32668)

- **[2026.12.18]**
  - Paper: [Confidence Coordination: Adaptive Decomposition and Execution of Long-Horizon Tasks](https://arxiv.org/abs/2612.29807)
  - Paper: [Reducing KV Cache Restoration Stalls in LLM Serving](https://arxiv.org/abs/2612.29939)
  - Paper: [Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream](https://arxiv.org/abs/2612.29956)
  - Paper: [VideoTBA: Building Time Budget Awareness into Long-Video Reasoning Agents](https://arxiv.org/abs/2612.30006)
  - Paper: [KNIT: Recovering the Passage That Top-k Truncation Cuts](https://arxiv.org/abs/2612.30020)
  - Paper: [AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents](https://arxiv.org/abs/2612.30089)
  - Paper: [When Does Reranking Resolve Conflicts in Conversational Memory?](https://arxiv.org/abs/2612.30091)
  - Paper: [IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory](https://arxiv.org/abs/2612.30095)
  - Paper: [LLM-Codec: Energy-Aware Hardware IP for High-Throughput LLM KV Cache Quantization](https://arxiv.org/abs/2612.30101)
  - Paper: [MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay](https://arxiv.org/abs/2612.30181)
  - Paper: [LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning](https://arxiv.org/abs/2612.30223) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://lsm-vlm.github.io/demo)
  - Paper: [CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models](https://arxiv.org/abs/2612.30283)
  - Paper: [MappedAttention: Grouping Similar Keys into Virtual Pages for Sparse Attention](https://arxiv.org/abs/2612.30315)
  - Paper: [SparseDFlash: Dynamic Context Retrieval for Long-Video Speculative Decoding](https://arxiv.org/abs/2612.30324)
  - Paper: [Native Sparse DeltaNet: Scaling Recurrent State via Hardware-Aligned Paging](https://arxiv.org/abs/2612.30355)
  - Paper: [Spec-MK: Fusing the Draft and Target Models of Speculative Decoding in One Persistent MegaKernel](https://arxiv.org/abs/2612.30452)
  - Paper: [FlashAttention Backward Pass on a NoC-Connected Core Grid](https://arxiv.org/abs/2612.30497)
  - Paper: [OmniRefill: Reclaiming Audio KV Budgets for Active Visual Refilling in Omni-Modal Videos](https://arxiv.org/abs/2612.30684)
  - Paper: [Obligo: Serving Hybrid LLM Agents via Recovery Obligations](https://arxiv.org/abs/2612.30793)
  - Paper: [DynaCAST: Intervention-Grounded State for Long-Horizon Language Agents](https://arxiv.org/abs/2612.30799)
  - Paper: [Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning](https://arxiv.org/abs/2612.30824)
  - Paper: [AgenttackBench: Multi-Host Long-Horizon Penetration Benchmark](https://arxiv.org/abs/2612.30825) [![GitHub Repo stars](https://img.shields.io/github/stars/Lee-AI-Security/AgenttackBench)](https://github.com/Lee-AI-Security/AgenttackBench)
  - Paper: [Training-Free Speedup for Retrieval-Augmented Generation with Staged Parallel Speculation](https://arxiv.org/abs/2612.30830)
  - Paper: [EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding](https://arxiv.org/abs/2612.30841)
  - Paper: [Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support](https://arxiv.org/abs/2612.30884) [![GitHub Repo stars](https://img.shields.io/github/stars/shibing624/memhub)](https://github.com/shibing624/memhub)
  - Paper: [Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning](https://arxiv.org/abs/2612.31065)
  - Paper: [Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving](https://arxiv.org/abs/2612.31105)
  - Paper: [Frequencies Rank, Probabilities Allocate: Calibrated Draft Trees for Drafter-Free Speculative Decoding](https://arxiv.org/abs/2612.31111)
  - Paper: [Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers](https://arxiv.org/abs/2612.31191) [![GitHub Repo stars](https://img.shields.io/github/stars/ruihuabunny/ALE-factory)](https://github.com/ruihuabunny/ALE-factory)
  - Paper: [QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding](https://arxiv.org/abs/2612.31275)
  - Paper: [Video KV Cache Compression via Coverage-Aware Selection](https://arxiv.org/abs/2612.31482)
  - Paper: [Advances in Visual Document Retrieval: Architectures, Benchmarks, and Challenges](https://arxiv.org/abs/2612.31527)
  - Paper: [AgentCore RL Toolkit: Scalable and Portable Reinforcement Learning for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.31645)
  - Paper: [CertK: Distributed Certified Indexing for Sharded Sparse Attention in Long-Context Language Models](https://arxiv.org/abs/2612.31652)
  - Paper: [Big Model, Fixed GPUs: Multi-GPU LLM Inference That Fits, Runs Fast, and Stays Accurate](https://arxiv.org/abs/2612.31723)

- **[2026.12.17]**
  - Paper: [Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression](https://arxiv.org/abs/2612.27765) [![GitHub Repo stars](https://img.shields.io/github/stars/openkedge/pdds)](https://github.com/openkedge/pdds/tree/aod-kv-compression-v1.3/aod-kv-compression)
  - Paper: [BLoCS-GDN: Block-Level Streaming and Cooperative Scheduling for Efficient Gated DeltaNet](https://arxiv.org/abs/2612.27978)
  - Paper: [Tracking Evolving Subspaces: Online Low-Rank Recurrent State Compression for Hybrid LLMs](https://arxiv.org/abs/2612.27979)
  - Paper: [Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents](https://arxiv.org/abs/2612.28038)
  - Paper: [Composable and Exact Context Parallelism for Million-Token LLM Training](https://arxiv.org/abs/2612.28227)
  - Paper: [On the Bias of Sparse Attention Prefilling: Where the Question Sits Decides the Score](https://arxiv.org/abs/2612.28503)
  - Paper: [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](https://arxiv.org/abs/2612.28608)
  - Paper: [A Compiler for Position-independent KV Cache Reuse](https://arxiv.org/abs/2612.28635)
  - Paper: [FastRebase: Online Low-Rank State Compression for Linear-Attention Decoding](https://arxiv.org/abs/2612.28739)
  - Paper: [Kwen: From Post-Trained Qwen to Fixed-State Recurrence](https://arxiv.org/abs/2612.28848)
  - Paper: [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390)
  - Paper: [DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression](https://arxiv.org/abs/2612.28907)
  - Paper: [MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management](https://arxiv.org/abs/2612.29028)
  - Paper: [Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](https://arxiv.org/abs/2612.28044) [![GitHub Repo stars](https://img.shields.io/github/stars/ZJU-REAL/ageval)](https://github.com/ZJU-REAL/ageval) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://zju-real.github.io/ageval/en/)
  - Paper: [J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking](https://arxiv.org/abs/2612.29110)

- **[2026.12.16]**
  - Paper: [RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution](https://arxiv.org/abs/2612.25912) [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/RetrievalAttention)](https://github.com/microsoft/RetrievalAttention)
  - Paper: [Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding](https://arxiv.org/abs/2612.26162) [![GitHub Repo stars](https://img.shields.io/github/stars/hzeng2000/Ocyroe)](https://github.com/hzeng2000/Ocyroe)
  - Paper: [Multi-Head Signed-Palette Attention: O(T * K) Decayed Linear Sequence Mixing That Outperforms RoPE + FlashAttention with Zero-Shot 8x Length Extrapolation](https://arxiv.org/abs/2612.26243)
  - Paper: [LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models](https://arxiv.org/abs/2612.26350)
  - Paper: [Online Context Distillation: Learning from a Single Forward Pass](https://arxiv.org/abs/2612.26372) [![GitHub Repo stars](https://img.shields.io/github/stars/MidbrainAI/online-context-distillation)](https://github.com/MidbrainAI/online-context-distillation)
  - Paper: [SinkLoop: Aligned Shallow-Prefill KV Reuse for Long-Context Recurrent-Depth Language Models](https://arxiv.org/abs/2612.26528) [![GitHub Repo stars](https://img.shields.io/github/stars/Joey-Zhang04/SinkLoop)](https://github.com/Joey-Zhang04/SinkLoop)
  - Paper: [PD Next: Reconciling Prefill and Decode for High-Goodput Sparse-Attention MoE Serving](https://arxiv.org/abs/2612.26609)
  - Paper: [CP-KV Sharding: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving](https://arxiv.org/abs/2612.26616)
  - Paper: [Uncovering the Agentic Cost of Low-Rank Compression](https://arxiv.org/abs/2612.27611)
  - Paper: [Predictable Output Harmonics When Key Quantization Breaks RoPE Shift Invariance](https://arxiv.org/abs/2612.27635)
  - Paper: [LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation](https://arxiv.org/abs/2612.26010)
  - Paper: [Fast Weight External Memory](https://arxiv.org/abs/2612.27029) [![GitHub Repo stars](https://img.shields.io/github/stars/sdkyuanpanda/FWEM)](https://github.com/sdkyuanpanda/FWEM)
  - Paper: [Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation](https://arxiv.org/abs/2612.26075) [![GitHub Repo stars](https://img.shields.io/github/stars/PolyU-VCLab/StreamDuo)](https://github.com/PolyU-VCLab/StreamDuo) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://polyu-vclab.github.io/StreamDuo-page/)
  - Paper: [SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos](https://arxiv.org/abs/2612.26210) [![GitHub Repo stars](https://img.shields.io/github/stars/Visionary-Laboratory/SceneCompiler)](https://github.com/Visionary-Laboratory/SceneCompiler) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://visionary-laboratory.github.io/SceneCompiler/)
  - Paper: [EviLoom: Query-Time Evidence Weaving from Multimodal Memory](https://arxiv.org/abs/2612.26268) [![GitHub Repo stars](https://img.shields.io/github/stars/Danielxu0208/EviLoom)](https://github.com/Danielxu0208/EviLoom)

- **[2026.12.15]**
  - Paper: [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](https://arxiv.org/abs/2612.23651)
  - Paper: [CoPI: Efficient Near-State Replay for Speculative Decoding with Linear Attention](https://arxiv.org/abs/2612.23679)
  - Paper: [Which Evicted Tokens Should a Constant-Memory Model Keep? Heavy-Hitter Guarantees for Streaming Attention](https://arxiv.org/abs/2612.23871)
  - Paper: [Tacit: Learning to Learn from a Poor Gradient for Forward-Only Document Internalization](https://arxiv.org/abs/2612.23880) [![GitHub Repo stars](https://img.shields.io/github/stars/zhyGuGu/Tacit)](https://github.com/zhyGuGu/Tacit)
  - Paper: [Certify with Cheap Keys, Attend with Exact Ones: Shadow-Key Mass Certificates for Sparse Attention](https://arxiv.org/abs/2612.23910)
  - Paper: [Compute, Commit, Retrieve: How Recurrent Computation Reaches Attention Memory in Hybrid Language Models](https://arxiv.org/abs/2612.23920)
  - Paper: [Facet: Query-Anchored Tangent Summaries of Skipped Chunks for Long-Context Attention](https://arxiv.org/abs/2612.23927)
  - Paper: [Orthogonal Looped Transformer](https://arxiv.org/abs/2612.24410)
  - Paper: [HelixLoop: Scaling Looped Transformers with Loop Transition Blocks](https://arxiv.org/abs/2612.24497)
  - Paper: [IwaPE: Symplectic Positional Encoding via the Iwasawa Decomposition](https://arxiv.org/abs/2612.24572)
  - Paper: [Don't Restart the Loop: Carrying State in Looped Diffusion Language Models](https://arxiv.org/abs/2612.24815)
  - Paper: [Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with $O(1)$ GPU Memory](https://arxiv.org/abs/2612.24831)
  - Paper: [Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models](https://arxiv.org/abs/2612.25599)
  - Paper: [MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](https://arxiv.org/abs/2612.23512)
  - Paper: [Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries](https://arxiv.org/abs/2612.23859)
  - Paper: [Think Silently, Zoom-In Out Loud: Hybrid Latent Reasoning for Long-Video Agents](https://arxiv.org/abs/2612.24034)
  - Paper: [UniVIA: A Unified Video Intelligence Architecture for Offline Understanding and Duplex Streaming Interaction](https://arxiv.org/abs/2612.24193)
  - Paper: [CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers](https://arxiv.org/abs/2612.24625) [![GitHub Repo stars](https://img.shields.io/github/stars/EonHao/CertMem)](https://github.com/EonHao/CertMem)
  - Paper: [TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding](https://arxiv.org/abs/2612.24502) [![GitHub Repo stars](https://img.shields.io/github/stars/kcz358/TileStream)](https://github.com/kcz358/TileStream) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://kcz358.github.io/TileStream/)
  - Paper: [Memory Enables Continual Improvement of Biomedical AI Agents](https://arxiv.org/abs/2612.24873) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://astrazeneca.github.io/dime-web/)

- **[2026.12.14]**
  - Paper: [LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems](https://arxiv.org/abs/2612.21308)
  - Paper: [Lease: Certified Reuse of Sparse Attention Routes for Long-Context Decoding](https://arxiv.org/abs/2612.21489)
  - Paper: [Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization](https://arxiv.org/abs/2612.21533)
  - Paper: [Attention Spoils Recurrence: Reversing Memory Roles in Hybrid Language Models](https://arxiv.org/abs/2612.21548)
  - Paper: [LoopDelta: Internal Bit Allocation for Cross-Loop Residual KV Codecs](https://arxiv.org/abs/2612.21564)
  - Paper: [Looped Transformers: From Parameter Efficiency to Inference-Time Scaling](https://arxiv.org/abs/2612.21644)
  - Paper: [Reusing Sparse Attention Routes Across Depth and Position with Hashed Challengers](https://arxiv.org/abs/2612.21712)
  - Paper: [Virtualizing Long-Context KV Caches with Multipole Far-Field Approximations: Zero-Sync GPU-LRU Offloading Beyond VRAM Limits](https://arxiv.org/abs/2612.21735) [![Static Badge](https://img.shields.io/badge/Code-blue)](https://gitlab.inria.fr/bramas/treecode-attention)
  - Paper: [Diagonal State Space Models Are Rational Dictionaries: Closed-Form Orthogonalization Removes Kernel-Bank Collapse](https://arxiv.org/abs/2612.21828)
  - Paper: [BCA: Bidirectional Causal Attention](https://arxiv.org/abs/2612.22625)
  - Paper: [DeltaLoop: Controlling Residual Writes in Looped Transformers](https://arxiv.org/abs/2612.22671)
  - Paper: [Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading](https://arxiv.org/abs/2612.22688)
  - Paper: [DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving](https://arxiv.org/abs/2612.22714)
  - Paper: [KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](https://arxiv.org/abs/2612.22802)
  - Paper: [Let Me Check: Reviewing and Revising LLM Constraints After Context Compaction](https://arxiv.org/abs/2612.21553)
  - Paper: [Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding](https://arxiv.org/abs/2612.21852) [![GitHub Repo stars](https://img.shields.io/github/stars/SuDIS-ZJU/ATOM)](https://github.com/SuDIS-ZJU/ATOM)
  - Paper: [Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents](https://arxiv.org/abs/2612.22220)
  - Paper: [VideoLedger: Index-and-Revisit Memory for Long-Horizon Video Stream Understanding](https://arxiv.org/abs/2612.22519)
  - Paper: [Revise, Replan, Remember: An Agentic Harness for Self-Improving Long-Form Audiovisual Storytelling](https://arxiv.org/abs/2612.21802)

- **[2026.12.13]**
  - Paper: [LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity](https://arxiv.org/abs/2612.20507)
  - Paper: [Do Linear Layers Really Remember? Disentangling Recurrent Memory from Softmax Free-Riding in Hybrid LLMs](https://arxiv.org/abs/2612.20573)
  - Paper: [Test-Time Training for Pretrained LLMs: An Empirical Study of Limited Fast-Weight Utilization](https://arxiv.org/abs/2612.20740)
  - Paper: [Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling](https://arxiv.org/abs/2612.20844) [![GitHub Repo stars](https://img.shields.io/github/stars/pgg3/delta-softmax)](https://github.com/pgg3/delta-softmax)
  - Paper: [WorkMem: Evolving Workspace Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.20547)
  - Paper: [Spatially-Grounded Long Video Generation with Self Geometry Forcing](https://arxiv.org/abs/2612.21014) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://chenguolin.github.io/projects/jag)

- **[2026.12.12]**
  - Paper: [Your KV Cache Quantizer Forgot to Subtract the Mean: Pre-RoPE Offset Removal with PRO-KV](https://arxiv.org/abs/2612.19709)
  - Paper: [ScaleShift: Shifting Block Scales to Accelerate Decode Attention on NVFP4 KV Caches](https://arxiv.org/abs/2612.20134) [![GitHub Repo stars](https://img.shields.io/github/stars/bosungan/ScaleShift)](https://github.com/bosungan/ScaleShift)
  - Paper: [One Learning Rate, Many Positional Steps: Position-Aware RoPE Preconditioning](https://arxiv.org/abs/2612.20186)

- **[2026.12.11]**
  - Paper: [Qwen4-35B-A3B on One H100: A Deployment-Centric Analysis of a Hybrid Linear/Sparse-Attention Mixture-of-Experts Model](https://arxiv.org/abs/2612.17856) [![GitHub Repo stars](https://img.shields.io/github/stars/divakar-yadav/qwen4-h100-serving)](https://github.com/divakar-yadav/qwen4-h100-serving)
  - Paper: [Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision](https://arxiv.org/abs/2612.18060)
  - Paper: [Gordian: Cutting the Knot to Upcycle Transformers into Position-Free Long-Context Hybrids](https://arxiv.org/abs/2612.18111)
  - Paper: [Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression](https://arxiv.org/abs/2612.18227)
  - Paper: [Treecode Attention: Multipole Far-Field Approximations for Sub-Linear Long-Context LLM Decoding on GPUs](https://arxiv.org/abs/2612.18616) [![Static Badge](https://img.shields.io/badge/Code-blue)](https://gitlab.inria.fr/bramas/treecode-attention)
  - Paper: [Coherent Parallel Drafting for Speculative Decoding in Looped Language Models](https://arxiv.org/abs/2612.19421)
  - Paper: [Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents](https://arxiv.org/abs/2612.18117) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://beyond-recall.github.io/)
  - Paper: [ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.18158)
  - Paper: [StrataMem: Heterogeneous Memory Abstractions for Efficient Streaming Video Reasoning](https://arxiv.org/abs/2612.18304)
  - Paper: [Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness](https://arxiv.org/abs/2612.19499)
  - Paper: [Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps](https://arxiv.org/abs/2612.18631) [![GitHub Repo stars](https://img.shields.io/github/stars/Hikari43/RF-for-TFL)](https://github.com/Hikari43/RF-for-TFL)

- **[2026.12.10]**
  - Paper: [LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine](https://arxiv.org/abs/2612.15928)
  - Paper: [CanonSparse: Replaying Sparse Computation Patterns for Efficient Long-Context Reinforcement Learning](https://arxiv.org/abs/2612.16055)
  - Paper: [BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving](https://arxiv.org/abs/2612.16196)
  - Paper: [Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving](https://arxiv.org/abs/2612.16206)
  - Paper: [KVCC: Compiling KV Cache Optimizations into Production Inference Engines](https://arxiv.org/abs/2612.16243)
  - Paper: [Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches](https://arxiv.org/abs/2612.16389)
  - Paper: [Outlier-Preserved Quantization for Speculative Decoding](https://arxiv.org/abs/2612.16478) [![GitHub Repo stars](https://img.shields.io/github/stars/whucs21Mzy/OPQSpec)](https://github.com/whucs21Mzy/OPQSpec)
  - Paper: [Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention](https://arxiv.org/abs/2612.16864)
  - Paper: [LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers](https://arxiv.org/abs/2612.17080)
  - Paper: [Accelerating Learned Sparse Attention via Low-bit Indexing with Grouped Execution and Refinement](https://arxiv.org/abs/2612.17562)
  - Paper: [Premix: Towards Optimal Caching for Hybrid LLM Serving](https://arxiv.org/abs/2612.17776)
  - Paper: [Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles](https://arxiv.org/abs/2612.15943)
  - Paper: [EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices](https://arxiv.org/abs/2612.17232) [![GitHub Repo stars](https://img.shields.io/github/stars/ahmedheakl/EfficientStream)](https://github.com/ahmedheakl/EfficientStream) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://ahmedheakl.github.io/EfficientStream/)
  - Paper: [Stepwise Semantic Uncertainty in Long-Form Language Generation](https://arxiv.org/abs/2612.16743)

- **[2026.12.09]**
  - Paper: [Flash-GDN2 (Part 1): Fast and Spectrally Bounded Gated DeltaNet-2 on Blackwell](https://arxiv.org/abs/2612.14177)
  - Paper: [AuthorityKV: Preventing Authority Reversals in KV-Cache Compression](https://arxiv.org/abs/2612.14376) [![GitHub Repo stars](https://img.shields.io/github/stars/XingjianZhang-dev/AuthorityKV)](https://github.com/XingjianZhang-dev/AuthorityKV)
  - Paper: [HiDraft: Long Context Speculative Decoding with Hierarchical Drafter KV](https://arxiv.org/abs/2612.14420) [![GitHub Repo stars](https://img.shields.io/github/stars/sharar-project/HiDraft)](https://github.com/sharar-project/HiDraft)
  - Paper: [Rhapsody: Efficient LLM Decoding at Scale via GPU-CSD Orchestration](https://arxiv.org/abs/2612.14422)
  - Paper: [Jumpin' Jack Flash: Enabling Long-context Decoding at Scale with ASU](https://arxiv.org/abs/2612.14543)
  - Paper: [Direct Mixture Optimization: Your Looped Language Model is Secretly a Finite Mixture Model](https://arxiv.org/abs/2612.14712)
  - Paper: [Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving](https://arxiv.org/abs/2612.14893)
  - Paper: [KFC: A Language and Compiler for Overlapping Compute and I/O on Hybrid HBM-HBF GPUs](https://arxiv.org/abs/2612.15049)
  - Paper: [UnifiedSparse: Cross-Phase KV Pooling for Disaggregated Sparse LLM Serving](https://arxiv.org/abs/2612.15197)
  - Paper: [DModel: Scheduling Communication-Computation Overlap for Hybrid-Parallel Foundation Model Training](https://arxiv.org/abs/2612.15224)
  - Paper: [SparseHBF: Efficient KV Management for Native Sparse Attention on High-Bandwidth Flash](https://arxiv.org/abs/2612.15728)
  - Paper: [Healing Unlocks Deep Cross-Layer KV Cache Compression](https://arxiv.org/abs/2612.15818)
  - Paper: [Lossless Compression of NVFP4 Expert Scales for Long-Context MoE Serving](https://arxiv.org/abs/2612.19178)
  - Paper: [Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents](https://arxiv.org/abs/2612.14626)
  - Paper: [CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents](https://arxiv.org/abs/2612.15367)
  - Paper: [Learning to Write Contextualized Visual Memories for Personal AI Agents](https://arxiv.org/abs/2612.15489) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://thaoshibe.github.io/multimodal-personal-agent/)
  - Paper: [MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design](https://arxiv.org/abs/2612.15467)
  - Paper: [ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA](https://arxiv.org/abs/2612.14415) [![GitHub Repo stars](https://img.shields.io/github/stars/XingjianZhang-dev/ProofKV)](https://github.com/XingjianZhang-dev/ProofKV)
  - Paper: [Learning to Reason over Long-Horizon Personal Visual Data](https://arxiv.org/abs/2612.15482) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://thaoshibe.github.io/multimodal-personal-agent/)
  - Paper: [CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval](https://arxiv.org/abs/2612.14996)

### Month Papers

<details><summary>Month Papers</summary>

- **[2026.12.08]**
  - Paper: [Expressivity Gains and Frozen-KV Bottlenecks in Looped Transformers](https://arxiv.org/abs/2612.12433)
  - Paper: [A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs](https://arxiv.org/abs/2612.12722)
  - Paper: [Beyond the Calibration Window: Memory-Length-Aware State Pruning for Linear Attention](https://arxiv.org/abs/2612.12939)
  - Paper: [Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving](https://arxiv.org/abs/2612.12957)
  - Paper: [Architecture-aware Kimi Delta Attention Inference on AMX CPUs](https://arxiv.org/abs/2612.12960)
  - Paper: [Scaling Looped Language Models: Regularization and Efficiency in Depth](https://arxiv.org/abs/2612.13385)
  - Paper: [TraCT: Disaggregated LLM Serving with CXL Shared Memory KV Cache at Rack Scale](https://arxiv.org/abs/2612.13607)
  - Paper: [BiTonic: Unlocking NVFP4 KV Cache for Long-Context LLM Decoding on FP8 Tensor Cores](https://arxiv.org/abs/2612.13790)
  - Paper: [Recoverable Context Compression for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.12493)
  - Paper: [VideoFS: Agentic Long-Form Video Understanding via File-System Workspaces](https://arxiv.org/abs/2612.12509) [![GitHub Repo stars](https://img.shields.io/github/stars/zhaozetong/videofs)](https://github.com/zhaozetong/videofs)
  - Paper: [Long-Term Textual-Visual Memory for Streaming Video Understanding](https://arxiv.org/abs/2612.12581) [![GitHub Repo stars](https://img.shields.io/github/stars/Haijun-Xiong/TriMem)](https://github.com/Haijun-Xiong/TriMem)
  - Paper: [Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies](https://arxiv.org/abs/2612.14093) [![GitHub Repo stars](https://img.shields.io/github/stars/crajah/post-graph-rag)](https://github.com/crajah/post-graph-rag) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://crajah.github.io/post-graph-rag/)

- **[2026.12.07]**
  - Paper: [Prefill Does Not Need the Full FFN](https://arxiv.org/abs/2612.10178)
  - Paper: [A Memory You Can't Recall Is No Memory at All: MEMENTO for Query-Agnostic KV Cache Compression in Multi-Turn Inference](https://arxiv.org/abs/2612.10360)
  - Paper: [LoopSeer: Budgeted Forest Verification for Looped Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.10513)
  - Paper: [CrossReplay: Prefix Caching Across Hybrid Language Models](https://arxiv.org/abs/2612.10955)
  - Paper: [SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload](https://arxiv.org/abs/2612.11196)
  - Paper: [MiniMax-M4: Scaling Model Intelligence Under Compute Constraints](https://arxiv.org/abs/2612.11484) [![GitHub Repo stars](https://img.shields.io/github/stars/MiniMax-AI/MiniMax-M4)](https://github.com/MiniMax-AI/MiniMax-M4)
  - Paper: [LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2612.11533) [![GitHub Repo stars](https://img.shields.io/github/stars/haiquanlu/LoopMax)](https://github.com/haiquanlu/LoopMax)
  - Paper: [Rearchitecting the KV Cache for On-CPU LLM Serving](https://arxiv.org/abs/2612.12029) [![GitHub Repo stars](https://img.shields.io/github/stars/GyuyeongKim/TileKV-public)](https://github.com/GyuyeongKim/TileKV-public)
  - Paper: [Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents](https://arxiv.org/abs/2612.10320)
  - Paper: [Reflective Dual-level Memory-augmented Agent for Long Video Comprehension](https://arxiv.org/abs/2612.10379)
  - Paper: [DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884)
  - Paper: [Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs](https://arxiv.org/abs/2612.10965) [![GitHub Repo stars](https://img.shields.io/github/stars/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient)](https://github.com/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient)
  - Paper: [Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030) [![GitHub Repo stars](https://img.shields.io/github/stars/R0k1e/vendor-onboarding)](https://github.com/R0k1e/vendor-onboarding)
  - Paper: [Post-Answer Rumination, Not Long Reasoning: Same-Trace Steering for Large Reasoning Models](https://arxiv.org/abs/2612.11290)
  - Paper: [FlashMEM: Bridging Agent Memory and Efficient LLM Inference](https://arxiv.org/abs/2612.11982) [![GitHub Repo stars](https://img.shields.io/github/stars/kvcache-ai/FlashMEM)](https://github.com/kvcache-ai/FlashMEM)
  - Paper: [CausalViT: A Native Causal Vision Encoder at Million-Token Scale](https://arxiv.org/abs/2612.11463) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://causalvit.github.io/)
  - Paper: [MIRAGE: Unlocking Proactive Video Understanding from Image Streams](https://arxiv.org/abs/2612.11602) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://kyutai.org/mirage)
  - Paper: [What Learned KV-Cache Compensation Actually Repairs](https://arxiv.org/abs/2612.11620) [![GitHub Repo stars](https://img.shields.io/github/stars/Kyouma45/CalKV)](https://github.com/Kyouma45/CalKV)

- **[2026.12.06]**
  - Paper: [MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588) [![GitHub Repo stars](https://img.shields.io/github/stars/MiniMax-AI/MFlashKV)](https://github.com/MiniMax-AI/MFlashKV)
  - Paper: [Depth Hybrid Attention](https://arxiv.org/abs/2612.09634)
  - Paper: [Averages Hide Needles: Tilted Chunk Summaries with Exact Outliers for Long-Context Attention](https://arxiv.org/abs/2612.09983)
  - Paper: [Training at Long Context via an Adaptive-Size Refreshable Memory](https://arxiv.org/abs/2612.10052) [![GitHub Repo stars](https://img.shields.io/github/stars/atom-llm/atom)](https://github.com/atom-llm/atom)
  - Paper: [Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving](https://arxiv.org/abs/2612.10091)
  - Paper: [Tessera: Composing Structured Sparse Attention with Calibrated Coverage for Long-Context Prefilling](https://arxiv.org/abs/2612.10092)
  - Paper: [GALA: Global Amortized Latent Attention for KV Cache Compression](https://arxiv.org/abs/2612.10105)
  - Paper: [I Told You Not To: Coding Agents Break Owner Rules They Can Still See](https://arxiv.org/abs/2612.09551) [![Static Badge](https://img.shields.io/badge/Model-blue)](https://huggingface.co/aideedamsyar/chaperone-qwen3-4b)
  - Paper: [From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs](https://arxiv.org/abs/2612.09789)

- **[2026.12.05]**
  - Paper: [QUILL: Query-Induced Readout Leverage for Long-Context Cache Eviction](https://arxiv.org/abs/2612.08713) [![GitHub Repo stars](https://img.shields.io/github/stars/nguyenngocbaocmt02/QUILL)](https://github.com/nguyenngocbaocmt02/QUILL)
  - Paper: [Solar Delta Attention: Channel-Grouped Decay Gates for Chunkwise Delta-Rule Linear Attention](https://arxiv.org/abs/2612.08728) [![GitHub Repo stars](https://img.shields.io/github/stars/UpstageAI/FlashSDA)](https://github.com/UpstageAI/FlashSDA)
  - Paper: [LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs](https://arxiv.org/abs/2612.08874)
  - Paper: [Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs](https://arxiv.org/abs/2612.09048) [![GitHub Repo stars](https://img.shields.io/github/stars/amy-77/Scale)](https://github.com/amy-77/Scale)
  - Paper: [EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization](https://arxiv.org/abs/2612.08451) [![GitHub Repo stars](https://img.shields.io/github/stars/HolaYan/EffiMem_Code)](https://github.com/HolaYan/EffiMem_Code)
  - Paper: [DAPC: Efficient Prompt Compression with Debiased Attention for Long-Context Transformer Inference](https://arxiv.org/abs/2612.08622) [![GitHub Repo stars](https://img.shields.io/github/stars/xiaoloongmeng/DAPC)](https://github.com/xiaoloongmeng/DAPC)
  - Paper: [Agent-Controlled Visual Memory for Video Generation](https://arxiv.org/abs/2612.09161)
  - Paper: [Long-Form Knowledge Graph-to-Text Generation](https://arxiv.org/abs/2612.09093)
  - Paper: [EverWorld: Explore, Interact, and Revisit a Persistent World in Long-Horizon Video Generation](https://arxiv.org/abs/2612.08518) [![GitHub Repo stars](https://img.shields.io/github/stars/Goya-ye/Everworld_main)](https://github.com/Goya-ye/Everworld_main)

- **[2026.12.04]**
  - Paper: [DeltaFlow: Extending Systolic Arrays from GEMM to Gated DeltaNet Attention](https://arxiv.org/abs/2612.06791) [![GitHub Repo stars](https://img.shields.io/github/stars/PercyHayes/DeltaFlow)](https://github.com/PercyHayes/DeltaFlow)
  - Paper: [CED-Loop: Depth Looping for Memory-Bound Decoder Inference](https://arxiv.org/abs/2612.07005)
  - Paper: [DepthPivot: Moving the Prefill-Decode Boundary in LLM Serving](https://arxiv.org/abs/2612.07221)
  - Paper: [RIHA: An RRAM-in-HBM Architecture for Capacity and Bandwidth Scaling in Long-Context LLM Inference](https://arxiv.org/abs/2612.07388)
  - Paper: [MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale](https://arxiv.org/abs/2612.07395)
  - Paper: [PACE: Predicting Action-Critical Evidence for KV Cache Compression in GUI Agents](https://arxiv.org/abs/2612.07418)
  - Paper: [Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving](https://arxiv.org/abs/2612.07603)
  - Paper: [Dual-Stream Agentic Memory Construction and Evaluation for Long-Term Persona-Driven Conversational Systems](https://arxiv.org/abs/2612.06745) [![GitHub Repo stars](https://img.shields.io/github/stars/Collab-Gen/RoleMemo)](https://github.com/Collab-Gen/RoleMemo)
  - Paper: [Beyond Source Records: Benchmarking Memory Control in LLM Agents](https://arxiv.org/abs/2612.06827)
  - Paper: [ReMind: Selective Memory Access for Streaming Video Understanding](https://arxiv.org/abs/2612.07124)
  - Paper: [EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization](https://arxiv.org/abs/2612.07317) [![GitHub Repo stars](https://img.shields.io/github/stars/Yisen-Feng/EpiSelect)](https://github.com/Yisen-Feng/EpiSelect)
  - Paper: [PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding](https://arxiv.org/abs/2612.07981) [![GitHub Repo stars](https://img.shields.io/github/stars/AlfredLyu/PIVOT)](https://github.com/AlfredLyu/PIVOT)
  - Paper: [How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation](https://arxiv.org/abs/2612.06975)
  - Paper: [Multimodal Temporal Alignment for Video In-Context Learning](https://arxiv.org/abs/2612.07131)

- **[2026.12.03]**
  - Paper: [Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid](https://arxiv.org/abs/2612.04818)
  - Paper: [Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling](https://arxiv.org/abs/2612.05460)
  - Paper: [LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs](https://arxiv.org/abs/2612.05572)
  - Paper: [SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization](https://arxiv.org/abs/2612.05716)
  - Paper: [XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving](https://arxiv.org/abs/2612.05921)
  - Paper: [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276) [![GitHub Repo stars](https://img.shields.io/github/stars/goombalab/ark)](https://github.com/goombalab/ark)
  - Paper: [Async Attention](https://arxiv.org/abs/2612.13771)
  - Paper: [LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](https://arxiv.org/abs/2612.04831) [![GitHub Repo stars](https://img.shields.io/github/stars/LongmemOS/longmemos-benchmarks)](https://github.com/LongmemOS/longmemos-benchmarks)
  - Paper: [Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning](https://arxiv.org/abs/2612.04928)
  - Paper: [Mem-$\infty$: Test-time Evolving Memory Embedding Models](https://arxiv.org/abs/2612.05129)
  - Paper: [GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games](https://arxiv.org/abs/2612.05164) [![GitHub Repo stars](https://img.shields.io/github/stars/xrose3159/GameStation)](https://github.com/xrose3159/GameStation)
  - Paper: [REMAIN: Remembering Past the Context in Streaming Egocentric Video](https://arxiv.org/abs/2612.05562)
  - Paper: [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645)
  - Paper: [NetHack+: A Configurable Environment for Long-Horizon Agent Research](https://arxiv.org/abs/2612.06161) [![GitHub Repo stars](https://img.shields.io/github/stars/liujonathan24/NetHack-hub)](https://github.com/liujonathan24/NetHack-hub)
  - Paper: [Agent Memory Scaling Laws for Verified Trainium Kernel Generation](https://arxiv.org/abs/2612.04978)

- **[2026.12.02]**
  - Paper: [LinearSpec: Drafting from the Target's Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models](https://arxiv.org/abs/2612.02985)
  - Paper: [DLA: Decomposed Latent Attention for Looped Language Models](https://arxiv.org/abs/2612.02990)
  - Paper: [Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error](https://arxiv.org/abs/2612.03029)
  - Paper: [Linear Attention Has Superlinear Capacity](https://arxiv.org/abs/2612.03155)
  - Paper: [Far, Not Just Long: What Limits Long-Context Speculative Decoding](https://arxiv.org/abs/2612.03576)
  - Paper: [Recurloop Transformer: Superposition Across Depth and Tokens](https://arxiv.org/abs/2612.03907) [![GitHub Repo stars](https://img.shields.io/github/stars/zgcagi/Recurloop)](https://github.com/zgcagi/Recurloop)
  - Paper: [Unwrite: Deleting Records from Linear Attention Memory without Replay](https://arxiv.org/abs/2612.04321) [![GitHub Repo stars](https://img.shields.io/github/stars/yihao-qiao/Unwrite)](https://github.com/yihao-qiao/Unwrite) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://yihao-qiao.github.io/Unwrite)
  - Paper: [Lightning Context Parallel](https://arxiv.org/abs/2612.04363) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://a-r-r-o-w.github.io/lightning-context-parallel/)
  - Paper: [Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models](https://arxiv.org/abs/2612.04683)
  - Paper: [RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366)
  - Paper: [LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning](https://arxiv.org/abs/2612.03534) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://jwbkim.github.io/longcontextvla/)
  - Paper: [Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](https://arxiv.org/abs/2612.03541)
  - Paper: [LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training](https://arxiv.org/abs/2612.03679) [![GitHub Repo stars](https://img.shields.io/github/stars/dltmddbs100/LEAN)](https://github.com/dltmddbs100/LEAN)
  - Paper: [DUNE: Keeping Derived Memories Consistent with Changing Facts](https://arxiv.org/abs/2612.03740)
  - Paper: [StratEdit: Curbing Overthinking Across 8B-550B LLMs via <0.3% Static Weight Edits Without RL](https://arxiv.org/abs/2612.04220)
  - Paper: [ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.03336) [![GitHub Repo stars](https://img.shields.io/github/stars/LegoX/ProgramGen)](https://github.com/LegoX/ProgramGen) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://programgen-public-docs.pages.dev)
  - Paper: [Critical Sequence Length: A Note on How Document Structure Bounds Gradient-Noise Reduction](https://arxiv.org/abs/2612.03183) [![GitHub Repo stars](https://img.shields.io/github/stars/sol0invictus/nanoScaling)](https://github.com/sol0invictus/nanoScaling) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://www.sunnyguha.com/blog/critical-sequence-length/)

- **[2026.12.01]**
  - Paper: [Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt](https://arxiv.org/abs/2612.00909) [![GitHub Repo stars](https://img.shields.io/github/stars/hriday1231/agent-kv-eviction)](https://github.com/hriday1231/agent-kv-eviction)
  - Paper: [Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers](https://arxiv.org/abs/2612.00989)
  - Paper: [AttnEx: Sparse-Attention Indexing with Per-Layer Head Allocation and Streaming Top-k](https://arxiv.org/abs/2612.01233)
  - Paper: [How Do Recurrent and Attention Layers Divide Labor in Hybrid Language Models?](https://arxiv.org/abs/2612.01267) [![GitHub Repo stars](https://img.shields.io/github/stars/ckpassenger/hybrid-gdn-fla)](https://github.com/ckpassenger/hybrid-gdn-fla)
  - Paper: [Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization](https://arxiv.org/abs/2612.01389) [![GitHub Repo stars](https://img.shields.io/github/stars/intel-samples/AACL-2026-Greedy-Hadamard-Alignment-Quantization)](https://github.com/intel-samples/AACL-2026-Greedy-Hadamard-Alignment-Quantization)
  - Paper: [AlignKV: Exact Evidence Recovery via Future-Use Distillation and Block-Aligned KV Selection](https://arxiv.org/abs/2612.01782)
  - Paper: [Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation](https://arxiv.org/abs/2612.01823)
  - Paper: [PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention](https://arxiv.org/abs/2612.01902)
  - Paper: [SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference](https://arxiv.org/abs/2612.02036) [![GitHub Repo stars](https://img.shields.io/github/stars/Dao-AILab/sealkv-kv-quant-inference)](https://github.com/Dao-AILab/sealkv-kv-quant-inference)
  - Paper: [Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference](https://arxiv.org/abs/2612.02368)
  - Paper: [How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training](https://arxiv.org/abs/2612.00825) [![GitHub Repo stars](https://img.shields.io/github/stars/Yuchi017/soft-compression-new-knowledge)](https://github.com/Yuchi017/soft-compression-new-knowledge)
  - Paper: [From Dilution to Alignment: Understanding and Mitigating Long-Context Safety Degradation](https://arxiv.org/abs/2612.01078)
  - Paper: [Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents](https://arxiv.org/abs/2612.01681) [![GitHub Repo stars](https://img.shields.io/github/stars/XMUDeepLIT/Self-Context)](https://github.com/XMUDeepLIT/Self-Context) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://self-context.github.io)
  - Paper: [VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding](https://arxiv.org/abs/2612.01732)
  - Paper: [Remembering What Matters: Balanced Memory for Ultra-Long Streaming Videos](https://arxiv.org/abs/2612.02863)

- **[2026.11.30]**
  - Paper: [PrefixChain: Compact Prefix Caching for Hybrid LLMs](https://arxiv.org/abs/2611.40264)
  - Paper: [KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches](https://arxiv.org/abs/2611.40469)
  - Paper: [A Shared Future-Attention Direction in Key Space for KV Cache Eviction](https://arxiv.org/abs/2611.40486)
  - Paper: [Closing the Loop with Fixed-Point Self-Attention](https://arxiv.org/abs/2611.40535)
  - Paper: [Explaining Length Extrapolation Across Attention Architectures](https://arxiv.org/abs/2611.40623)
  - Paper: [IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving](https://arxiv.org/abs/2611.41127)
  - Paper: [Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models](https://arxiv.org/abs/2611.41720)
  - Paper: [Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](https://arxiv.org/abs/2611.41874) [![GitHub Repo stars](https://img.shields.io/github/stars/llmsforall/millie-runtime)](https://github.com/llmsforall/millie-runtime)
  - Paper: [LFM3 Technical Report](https://arxiv.org/abs/2612.00514) [![Static Badge](https://img.shields.io/badge/Model-blue)](https://huggingface.co/collections/LiquidAI/lfm3)
  - Paper: [Native Compressed Attention: Trainable Attention with Non-Uniform KV Compression](https://arxiv.org/abs/2612.00550)
  - Paper: [Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness](https://arxiv.org/abs/2611.40368) [![GitHub Repo stars](https://img.shields.io/github/stars/HJSang/git-harness)](https://github.com/HJSang/git-harness)
  - Paper: [StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://colezwhy.github.io/statestream-page/)
  - Paper: [EpiStream: Utility-Aware Temporal Abstraction for Dense-Action Streams](https://arxiv.org/abs/2611.40515) [![GitHub Repo stars](https://img.shields.io/github/stars/BryanTan0619/EpiStream)](https://github.com/BryanTan0619/EpiStream)
  - Paper: [When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift](https://arxiv.org/abs/2611.40585)
  - Paper: [JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces](https://arxiv.org/abs/2611.40844)
  - Paper: [LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant](https://arxiv.org/abs/2611.40933) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://mcg-nju.github.io/LiveCue)
  - Paper: [PRISM: A Personalized Dual-Memory Self-Evolving Framework](https://arxiv.org/abs/2611.41123)
  - Paper: [AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding](https://arxiv.org/abs/2611.41129)
  - Paper: [StreamDR: Benchmarking Deep Research on Streaming Video](https://arxiv.org/abs/2611.41405) [![GitHub Repo stars](https://img.shields.io/github/stars/DuowenC/StreamDR)](https://github.com/DuowenC/StreamDR)
  - Paper: [Programmatic Multimodal Memory: Learning to Read Long Videos with Code](https://arxiv.org/abs/2611.41408) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://shadow-weave.github.io/PMM/) [![GitHub Repo stars](https://img.shields.io/github/stars/Shadow-Weave/PMM)](https://github.com/Shadow-Weave/PMM)
  - Paper: [SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation](https://arxiv.org/abs/2611.41420) [![GitHub Repo stars](https://img.shields.io/github/stars/xxyQwQ/SuffiCE)](https://github.com/xxyQwQ/SuffiCE)
  - Paper: [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](https://arxiv.org/abs/2611.41580) [![GitHub Repo stars](https://img.shields.io/github/stars/jshmshijh/OmniMemBench)](https://github.com/jshmshijh/OmniMemBench) [![Static Badge](https://img.shields.io/badge/Data-blue)](https://huggingface.co/datasets/jshmsjh/OmniMemBench)
  - Paper: [FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work](https://arxiv.org/abs/2611.41685)
  - Paper: [EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://yfbacc.github.io/EvoMA/)
  - Paper: [ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression](https://arxiv.org/abs/2611.41446) [![GitHub Repo stars](https://img.shields.io/github/stars/KAIST-Visual-AI-Group/ReSQue)](https://github.com/KAIST-Visual-AI-Group/ReSQue) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://resque-streaming-kv.github.io/)
  - Paper: [Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory](https://arxiv.org/abs/2611.40926)

- **[2026.11.29]**
  - Paper: [NestMSQ: Nested Multi-State Quantization for Fast and Accurate LLM Prefill and Decoding](https://arxiv.org/abs/2611.39201)
  - Paper: [MoTA: Moment-Tilted Attention for Looped Transformers](https://arxiv.org/abs/2611.39477)
  - Paper: [SplitVerify: CPU-GPU Speculative Verification for Exact Long-Context Decoding](https://arxiv.org/abs/2611.39543)
  - Paper: [Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents](https://arxiv.org/abs/2611.39694) [![GitHub Repo stars](https://img.shields.io/github/stars/ddshif/TALA)](https://github.com/ddshif/TALA)
  - Paper: [HBFWeave: Coordinating DRAM and High Bandwidth Flash for Sparse LLM Inference](https://arxiv.org/abs/2611.39751)
  - Paper: [SparseWafer: Fast Dynamic Sparse Prefill on a Wafer-Scale Accelerator](https://arxiv.org/abs/2611.39931)
  - Paper: [Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2611.40037) [![GitHub Repo stars](https://img.shields.io/github/stars/whucs21Mzy/loopahead)](https://github.com/whucs21Mzy/loopahead)
  - Paper: [BiFocal: Self-Evolving Local-Global Memory Agents for Long-Video Reasoning](https://arxiv.org/abs/2611.39242)
  - Paper: [SCROLL: Lightweight Visual Indexing for On-Demand Evidence Exploration for Streaming Video Understanding](https://arxiv.org/abs/2611.39323)
  - Paper: [Think Before Watching: Planning to Select Frames for Video Understanding](https://arxiv.org/abs/2611.39331)
  - Paper: [You Don't Need Long Context, You Need the Record](https://arxiv.org/abs/2611.39334)
  - Paper: [Omni-modal Compression can be Surprisingly Simple](https://arxiv.org/abs/2611.39519) [![GitHub Repo stars](https://img.shields.io/github/stars/jerryliang24/Simple-Omni-Compression)](https://github.com/jerryliang24/Simple-Omni-Compression) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://jerryliang24.github.io/SOC/)
  - Paper: [Video models are in-context learners](https://arxiv.org/abs/2611.40122) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://video-in-context-learning.github.io)

- **[2026.11.28]**
  - Paper: [Direct access attention: associative recall at a fraction of the compute of softmax, linear attention and state-space models](https://arxiv.org/abs/2611.38402)
  - Paper: [Joint KV-Cache and Recurrent-State Quantization in Hybrid Linear-Attention LLMs](https://arxiv.org/abs/2611.38968) [![GitHub Repo stars](https://img.shields.io/github/stars/skytinstone/hybridquant)](https://github.com/skytinstone/hybridquant)
  - Paper: [ZenMargin: Margin-Refined Two-Limb FP4 Attention for Long-Context Language Models](https://arxiv.org/abs/2611.39144) [![GitHub Repo stars](https://img.shields.io/github/stars/wrencanfly/ZenMargin)](https://github.com/wrencanfly/ZenMargin)
  - Paper: [WM-Bench: A Diagnostic Benchmark for Working Memory in Egocentric Visual Assistants](https://arxiv.org/abs/2611.38397)
  - Paper: [ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies](https://arxiv.org/abs/2611.38435)
  - Paper: [StreamDLM: Streaming Video Understanding with Diffusion Large Language Model](https://arxiv.org/abs/2611.38688) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://streamdlm.github.io/)
  - Paper: [ReViM: Rethinking the Memory Lifecycle through Associative Memory and Experience Learning for Agentic Long Video Understanding](https://arxiv.org/abs/2611.38744)

- **[2026.11.27]**
  - Paper: [WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs](https://arxiv.org/abs/2611.36893)
  - Paper: [SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services](https://arxiv.org/abs/2611.37527)
  - Paper: [Rectifying Latent Dynamics inside Looped Transformers](https://arxiv.org/abs/2611.37814)
  - Paper: [Native Position Reindexing for Sparse Attention](https://arxiv.org/abs/2611.37952) [![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/RiRoPE)](https://github.com/Tencent-Hunyuan/RiRoPE)
  - Paper: [TesseraKV: KV Paging via Co-retrieval](https://arxiv.org/abs/2611.38220)
  - Paper: [Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting](https://arxiv.org/abs/2611.38273)
  - Paper: [Sparse Attention with Entropy-Triggered KV Refresh](https://arxiv.org/abs/2611.38285)
  - Paper: [Write, Return, Reserve: KV Memory for Multi-User CPU LLM Servers under a Memory Budget](https://arxiv.org/abs/2612.02487)
  - Paper: [Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen](https://arxiv.org/abs/2611.36988)
  - Paper: [Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments](https://arxiv.org/abs/2611.37136)
  - Paper: [MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization](https://arxiv.org/abs/2611.37442)
  - Paper: [PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos](https://arxiv.org/abs/2611.37686) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](http://prep.insait.ai)
  - Paper: [Native Scalable Memory Models with Transformers](https://arxiv.org/abs/2611.37432) [![GitHub Repo stars](https://img.shields.io/github/stars/hustvl/MeT)](https://github.com/hustvl/MeT) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://hustvl.github.io/MeT)
  - Paper: [ICL-R: Reconstructing the Computational Effects of Demonstrations for Implicit Multimodal In-Context Learning](https://arxiv.org/abs/2611.37031)

- **[2026.11.26]**
  - Paper: [SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches](https://arxiv.org/abs/2611.35534)
  - Paper: [Large Learning Rates Impair Length Generalization](https://arxiv.org/abs/2611.35584)
  - Paper: [RebaseKV: Hiding Prefill Latency in Multi-Agent LLMs via Optimistic Cache Alignment](https://arxiv.org/abs/2611.35764)
  - Paper: [A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal](https://arxiv.org/abs/2611.36044)
  - Paper: [cuDNN Linear Attention: Optimized Mamba-2, GDN, GDP, KDA, and GDN-2 Kernels for NVIDIA GPUs](https://arxiv.org/abs/2611.36424)
  - Paper: [Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals](https://arxiv.org/abs/2611.36567)
  - Paper: [Dovetail: Enabling FP4 KV Cache for Efficient LLM Serving on FP8-Capable GPUs](https://arxiv.org/abs/2612.04377)
  - Paper: [VideoDispatch: Global Planning and Local Searching for Long Video Understanding](https://arxiv.org/abs/2611.35368)
  - Paper: [Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs](https://arxiv.org/abs/2611.35456) [![GitHub Repo stars](https://img.shields.io/github/stars/armenjeddi/memryoshka)](https://github.com/armenjeddi/memryoshka)
  - Paper: [VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding](https://arxiv.org/abs/2611.35465) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://wywywang.github.io/VideoNPC-demo)
  - Paper: [LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control](https://arxiv.org/abs/2611.35645)
  - Paper: [TIMA: Test-Time Internalization for Agentic Memory](https://arxiv.org/abs/2611.35707)
  - Paper: [Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training](https://arxiv.org/abs/2611.35793) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://mem-ttt.github.io/)
  - Paper: [StreamWeave: Curating Multi-Timescale Visual Evidence for Streaming Video Understanding](https://arxiv.org/abs/2611.35833)
  - Paper: [PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution](https://arxiv.org/abs/2611.36134)
  - Paper: [Beyond Heuristics: Learning to Compress Visual Tokens for Video Large Language Models](https://arxiv.org/abs/2611.36139) [![GitHub Repo stars](https://img.shields.io/github/stars/xiaozhang79/COMPACT)](https://github.com/xiaozhang79/COMPACT)
  - Paper: [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401) [![GitHub Repo stars](https://img.shields.io/github/stars/Radmo3/memgate)](https://github.com/Radmo3/memgate)
  - Paper: [Remembering with Foresight: Pseudo-Query Guided Memory for Streaming Video Understanding](https://arxiv.org/abs/2611.36475)
  - Paper: [MMPact: Autonomous Multimodal Context Compaction for LLM Agents](https://arxiv.org/abs/2611.36644) [![GitHub Repo stars](https://img.shields.io/github/stars/UCSB-NLP-Chang/MMPact)](https://github.com/UCSB-NLP-Chang/MMPact)
  - Paper: [MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](https://arxiv.org/abs/2611.36706) [![GitHub Repo stars](https://img.shields.io/github/stars/Litong-Liu/MemRSI)](https://github.com/Litong-Liu/MemRSI)

- **[2026.11.25]**
  - Paper: [State Space Attention: Learning Context-Dependent Memory Retention](https://arxiv.org/abs/2611.33625) [![GitHub Repo stars](https://img.shields.io/github/stars/Ege-Cakar/State-Space-Attention)](https://github.com/Ege-Cakar/State-Space-Attention)
  - Paper: [Read Before You Use: Improving Visual Memory Utilization in Vision-Language Models](https://arxiv.org/abs/2611.33687)
  - Paper: [Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://nvlabs.github.io/LongLive/Agentic-LongLive/)
  - Paper: [DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity](https://arxiv.org/abs/2611.34776)
  - Paper: [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://arxiv.org/abs/2611.34232)
  - Paper: [EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams](https://arxiv.org/abs/2611.34400)

- **[2026.11.24]**
  - Paper: [Factorized Context Attention: From Emulated to Native Grid Probing](https://arxiv.org/abs/2611.32423) [![GitHub Repo stars](https://img.shields.io/github/stars/mohammad2012191/FCA)](https://github.com/mohammad2012191/FCA)
  - Paper: [Integral DeltaNet: Improved Linear Attention with Adaptive Memory Integration](https://arxiv.org/abs/2611.32063)
  - Paper: [Eliciting the Recall Capacity of Linear Attention](https://arxiv.org/abs/2611.32969)
  - Paper: [One Token, Many Lessons: Sliding-Window Attention within Gated Delta Networks](https://arxiv.org/abs/2611.33257)
  - Paper: [Norn: Context-Length-Aware Optimization of Weight and KV Cache Placement for Offloaded LLM Inference](https://arxiv.org/abs/2611.32295)
  - Paper: [LoomKV: Lossless KV Cache Compression from GPU Memory to SSD for LLM Serving](https://arxiv.org/abs/2611.32954)
  - Paper: [Leto: Utility-Centric Agent Memory](https://arxiv.org/abs/2611.33005)
  - Paper: [Searching Ultra-Long Videos with Decision Models](https://arxiv.org/abs/2611.33368) [![GitHub Repo stars](https://img.shields.io/github/stars/CeeZh/DeLoVi)](https://github.com/CeeZh/DeLoVi)
  - Paper: [TESS: Query-Guided Temporal Event-Structured Frame Selection for Long-Video Understanding](https://arxiv.org/abs/2611.32410)
  - Paper: [Cheap Memory Costs Future Compute: Co-Designing Persistent KV and GPU Execution for Efficient Streaming Video Diffusion](https://arxiv.org/abs/2611.31892)
  - Paper: [When Exact Token Importance Is Not Enough: Limits of Top-K Selection in LLM Attention](https://arxiv.org/abs/2611.32324)

- **[2026.11.23]**
  - Paper: [Near-Far Attention: Region-Aware Sparse Retrieval for Long-Context LLM Decoding](https://arxiv.org/abs/2611.30554)
  - Paper: [Fast 4-bit KV-Cache Decoding on Hopper GPUs: Why Existing Kernels Are Slow and How to Fix Them](https://arxiv.org/abs/2611.30027) [![GitHub Repo stars](https://img.shields.io/github/stars/thomaszhang2661/kv4-hopper)](https://github.com/thomaszhang2661/kv4-hopper)
  - Paper: [LiveLoRA: Exact KV Cache Migration Across LoRA Updates for LLM Agents](https://arxiv.org/abs/2611.31105)
  - Paper: [Post-Training Agents for Long-Document Reasoning](https://arxiv.org/abs/2611.30090)
  - Paper: [Structure-Exploiting Hierarchical Retrieval for Long Narrative Documents: A Precision-Oriented Alternative to Learned Abstraction Trees](https://arxiv.org/abs/2611.29966)
  - Paper: [Retrieval-Augmented Generation in the Agentic Era: Tradition, Present, and Prospect](https://arxiv.org/abs/2611.30181)
  - Paper: [DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents](https://arxiv.org/abs/2611.30412)
  - Paper: [When Does Optical Context Compression Pay Off? A Decode-Aware Cost Analysis of Reasoning VLMs](https://arxiv.org/abs/2611.30130)
  - Paper: [Wavefront: Low-Rank Drafting with Parallel Causal Refinement for Speculative Decoding](https://arxiv.org/abs/2611.31638)
  - Paper: [PackLoop: Row-Packed Self-Speculative Decoding for Looped Language Models under Concurrency](https://arxiv.org/abs/2611.30205)
  - Paper: [ANOR: Scaling Sparse Attention with a GPU-PNM Computing Hierarchy](https://arxiv.org/abs/2611.30417)
  - Paper: [OWE-Bench: A long-horizon benchmark for measuring real-world engineering](https://arxiv.org/abs/2611.30017) [![GitHub Repo stars](https://img.shields.io/github/stars/Mercor-Intelligence/OpenWorldEngineer)](https://github.com/Mercor-Intelligence/OpenWorldEngineer)

- **[2026.11.22]**
  - Paper: [QASparse: Query-Adaptive Sparse Attention with Tailored Budgets and Tokens](https://arxiv.org/abs/2611.29280)
  - Paper: [Gossamer: A Utility-Driven Architecture for Constant-Budget KV Cache Compression in Reasoning LLMs](https://arxiv.org/abs/2611.29497)
  - Paper: [Position-Skipped Distillation of Sparse-Attention Indexers: Train Short, Serve Long](https://arxiv.org/abs/2611.29664)

- **[2026.11.21]**
  - Paper: [DisSparse: Pipelined Top-$p$ Sparse Attention for Long-Context LLM Serving](https://arxiv.org/abs/2611.28522) [![GitHub Repo stars](https://img.shields.io/github/stars/nnurlan008/DisSparse)](https://github.com/nnurlan008/DisSparse)
  - Paper: [NoHairCache: Calibrate-Once KV Cache Eviction with One Power-Law Exponent](https://arxiv.org/abs/2611.29006)
  - Paper: [IndexerStage: Staging Indexer-K across Memory Tiers for Sparse-Attention LLM Serving](https://arxiv.org/abs/2611.28625)
  - Paper: [Make Position Uninformative: Exchangeable Self-Distillation Flattens the Lost-in-the-Middle Curve](https://arxiv.org/abs/2611.28638)
  - Paper: [LoopSeek: Decoupling System One Search from System Two Answering for Long Video Understanding](https://arxiv.org/abs/2611.28635)

- **[2026.11.20]**
  - Paper: [LongCat Recall Sparse Attention: Co-Designing Key Organization and Retrieval for Long-Context Inference](https://arxiv.org/abs/2611.27233)
  - Paper: [RefineKV: Query-Adaptive KV Cache Compression via Attention-Error Bounds](https://arxiv.org/abs/2611.28171)
  - Paper: [MemOnce: A Scalable Memory Architecture for Large Language Models](https://arxiv.org/abs/2611.27973) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://clare-nie.github.io/MemOnce)
  - Paper: [Turnout: Adaptive Attention Switching for Efficient Reasoning](https://arxiv.org/abs/2611.27500)
  - Paper: [VideoJSON: A Minimal Harness Beats Purpose-Built Memory for Ultra-Long Video Understanding](https://arxiv.org/abs/2611.28167)
  - Paper: [VMSA: Video Memory Skill Agent for Long Video Understanding](https://arxiv.org/abs/2611.27381)
  - Paper: [MoHA: Model-Conditioned Harness Adaptation for Long-Video Agents](https://arxiv.org/abs/2611.27646) [![GitHub Repo stars](https://img.shields.io/github/stars/roverx12345/MoHA)](https://github.com/roverx12345/MoHA)
  - Paper: [Contexture: Runtime Context Eviction for High-Throughput Agent Serving](https://arxiv.org/abs/2611.26980)
  - Paper: [Degradation of Language Models under Controlled Load: Synchronization, Rule Execution and Misfires on the Background](https://arxiv.org/abs/2611.27404) [![GitHub Repo stars](https://img.shields.io/github/stars/kutomanovhennadii/instruction-capacity)](https://github.com/kutomanovhennadii/instruction-capacity)

- **[2026.11.19]**
  - Paper: [DTS: Delta-Based Tile Scoring for Efficient Long-Context Sparse Attention](https://arxiv.org/abs/2611.25938)
  - Paper: [HiSA: Sparsifying the Hidden Dimension of RoPE Attention in LLMs](https://arxiv.org/abs/2611.26363) [![GitHub Repo stars](https://img.shields.io/github/stars/ambroise-b/hisa)](https://github.com/ambroise-b/hisa)
  - Paper: [Aggron: Aggressive Compression of Agentic KV Caches during Head-of-Line Stalls in the Request Queue](https://arxiv.org/abs/2611.26435)
  - Paper: [AscMLA: Unlocking FP4 Efficiency for Long-Context MLA Decoding through Asymmetric Scaling](https://arxiv.org/abs/2611.26106)
  - Paper: [FrontierReplay: Split-Free Exact Prefix Caching for Hybrid Language Models](https://arxiv.org/abs/2611.26020)
  - Paper: [Fold the Loop: Decoding-Time KV Memory for Looped Vision-Language Models](https://arxiv.org/abs/2611.25369)
  - Paper: [ChronoDossier: Long-Form Personas as Temporal Memory Representations](https://arxiv.org/abs/2611.25407)
  - Paper: [MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management](https://arxiv.org/abs/2611.26427) [![GitHub Repo stars](https://img.shields.io/github/stars/xuyang-liu16/MemFolder)](https://github.com/xuyang-liu16/MemFolder)
  - Paper: [Query-Aware vs. Query-Agnostic Training-Free Video Token Pruning in Multimodal LLMs](https://arxiv.org/abs/2611.25537)
  - Paper: [NariQ: Sub-3-Bit Quantization for Long-Horizon Agentic Tasks](https://arxiv.org/abs/2611.26157) [![GitHub Repo stars](https://img.shields.io/github/stars/nari-labs/nari-llama.cpp)](https://github.com/nari-labs/nari-llama.cpp)
  - Paper: [ForeSeek: Foresight-Driven Reasoning for Long-Form Video Understanding](https://arxiv.org/abs/2611.26024) [![GitHub Repo stars](https://img.shields.io/github/stars/harry0021/ForeSeek)](https://github.com/harry0021/ForeSeek)
  - Paper: [EvoMem: Self-Evolving Skills for Time-Aware Long Video Memory Agents](https://arxiv.org/abs/2611.25889)
  - Paper: [Perceive Once, Escalate on Demand: Handing Off Visual KV Memory from Small to Large VLMs](https://arxiv.org/abs/2611.26902)
  - Paper: [Accelerating Mixture of Block Attention via Dynamic Routing, KV-Centric Execution and Runtime Pipelining](https://arxiv.org/abs/2611.26268)
  - Paper: [EgoWitness: Benchmarking Instance-Level Spatial Memory and Reasoning in Egocentric Video Streams](https://arxiv.org/abs/2611.25849) [![GitHub Repo stars](https://img.shields.io/github/stars/egowitness/EgoWitness)](https://github.com/egowitness/EgoWitness) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://egowitness.github.io/)
  - Paper: [Beam Model Technical Report](https://arxiv.org/abs/2611.26358)

- **[2026.11.18]**
  - Paper: [Toaster: Nonlinear Memory from Cascaded Linear Memories and Target Propagation](https://arxiv.org/abs/2611.23648)
  - Paper: [Twindex: Index Cache Offloading with Coarse-to-Fine Selection for Long-Context Sparse-Attention Serving](https://arxiv.org/abs/2611.25078)
  - Paper: [On-Policy Morphing into Hybrid Attention Models](https://arxiv.org/abs/2611.24809)
  - Paper: [Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents](https://arxiv.org/abs/2611.25123)
  - Paper: [Do VLMs Need to Keep Looking at Long Videos? Write It Down, Then Look Away](https://arxiv.org/abs/2611.24259)
  - Paper: [NullTok: empirical-null token selection for training-free long video understanding](https://arxiv.org/abs/2611.23881) [![GitHub Repo stars](https://img.shields.io/github/stars/potato-kitty/NullTok)](https://github.com/potato-kitty/NullTok)
  - Paper: [Semantic Context Handoff with On-Demand Evidence for Long-Horizon Agents](https://arxiv.org/abs/2611.24357)
  - Paper: [LoopCache: Accelerating Long-Context Self-Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2611.24301)
  - Paper: [BitPrefill: W1.58A4 Tensor-Core Acceleration for Compute-Bound LLM Prefill](https://arxiv.org/abs/2611.26657)
  - Paper: [Measuring and Charging for Retained Context in Long-Context LLM Services](https://arxiv.org/abs/2611.24071)

- **[2026.11.17]**
  - Paper: [Storing the Gemma 4 K=V Cache Once: Exact Global-KV Memory Savings in a Paged Serving Engine with Unchanged Attention Kernels](https://arxiv.org/abs/2611.23035) [![GitHub Repo stars](https://img.shields.io/github/stars/Kushagrabainsla/gemma4-compact-kv)](https://github.com/Kushagrabainsla/gemma4-compact-kv)
  - Paper: [EvoDisco: Strategy Discovery for Evolving Agent Memory](https://arxiv.org/abs/2611.22102)
  - Paper: [ARISE: Practical Self-Evolving Memory for Accurate and Cost-Efficient Enterprise Agents](https://arxiv.org/abs/2611.23588)
  - Paper: [StitchRAG: Constructing Compact and Evidence-Preserving Contexts for RAG with Diffusion-Based Stitching](https://arxiv.org/abs/2611.22766)
  - Paper: [VTree: Question-Driven Growth of Hierarchical Memory for Agentic Long-Video Understanding](https://arxiv.org/abs/2611.28093)
  - Paper: [FrameRouter: Frame Budget Routing for Long-Video Understanding on Video-MME-v2 and Beyond](https://arxiv.org/abs/2611.23055) [![GitHub Repo stars](https://img.shields.io/github/stars/bingjunluo/FrameRouter)](https://github.com/bingjunluo/FrameRouter)
  - Paper: [CrossEnv: Synthesizing Verifiable Cross-Environment Tasks for Long-Horizon Agent Training](https://arxiv.org/abs/2611.22777)
  - Paper: [Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness](https://arxiv.org/abs/2611.23346)
  - Paper: [DexAttention: Distributed Sparse Attention through Rapid Online Planning and Persistent GPU Execution](https://arxiv.org/abs/2611.23512) [![GitHub Repo stars](https://img.shields.io/github/stars/CsRic/DexAttention)](https://github.com/CsRic/DexAttention)
  - Paper: [XM-Sparse: High-Throughput Sparse-Attention LLM Serving over Scale-up Memory Pools](https://arxiv.org/abs/2611.22280)
  - Paper: [NexSight: Verifiable Tasks for Fine-Grained Agentic Long-Video Understanding](https://arxiv.org/abs/2611.22790)
  - Paper: [Long-Context Generation Is a Sampling Problem (When You Turn Up the Heat)](https://arxiv.org/abs/2611.22148)
  - Paper: [BOS Summary: The First Token Matters](https://arxiv.org/abs/2611.23508)

- **[2026.11.16]**
  - Paper: [Lost in a Few Heads: Diagnosing and Repairing Block Selection in Sparse Attention](https://arxiv.org/abs/2611.21917) [![GitHub Repo stars](https://img.shields.io/github/stars/zhangwenhe1007/blind-attention-heads)](https://github.com/zhangwenhe1007/blind-attention-heads)
  - Paper: [Global Importance Estimation for KV Cache Eviction](https://arxiv.org/abs/2611.24969)
  - Paper: [MiSTiQ: MicroScaling Trellis Quantization for Extreme KV Cache Compression](https://arxiv.org/abs/2611.21216)
  - Paper: [GaugeRoPE: RoPE-Compatible Executable Latent Attention](https://arxiv.org/abs/2611.20524)
  - Paper: [KV-LTM: Persistent Per-Session KV Caches as Long-Term Memory for Personal Assistants](https://arxiv.org/abs/2611.21998)
  - Paper: [Instant Weight-Space Consolidation for Long-Term Memory in LLMs](https://arxiv.org/abs/2611.20759)
  - Paper: [MovieRoll: A Systematic Framework for Rolling Out Long-Form Videos](https://arxiv.org/abs/2611.21339)
  - Paper: [From Repositories to Training Environments: Scaling Long-Horizon Coding Agents with Environment Evolution Loop](https://arxiv.org/abs/2611.21152)

- **[2026.11.15]**
  - Paper: [EfficientSkill: Learning Skills for Token-Efficient Multi-Turn Agents](https://arxiv.org/abs/2611.19823)
  - Paper: [Making Preemption Productive in Long-Output LLM Serving](https://arxiv.org/abs/2611.20106)
  - Paper: [HEAMS: Holistic Evaluation of Agent Memory Systems](https://arxiv.org/abs/2611.20144) [![GitHub Repo stars](https://img.shields.io/github/stars/milatechtransfer/heams)](https://github.com/milatechtransfer/heams)

- **[2026.11.14]**
  - Paper: [KaleidoKV: Rearranging Evidence for Efficient KV Cache Reuse in Offline RAG Inference](https://arxiv.org/abs/2611.19253)
  - Paper: [SMELL: Sparsity-aware Memory Efficient Federated Fine-tuning for Long-context LLMs](https://arxiv.org/abs/2611.19349)
  - Paper: [Read Boundaries in Agent Memory: Consistency, Completeness, and Repair](https://arxiv.org/abs/2611.19264)

- **[2026.11.13]**
  - Paper: [Bilateral Log-Linear Attention](https://arxiv.org/abs/2611.18974)
  - Paper: [NVFP4-MLA: Unified FP4 KV-Cache Storage and Attention Computation for Multi-Head Latent Attention](https://arxiv.org/abs/2611.18972)
  - Paper: [CarryOn: Learning What to Keep in Context for Long-Horizon LLM Agents](https://arxiv.org/abs/2611.17808)
  - Paper: [DoubleTake: Focused Verification of Visual Evidence for Long-Document Understanding](https://arxiv.org/abs/2611.17853)
  - Paper: [LMEG-Doc: Layout-Grounded Multi-View Evidence Graphs for Multimodal Long-Document Retrieval](https://arxiv.org/abs/2611.18901)
  - Paper: [Co-Sight Harness: Externalized Control Assets and Deterministic Enforcement for Long-Horizon Business Agents](https://arxiv.org/abs/2611.17696) [![GitHub Repo stars](https://img.shields.io/github/stars/ZTE-AICloud/Co-Sight)](https://github.com/ZTE-AICloud/Co-Sight)
  - Paper: [Callo: Serving Cache-Miss Requests with Speculative Decoding on Invalidated KV under Prefill-Decode Disaggregation](https://arxiv.org/abs/2611.18459)
  - Paper: [OutfitterBench: Evaluating LLM Agents on Long-Horizon Resource Allocation and Commitment Coordination](https://arxiv.org/abs/2611.17933) [![GitHub Repo stars](https://img.shields.io/github/stars/adminblackjack/OutfitterBench)](https://github.com/adminblackjack/OutfitterBench)

- **[2026.11.11]**
  - Paper: [Read Once, Answer Many: Parallel Prompting for Shared-Context LLM Inference](https://arxiv.org/abs/2611.15130) [![GitHub Repo stars](https://img.shields.io/github/stars/jlab-nlp/parallel-prompting)](https://github.com/jlab-nlp/parallel-prompting) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://jlab-nlp.github.io/parallel-prompting/)
  - Paper: [Mask-Pattern Position Augmentation: Training-Free Long-Context Extrapolation for Diffusion LLMs](https://arxiv.org/abs/2611.15029)
  - Paper: [MIGRO: A Decoupled and Portable Long-Term Memory System for Language Models](https://arxiv.org/abs/2611.15315) [![GitHub Repo stars](https://img.shields.io/github/stars/zOUMINGXI/MIGRO)](https://github.com/zOUMINGXI/MIGRO)
  - Paper: [Recompute or Restore? Host-Tier KV for Multi-Model Agent Workflows on a Static-Graph NPU Serving Stack](https://arxiv.org/abs/2611.15126)
  - Paper: [Keep Images in Sight: Visual Position Re-Anchoring for Long-Context MLLMs](https://arxiv.org/abs/2611.15100)

- **[2026.11.10]**
  - Paper: [OpticalRAG: Pixel-Space Compression for Token-Efficient Retrieval-Augmented Generation](https://arxiv.org/abs/2611.13675) [![GitHub Repo stars](https://img.shields.io/github/stars/brighterr/OpticalRAG)](https://github.com/brighterr/OpticalRAG)
  - Paper: [Can KV Cache Be Reused Across Model Updates? A DeepSeek-V4-Flash Case Study](https://arxiv.org/abs/2611.14051)
  - Paper: [Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving](https://arxiv.org/abs/2611.13412)
  - Paper: [Coding Agent Memory Post-Training II: Unlocking the Memory Potential of Pre-trained File Operations for Long-Horizon Tasks via On-Policy Distillation](https://arxiv.org/abs/2611.14009)
  - Paper: [When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents](https://arxiv.org/abs/2611.14326)

- **[2026.11.09]**
  - Paper: [Looping Deeper Without Growing the KV Cache: Recurrent Depth for Causal Encoder-Decoders](https://arxiv.org/abs/2611.13378)
  - Paper: [Evolving Infra: Agent-Adaptive LLM Serving at Scale](https://arxiv.org/abs/2611.12304)
  - Paper: [Infrathon: Benchmarking Language Agents for Real-World, Long-Horizon AI Infra Optimization](https://arxiv.org/abs/2611.11995)

- **[2026.11.08]**
  - Paper: [Verify Before You Fetch: Reliable KV Cache Compression for LLM Inference](https://arxiv.org/abs/2611.11319) [![GitHub Repo stars](https://img.shields.io/github/stars/epsilon-prime/verifiedKV)](https://github.com/epsilon-prime/verifiedKV)
  - Paper: [UTOPI: Efficient Egocentric Long-Video Understanding in AR via User-Guided Token Pre-Compression](https://arxiv.org/abs/2611.11562)
  - Paper: [THEATRON: A Benchmark for Evaluating Persona Persistence in Long-Horizon LLM Decision-Making](https://arxiv.org/abs/2611.11487) [![GitHub Repo stars](https://img.shields.io/github/stars/yuyan12138/theatron)](https://github.com/yuyan12138/theatron)

- **[2026.11.07]**
  - Paper: [Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction](https://arxiv.org/abs/2611.10439)
  - Paper: [Coverage-Verified Sparse Attention: Closed-Loop Quality Control for Long-Context LLM Decoding](https://arxiv.org/abs/2611.10634)
  - Paper: [LongCapHarness: Capability-Guided Auto-Harnessing for Long-Context Reasoning](https://arxiv.org/abs/2611.10463)

- **[2026.11.06]**
  - Paper: [PACE: Keeping the Right Tokens in the KV Cache Is Not Enough for Long-Horizon LLM Agents](https://arxiv.org/abs/2611.10240)
  - Paper: [BitDecoding-FP4: Native FP4 KV Cache Decoding via Algorithm-System Co-Design](https://arxiv.org/abs/2611.09825) [![GitHub Repo stars](https://img.shields.io/github/stars/OpenBitSys/BitDecoding-FP4)](https://github.com/OpenBitSys/BitDecoding-FP4)
  - Paper: [FOSCAR: Accelerating Decode Attention over 2- and 4-Bit KV Caches through Affine Folding](https://arxiv.org/abs/2611.09722) [![GitHub Repo stars](https://img.shields.io/github/stars/FutureMLS-Lab/FOSCAR)](https://github.com/FutureMLS-Lab/FOSCAR)
  - Paper: [DARIC: A Position-Independent KV Cache Reuse System with Distribution-Aware Recomputation](https://arxiv.org/abs/2611.09109) [![GitHub Repo stars](https://img.shields.io/github/stars/Lenovo-ICI/DARIC)](https://github.com/Lenovo-ICI/DARIC)
  - Paper: [Query-Guided RoPE Modulation for Lost-in-the-Middle Mitigation in Long-Context LLMs](https://arxiv.org/abs/2611.09554) [![GitHub Repo stars](https://img.shields.io/github/stars/iZHpy/QGPM)](https://github.com/iZHpy/QGPM)

- **[2026.11.05]**
  - Paper: [Muir: Linear Attention with Sensitivity-Allocated Gating and Matched-Filter Readout](https://arxiv.org/abs/2611.08376)
  - Paper: [FlashOffloading: Low-Latency KV Cache Offloading for Long-Context LLM Serving](https://arxiv.org/abs/2611.07542)
  - Paper: [ConvPE: Convolutional Position Embedding Improves Transformers](https://arxiv.org/abs/2611.07749) [![GitHub Repo stars](https://img.shields.io/github/stars/wzhagi/convpe)](https://github.com/wzhagi/convpe)
  - Paper: [AttnSR: Attention Step Reward for Long-Horizon Agentic RL](https://arxiv.org/abs/2611.07932) [![GitHub Repo stars](https://img.shields.io/github/stars/fairyshine/AttnSR)](https://github.com/fairyshine/AttnSR)
  - Paper: [AutoCompress: Automated Hardware-Guided Model Compression](https://arxiv.org/abs/2611.08290)
  - Paper: [ZYFA: Speed and Accuracy of FP8 FlashAttention on AMD CDNA4](https://arxiv.org/abs/2611.07496) [![GitHub Repo stars](https://img.shields.io/github/stars/Zyphra/zyfa)](https://github.com/Zyphra/zyfa)

- **[2026.11.04]**
  - Paper: [Recursive Sparse Attention: Million-Token Length Extrapolation at Logarithmic Cost](https://arxiv.org/abs/2611.07232)
  - Paper: [EchoKV: Self-Corrective KV Cache Eviction via Iterative Query Feedback](https://arxiv.org/abs/2611.05903)
  - Paper: [LowRAM: Low-Rank Keys and Amortised Values for Composable KV Cache Compression at Test-Time](https://arxiv.org/abs/2611.07025)
  - Paper: [Does Context Compression Preserve Refusal Alignment?](https://arxiv.org/abs/2611.06380)
  - Paper: [Tools Need Not Speak in Text: Latent Context Compression for Agents](https://arxiv.org/abs/2611.06500) [![GitHub Repo stars](https://img.shields.io/github/stars/THU-Agent/Coca-cola)](https://github.com/THU-Agent/Coca-cola)
  - Paper: [TileQuant: Tile as the Precision-Allocation Unit for LLM Mixed-Precision Post-Training Quantization](https://arxiv.org/abs/2611.07217) [![GitHub Repo stars](https://img.shields.io/github/stars/HanzhiZhang-Ulrica/TileQuant)](https://github.com/HanzhiZhang-Ulrica/TileQuant)
  - Paper: [What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?](https://arxiv.org/abs/2611.06483) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://rethinking-agentic-rl.github.io/)
  - Paper: [Accelerating Long-Context Decoding in Large-Scale Hybrid LLMs Without Retraining](https://arxiv.org/abs/2611.06133)
  - Paper: [LongBanana: An Expert-Verified Benchmark for Long-Context Multi-Reference Image Synthesis](https://arxiv.org/abs/2611.06856) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://long-banana.com/)
  - Paper: [Micius-Flash: Lightweight Agentic Intelligence for Engineering](https://arxiv.org/abs/2611.10015)

- **[2026.11.03]**
  - Paper: [Think Less, Locally: Local Preference Learning for Reasoning Compression](https://arxiv.org/abs/2611.04814) [![GitHub Repo stars](https://img.shields.io/github/stars/MuyaoYuan/LoCo)](https://github.com/MuyaoYuan/LoCo)
  - Paper: [ToolSpace: Scaling Tool-Centric Environment Synthesis for Long-Horizon Agents](https://arxiv.org/abs/2611.05036)
  - Paper: [Adversarial Speculative Reasoning Improves Long Horizon Agents](https://arxiv.org/abs/2611.05345)
  - Paper: [You don't need long context](https://arxiv.org/abs/2611.05306)

- **[2026.11.02]**
  - Paper: [Multi-layer Indexer: Overlapping Selection and Attention in DeepSeek Sparse Attention](https://arxiv.org/abs/2611.03768) [![GitHub Repo stars](https://img.shields.io/github/stars/ArjunKrishnak/dsa-multi-layer-indexer)](https://github.com/ArjunKrishnak/dsa-multi-layer-indexer)
  - Paper: [Dory1.0-4B: A Looped Normalized-GPT](https://arxiv.org/abs/2611.03998)
  - Paper: [EvoMemState: Evolving Memory State for Personal Agents](https://arxiv.org/abs/2611.03743) [![GitHub Repo stars](https://img.shields.io/github/stars/XMUDeepLIT/EvoMemState)](https://github.com/XMUDeepLIT/EvoMemState)
  - Paper: [TRIO: Task Refinement with Individual Optimization for Retrieval-Augmented Generation](https://arxiv.org/abs/2611.02810) [![GitHub Repo stars](https://img.shields.io/github/stars/yingtaoren/TRIO)](https://github.com/yingtaoren/TRIO)
  - Paper: [Why Pay for Long Reasoning When Rewrite Do Trick? Causal Effects of Reasoning History Compaction on Future Generation and Agent Cost](https://arxiv.org/abs/2611.03852)
  - Paper: [SpecOPD: Branch-Parallel On-Policy Distillation for Speculative Decoding](https://arxiv.org/abs/2611.02846)
  - Paper: [FLAMIA: FLAsh MIcroscaling Attention for Fast and Causally Safe Training on Blackwell](https://arxiv.org/abs/2611.03344)
  - Paper: [The SIMPLE Law for Energy Cost of LLM Inference](https://arxiv.org/abs/2611.03330)

- **[2026.11.01]**
  - Paper: [Who Asks, Who Answers: Linear Attention Builds the Query in Hybrid Language Models](https://arxiv.org/abs/2611.01909) [![GitHub Repo stars](https://img.shields.io/github/stars/yuang-chen/LinearQuery)](https://github.com/yuang-chen/LinearQuery)
  - Paper: [EarlySelectKV: Anticipatory KV Selection via Cross-Layer Query Proxies](https://arxiv.org/abs/2611.01715) [![GitHub Repo stars](https://img.shields.io/github/stars/sea-with-sakura/EarlySelectKV)](https://github.com/sea-with-sakura/EarlySelectKV)
  - Paper: [Learning-to-Memorize: Dynamic Context Management for Long-Horizon Autoregressive Video Generation](https://arxiv.org/abs/2611.01858)
  - Paper: [Switch-SWE: Do Coding Agents Hold Focus When Switching Between Unfinished Tasks?](https://arxiv.org/abs/2611.02017)

- **[2026.10.31]**
  - Paper: [Fast and Exact Relative-Position Attention via Structure-Aware Kernels](https://arxiv.org/abs/2611.01182)
  - Paper: [Wave Forcing: Towards Speed-of-Light Streaming Video Generation](https://arxiv.org/abs/2611.00859)
  - Paper: [Elastic Precision: Software-Hardware Co-Design of a Mixed-Precision Architecture for Long-Context LLM Inference](https://arxiv.org/abs/2611.00915)
  - Paper: [DramaVQA: Probing Detailed Understanding of Ultra-Long TV Dramas](https://arxiv.org/abs/2611.00769) [![GitHub Repo stars](https://img.shields.io/github/stars/xinyuehuo/DramaVQA)](https://github.com/xinyuehuo/DramaVQA)

- **[2026.10.30]**
  - Paper: [Subquadratic Attention with a Hierarchical Tree-Structured Indexer](https://arxiv.org/abs/2610.42112)
  - Paper: [Latent Sparse Attention: Towards Subquadratic Ultra-Long Context Attention](https://arxiv.org/abs/2610.42147)
  - Paper: [Dynamical Memory Transformer: Selective Recurrent Memories with Constant Cost Attention](https://arxiv.org/abs/2610.41850)
  - Paper: [Context as Infrastructure: Knowledge Compilation for Retrieval in Agentic Systems with Harnesses](https://arxiv.org/abs/2610.41172)
  - Paper: [In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents](https://arxiv.org/abs/2610.41291) [![GitHub Repo stars](https://img.shields.io/github/stars/RISE-X-Lab/Agentic-Soft-Token)](https://github.com/RISE-X-Lab/Agentic-Soft-Token)
  - Paper: [GraphNIAH: A Benchmark for Long-Context Reasoning over Real-World Graphs](https://arxiv.org/abs/2610.41704)
  - Paper: [LF-VideoQA: Evaluating Long-Video Understanding with Long-Form Theory-of-Mind Questions](https://arxiv.org/abs/2611.00383)

- **[2026.10.29]**
  - Paper: [MemSteer: Turning User Histories into Supervision for Agent Memory Optimization](https://arxiv.org/abs/2610.39276)
  - Paper: [Long-Term Agent Memory through Complementary Curation and Consolidation](https://arxiv.org/abs/2610.39790)
  - Paper: [Glance: The Generator Is Its Own Reranker](https://arxiv.org/abs/2610.40454)
  - Paper: [VideoMemBench: How Well Do MLLMs Remember in Video Conversations?](https://arxiv.org/abs/2610.40131)

- **[2026.10.28]**
  - Paper: [Dual DeltaNet: Value-Side Memory Reorganization for Linear Attention](https://arxiv.org/abs/2610.38578) [![GitHub Repo stars](https://img.shields.io/github/stars/ReichtumQian/DualDeltaNet)](https://github.com/ReichtumQian/DualDeltaNet)
  - Paper: [Nemotron 3.5 Super and Lightning: Open, Efficient Mixture-of-Experts Hybrid Mamba-Transformer Models for Agentic AI](https://arxiv.org/abs/2610.38095)

- **[2026.10.27]**
  - Paper: [DeFT-RAG: Decomposing Multi-Hop Questions into Self-Contained Sub-Questions with Reusable Answers](https://arxiv.org/abs/2610.37826) [![GitHub Repo stars](https://img.shields.io/github/stars/Dingyi-Kang/DeFT-RAG)](https://github.com/Dingyi-Kang/DeFT-RAG)

- **[2026.10.26]**
  - Paper: [Learning to Remember: Advances in Memory Mechanisms for Large Language Models](https://arxiv.org/abs/2610.35089)
  - Paper: [S3AC: Stabilized, Selective, and Scalable Actor-Critic for LLM Reasoning](https://arxiv.org/abs/2610.35518)
  - Paper: [More Memory, Better Videos? A Controlled Study of Visual Memory in Long-Video Generation](https://arxiv.org/abs/2610.35001)
  - Paper: [Instruction Capacity: Behavior and Degradation of Language Models under Controlled Load](https://arxiv.org/abs/2610.36095) [![GitHub Repo stars](https://img.shields.io/github/stars/kutomanovhennadii/instruction-capacity)](https://github.com/kutomanovhennadii/instruction-capacity)

- **[2026.10.25]**
  - Paper: [Rethinking Retrieval in the Long-Context Era: Training-Free Semantic Trees for Adaptive Context Construction](https://arxiv.org/abs/2610.34146)

- **[2026.10.23]**
  - Paper: [HyScale: Scaling Long-Context Training for Learned Sparse Attention](https://arxiv.org/abs/2610.32057)
  - Paper: [Accordion: Elastic-Depth Inference via Fixed-Prefix Layer Looping](https://arxiv.org/abs/2610.32492)
  - Paper: [Agentic Memory Management Is the Next Frontier of Information Retrieval](https://arxiv.org/abs/2610.32464)

</details>

## 📜 Papers

Paper entries live under [`papers/`](papers/) so this README stays under GitHub's homepage size limit.
For an interactive chapter reader (search + in-page paper cards), open the
[project homepage](https://xnhyacinth.github.io/projects/Awesome-LCLM/).

<details open>
<summary><b>Attention, recurrence &amp; systems</b></summary>

- [1. Survey Papers](papers/01-survey.md)
- [2. Efficient Attention](papers/02-efficient-attention.md)
- [3. KV-Cache Optimization](papers/03-kv-cache.md)
- [4. Recurrent Transformers](papers/04-recurrent-transformers.md)
- [5. State Space Models &amp; Hybrids](papers/05-state-space-models.md)
- [17. Inference Acceleration &amp; Serving](papers/17-inference-acceleration.md)

</details>

<details open>
<summary><b>Training, position &amp; memory</b></summary>

- [6. Position Encoding &amp; Length Extrapolation](papers/06-position-encoding.md)
- [7. Long-Context Training](papers/07-long-context-training.md)
- [8. Long-Term Memory](papers/08-long-term-memory.md)
- [9. Retrieval-Augmented Generation](papers/09-retrieval-augmented-generation.md)
- [10. In-Context Learning (Many-shot / Long-ICL)](papers/10-in-context-learning.md)

</details>

<details open>
<summary><b>Compression, reasoning &amp; multimodal</b></summary>

- [11. Context Compression](papers/11-context-compression.md)
- [12. Model Compression for Long Context](papers/12-model-compression.md)
- [13. Long Reasoning (Long CoT)](papers/13-long-reasoning.md)
- [14. Long Video &amp; Image](papers/14-long-video-image.md)
- [15. Long-Horizon Agents](papers/15-long-horizon-agents.md)
- [16. Long-form Text Generation](papers/16-long-form-text-generation.md)

</details>

<details open>
<summary><b>Evaluation &amp; reports</b></summary>

- [18. Benchmarks &amp; Evaluation](papers/18-benchmarks.md)
- [19. Technical Reports (Long-Context Models)](papers/19-technical-reports.md)
- [20. Blogs &amp; Tutorials](papers/20-blogs.md)

</details>

## Acknowledgements

Please contact me if I miss your names in the list, I will add you back ASAP!

### Contributors

<a href="https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Xnhyacinth/Awesome-LLM-Long-Context-Modeling" alt="Contributors"/>
</a>

### Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=Xnhyacinth/Awesome-LLM-Long-Context-Modeling&type=Timeline)](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling/stargazers)
