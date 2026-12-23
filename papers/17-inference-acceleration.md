# 17. Inference Acceleration & Serving

[← Back to README](../README.md#-papers)

<!-- chapter-toc -->
- [17.1 Speculative & Parallel Decoding](#171-speculative--parallel-decoding)
- [17.2 Quantization-Aware Long-Context Inference](#172-quantization-aware-long-context-inference)
- [17.3 Prefill & Sparse Attention Acceleration](#173-prefill--sparse-attention-acceleration)
- [17.4 System & Serving Optimization](#174-system--serving-optimization)
<!-- /chapter-toc -->

#### 17.1 Speculative & Parallel Decoding

1. [**LongSpec: Long-Context Speculative Decoding with Efficient Drafting and Verification.**](https://arxiv.org/abs/2502.17421) _Penghui Yang, Cunxiao Du, Fengzhuo Zhang, Haonan Wang, Tianyu Pang, Chao Du, Bo An._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/sail-sg/LongSpec)](https://github.com/sail-sg/LongSpec)

2. [**Long-Context Inference with Retrieval-Augmented Speculative Decoding.**](https://arxiv.org/abs/2502.20330) _Guanzheng Chen, Qilong Feng, Jinjie Ni, Xin Li, Michael Qizhe Shieh._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/John-AI-Lab/RAPID)](https://github.com/John-AI-Lab/RAPID)

3. [**Efficient Reasoning for LLMs through Speculative Chain-of-Thought.**](https://arxiv.org/abs/2504.19095) _Jikai Wang, Juntao Li, Lijun Wu, Min Zhang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/Jikai0Wang/Speculative_CoT)](https://github.com/Jikai0Wang/Speculative_CoT)

4. [**SpecExtend: A Drop-in Enhancement for Speculative Decoding of Long Sequences.**](https://arxiv.org/abs/2505.20776) _Jungyoub Cha, Hyunjong Kim, Sungzoon Cho._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/jycha98/SpecExtend)](https://github.com/jycha98/SpecExtend)

5. [**Mamba Drafters for Speculative Decoding.**](https://arxiv.org/abs/2506.01206) _Daewon Choi, Seunghyuk Oh, Saket Dingliwal, Jihoon Tack, Kyuyoung Kim, Woomin Song, Seojin Kim, Insu Han, Jinwoo Shin, Aram Galstyan, Shubham Katiyar, Sravan Babu Bodapati._ Arxiv 2025.

6. [**SwiftSpec: Ultra-Low Latency LLM Decoding by Scaling Asynchronous Speculative Decoding.**](https://arxiv.org/abs/2506.11309) _Ziyi Zhang, Ziheng Jiang, Chengquan Jiang, Menghan Yu, Size Zheng, Haibin Lin, Henry Hoffmann, Xin Liu._ Arxiv 2025.

7. [**Scaling Up, Speeding Up: A Benchmark of Speculative Decoding for Efficient LLM Test-Time Scaling.**](https://arxiv.org/abs/2509.04474) _Shengyin Sun, Yiming Li, Xing Li, Yingzhao Lian, Weizhe Lin, Hui-Ling Zhen, Zhiyuan Yang, Chen Chen, Xianzhi Yu, Mingxuan Yuan, Chen Ma._ Arxiv 2025.

8. [**ParallelVLM: Lossless Video-LLM Acceleration with Visual Alignment Aware Parallel Speculative Decoding.**](https://arxiv.org/abs/2603.19610) _Quan Kong, Yuhao Shen, Yicheng Ji, Huan Li, Cong Wang._ Arxiv 2026.

9. [**HIPPO: Accelerating Video Large Language Models Inference via Holistic-aware Parallel Speculative Decoding.**](https://arxiv.org/abs/2601.08273) _Qitan Lv, Tianyu Liu, Wen Wu, Xuenan Xu, Bowen Zhou, Feng Wu, Chao Zhang._ Arxiv 2026.

10. [**L-MTP: Leap Multi-Token Prediction Beyond Adjacent Context for Large Language Models.**](https://arxiv.org/abs/2505.17505) _Xiaohao Liu, Xiaobo Xia, Weixiang Zhao, Manyi Zhang, Xianzhi Yu, Xiu Su, Shuo Yang, See-Kiong Ng, Tat-Seng Chua._ Arxiv 2025.

11. [**Self-Distillation for Multi-Token Prediction.**](https://arxiv.org/abs/2603.23911) _Guoliang Zhao, Ruobing Xie, An Wang, Shuaipeng Li, Huaibing Xie, Xingwu Sun._ Arxiv 2026.

12. [**From Hours to Minutes: Lossless Acceleration of Ultra Long Sequence Generation up to 100K Tokens.**](https://arxiv.org/abs/2502.18890) _Tong Wu, Junzhe Shen, Zixia Jia, Yuxuan Wang, Zilong Zheng._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/bigai-nlco/TokenSwift)](https://github.com/bigai-nlco/TokenSwift)

13. [**MagicDec: Breaking the Latency-Throughput Tradeoff for Long Context Generation with Speculative Decoding.**](https://arxiv.org/abs/2408.11049) _Jian Chen, Vashisth Tiwari, Ranajoy Sadhukhan, Zhuoming Chen, Jinyuan Shi, Ian En-Hsu Yen, Beidi Chen._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/Infini-AI-Lab/MagicDec)](https://github.com/Infini-AI-Lab/MagicDec/)

14. [**Speculative Prefill: Turbocharging TTFT with Lightweight and Training-Free Token Importance Estimation.**](https://arxiv.org/abs/2502.02789) _Jingyu Liu, Beidi Chen, Ce Zhang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/Jingyu6/speculative_prefill)](https://github.com/Jingyu6/speculative_prefill)

15. [**QuantSpec: Self-Speculative Decoding with Hierarchical Quantized KV Cache.**](https://arxiv.org/abs/2502.10424) _Rishabh Tiwari, Haocheng Xi, Aditya Tomar, Coleman Hooper, Sehoon Kim, Maxwell Horton, Mahyar Najibi, Michael W. Mahoney, Kurt Keutzer, Amir Gholami._ Arxiv 2025.

16. [**Radar: Fast Long-Context Decoding for Any Transformer.**](https://arxiv.org/abs/2503.10571) _Yongchang Hao, Mengyao Zhai, Hossein Hajimirsadeghi, Sepidehsadat Hosseini, Frederick Tung._ ICLR 2025.

17. [**SpeCache: Speculative Key-Value Caching for Efficient Generation of LLMs.**](https://arxiv.org/abs/2503.16163) _Shibo Jie, Yehui Tang, Kai Han, Zhi-Hong Deng, Jing Han._ Arxiv 2025.

18. [**FocusLLM: Scaling LLM's Context by Parallel Decoding.**](https://arxiv.org/abs/2408.11745) _Zhenyu Li, Yike Zhang, Tengyu Pan, Yutao Sun, Zhichao Duan, Junjie Fang, Rong Han, Zixuan Wang, Jianyong Wang._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/leezythu/FocusLLM)](https://github.com/leezythu/FocusLLM)

19. [**Position-Aware Depth Decay Decoding (D3): Boosting Large Language Model Inference Efficiency.**](https://arxiv.org/abs/2503.08524) _Siqi Fan, Xuezhi Fang, Xingrun Xing, Peng Han, Shuo Shang, Yequan Wang._ Arxiv 2025.

20. [**AdaSkip: Adaptive Sublayer Skipping for Accelerating Long-Context LLM Inference.**](https://arxiv.org/abs/2501.02336) _Zhuomin He, Yizhen Yao, Pengfei Zuo, Bin Gao, Qinya Li, Zhenzhe Zheng, Fan Wu._ AAAI 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/ASISys/AdaSkip)](https://github.com/ASISys/AdaSkip)

21. [**Bole: Efficient Tree Speculation for Hybrid-Attention Language Models.**](https://arxiv.org/abs/2608.01651) _Li Wang, Yi Su, Xiabao Wu, Chiran You, Yongchao Liu, Zhan Qiu, Juelu Zhang, Jiajun Zheng, Fangxin Liu, Jie Zhang, Chen Tian, Chengying Huan._ Arxiv 2026.

22. [**SpecLA: Efficient Speculative Decoding for Linear-Attention Models.**](https://arxiv.org/abs/2607.16673) _Zhibin Wang, Xuying Han, Zhaohua Yang, Fuliang Liu, Xue Li, Rong Gu, Sheng Zhong, Chen Tian._ Arxiv 2026.

23. [**ASPIRE: Asynchronous Batched Self-Speculative Decoding for Long-Context LLM Inference.**](https://arxiv.org/abs/2609.17943) _Amir Ziashahabi, Hossein Entezari Zarch, Lei Gao, Murali Annavaram, Salman Avestimehr._ Arxiv 2026.

24. [**DLite: History-free Speculative Decoding for Agentic AI.**](https://arxiv.org/abs/2610.23787) _Jiaming Xu, Hanzhen Wang, Tianlang Zhao, Jiewen Xiao, Chengze Yuan, Jiayi Pan, Yongkang Zhou, Jiancai Ye, Yu Wang, Guohao Dai._ Arxiv 2026.

25. [**Online Draft Co-Training for Speculative Decoding in Large-Scale, Long-Context RL Post-Training.**](https://arxiv.org/abs/2609.07108) _Zili Wang, Zhaopeng Qiu, Yuekai Zhang, Shuang Yu, Junjie Lai._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/NVIDIA-NeMo/RL)](https://github.com/NVIDIA-NeMo/RL)

26. [**SpecOPD: Branch-Parallel On-Policy Distillation for Speculative Decoding.**](https://arxiv.org/abs/2611.02846) _Tianyu Liu, Jun Zhang, Wenjie Huang, Yuhao Shen, Tianqi Xu, Xinyue Hao, Hongyaoxing Gu, Xuyang Liu, Baolin Zhang, Yating Zhu, Shuang Ge, Jun Dai, Lei Chen, Yue Li, Mingchen Wan._ Arxiv 2026.

27. [**Adversarial Speculative Reasoning Improves Long Horizon Agents.**](https://arxiv.org/abs/2611.05345) _Hongyin Luo, Wei Fang, Lijie Yang, Owen Stepan, Daniel Suit, Jeff Krapf, Dana Wensberg, Jack O'Brien._ Arxiv 2026.

28. [**Callo: Serving Cache-Miss Requests with Speculative Decoding on Invalidated KV under Prefill-Decode Disaggregation.**](https://arxiv.org/abs/2611.18459) _Jianjun Ou, Matthew Lentz._ Arxiv 2026.

29. [**LoopCache: Accelerating Long-Context Self-Speculative Decoding for Looped Transformers.**](https://arxiv.org/abs/2611.24301) _Zizhuo Fu, Haochen Huang, Shengxuan Qiu, Linye Wei, Ziyu Tang, Runsheng Wang, Meng Li._ Arxiv 2026.

30. [**Wavefront: Low-Rank Drafting with Parallel Causal Refinement for Speculative Decoding.**](https://arxiv.org/abs/2611.31638) _Huy Huu Nguyen, Xin Huang._ Arxiv 2026.

31. [**PackLoop: Row-Packed Self-Speculative Decoding for Looped Language Models under Concurrency.**](https://arxiv.org/abs/2611.30205) _Runguo Li, Dezhen Lu._ Arxiv 2026.

32. [**DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity.**](https://arxiv.org/abs/2611.34776) _Hong Liu, Rui Cen, Junhan Shi, Lin Niu, Runzhi Fan, Zhaojing Zhou, Haodi Lei, Jiebin Zhang, Saiyong Yang, Junqiang Zheng, Zhenghai Xue, Guanghua Yu, Jianchen Zhu._ Arxiv 2026.

33. [**SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches.**](https://arxiv.org/abs/2611.35534) _Minsub Kim, Jaeeun Kil, Sungjae Lee, Jiwon Ryu, Jeongtae Lee, Hanbae Seo, Hoseung Kim, Sunghwan Shim, Jaegwang Lee, Hyunjoon Jeong, Junhee Yoo, Sunghyeon Woo._ Arxiv 2026.

34. [**SplitVerify: CPU-GPU Speculative Verification for Exact Long-Context Decoding.**](https://arxiv.org/abs/2611.39543) _Aswin Raj R._ Arxiv 2026.

35. [**Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers.**](https://arxiv.org/abs/2611.40037) _Ziyang Ma, Zihong Zhang, Tinghao Dong, Zuchao Li, Lefei Zhang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/whucs21Mzy/loopahead)](https://github.com/whucs21Mzy/loopahead)

36. [**Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers.**](https://arxiv.org/abs/2612.00989) _Peihao Yang, Bo Gao, Teng Ma, Tinghe Zhu, Zheng Liu, Tao Ma._ Arxiv 2026.

37. [**LinearSpec: Drafting from the Target's Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models.**](https://arxiv.org/abs/2612.02985) _Haiyu Wang, Sai Qian Zhang, Steven Li._ Arxiv 2026.

38. [**Far, Not Just Long: What Limits Long-Context Speculative Decoding.**](https://arxiv.org/abs/2612.03576) _Xiaolin Lin, Kai-Chiang Wu, Freddy Gabbay, Shaoyi Huang, Bing Li, Grace Li Zhang._ Arxiv 2026.

39. [**LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs.**](https://arxiv.org/abs/2612.05572) _Zhe Dong, Guanyu Cai, Jiliang Wang._ Arxiv 2026.

40. [**LoopSeer: Budgeted Forest Verification for Looped Mixture-of-Experts Language Models.**](https://arxiv.org/abs/2612.10513) _Muhan Xiao, Shijian Li._ Arxiv 2026.

41. [**LoopMax: Aggressive Speculative Decoding for Looped Transformers.**](https://arxiv.org/abs/2612.11533) _Haiquan Lu, Zigeng Chen, Xinchao Wang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/haiquanlu/LoopMax)](https://github.com/haiquanlu/LoopMax)

42. [**HiDraft: Long Context Speculative Decoding with Hierarchical Drafter KV.**](https://arxiv.org/abs/2612.14420) _Po-Shen Chen, Brian J Chan, Chi-Chih Chang, Yahya Emara, Hen-Hsen Huang, Mohamed Abdelfattah, Kai-Chiang Wu._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/sharar-project/HiDraft)](https://github.com/sharar-project/HiDraft)

43. [**Coherent Parallel Drafting for Speculative Decoding in Looped Language Models.**](https://arxiv.org/abs/2612.19421) _Tianyi Zhao, Chen Chen._ Arxiv 2026.

44. [**CoPI: Efficient Near-State Replay for Speculative Decoding with Linear Attention.**](https://arxiv.org/abs/2612.23679) _Wenfeng Wang, Xiaofeng Hou, Cheng Xu, Jia Chen, Xinfeng Xia, Jiacheng Liu, Minyi Guo, Chao Li._ Arxiv 2026.

45. [**Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding.**](https://arxiv.org/abs/2612.26162) _Hui Zeng, Xinran Wei, Wenxuan Hou, Zixiang Wei, Xuwen Xiang, Hui Li, Tianyang Zheng, Fusong Ju, Huanhuan Xia, Pengfei Yang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/hzeng2000/Ocyroe)](https://github.com/hzeng2000/Ocyroe)

46. [**LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models.**](https://arxiv.org/abs/2612.26350) _Wenshuai Yao, Yuannuo Feng, Yizhe Chen, Wenyong Zhou._ Arxiv 2026.

47. [**SparseDFlash: Dynamic Context Retrieval for Long-Video Speculative Decoding.**](https://arxiv.org/abs/2612.30324) _Won Young Jhoo, Youngjae Cho, Jongsuk Kim._ ICLR 2027.

48. [**Spec-MK: Fusing the Draft and Target Models of Speculative Decoding in One Persistent MegaKernel.**](https://arxiv.org/abs/2612.30452) _Wenxin Dong, Hui Xu, Mingqing Hu, Xuewu Jiao, Lin Liu._ Arxiv 2026.

49. [**Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving.**](https://arxiv.org/abs/2612.31105) _Jaeyeong Park, Changjo Lee, Myeonggyun Han._ Arxiv 2026.

50. [**Frequencies Rank, Probabilities Allocate: Calibrated Draft Trees for Drafter-Free Speculative Decoding.**](https://arxiv.org/abs/2612.31111) _Chenyu Wang, Yi Liu, Baoqing Li, Min Tu._ Arxiv 2026.

51. [**QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding.**](https://arxiv.org/abs/2612.31275) _Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo, De-Chuan Zhan, Han-Jia Ye._ Arxiv 2026.

52. [**Routing the Speculation: Expert-Activation Footprint as a Missing Dimension in MoE Speculative Decoding.**](https://arxiv.org/abs/2612.32635) _Farhoud Jafari Kaleibar, Amr M. Zaki, Honggeun Ji, Marin Litoiu._ Arxiv 2026.

53. [**Pipelining the Loop Lattice: Exact Block-Speculative Decoding for Looped Language Models.**](https://arxiv.org/abs/2612.33353) _Runguo Li, Zixiang Ni._ Arxiv 2026.

54. [**Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B.**](https://arxiv.org/abs/2612.33910) _Li Wan, Wentao Lu, Jesse Clark._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/ai-celeris/vllm-uno)](https://github.com/ai-celeris/vllm-uno)

55. [**Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU.**](https://arxiv.org/abs/2612.34918) _Stef Cuyckens, Robin Geens, Chao Fang, Marian Verhelst._ Arxiv 2026.

56. [**Speculative Decoding Already Knows Where Your Model Is Unsure.**](https://arxiv.org/abs/2612.35041) _Sri Surya Sameer Vaddhiparthy, Harshitha Chollangi, SVSLN Surya Suhas Vaddhiparthy._ Arxiv 2026.

57. [**Just-in-Time Speculative Decoding.**](https://arxiv.org/abs/2612.35758) _Ayoub Hammal, Pierre Zweigenbaum, Caio Corro._ Arxiv 2026.

58. [**FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding.**](https://arxiv.org/abs/2612.37709) _Marianne Arriola, Yonggan Fu, Nicolai Oswald, Jindong Jiang, Nima Fathi, Shih-Yang Liu, Qi Cheng, Ali Taghibakhshi, Rui Pan, Xin Li, Volodymyr Kuleshov, Pavlo Molchanov._ Arxiv 2026.

#### 17.2 Quantization-Aware Long-Context Inference

1. [**Rotate, Clip, and Partition: Towards W2A4KV4 Quantization by Integrating Rotation and Learnable Non-uniform Quantizer.**](https://arxiv.org/abs/2502.15779) _Euntae Choi, Sumin Song, Woosang Lim, Sungjoo Yoo._ Arxiv 2025.

2. [**KVSink: Understanding and Enhancing the Preservation of Attention Sinks in KV Cache Quantization for LLMs.**](https://arxiv.org/abs/2508.04257) _Zunhai Su, Kehong Yuan._ COLM 2025.

3. [**CaliDrop: KV Cache Compression with Calibration.**](https://arxiv.org/abs/2507.19906) _Yi Su, Quantong Qiu, Yuechi Zhou, Juntao Li, Qingrong Xia, Ping Li, Xinyu Duan, Zhefeng Wang, Min Zhang._ Arxiv 2025.

4. [**CommVQ: Commutative Vector Quantization for KV Cache Compression.**](https://arxiv.org/abs/2506.18879) _Junyan Li, Yang Zhang, Muhammad Yusuf Hassan, Talha Chafekar, Tianle Cai, Zhile Ren, Pengsheng Guo, Foroozan Karimzadeh, Colorado Reed, Chong Wang, Chuang Gan._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/UMass-Embodied-AGI/CommVQ)](https://github.com/UMass-Embodied-AGI/CommVQ)

5. [**KVmix: Gradient-Based Layer Importance-Aware Mixed-Precision Quantization for KV Cache.**](https://arxiv.org/abs/2506.08018) _Fei Li, Song Liu, Weiguo Wu, Shiqiang Nie, Jinyu Wang._ Arxiv 2025.

6. [**PM-KVQ: Progressive Mixed-precision KV Cache Quantization for Long-CoT LLMs.**](https://arxiv.org/abs/2505.18610) _Tengxuan Liu, Shiyao Li, Jiayi Yang, Tianchen Zhao, Feng Zhou, Xiaohui Song, Guohao Dai, Shengen Yan, Huazhong Yang, Yu Wang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/thu-nics/PM-KVQ)](https://github.com/thu-nics/PM-KVQ)

7. [**SQuat: Subspace-orthogonal KV Cache Quantization.**](https://arxiv.org/abs/2503.24358) _Hao Wang, Ligong Han, Kai Xu, Akash Srivastava._ Arxiv 2025.

8. [**Cocktail: Chunk-Adaptive Mixed-Precision Quantization for Long-Context LLM Inference.**](https://arxiv.org/abs/2503.23294) _Wei Tao, Bin Zhang, Xiaoyang Qu, Jiguang Wan, Jianzong Wang._ DATE 2025.

9. [**LogQuant: Log-Distributed 2-Bit Quantization of KV Cache with Superior Accuracy Preservation.**](https://arxiv.org/abs/2503.19950) _Han Chen, Zicong Jiang, Zining Zhang, Bingsheng He, Pingyi Luo, Mian Lu, Yuqiang Chen._ ICLR 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/Concyclics/LogQuantKV)](https://github.com/Concyclics/LogQuantKV)

10. [**A2ATS: Retrieval-Based KV Cache Reduction via Windowed Rotary Position Embedding and Query-Aware Vector Quantization.**](https://arxiv.org/abs/2502.12665) _Junhui He, Junna Xing, Nan Wang, Rui Xu, Shangyu Wu, Peng Zhou, Qiang Liu, Chun Jason Xue, Qingan Li._ Arxiv 2025.

11. [**KVTuner: Sensitivity-Aware Layer-wise Mixed Precision KV Cache Quantization for Efficient and Nearly Lossless LLM Inference.**](https://arxiv.org/abs/2502.04420) _Xing Li, Zeyu Xing, Yiming Li, Linping Qu, Hui-Ling Zhen, Wulong Liu, Yiwu Yao, Sinno Jialin Pan, Mingxuan Yuan._ Arxiv 2025.

12. [**AKVQ-VL: Attention-Aware KV Cache Adaptive 2-Bit Quantization for Vision-Language Models.**](https://arxiv.org/abs/2501.15021) _Zunhai Su, Wang Shen, Linge Li, Zhe Chen, Hanyu Wei, Huangqi Yu, Kehong Yuan._ Arxiv 2025.

13. [**PQCache: Product Quantization-based KVCache for Long Context LLM Inference.**](https://arxiv.org/abs/2407.12820) _Hailin Zhang, Xiaodong Ji, Yilin Chen, Fangcheng Fu, Xupeng Miao, Xiaonan Nie, Weipeng Chen, Bin Cui._ Arxiv 2024.

14. [**KVarN: Variance-Normalized KV-Cache Quantization Mitigates Error Accumulation in Reasoning Tasks.**](https://arxiv.org/abs/2606.03458) _Lorenz K. Muller, Philippe Bich, Chiara Boretti, Hyun-Min Chang, Jiawei Zhuang, Lukas Cavigelli._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/huawei-csl/KVarN)](https://github.com/huawei-csl/KVarN)

15. [**Unlocking Data-free Low-bit Quantization with Matrix Decomposition for KV Cache Compression.**](https://arxiv.org/abs/2405.12591) _Peiyu Liu, Ze-Feng Gao, Wayne Xin Zhao, Yipeng Ma, Tao Wang, Ji-Rong Wen._ Arxiv 2024.

16. [**ChunkKV: Semantic-Preserving KV Cache Compression for Efficient Long-Context LLM Inference.**](https://arxiv.org/abs/2502.00299) _Xiang Liu, Zhenheng Tang, Peijie Dong, Zeyu Li, Bo Li, Xuming Hu, Xiaowen Chu._ Arxiv 2025.

17. [**BitDecoding: Unlocking Tensor Cores for Long-Context LLMs Decoding with Low-Bit KV Cache.**](https://arxiv.org/abs/2503.18773) _Dayou Du, Shijie Cao, Jianyi Cheng, Ting Cao, Mao Yang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/DD-DuDa/BitDecoding)](https://github.com/DD-DuDa/BitDecoding)

18. [**Oaken: Fast and Efficient LLM Serving with Online-Offline Hybrid KV Cache Quantization.**](https://arxiv.org/abs/2503.18599) _Minsu Kim, Seongmin Hong, RyeoWook Ko, Soongyu Choi, Hunjong Lee, Junsoo Kim, Joo-Young Kim, Jongse Park._ Arxiv 2025.

19. [**Lookahead Q-Cache: Achieving More Consistent KV Cache Eviction via Pseudo Query.**](https://arxiv.org/abs/2505.20334) _Yixuan Wang, Shiyu Ji, Yijun Liu, Yuzhuang Xu, Yang Xu, Qingfu Zhu, Wanxiang Che._ Arxiv 2025.

20. [**TaDA: Training-free recipe for Decoding with Adaptive KV Cache Compression and Mean-centering.**](https://arxiv.org/abs/2506.04642) _Vinay Joshi, Pratik Prabhanjan Brahma, Zicheng Liu, Emad Barsoum._ Arxiv 2025.

21. [**LeanK: Learnable K Cache Channel Pruning for Efficient Decoding.**](https://arxiv.org/abs/2508.02215) _Yike Zhang, Zhiyuan He, Huiqiang Jiang, Chengruidong Zhang, Yuqing Yang, Jianyong Wang, Lili Qiu._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/MInference)](https://github.com/microsoft/MInference/tree/main/LeanK)

22. [**MadaKV: Adaptive Modality-Perception KV Cache Eviction for Efficient Multimodal Long-Context Inference.**](https://arxiv.org/abs/2506.15724) _Kunxi Li, Zhonghua Jiang, Zhouzhou Shen, Zhaode Wang, Chengfei Lv, Shengyu Zhang, Fan Wu, Fei Wu._ Arxiv 2025.

23. [**Disaggregated Quantization: Specializing LLM Prefill and Decode.**](https://arxiv.org/abs/2609.26333) _Andrei Panferov, Maximilian Kleinegger, Sweta Priyadarshi, Tijmen Blankevoort, Dan Alistarh._ Arxiv 2026.

24. [**Elastic Precision: Software-Hardware Co-Design of a Mixed-Precision Architecture for Long-Context LLM Inference.**](https://arxiv.org/abs/2611.00915) _Boyang Chen, Xiao Wu, Haoran Wu, Yiren Zhao._ Arxiv 2026.

25. [**BitPrefill: W1.58A4 Tensor-Core Acceleration for Compute-Bound LLM Prefill.**](https://arxiv.org/abs/2611.26657) _Fang Chen, Xuming Chen, Sanmukh Kuppannagari, Gourav Datta._ Arxiv 2026.

26. [**A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal.**](https://arxiv.org/abs/2611.36044) _Pushkar Patel, Romit Jain, Tejesh Bhalla._ Arxiv 2026.

27. [**Outlier-Preserved Quantization for Speculative Decoding.**](https://arxiv.org/abs/2612.16478) _Ziyang Ma, Zihong Zhang, Zuchao Li, Baoyuan Qi._ AAAI 2027. [![GitHub Repo stars](https://img.shields.io/github/stars/whucs21Mzy/OPQSpec)](https://github.com/whucs21Mzy/OPQSpec)

28. [**Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision.**](https://arxiv.org/abs/2612.18060) _Tianle Zhou, Yang Zhang, Tianyu Wu, Zhuohan Wang, William Nixon, Zhaoyuan Su, Juncheng Yang._ Arxiv 2026.

#### 17.3 Prefill & Sparse Attention Acceleration

1. [**CritiPrefill: A Segment-wise Criticality-based Approach for Prefilling Acceleration in LLMs.**](https://arxiv.org/abs/2409.12490) _Junlin Lv, Yuan Feng, Xike Xie, Xin Jia, Qirong Peng, Guiming Xie._ Arxiv 2024.

2. [**Star Attention: Efficient LLM Inference over Long Sequences.**](https://arxiv.org/pdf/2411.17116) _Shantanu Acharya, Fei Jia, Boris Ginsburg._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/NVIDIA/Star-Attention)](https://github.com/NVIDIA/Star-Attention)

3. [**FlexPrefill: A Context-Aware Sparse Attention Mechanism for Efficient Long-Sequence Inference.**](https://arxiv.org/abs/2502.20766) _Xunhao Lai, Jianqiao Lu, Yao Luo, Yiyuan Ma, Xun Zhou._ ICLR 2025 Oral.

4. [**Progressive Sparse Attention: Algorithm and System Co-design for Efficient Attention in LLM Serving.**](https://arxiv.org/abs/2503.00392) _Qihui Zhou, Peiqi Yin, Pengfei Zuo, James Cheng._ Arxiv 2025.

5. [**Hardware-Efficient Attention for Fast Decoding.**](https://arxiv.org/abs/2505.21487) _Ted Zadouri, Hubert Strauss, Tri Dao._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/Dao-AILab/grouped-latent-attention)](https://github.com/Dao-AILab/grouped-latent-attention)

6. [**UniPrefill: Universal Long-Context Prefill Acceleration via Block-wise Dynamic Sparsification.**](https://arxiv.org/abs/2605.06221) _Qihang Fan, Huaibo Huang, Zhiying Wu, Bingning Wang, Ran He._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/qhfan/UniPrefill)](https://github.com/qhfan/UniPrefill)

7. [**MInference 1.0: Accelerating Pre-filling for Long-Context LLMs via Dynamic Sparse Attention.**](https://arxiv.org/abs/2407.02490) _Huiqiang Jiang, Yucheng Li, Chengruidong Zhang, Qianhui Wu, Xufang Luo, Surin Ahn, Zhenhua Han, Amir H. Abdi, Dongsheng Li, Chin-Yew Lin, Yuqing Yang, Lili Qiu._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/MInference)](https://github.com/microsoft/MInference)
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://hqjiang.com/minference.html)

8. [**SentenceVAE: Faster, Longer and More Accurate Inference with Next-sentence Prediction for Large Language Models.**](https://arxiv.org/abs/2408.00655) _Hongjun An, Yifan Chen, Xiaozhen Qiao, Zhe Sun, Xuelong Li._ Arxiv 2024.

9. [**DTRNet: Dynamic Token Routing Network to Reduce Quadratic Costs in Transformers.**](https://arxiv.org/abs/2509.00925) _Aman Sharma, Saeed Najafi, Parsa Farinneya, Benyamin Jamialahmadi, Marzieh S. Tahaei, Yuhe Fan, Mehdi Rezagholizadeh, Boxing Chen, Aref Jafari._ Arxiv 2025.

10. [**Inference Time Context Sparsity: Illusion or Opportunity?**](https://arxiv.org/abs/2605.24168) _Sahil Joshi, Prithvi Dixit, Agniva Chowdhury, Anshumali Shrivastava, Joseph E. Gonzalez, Ion Stoica, Kumar Krishna Agrawal, Aditya Desai._ Arxiv 2026.

11. [**SparDA: Sparse Decoupled Attention for Efficient Long-Context LLM Inference.**](https://arxiv.org/abs/2606.04511) _Yaosheng Fu, Guangxuan Xiao, Xin Dong, Song Han, Oreste Villa._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/NVlabs/SparDA)](https://github.com/NVlabs/SparDA)

12. [**How Much Dense Attention is Necessary? Oracle-Guided Sparse Prefill for Full/GQA Layers in Hybrid Long-Context Models.**](https://arxiv.org/abs/2606.07703) _Hongxing Wang, Harenome Razanajato, Zhen Zhang, Yujie Yuan, Hongsheng Liu._ Arxiv 2026.

13. [**Predict, Reuse, and Repair: Accelerating Dynamic Sparse Attention for Long-Context LLM Decoding.**](https://arxiv.org/abs/2606.30389) _Tianyu Wang, Gourav Rattihalli, Aditya Dhakal, Junbo Li, Zhiwei Ren, Dejan Milojicic, Longfei Shangguan._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Tianyu9748/Incremental_FlashAttention)](https://github.com/Tianyu9748/Incremental_FlashAttention)

14. [**CompactAttention: Accelerating Chunked Prefill with Block-Union KV Selection.**](https://arxiv.org/abs/2605.16839) _Jiwon Song, Dongwon Jo, Beomseok Kang, Jae-Joon Kim._ Arxiv 2026.

15. [**Heterogeneous LLM Serving with General-Purpose Processing-Near-Memory for Retrieval-Based Sparse Attention.**](https://arxiv.org/abs/2608.03555) _Hyungkyu Ham, Junhyeong Bae, Seungheon Lee, Myeongjae Jeon, Gwangsun Kim._ Arxiv 2026.

16. [**LOCKS: Page-Local Compact Key Summaries for Efficient Long-Context Decoding.**](https://arxiv.org/abs/2607.24555) _Junsung Hwang._ Arxiv 2026.

17. [**Compute Globally, Materialize Locally: The Memory Contract of Sparse Event-KV.**](https://arxiv.org/abs/2607.23693) _Zefeng Cai, Zerui Cai._ Arxiv 2026.

18. [**Full-Pipeline Inference Optimization for MiMo-V2.5 Series: Pushing Hybrid SWA Efficiency to the Limit.**](https://arxiv.org/abs/2607.13095) _Xiaomi MiMo Team._ Arxiv 2026.

19. [**Vortex: Efficient and Programmable Sparse Attention Serving for AI Agents.**](https://arxiv.org/abs/2606.06453) _Zhuoming Chen, Xinrui Zhong, Qilong Feng, Ranajoy Sadhukhan, Yang Zhou, Michael Qizhe Shieh, Zhihao Jia, Beidi Chen._ Arxiv 2026.

20. [**SAC: Disaggregated KV Cache System for Sparse Attention LLMs with CXL.**](https://arxiv.org/abs/2606.19746) _Ruiyang Ma, Teng Ma, Junru Li, Hantian Zha, Xuchun Shang, Qingda Hu, Zheng Liu, Xinjun Yang, Tao Ma, Guojie Luo._ Arxiv 2026.

21. [**Prefilling-dLLM: Predictive Prefilling for Long-Context Inference in Diffusion Language Models.**](https://arxiv.org/abs/2606.10537) _Jing Xiong, Qi Han, Shansan Gong, Yunta Hsieh, Chengyue Wu, Chaofan Tao, Chenyang Zhao, Ngai Wong._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/menik1126/Prefilling-dLLM)](https://github.com/menik1126/Prefilling-dLLM)

22. [**FlashPrefill V2: Block-Sparse Prefill Attention for Long-Context LLM Serving.**](https://arxiv.org/abs/2608.19758) _Qihang Fan, Huaibo Huang, Zhiying Wu, Bingning Wang, Ran He._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/qhfan/FlashPrefillv2)](https://github.com/qhfan/FlashPrefillv2)

23. [**FLAMIA: FLAsh MIcroscaling Attention for Fast and Causally Safe Training on Blackwell.**](https://arxiv.org/abs/2611.03344) _Fedor Velikonivtsev, Mikhail Koltakov, Denis Kuznedelev._ Arxiv 2026.

24. [**Accelerating Long-Context Decoding in Large-Scale Hybrid LLMs Without Retraining.**](https://arxiv.org/abs/2611.06133) _João Eduardo Batista, Emil Vatai, Mohamed Wahib._ Arxiv 2026.

25. [**ZYFA: Speed and Accuracy of FP8 FlashAttention on AMD CDNA4.**](https://arxiv.org/abs/2611.07496) _Quentin Anthony, Ganesh Bikshandi, Praneeth Medepalli, Stephen Ebert._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Zyphra/zyfa)](https://github.com/Zyphra/zyfa)

26. [**DexAttention: Distributed Sparse Attention through Rapid Online Planning and Persistent GPU Execution.**](https://arxiv.org/abs/2611.23512) _Sirui Chen, Xuehai Qian._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/CsRic/DexAttention)](https://github.com/CsRic/DexAttention)

27. [**XM-Sparse: High-Throughput Sparse-Attention LLM Serving over Scale-up Memory Pools.**](https://arxiv.org/abs/2611.22280) _Yijun Sun, Xudong Liao, Zhuobin Huang, Kai Chen, Nikita Lazarev, Zhizhen Zhong._ Arxiv 2026.

28. [**Accelerating Mixture of Block Attention via Dynamic Routing, KV-Centric Execution and Runtime Pipelining.**](https://arxiv.org/abs/2611.26268) _Yingqi Shi, Junru Lu, Yun Liu, Di Yin, Xing Sun._ Arxiv 2026.

29. [**ANOR: Scaling Sparse Attention with a GPU-PNM Computing Hierarchy.**](https://arxiv.org/abs/2611.30417) _Hyunsu Ye, Hyunmin Choi, Jaehong Cho, Jaeseo Lee, Hyeongseok Gwak, Joohee Lee, Donguk Moon, Woosuk Chung, Hoshik Kim, Kiwan Maeng, Jongse Park._ Arxiv 2026.

30. [**HBFWeave: Coordinating DRAM and High Bandwidth Flash for Sparse LLM Inference.**](https://arxiv.org/abs/2611.39751) _Tenghao Zhao, Shuzhang Zhong, HongKai Liao, Zizhuo Fu, Tongbin Zhao, Yifan Zhou, Weikai Xu, Meng Li._ Arxiv 2026.

31. [**SparseWafer: Fast Dynamic Sparse Prefill on a Wafer-Scale Accelerator.**](https://arxiv.org/abs/2611.39931) _Jianchang Su, Yifan Zhang, Wei Zhang._ Arxiv 2026.

32. [**SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization.**](https://arxiv.org/abs/2612.05716) _Jianxing Xu, Yuanbo Wen, Yihan Wang, Jun Bi, Jianuo Xin, Xiyue Yu, Zidong Du, Qi Guo._ Arxiv 2026.

33. [**DeltaFlow: Extending Systolic Arrays from GEMM to Gated DeltaNet Attention.**](https://arxiv.org/abs/2612.06791) _Shaowei Gu, Qinyan Zhang, Xuerui Qiu, Jiabo Tong, Anjie Hu, Yu Shi, Bo Xu, Guoqi Li._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/PercyHayes/DeltaFlow)](https://github.com/PercyHayes/DeltaFlow)

34. [**RIHA: An RRAM-in-HBM Architecture for Capacity and Bandwidth Scaling in Long-Context LLM Inference.**](https://arxiv.org/abs/2612.07388) _Haoran Wang, Jie Ren, Nazek El-Atab._ Arxiv 2026.

35. [**Prefill Does Not Need the Full FFN.**](https://arxiv.org/abs/2612.10178) _Zhiyuan Wang, Xuan Luo, Sirui Zeng, Xifeng Yan._ Arxiv 2026.

36. [**A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs.**](https://arxiv.org/abs/2612.12722) _Guowei Zhu._ Arxiv 2026.

37. [**Architecture-aware Kimi Delta Attention Inference on AMX CPUs.**](https://arxiv.org/abs/2612.12960) _Yukun Zhou, Yiming Qiao, Guangxin He._ Arxiv 2026.

38. [**KFC: A Language and Compiler for Overlapping Compute and I/O on Hybrid HBM-HBF GPUs.**](https://arxiv.org/abs/2612.15049) _Zhuoran Li, Wei Kong, Xuxiao Yang, Zhuohang Bian, Yibo Zhao, Ling Liang, Guangyu Sun, Teng Ma, Youwei Zhuo._ Arxiv 2026.

39. [**Accelerating Learned Sparse Attention via Low-bit Indexing with Grouped Execution and Refinement.**](https://arxiv.org/abs/2612.17562) _Jiayang Shi, Zhichao Sun, Tao Ji, Tao Gui, Qi Zhang, Xuanjing Huang._ Arxiv 2026.

40. [**Characterizing Grouped-Query Attention on Bank-Level Processing-in-Memory.**](https://arxiv.org/abs/2612.31869) _Gunjan Jha, Anshul Jha, Jeeho Ryoo, Eugene John._ Arxiv 2026.

41. [**SSP: Self-Speculative Prefill.**](https://arxiv.org/abs/2612.33266) _Jing Zhang, Zuqi Zhang, Yifeng Yuan, Wei-Han Yu, Ka-Fai Un, Jiawei Xu._ Arxiv 2026.

42. [**REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches.**](https://arxiv.org/abs/2612.34146) _Qian Xu, Feng Zhang, Wenhao Li, Yuhao Shen, Jinyang Wu, Yifei Xia, Haofeng Xu, Kun Chen, Jun Zhang, Mengsi Lyu, Zhou You, Ruidi Zhu, Lingxiao Wang, Tiezhu Gao, Yonghua Lin, Zhuo Chen, Xiaoyong Du._ ICLR 2027.

43. [**Multi-Stage Approximate Top-k Selection with Hardware-Aware Optimizer on Vector Processors.**](https://arxiv.org/abs/2612.34744) _Simon Haepers, Robin Geens, Chao Fang, Marian Verhelst._ Arxiv 2026.

#### 17.4 System & Serving Optimization

1. [**EPIC: Efficient Position-Independent Context Caching for Serving Large Language Models.**](https://arxiv.org/abs/2410.15332) _Junhao Hu, Wenrui Huang, Haoyi Wang, Weidong Wang, Tiancheng Hu, Qin Zhang, Hao Feng, Xusheng Chen, Yizhou Shan, Tao Xie._ Arxiv 2024.

2. [**BatchLLM: Optimizing Large Batched LLM Inference with Global Prefix Sharing and Throughput-oriented Token Batching.**](https://arxiv.org/abs/2412.03594) _Zhen Zheng, Xin Ji, Taosong Fang, Fanghao Zhou, Chuanjie Liu, Gang Peng._ Arxiv 2024.

3. [**LServe: Efficient Long-sequence LLM Serving with Unified Sparse Attention.**](https://arxiv.org/abs/2502.14866) _Shang Yang, Junxian Guo, Haotian Tang, Qinghao Hu, Guangxuan Xiao, Jiaming Tang, Yujun Lin, Zhijian Liu, Yao Lu, Song Han._ MLSys 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/mit-han-lab/omniserve)](https://github.com/mit-han-lab/omniserve)

4. [**LoopServe: An Adaptive Dual-phase LLM Inference Acceleration System for Multi-Turn Dialogues.**](https://arxiv.org/abs/2507.13681) _Haoyang Li, Zhanchao Xu, Yiming Li, Xuejia Chen, Darian Li, Anxin Tian, Qingfa Xiao, Cheng Deng, Jun Wang, Qing Li, Lei Chen, Mingxuan Yuan._ Arxiv 2025.

5. [**Online Scheduling for LLM Inference with KV Cache Constraints.**](https://arxiv.org/abs/2502.07115) _Patrick Jaillet, Jiashuo Jiang, Chara Podimata, Zijie Zhou._ Arxiv 2025.

6. [**FlowKV: A Disaggregated Inference Framework with Low-Latency KV Cache Transfer and Load-Aware Scheduling.**](https://arxiv.org/abs/2504.03775) _Weiqing Li, Guochao Jiang, Xiangyong Ding, Zhangcheng Tao, Chuzhan Hao, Chenfeng Xu, Yuewei Zhang, Hao Wang._ Arxiv 2025.

7. [**Apt-Serve: Adaptive Request Scheduling on Hybrid Cache for Scalable LLM Inference Serving.**](https://arxiv.org/abs/2504.07494) _Shihong Gao, Xin Zhang, Yanyan Shen, Lei Chen._ Arxiv 2025.

8. [**CALVO: Cache-Aware LLM Serving for Network-Intensive Inference.**](https://arxiv.org/abs/2603.21257) _Weiye Wang, Chen Chen, Junxue Zhang, Zhusheng Wang, Hui Yuan, Zixuan Guan, Xiaolong Zheng, Qizhen Weng, Yin Chen, Minyi Guo._ Arxiv 2026.

9. [**TokenDance: Scaling Multi-Agent LLM Serving via Collective KV Cache Sharing.**](https://arxiv.org/abs/2604.03143) _Zhuohang Bian, Feiyang Wu, Chengrui Zhang, Hangcheng Dong, Yun Liang, Youwei Zhuo._ Arxiv 2026.

10. [**KVServe: Service-Aware KV Cache Compression for Communication-Efficient Disaggregated LLM Serving.**](https://arxiv.org/abs/2605.13734) _Zedong Liu, Xinyang Ma, Dejun Luo, Hairui Zhao, Bing Lu, Wenjing Huang, Yida Gu, Xingchen Liu, Zheng Wei, Jinyang Liu, Dingwen Tao, Guangming Tan._ SIGCOMM 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/hpdps-group/KVServe)](https://github.com/hpdps-group/KVServe)

11. [**Tutti: Making SSD-Backed KV Cache Practical for Long-Context LLM Serving.**](https://arxiv.org/abs/2605.03375) _Shi Qiu, Yifan Hu, Xintao Wang, Wenhao Zhu, Jianqin Yan, Hao Chen, Kaiqiang Xu, Kai Chen, Yiming Zhang._ Arxiv 2026.

12. [**Parallel Context Compaction for Long-Horizon LLM Agent Serving.**](https://arxiv.org/abs/2605.23296) _Musa Cim, Burak Topcu, Chita Das, Mahmut Taylan Kandemir._ Arxiv 2026.

13. [**RedKnot: Efficient Long-Context LLM Serving with Head-Aware KV Reuse and SegPagedAttention.**](https://arxiv.org/abs/2606.06256) _Yang Liu, ZhaoKai Luo, HuaYi Jin, ZhiYong Wang, RuoZhou He, BoYu Wang, Guanjie Chen, Junhao Hu._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/rednote-machine-learning/RedKnot)](https://github.com/rednote-machine-learning/RedKnot)

14. [**Runtime Observability for Heterogeneous Attention Memory.**](https://arxiv.org/abs/2608.05863) _Fanzhe Wei, Li Liu, Ziyang Wang, Chenyu Wang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/metask-ai/witprobe-attention-memory)](https://github.com/metask-ai/witprobe-attention-memory)

15. [**An Internet for the KV Cache: Rethinking Classical Infrastructure Boundaries in the LLM Inference Age.**](https://arxiv.org/abs/2608.01526) _Siddhant Ray, Nick Feamster, Junchen Jiang._ Arxiv 2026.

16. [**Robust KV Cache Management for LLM Serving under Output Token Length Uncertainty.**](https://arxiv.org/abs/2607.16892) _Jiaming Cheng, Duong The Do, Duong Tung Nguyen._ Arxiv 2026.

17. [**HYPIC: Accelerating Hybrid-Attention LLM Serving with Position-Independent Caching.**](https://arxiv.org/abs/2607.01299) _Yifei Liu, Juntong Wu, Yang Liu, Junhao Hu, Minghao Li, Xiaoxu Chen, Weihang Chen._ Arxiv 2026.

18. [**Leyline: KV Cache Directives for Agentic Inference.**](https://arxiv.org/abs/2606.01065) _Bole Ma, Jan Eitzinger, Harald Koestler._ Arxiv 2026.

19. [**PersistentKV: Page-Aware Decode Scheduling for Long-Context LLM Serving on Commodity GPUs.**](https://arxiv.org/abs/2606.26666) _Muhammad Ahmed._ Arxiv 2026.

20. [**SwiftCache: Efficient LLM Serving for Multi-turn Conversations with Heterogeneous KV Cache Sharing.**](https://arxiv.org/abs/2606.16135) _Jianmin Hu, Minxian Xu, Sa Wang, Chong Ma, Min Shen, Kejiang Ye, Lin Qu, Chengzhong Xu._ Arxiv 2026.

21. [**SparseEngine: Sparse-First Inference Engine.**](https://arxiv.org/abs/2609.39068) _Jitai Hao, Quansheng Gu, Qiang Huang, Jun Yu._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/CURRENTF/SparseEngine)](https://github.com/CURRENTF/SparseEngine)

22. [**Empowering Hybrid Attention Models on NPUs.**](https://arxiv.org/abs/2609.32114) _Yinyuan Zhang, Daliang Xu, Xiaolong Huang, Wangsong Yin, Yun Ma, Mengwei Xu, Gang Huang._ Arxiv 2026.

23. [**Native Dual Pools or Shared Paging? Memory Organization for Concurrent Hybrid LLM Serving.**](https://arxiv.org/abs/2610.15755) _Dongwook Kang._ Arxiv 2026.

24. [**Local Inference of LLMs on Long Contexts: A Data Systems Perspective.**](https://arxiv.org/abs/2610.28223) _Mattias Dürrmeier, Alberto Lerner._ Arxiv 2026.

25. [**The SIMPLE Law for Energy Cost of LLM Inference.**](https://arxiv.org/abs/2611.03330) _Hiari Pizzini Cavagna, Andrea Proia, Daniele Cesarini, Zeynep Kiziltan, Andrea Bartolini._ Arxiv 2026.

26. [**Evolving Infra: Agent-Adaptive LLM Serving at Scale.**](https://arxiv.org/abs/2611.12304) _Hao Kang, Weili Xu, Ziyang Li, Zheng Du, Hanchen Li, Tian Xia, Song Bian, Tushar Krishna, Huizi Mao, Ion Stoica, Song Han._ Arxiv 2026.

27. [**Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving.**](https://arxiv.org/abs/2611.13412) _Wen Huang, Jack Liu._ Arxiv 2026.

28. [**Making Preemption Productive in Long-Output LLM Serving.**](https://arxiv.org/abs/2611.20106) _Ziji Shi, Xinyi Wan, Chaoyi Ruan, Guangxing Huang, Min Lin, Jialin Li._ Arxiv 2026.

29. [**Measuring and Charging for Retained Context in Long-Context LLM Services.**](https://arxiv.org/abs/2611.24071) _Yi Lu, Qianshi Lin, Yumeng Yang, Hongxia Wang._ Arxiv 2026.

30. [**Contexture: Runtime Context Eviction for High-Throughput Agent Serving.**](https://arxiv.org/abs/2611.26980) _Colin Hong, Bryan Shan, Wei Siong Pang, Chengzhi Lu, Xu Guo, Nitin Shivaraman, Tao Luo, Esha Choukse, Kisson Lin, Dmitrii Ustiugov._ Arxiv 2026.

31. [**Can Agent Harnesses and Inference Engines Hear Each Other? The HEAR Protocol for Agentic LLM Serving.**](https://arxiv.org/abs/2610.06597) _Jiaqi Zhao, Haodong Chen, Jitai Hao, Wei Zhao, Jinghao Pang, Qiang Huang, Jun Yu._ Arxiv 2026.

32. [**RebaseKV: Hiding Prefill Latency in Multi-Agent LLMs via Optimistic Cache Alignment.**](https://arxiv.org/abs/2611.35764) _Jiayu Qin, Ankith M S, Harpreet Kaur, Kevin Zhai, Sumit Negi, Changyou Chen._ Arxiv 2026.

33. [**SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services.**](https://arxiv.org/abs/2611.37527) _Xijia Feng, Han Qiu, Jianshuo Dong, Biplab Sikdar._ EACL 2027 Findings.

34. [**IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving.**](https://arxiv.org/abs/2611.41127) _Yuzheng Wang, Yilong Luo, Junhao Hu, Tiancheng Hu, Wenbo Wu, Wenpin Jiao, Zhongzhe Hu, Tao Xie._ Arxiv 2026.

35. [**CED-Loop: Depth Looping for Memory-Bound Decoder Inference.**](https://arxiv.org/abs/2612.07005) _Xinyu Nan, Zinan Wang, He Huang, Zhiyuan Lin, Zhenzhe Sun, Peng Geng._ Arxiv 2026.

36. [**DepthPivot: Moving the Prefill-Decode Boundary in LLM Serving.**](https://arxiv.org/abs/2612.07221) _Hao Zhou, Long Zhou, Mëmëdhe Ibrahimi, Sebastiano Miano, Xin Zhang, Zheng Zhang, Francesco Musumeci, Massimo Tornatore._ Arxiv 2026.

37. [**LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs.**](https://arxiv.org/abs/2612.08874) _Taehwan Park, Joonha Park, Jaeyun Shim, Seonjin Na, Taesik Gong._ Arxiv 2026.

38. [**Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving.**](https://arxiv.org/abs/2612.10091) _Chao Wang, Ye Liu, Siyu Li, Qing Yang, Jin Wei, Gai Liu._ Arxiv 2026.

39. [**SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload.**](https://arxiv.org/abs/2612.11196) _Jie Dai, Meng Hao, Weizhe Zhang, Jiaxi Li, Hongwei Yang, Hui He, Desheng Wang._ Arxiv 2026.

40. [**Rhapsody: Efficient LLM Decoding at Scale via GPU-CSD Orchestration.**](https://arxiv.org/abs/2612.14422) _Chenxuan Yao, Hua Cheng, Mingqi Li, Feifan Liu, Lin Wang, Yuchong Hu, Chuang Gan, Dan Feng, Shai Aviram Bergman, Ji Zhang._ Arxiv 2026.

41. [**Jumpin' Jack Flash: Enabling Long-context Decoding at Scale with ASU.**](https://arxiv.org/abs/2612.14543) _Chenxuan Yao, Longfei Luo, Erci Xu, Yuchong Hu, Yixiao Gao, Jun Liu, Gong Zhang, Shai Aviram Bergman, Ji Zhang._ Arxiv 2026.

42. [**Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving.**](https://arxiv.org/abs/2612.14893) _Tiancheng Zhang, Yunfeng Zhao, Cheng Zhang, Xiaofei Wang._ Arxiv 2026.

43. [**MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design.**](https://arxiv.org/abs/2612.15467) _Yongjun He, Boran Han, Annan Yu, Yu Huang, Xiyuan Zhang, Bernie Wang, Shuai Zhang._ Arxiv 2026.

44. [**LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers.**](https://arxiv.org/abs/2612.17080) _Jiayu Qin, Shipeng Bai, You Wu, Hong Liu, Xili Wang, Pingwei Sun, Jianchao Tan, Jiacheng Li, He Zhang, Yifan Lu, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai._ Arxiv 2026.

45. [**Qwen4-35B-A3B on One H100: A Deployment-Centric Analysis of a Hybrid Linear/Sparse-Attention Mixture-of-Experts Model.**](https://arxiv.org/abs/2612.17856) _Divakar Kumar Yadav, Deepak Kumar, Tian Zhao._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/divakar-yadav/qwen4-h100-serving)](https://github.com/divakar-yadav/qwen4-h100-serving)

46. [**LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity.**](https://arxiv.org/abs/2612.20507) _Sukmin Cho, Jihoon Kim, Seungjae Moon, Sangjin Choi, Youngjin Kwon._ Arxiv 2026.

47. [**PD Next: Reconciling Prefill and Decode for High-Goodput Sparse-Attention MoE Serving.**](https://arxiv.org/abs/2612.26609) _Hao Yin, Yichen Wang, Hanrui Zhang, Fangyong Jin, Junping Zhao._ Arxiv 2026.

48. [**Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents.**](https://arxiv.org/abs/2612.28038) _Haoxuan Jia, Yingguang Yang, Yang Liu, Shang Luo, Chenhao Wu, Yangming Li, Yancheng Chen, Kefu Xu, Congjing Ran, Hao Peng, Philip S. Yu, Bin Chong._ Arxiv 2026.

49. [**Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving.**](https://arxiv.org/abs/2612.29390) _Akshat Valse, Mahdi Samani, Ali Jannesari._ Arxiv 2026.

50. [**Big Model, Fixed GPUs: Multi-GPU LLM Inference That Fits, Runs Fast, and Stays Accurate.**](https://arxiv.org/abs/2612.31723) _Luv Verma._ Arxiv 2026.

51. [**ORAS: Opportunistic Runahead for Memory-Constrained Agent Serving.**](https://arxiv.org/abs/2612.31797) _Eunyeong Cho, Jinha Chung, Jehyeon Bang, Minsoo Rhu._ Arxiv 2026.

52. [**Portix: Efficient LLM Inference Rescheduling via Progressive KV Cache Migration.**](https://arxiv.org/abs/2612.31839) _Yu Zhao, Shihao Zhou, Boyu Liu, Zaige Fei, Han Tian, Di Chai, Dian Shen, Junxue Zhang._ Arxiv 2026.

53. [**Loop.xpu: Efficient Looped Language Model Inference on Heterogeneous Mobile SoCs.**](https://arxiv.org/abs/2612.32117) _Hailong Zou, Taohong Han, Maoliang Li, Yuze Lei, Jiayu Chen, Zihao Zheng, Jiawei Yang, Xiang Chen._ Arxiv 2026.

54. [**MoE-Suika: Reusing Quantized Draft Weights for Lossless MoE Expert Offloading.**](https://arxiv.org/abs/2612.32217) _Peirui Liu, Jiacheng Liu, Han Yang, Haozhe Wei, Wenfeng Wang, Xiaofeng Hou._ Arxiv 2026.

55. [**Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference.**](https://arxiv.org/abs/2612.32537) _Michael Gschwind, Julien Demouth, Carlo del Mundo, Trenton Starkey, Mike Houston._ Arxiv 2026.

56. [**SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity.**](https://arxiv.org/abs/2612.32668) _Yufan Du, Yuhang Du, Chengxuan Wang, Zishen Wan, Shan Yu, Xuanfei Ren, Zifan He, Zijian Ding, Blaise Tine, Jason Cong._ Arxiv 2026.

57. [**RackRelay: Dynamic, High-Density Multi-LLM Serving on Rack-Scale GPUs.**](https://arxiv.org/abs/2612.32713) _Yiming Xiang, Haiyang Shi, Jiaxin Shan, Emmett Witchel, Liguang Xie._ Arxiv 2026.

58. [**CoordFlow: Taming PCIe Contention Collapse via Time-Shared Link Scheduling for LLM Serving.**](https://arxiv.org/abs/2612.33453) _Desen Sun, Sihang Liu._ Arxiv 2026.

59. [**Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs.**](https://arxiv.org/abs/2612.33869) _Haoyu Gong, Zhaokang Ke, David Du._ Arxiv 2026.

60. [**How Inference Changes LLMs from Black Box to White Box: Unified-Memory Prototyping, Zero-Patch vLLM and SGLang Plug-ins, and Cross-Engine Equivalence.**](https://arxiv.org/abs/2612.33896) _Jioh Jung._ Arxiv 2026.

61. [**Hierarchical Adaptive Token Offloading for Device-Edge Collaborative LLM Inference with Speculative Decoding.**](https://arxiv.org/abs/2612.34111) _Zengzipeng Tang, Yuxuan Sun, Jialin Dong, Sheng Zhou, Zhisheng Niu._ Arxiv 2026.

62. [**Mixture of Components (MoC): Composable Models and Efficient Serving for Long-Horizon Physical AI Inference.**](https://arxiv.org/abs/2612.35034) _Siddhant Ray, Ganesh Ananthanarayanan, Xenofon Foukas, Sanjeev Mehrotra, Bozidar Radunovic, Nick Feamster, Junchen Jiang._ Arxiv 2026.

63. [**Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable.**](https://arxiv.org/abs/2612.35423) _Jerry Bao._ Arxiv 2026.

64. [**CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents.**](https://arxiv.org/abs/2612.35695) _Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh._ Arxiv 2026.

65. [**H-OPT: Drafting Beyond Verification for Expert Caching in MoE Inference.**](https://arxiv.org/abs/2612.35846) _Omar, Yunzhao, Z. Jonny, Y. Charlie._ Arxiv 2026.

66. [**Duet: Harmonizing Compute and Memory Demands for LLM Decoding.**](https://arxiv.org/abs/2612.35933) _Cong Guo, Xuanzeng Song, Bowen Duan, Haoxuan Shan, Chiyue Wei, Yuzhe Fu, Adnan Aziz, Hai Li, Yiran Chen._ HPCA 2027.

67. [**When Power Is the Limit: Power-Aware Planning for LLM Training and Serving on AMD Instinct GPUs.**](https://arxiv.org/abs/2612.35957) _Anshu Raina, Rajesh Poornachandran, Yanyuan Qin, Kailash Gogineni, Ravi Gupta, Shiksha Patel, Peyman Razaghi, Lorri Rao, Yao Fu, Meena Arunachalam, Zhenyu Gu, Emad Barsoum._ Arxiv 2026.

68. [**LLM-PTP: A Transparent and Adaptive GPU+PIM Co-Design for LLM Inference.**](https://arxiv.org/abs/2612.36251) _Gang Liu, Guizhe Zhang, Junyan Hu, Jianguo Chen, Lixin Duan._ ICCD 2026.

69. [**SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving.**](https://arxiv.org/abs/2612.36498) _Hyejung Hwang, Jaeyoung Sim, Yuhsing Li, Ganghyun Kim, Chaerim Lim, Rathijit Sen, Jinkyu Jeong, Sangming Jung, Dongwook Kim, Takki Yu, Kwanghyun Park._ INFOCOM 2027.
