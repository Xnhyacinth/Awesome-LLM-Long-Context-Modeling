# 2. Efficient Attention

[← Back to README](../README.md#-papers)

<!-- chapter-toc -->
- [2.1 Sparse Attention](#21-sparse-attention)
- [2.2 Linear Attention](#22-linear-attention)
- [2.3 Memory / IO-Aware Kernels](#23-memory--io-aware-kernels)
- [2.4 Latent / Alternative Attention](#24-latent--alternative-attention)
<!-- /chapter-toc -->

#### 2.1 Sparse Attention

1. [**Generating Long Sequences with Sparse Transformers.**](https://arxiv.org/abs/1904.10509) _Rewon Child, Scott Gray, Alec Radford, Ilya Sutskever._ Arxiv 2019.

2. [**Blockwise selfattention for long document understanding.**](https://aclanthology.org/2020.findings-emnlp.232/) _Jiezhong Qiu, Hao Ma, Omer Levy, Wen-tau Yih, Sinong Wang, Jie Tang._ EMNLP 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/xptree/BlockBERT)](https://github.com/xptree/BlockBERT)

3. [**Longformer: The Long-Document Transformer.**](https://arxiv.org/abs/2004.05150) _Iz Beltagy, Matthew E. Peters, Arman Cohan._ Arxiv 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/allenai/longformer)](https://github.com/allenai/longformer)

4. [**ETC: Encoding Long and Structured Inputs in Transformers.**](https://aclanthology.org/2020.emnlp-main.19/) _Joshua Ainslie, Santiago Ontanon, Chris Alberti, Vaclav Cvicek, Zachary Fisher, Philip Pham, Anirudh Ravula, Sumit Sanghai, Qifan Wang, Li Yang._ EMNLP 2020.

5. [**Big Bird: Transformers for Longer Sequences.**](https://papers.nips.cc/paper/2020/hash/c8512d142a2d849725f31a9a7a361ab9-Abstract.html) _Manzil Zaheer, Guru Guruganesh, Kumar Avinava Dubey, Joshua Ainslie, Chris Alberti, Santiago Ontanon, Philip Pham, Anirudh Ravula, Qifan Wang, Li Yang, Amr Ahmed._ NeurIPS 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/google-research/bigbird)](https://github.com/google-research/bigbird)

6. [**Reformer: The efficient transformer.**](https://arxiv.org/abs/2001.04451) _Nikita Kitaev, Łukasz Kaiser, Anselm Levskaya._ ICLR 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/lucidrains/reformer-pytorch)](https://github.com/lucidrains/reformer-pytorch)

7. [**Sparse Sinkhorn Attention.**](https://arxiv.org/abs/2002.11296) _Yi Tay, Dara Bahri, Liu Yang, Donald Metzler, Da-Cheng Juan._ ICML 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/lucidrains/sinkhorn-transformer)](https://github.com/lucidrains/sinkhorn-transformer)

8. [**Sparse and continuous attention mechanisms.**](https://arxiv.org/abs/2006.07214) _André F. T. Martins, António Farinhas, Marcos Treviso, Vlad Niculae, Pedro M. Q. Aguiar, Mário A. T. Figueiredo._ NIPS 2020.

9. [**Efficient Content-Based Sparse Attention with Routing Transformers.**](https://aclanthology.org/2021.tacl-1.4/) _Aurko Roy, Mohammad Saffar, Ashish Vaswani, David Grangier._ TACL 2021. [![GitHub Repo stars](https://img.shields.io/github/stars/lucidrains/routing-transformer)](https://github.com/lucidrains/routing-transformer)

10. [**LongT5: Efficient text-to-text transformer for long sequences.**](https://aclanthology.org/2022.findings-naacl.55/) _Mandy Guo, Joshua Ainslie, David Uthus, Santiago Ontanon, Jianmo Ni, Yun-Hsuan Sung, Yinfei Yang._ NAACL 2022. [![GitHub Repo stars](https://img.shields.io/github/stars/google-research/longt5)](https://github.com/google-research/longt5)

11. [**Efficient Long-Text Understanding with Short-Text Models.**](https://aclanthology.org/2023.tacl-1.17/) _Maor Ivgi, Uri Shaham, Jonathan Berant._ TACL 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/Mivg/SLED)](https://github.com/Mivg/SLED)

12. [**Parallel Context Windows for Large Language Models.**](https://aclanthology.org/2023.acl-long.352/) _Nir Ratner, Yoav Levine, Yonatan Belinkov, Ori Ram, Inbal Magar, Omri Abend, Ehud Karpas, Amnon Shashua, Kevin Leyton-Brown, Yoav Shoham._ ACL 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/AI21Labs/Parallel-Context-Windows)](https://github.com/AI21Labs/Parallel-Context-Windows)

13. [**Unlimiformer: Long-Range Transformers with Unlimited Length Input.**](https://arxiv.org/abs/2305.01625) _Amanda Bertsch, Uri Alon, Graham Neubig, Matthew R. Gormley._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/abertsch72/unlimiformer)](https://github.com/abertsch72/unlimiformer)

14. [**Landmark Attention: Random-Access Infinite Context Length for Transformers.**](https://arxiv.org/abs/2305.16300) _Amirkeivan Mohtashami, Martin Jaggi_ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/epfml/landmark-attention)](https://github.com/epfml/landmark-attention)

15. [**LONGNET: Scaling Transformers to 1,000,000,000 Tokens.**](https://arxiv.org/abs/2307.02486) _Jiayu Ding, Shuming Ma, Li Dong, Xingxing Zhang, Shaohan Huang, Wenhui Wang, Nanning Zheng, Furu Wei._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/kyegomez/LongNet)](https://github.com/kyegomez/LongNet)

16. [**MEGABYTE: Predicting Million-byte Sequences with Multiscale Transformers.**](https://arxiv.org/abs/2305.07185) _Lili Yu, Dániel Simig, Colin Flaherty, Armen Aghajanyan, Luke Zettlemoyer, Mike Lewis._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/lucidrains/MEGABYTE-pytorch)](https://github.com/lucidrains/MEGABYTE-pytorch)

17. [**Dynamic Context Pruning for Efficient and Interpretable Autoregressive Transformers.**](https://arxiv.org/abs/2305.15805) _Sotiris Anagnostidis, Dario Pavllo, Luca Biggio, Lorenzo Noci, Aurelien Lucchi, Thomas Hofmann._ Arxiv 2023.

18. [**Long-range Language Modeling with Self-retrieval.**](https://arxiv.org/abs/2306.13421) _Ohad Rubin, Jonathan Berant._ Arxiv 2023.

19. [**Max-Margin Token Selection in Attention Mechanism.**](https://arxiv.org/abs/2306.13596) _Davoud Ataee Tarzanagh, Yingcong Li, Xuechen Zhang, Samet Oymak._ Arxiv 2023.

20. [**Chunk, Align, Select: A Simple Long-sequence Processing Method for Transformers.**](https://arxiv.org/abs/2308.13191) _Jiawen Xie, Pengyu Cheng, Xiao Liang, Yong Dai, Nan Du._ Arxiv 2023.

21. [**Sparse Token Transformer with Attention Back Tracking.**](https://openreview.net/forum?id=VV0hSE8AxCw) _Heejun Lee, Minki Kang, Youngwan Lee, Sung Ju Hwang._ ICLR 2023.

22. [**Empower Your Model with Longer and Better Context Comprehension.**](https://arxiv.org/pdf/2307.13365v2.pdf) _YiFei Gao, Lei Wang, Jun Fang, Longhua Hu, Jun Cheng._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/yileijin/attention-transition)](https://github.com/yileijin/attention-transition)

23. [**Efficient Streaming Language Models with Attention Sinks.**](https://arxiv.org/pdf/2309.17453.pdf) _Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han, Mike Lewis._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/mit-han-lab/streaming-llm)](https://github.com/mit-han-lab/streaming-llm)

24. [**HyperAttention: Long-context Attention in Near-Linear Time.**](https://arxiv.org/abs/2310.05869) _Insu Han, Rajesh Jayaram, Amin Karbasi, Vahab Mirrokni, David P. Woodruff, Amir Zandieh._ Arxiv 2023.

25. [**Fovea Transformer: Efficient Long-Context Modeling with Structured Fine-to-Coarse Attention.**](https://arxiv.org/pdf/2311.07102v1.pdf) _Ziwei He,Jian Yuan,Le Zhou,Jingwen Leng,Bo Jiang._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/ZiweiHe/Fovea-Transformer)](https://github.com/ZiweiHe/Fovea-Transformer)

26. [**LongHeads: Multi-Head Attention is Secretly a Long Context Processor.**](https://arxiv.org/abs/2402.10685) _Yi Lu, Xin Zhou, Wei He, Jun Zhao, Tao Ji, Tao Gui, Qi Zhang, Xuanjing Huang._ Arxiv 2024.

27. [**Zebra: Extending Context Window with Layerwise Grouped Local-Global Attention.**](https://arxiv.org/abs/2312.08618) _Kaiqiang Song, Xiaoyang Wang, Sangwoo Cho, Xiaoman Pan, Dong Yu._ Arxiv 2023.

28. [**Sequence can Secretly Tell You What to Discard.**](https://arxiv.org/abs/2404.15949) _Jincheng Dai, Zhuowei Huang, Haiyun Jiang, Chen Chen, Deng Cai, Wei Bi, Shuming Shi._ Arxiv 2024.

29. [**SinkLoRA: Enhanced Efficiency and Chat Capabilities for Long-Context Large Language Models.**](https://arxiv.org/abs/2406.05678) _Hengyu Zhang._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/Dexter-GT-86/SinkLoRA)](https://github.com/Dexter-GT-86/SinkLoRA)

30. [**HiP Attention: Sparse Sub-Quadratic Attention with Hierarchical Attention Pruning.**](https://arxiv.org/abs/2406.09827) _Heejun Lee, Geon Park, Youngwan Lee, Jina Kim, Wonyoung Jeong, Myeongjae Jeon, Sung Ju Hwang._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/DeepAuto-AI/hip-attention)](https://github.com/DeepAuto-AI/hip-attention)

31. [**Taking a Deep Breath: Enhancing Language Modeling of Large Language Models with Sentinel Tokens.**](https://arxiv.org/abs/2406.10985) _Weiyao Luo, Suncong Zheng, Heming Xia, Weikang Wang, Yan Lei, Tianyu Liu, Shuang Chen, Zhifang Sui._ Arxiv 2024.

32. [**MoA: Mixture of Sparse Attention for Automatic Large Language Model Compression.**](https://arxiv.org/abs/2406.14909) _Weiyao Luo, Suncong Zheng, Heming Xia, Weikang Wang, Yan Lei, Tianyu Liu, Shuang Chen, Zhifang Sui._ Arxiv 2024.

33. [**Sparser is Faster and Less is More: Efficient Sparse Attention for Long-Range Transformers.**](https://arxiv.org/abs/2406.16747) _Chao Lou, Zixia Jia, Zilong Zheng, Kewei Tu._ Arxiv 2024.

34. [**Near-Lossless Acceleration of Long Context LLM Inference with Adaptive Structured Sparse Attention.**](https://arxiv.org/abs/2406.15486) _Qianchao Zhu, Jiangfei Duan, Chang Chen, Siran Liu, Xiuhong Li, Guanyu Feng, Xin Lv, Huanqi Cao, Xiao Chuanfu, Xingcheng Zhang, Dahua Lin, Chao Yang._ Arxiv 2024.

35. [**Weighted Grouped Query Attention in Transformers.**](https://arxiv.org/abs/2407.10855) _Sai Sena Chinnakonduru, Astarag Mohapatra._ Arxiv 2024.

36. [**Selective Attention Improves Transformer.**](https://arxiv.org/abs/2410.02703) _Yaniv Leviathan, Matan Kalman, Yossi Matias._ Arxiv 2024.

37. [**TidalDecode: Fast and Accurate LLM Decoding with Position Persistent Sparse Attention.**](https://arxiv.org/abs/2410.05076) _Lijie Yang, Zhihao Zhang, Zhuofu Chen, Zikun Li, Zhihao Jia._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/DerrickYLJ/TidalDecode)](https://github.com/DerrickYLJ/TidalDecode)

38. [**FltLM: An Intergrated Long-Context Large Language Model for Effective Context Filtering and Understanding.**](https://arxiv.org/abs/2410.06886) _Jingyang Deng, Zhengyang Shen, Boyang Wang, Lixin Su, Suqi Cheng, Ying Nie, Junfeng Wang, Dawei Yin, Jinwen Ma._ Arxiv 2024.

39. [**Beyond Linear Approximations: A Novel Pruning Approach for Attention Matrix.**](https://arxiv.org/abs/2410.11261) _Yingyu Liang, Jiangxuan Long, Zhenmei Shi, Zhao Song, Yufa Zhou._ Arxiv 2024.

40. [**Extra Global Attention Designation Using Keyword Detection in Sparse Transformer Architectures.**](https://arxiv.org/abs/2410.08971) _Evan Lucas, Dylan Kangas, Timothy C Havens._ Arxiv 2024.

41. [**SeerAttention: Learning Intrinsic Sparse Attention in Your LLMs.**](https://arxiv.org/abs/2410.13276) _Yizhao Gao, Zhichen Zeng, Dayou Du, Shijie Cao, Hayden Kwok-Hay So, Ting Cao, Fan Yang, Mao Yang._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/SeerAttention)](https://github.com/microsoft/SeerAttention)

42. [**Selective Attention: Enhancing Transformer through Principled Context Control.**](https://arxiv.org/abs/2411.12892) _Xuechen Zhang, Xiangyu Chang, Mingchen Li, Amit Roy-Chowdhury, Jiasi Chen, Samet Oymak._ NeurIPS 2024.

43. [**Core Context Aware Attention for Long Context Language Modeling.**](https://arxiv.org/abs/2412.12465) _Yaofo Chen, Zeng You, Shuhai Zhang, Haokun Li, Yirui Li, Yaowei Wang, Mingkui Tan._ Arxiv 2024.

44. [**Inference-time sparse attention with asymmetric indexing.**](https://arxiv.org/abs/2502.08246) _Pierre-Emmanuel Mazaré, Gergely Szilvasy, Maria Lomeli, Francisco Massa, Naila Murray, Hervé Jégou, Matthijs Douze._ Arxiv 2025.

45. [**Top-Theta Attention: Sparsifying Transformers by Compensated Thresholding.**](https://arxiv.org/abs/2502.08363) _Konstantin Berestizshevsky, Renzo Andri, Lukas Cavigelli._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/kostyanoob/top-theta-attention)](https://github.com/kostyanoob/top-theta-attention)

46. [**MoBA: Mixture of Block Attention for Long-Context LLMs.**](https://arxiv.org/abs/2502.13189) _Enzhe Lu, Zhejun Jiang, Jingyuan Liu, Yulun Du, Tao Jiang, Chao Hong, Shaowei Liu, Weiran He, Enming Yuan, Yuzhi Wang, Zhiqi Huang, Huan Yuan, Suting Xu, Xinran Xu, Guokun Lai, Yanru Chen, Huabin Zheng, Junjie Yan, Jianlin Su, Yuxin Wu, Neo Y. Zhang, Zhilin Yang, Xinyu Zhou, Mingxing Zhang, Jiezhong Qiu._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/MoonshotAI/MoBA)](https://github.com/MoonshotAI/MoBA)

47. [**Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention.**](https://arxiv.org/abs/2502.11089) _Jingyang Yuan, Huazuo Gao, Damai Dai, Junyu Luo, Liang Zhao, Zhengyan Zhang, Zhenda Xie, Y. X. Wei, Lean Wang, Zhiping Xiao, Yuqing Wang, Chong Ruan, Ming Zhang, Wenfeng Liang, Wangding Zeng._ Arxiv 2025.

48. [**Neural Attention Search.**](https://arxiv.org/abs/2502.13251) _Difan Deng, Marius Lindauer._ Arxiv 2025.

49. [**PowerAttention: Exponentially Scaling of Receptive Fields for Effective Sparse Attention.**](https://arxiv.org/abs/2503.03588) _Lida Chen, Dong Xu, Chenxin An, Xintao Wang, Yikai Zhang, Jiangjie Chen, Zujie Liang, Feng Wei, Jiaqing Liang, Yanghua Xiao, Wei Wang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/w568w/PowerAttention)](https://github.com/w568w/PowerAttention)

50. [**Cost-Optimal Grouped-Query Attention for Long-Context LLMs.**](https://arxiv.org/abs/2503.09579) _Yingfa Chen, Yutong Wu, Xu Han, Zhiyuan Liu, Maosong Sun._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/THUNLP/cost-optimal-gqa)](https://github.com/THUNLP/cost-optimal-gqa)

51. [**OmniKV: Dynamic Context Selection for Efficient Long-Context LLMs**](https://openreview.net/forum?id=ulCAPXYXfa) _Jitai Hao, Yuke Zhu, Tian Wang, Jun Yu, Xin Xin, Bo Zheng, Zhaochun Ren, Sheng Guo._ ICLR 2025.

52. [**XAttention: Block Sparse Attention with Antidiagonal Scoring.**](https://arxiv.org/abs/2503.16428) _Ruyi Xu, Guangxuan Xiao, Haofeng Huang, Junxian Guo, Song Han._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/mit-han-lab/x-attention)](https://github.com/mit-han-lab/x-attention)

53. [**The Sparse Frontier: Sparse Attention Trade-offs in Transformer LLMs.**](https://arxiv.org/pdf/2504.17768) _Piotr Nawrot, Robert Li, Renjie Huang, Sebastian Ruder, Kelly Marchisio, Edoardo M. Ponti._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/PiotrNawrot/sparse-frontier)](https://github.com/PiotrNawrot/sparse-frontier)

54. [**Mixture of Sparse Attention: Content-Based Learnable Sparse Attention via Expert-Choice Routing.**](https://arxiv.org/abs/2505.00315) _Piotr Piękos, Róbert Csordás, Jürgen Schmidhuber._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/piotrpiekos/MoSA)](https://github.com/piotrpiekos/MoSA)

55. [**Multi-head Temporal Latent Attention.**](https://arxiv.org/abs/2505.13544) _Keqi Deng, Philip C. Woodland._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/D-Keqi/mtla)](https://github.com/D-Keqi/mtla)

56. [**Scale-invariant Attention.**](https://arxiv.org/abs/2505.17083) _Ben Anson, Xi Wang, Laurence Aitchison._ Arxiv 2025.

57. [**SageAttention2++: A More Efficient Implementation of SageAttention2.**](https://arxiv.org/abs/2505.21136) _Jintao Zhang, Xiaoming Xu, Jia Wei, Haofeng Huang, Pengle Zhang, Chendong Xiang, Jun Zhu, Jianfei Chen._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/thu-ml/SageAttention)](https://github.com/thu-ml/SageAttention)

58. [**HATA: Trainable and Hardware-Efficient Hash-Aware Top-k Attention for Scalable Large Model Inference.**](https://arxiv.org/abs/2506.02572) _Ping Gong, Jiawei Yi, Shengnan Wang, Juncheng Zhang, Zewen Jin, Ouxiang Zhou, Ruibo Liu, Guanbin Xu, Youhui Bai, Bowen Ye, Kun Yuan, Tong Yang, Gong Zhang, Renhai Chen, Feng Wu, Cheng Li._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/gpzlx1/HATA)](https://github.com/gpzlx1/HATA)

59. [**Rectified Sparse Attention.**](https://arxiv.org/abs/2506.04108) _Yutao Sun, Tianzhu Ye, Li Dong, Yuqing Xia, Jian Chen, Yizhao Gao, Shijie Cao, Jianyong Wang, Furu Wei._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/unilm)](https://github.com/microsoft/unilm/tree/master/ReSA/)

60. [**SeerAttention-R: Sparse Attention Adaptation for Long Reasoning.**](https://arxiv.org/abs/2506.08889) _Yizhao Gao, Shuming Guo, Shijie Cao, Yuqing Xia, Yu Cheng, Lei Wang, Lingxiao Ma, Yutao Sun, Tianzhu Ye, Li Dong, Hayden Kwok-Hay So, Yu Hua, Ting Cao, Fan Yang, Mao Yang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/SeerAttention)](https://github.com/microsoft/SeerAttention)

61. [**Lag-Relative Sparse Attention In Long Context Training.**](https://arxiv.org/abs/2506.11498) _Manlai Liang, Wanyi Huang, Mandi Liu, Huaijun Li, Jinlong Li._ Arxiv 2025.

62. [**DAM: Dynamic Attention Mask for Long-Context Large Language Model Inference Acceleration.**](https://arxiv.org/abs/2506.11104) _Hanzhi Zhang, Heng Fan, Kewei Sha, Yan Huang, Yunhe Feng._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/HanzhiZhang-Ulrica/DAM)](https://github.com/HanzhiZhang-Ulrica/DAM)

63. [**Fast and Simplex: 2-Simplicial Attention in Triton.**](https://arxiv.org/abs/2507.02754) _Aurko Roy, Timothy Chou, Sai Surya Duvvuri, Sijia Chen, Jiecao Yu, Xiaodong Wang, Manzil Zaheer, Rohan Anil._ Arxiv 2025.

64. [**TriangleMix: A Lossless and Efficient Attention Pattern for Long Context Prefilling.**](https://arxiv.org/abs/2507.21526) _Zhiyuan He, Yike Zhang, Chengruidong Zhang, Huiqiang Jiang, Yuqing Yang, Lili Qiu._ Arxiv 2025.

65. [**Trainable Dynamic Mask Sparse Attention.**](https://arxiv.org/abs/2508.02124) _Jingze Shi, Yifan Wu, Bingheng Wu, Yiran Peng, Liangdong Wang, Guang Liu, Yuyu Luo._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/SmallDoges/flash-dmattn)](https://github.com/SmallDoges/flash-dmattn)

66. [**Less Is More: Training-Free Sparse Attention with Global Locality for Efficient Reasoning.**](https://arxiv.org/abs/2508.07101) _Lijie Yang, Zhihao Zhang, Arti Jain, Shijie Cao, Baihong Yuan, Yiwei Chen, Zhihao Jia, Ravi Netravali._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/DerrickYLJ/LessIsMore)](https://github.com/DerrickYLJ/LessIsMore)

67. [**Elastic Attention: Test-time Adaptive Sparsity Ratios for Efficient Transformers.**](https://arxiv.org/abs/2601.17367) _Zecheng Tang, Quantong Qiu, Yi Yang, Zhiyi Hong, Haiya Xiang, Kebin Liu, Qingqing Dang, Juntao Li, Min Zhang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/LCM-Lab/Elastic-Attention)](https://github.com/LCM-Lab/Elastic-Attention)

68. [**HISA: Efficient Hierarchical Indexing for Fine-Grained Sparse Attention.**](https://arxiv.org/abs/2603.28458) _Yufei Xu, Fanxu Meng, Fan Jiang, Yuxuan Wang, Ruijie Zhou, Jiexi Wu, Zhixin Pan, Zhaohui Wang, Xiaojuan Tang, Wenjie Pei, Tongxuan Liu, Di yin, Xing Sun, Muhan Zhang._ Arxiv 2026.

69. [**Why Attend to Everything? Focus is the Key.**](https://arxiv.org/abs/2604.03260) _Hengshuai Yao, Xing Chen, Ahmed Murtadha, Jin Li, Shuai Shao, Yasin Abbasi Yadkori, Guan Wang, Mingli Yuan, William Chen, Sen Song._ Arxiv 2026.

70. [**Long-Context Generalization with Sparse Attention.**](https://arxiv.org/abs/2506.16640) _Pavlo Vasylenko, Marcos Treviso, André F. T. Martins._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/deep-spin/bigfish)](https://github.com/deep-spin/bigfish)

71. [**Erniesparse: Learning hierarchical efficient transformer through regularized self-attention.**](https://arxiv.org/abs/2203.12276) _Yang Liu, Jiaxiang Liu, Li Chen, Yuxiang Lu, Shikun Feng, Zhida Feng, Yu Sun, Hao Tian, Hua Wu, Haifeng Wang._ Arxiv 2022.

72. [**Scalable-Softmax Is Superior for Attention.**](https://arxiv.org/abs/2501.19399) _Ken M. Nakanishi._ Arxiv 2025.

73. [**Attention Is All You Need But You Don't Need All Of It For Inference of Large Language Models.**](https://arxiv.org/abs/2407.15516) _Georgy Tyukin, Gbetondji J-S Dovonon, Jean Kaddour, Pasquale Minervini._ ICML 2024 TF2M workshop.

74. [**Differential Transformer.**](https://arxiv.org/abs/2410.05258) _Tianzhu Ye, Li Dong, Yuqing Xia, Yutao Sun, Yi Zhu, Gao Huang, Furu Wei._ Arxiv 2024.

75. [**UNIQUE: Universal Top-k Sparse Attention for Training-free Inference and Sparsity-aware Training.**](https://arxiv.org/abs/2605.27740) _Keqi Deng, Shaoshi Ling, Ruchao Fan, Jinyu Li._ Arxiv 2026.

76. [**MiniMax Sparse Attention.**](https://arxiv.org/abs/2606.13392) _Xunhao Lai, Weiqi Xu, Yufeng Yang, Qiaorui Chen, Yang Xu, Lunbin Zeng, Xiaolong Li, Haohai Sun, Haichao Zhu, Vito Zhang, Jinkai Hu, Jiayao Li, Rui Gao, Zekun Li, Songquan Zhu, Jingkai Zhou, Pengyu Zhao._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/MiniMax-AI/MSA)](https://github.com/MiniMax-AI/MSA)

77. [**COBS: Cumulant Order Block Sparse Attention.**](https://arxiv.org/abs/2607.09052) _Alexander Tian, Aditya Ghai, Sanjit Neelam, Zaal Vasania, Akshay Mishra._ Arxiv 2026.

78. [**Hierarchical Sparse Attention Done Right: Toward Infinite Context Modeling.**](https://arxiv.org/abs/2607.02980) _Xiang Hu, Xinyu Wei, Hao Gu, Minshen Zhang, Tian Liang, Huayang Li, Lei Zhu, Yan Wang, Sirui Han, Yushi Bai, Kewei Tu, Haitao Mi, Leo Liang._ Arxiv 2026.

79. [**You Only Index Once: Cross-Layer Sparse Attention with Shared Routing.**](https://arxiv.org/abs/2606.06467) _Yutao Sun, Yanqi Zhang, Li Dong, Jianyong Wang, Furu Wei._ Arxiv 2026.

80. [**Augmenting Attention with Exponentially Decaying Memory Improves Query-Aware KV Sparsity.**](https://arxiv.org/abs/2605.28640) _Xiuying Wei, Caglar Gulcehre._ Arxiv 2026.

81. [**AB-Sparse: Sparse Attention with Adaptive Block Size for Accurate and Efficient Long-Context Inference.**](https://arxiv.org/abs/2605.12110) _Di Liu, Ruitian Wang, Chen Chen, Mingliang Gong, Yongjie Yuan, Han Zhao, Yu Feng, Quan Chen, Minyi Guo._ Arxiv 2026.

82. [**MISA: Mixture of Indexer Sparse Attention for Long-Context LLM Inference.**](https://arxiv.org/abs/2605.07363) _Ruijie Zhou, Fanxu Meng, Yufei Xu, Tongxuan Liu, Guangming Lu, Muhan Zhang, Wenjie Pei._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/MuLabPKU/TransArch)](https://github.com/MuLabPKU/TransArch)

83. [**LISA: Linear-Indexed Sparse Attention for Efficient Long-Context Reasoning.**](https://arxiv.org/abs/2607.19358) _Yu Zhao, Zekun Zhang, Fan Jiang, Bo Zeng, Linlong Xu, Shimin Shan, Yu Liu, Longyue Wang, Weihua Luo._ Arxiv 2026.

84. [**RIS-Kernel: A Model-Agnostic Architecture for Long-Context LLM Inference via Sparse Attention.**](https://arxiv.org/abs/2607.21927) _Anderson R. Santos._ Arxiv 2026.

85. [**Parameter-free Adaptive Sparse Attention via Compression-Based Content Selection.**](https://arxiv.org/abs/2607.21752) _Debarshi Kundu, Swaroop Ghosh, Vasant Honavar._ Arxiv 2026.

86. [**Learning What Matters: Supervising Sparse Attention Routing with Causal Evidence Sets.**](https://arxiv.org/abs/2607.21692) _Jim Allchin._ Arxiv 2026.

87. [**ScalingAttention: Discovering Intrinsic Sparse Attention Topology for Video Diffusion Transformers.**](https://arxiv.org/abs/2606.23019) _Ruiliang Zhou, Xuecheng Wu, Kang He, Guangyun Han, Bin Liu, Qinqin Chen, Wende Xu, Qingjie Zhao, Chengru Song._ Arxiv 2026.

88. [**Flux Attention: Context-Aware Hybrid Attention for Efficient LLMs Inference.**](https://arxiv.org/abs/2604.07394) _Quantong Qiu, Zhiyi Hong, Yi Yang, Haitian Wang, Kebin Liu, Qingqing Dang, Juntao Li, Min Zhang._ Arxiv 2026.

89. [**AsyncTLS: Efficient Generative LLM Inference with Asynchronous Two-level Sparse Attention.**](https://arxiv.org/abs/2604.07815) _Yuxuan Hu, Jianchao Tan, Jiaqi Zhang, Wen Zan, Pingwei Sun, Yifan Lu, Yerui Sun, Yuchen Xie, Xunliang Cai, Jing Zhang._ Arxiv 2026.

90. [**MSA: Memory Sparse Attention for Efficient End-to-End Memory Model Scaling to 100M Tokens.**](https://arxiv.org/abs/2603.23516) _Yu Chen, Runkai Chen, Sheng Yi, Xinda Zhao, Xiaohong Li, Jianjin Zhang, Jun Sun, Chuanrui Hu, Yunyun Han, Lidong Bing, Yafeng Deng, Tianqiao Chen._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/EverMind-AI/MSA)](https://github.com/EverMind-AI/MSA)

91. [**HySparse: A Hybrid Sparse Attention Architecture with Oracle Token Selection and KV Cache Sharing.**](https://arxiv.org/abs/2602.03560) _Yizhao Gao, Jianyu Wei, Qihao Zhang, Yu Cheng, Shimao Chen, Zhengju Tang, Zihan Jiang, Yifan Song, Hailin Zhang, Liang Zhao, Bo Yang, Gang Wang, Shijie Cao, Fuli Luo._ Arxiv 2026.

92. [**SCOPE: Subspace Clustering with Online Per-Head Top-K Estimation for Sparse Video Attention.**](https://arxiv.org/abs/2608.12780) _Qi Zhao, Qirui Li, Hanlin Tang, Yiduo Li, Zhen Guo, Cuifeng Shen, Chao Xu, Zhaosheng Chi, Xiaojin Lu, Kan Liu, Tao Lan, Lin Qu, Xi Li._ Arxiv 2026.

93. [**LoSA: Near-Lossless Sparse Attention for Training-Free Video Diffusion Acceleration.**](https://arxiv.org/abs/2608.12032) _Enhuai Liu, Yunke Wang, Yutong Wang, Changming Sun, Chang Xu._ Arxiv 2026.

94. [**SparSTAR: Sparse Attention for SpaceTime AutoRegressive Video Synthesis.**](https://arxiv.org/abs/2608.10519) _Jongbeom Lee, Hyunwoo Yu, Jincheol Yang, Jaemin Choi, Suk-Ju Kang._ Arxiv 2026.

95. [**HiSparse: Scaling Sparse-Attention Decoding with Hierarchical KV Cache Management.**](https://arxiv.org/abs/2608.07009) _Zhiqiang Xie, Zhangheng Huang, Tingwei Huang, Ziyi Xu, Ruiyang Ma, Christos Kozyrakis._ Arxiv 2026.

96. [**Autonomy-of-Heads: Data-Free Sparse Attention from Frozen Query-Key Geometry.**](https://arxiv.org/abs/2608.06849) _Yehan Yang, Junyuan Shang, Yang Li, Guanqun Zhao, Shuohuan Wang, Dianhai Yu._ Arxiv 2026.

97. [**SPADE: An Input-Adaptive Sparse Attention Engine for Fast Video Diffusion Models Inference.**](https://arxiv.org/abs/2608.03335) _Shanghao Liu, Renze Chen, Size Zheng, Yuanqiang Liu, Yun Liang, Hailong Yang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/6somehow/DAC-SPADE)](https://github.com/6somehow/DAC-SPADE)

98. [**ATFlash: Per-RoPE-Wavelength Attention Windows for Compute/Memory-Efficient LLM Inference.**](https://arxiv.org/abs/2608.02947) _Shun-ichiro Hayashi, Daichi Mukunoki, Tetsuya Hoshino, Takahiro Katagiri._ Arxiv 2026.

99. [**Understanding Sparse Attention Selectivity in Long-Context Foundation Models via Counterfactual Evaluation.**](https://arxiv.org/abs/2608.01676) _Xingyu Ren, Youran Sun, Chugang Yi, Haizhao Yang._ Arxiv 2026.

100. [**LongCat Sparse Attention: Taming the Lightning via Streaming-aware Hierarchical Cross-Layer Indexing.**](https://arxiv.org/abs/2608.01662) _Wen Zan, Jiaqi Zhang, Jianchao Tan, Hong Liu, Cunguang Wang, Xiang Li, Duyue Ma, Guanyu Wu, Yifan Lu, Fengcun Li, Yerui Sun, Peng Pei, Yuchen Xie, Xunliang Cai._ Arxiv 2026.

101. [**Recall Before You Rank: Similarity-Guided Top-$K$ Reuse for Efficient Long-Context Attention.**](https://arxiv.org/abs/2607.27692) _Wenshuai Yao, Wenyong Zhou, Hanyong Shao, Yizhe Chen, Zhiyuan Ning, Yuannuo Feng, Ru Huang, Kechao Tang._ Arxiv 2026.

102. [**CoSA: Accelerating Long-Context Inference via Proxy-Kernel Co-Designed Sparse Attention.**](https://arxiv.org/abs/2607.25291) _Yufei Xue, Lin Niu, Hong Liu, Siran Liu, Hanyong Shao, Wei Liu, Guanghua Yu, Jianchen Zhu, Jun Zhang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Tencent/AngelSlim)](https://github.com/Tencent/AngelSlim)

103. [**PIVOT: Efficient Query-Group Indexing for Token-Level Sparse Attention.**](https://arxiv.org/abs/2607.24593) _Hong Liu, Yuan Cheng, Lin Niu, Yi Su, Yufei Xue, Anmin Liu, Guanghua Yu, Jianchen Zhu._ Arxiv 2026.

104. [**Sol-Attn: Accelerating Video Generation Inference via On-the-Fly Attention Sparsification.**](https://arxiv.org/abs/2607.24027) _Haopeng Li, Yitong Li, Junsong Chen, Tian Ye, Haozhe Liu, Jincheng Yu, Duomin Wang, Ruihua Zhang, Zeke Xie, Enze Xie, Song Han._ Arxiv 2026.

105. [**ELSAA: Efficient Low-Rank and Sparse Attention Approximation for Training Transformers.**](https://arxiv.org/abs/2607.20214) _Mahdi Heidari, Mohammad Mahdi Rahimi, Jaekyun Moon._ Arxiv 2026.

106. [**MATCH: Modulating Attention via In-Context Retrieval for Long-Context Transformers.**](https://arxiv.org/abs/2606.29844) _Linrui Ma, Chun Hei Lo, Xinyu Wang, Peng Lu, Xihao Yuan, Hanting Chen, Kai Han, Xinghao Chen, Chengjun Zhan, Hanlin Xu, Yichun Yin, Lifeng Shang, Feng Wen, Boxing Chen, Yufei Cui._ ACL 2026.

107. [**SpotAttention: Plug-In Block-Sparse Routing for Pretrained Long-Context Transformers.**](https://arxiv.org/abs/2606.22874) _Huzama Ahmad, Se-Young Yun._ Arxiv 2026.

108. [**ConSA: Controllable Sparsity in Hybrid Attention via Learnable Allocation.**](https://arxiv.org/abs/2606.18056) _Yao Chen, Yinqi Yang, Junyuan Shang, Xiangzhao Hao, Simeng Zhang, Yilong Chen, Tingwen Liu, Shuohuan Wang, Dianhai Yu._ Arxiv 2026.

109. [**LVSA: Training-Free Sparse Attention for Long Video Diffusion.**](https://arxiv.org/abs/2605.31057) _Gael Glorian, Ioannis Lamprou, Zhen Zhang, Yujie Yuan, Hongsheng Liu._ Arxiv 2026.

110. [**Training-free sparse attention based on cumulative energy filtering.**](https://arxiv.org/abs/2606.16317) _Chunlu Li, Yixuan Pan, Bai Du, Zhenyuan Chen, Yanzhao Li, Hui Dong, Hui Wang, Zhiqiang Zou._ Arxiv 2026.

111. [**Depth-Staggered Fibonacci Spacing for Sparse Attention: Static Schedules Beat Learned Dilation and Extrapolate Where Dense Attention Fails.**](https://arxiv.org/abs/2606.28560) _Chad A. Capps._ Arxiv 2026.

112. [**Language Models Can Control Their Own Attention.**](https://arxiv.org/abs/2609.02737) _Namgyu Ho, Huzama Ahmad, Woosung Koh, Se-Young Yun, Tal Schuster, Cicero Nogueira dos Santos._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/itsnamgyu/declarative-attention)](https://github.com/itsnamgyu/declarative-attention)

113. [**SAS: Simple Attention Sparsification via End-to-End Optimization of Context Ranking.**](https://arxiv.org/abs/2609.13141) _Zhiwei Li, Lei Zhu, Hao Gu, Xiang Hu, Yan Wang, Haitao Mi, Sirui Han, Leo Liang, Zhijiang Guo._ NeurIPS 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/Simple-Attention-Sparsification)](https://github.com/Tencent-Hunyuan/Simple-Attention-Sparsification)

114. [**DoSA: Dots Sparse Attention.**](https://arxiv.org/abs/2610.13990) _Fanxu Meng, Taosong Fang._ Arxiv 2026.

115. [**Block Sparse Attention with Log-Linear Complexity.**](https://arxiv.org/abs/2609.31093) _Bohao Tang, Zhen Qin, Yuqi Pan, Zheng Li, Pengfei Liu._ Arxiv 2026.

116. [**Joint Subspace Sparse Attention for Efficient Long-Context Decoding.**](https://arxiv.org/abs/2610.19026) _Jiwon Song, Yoongon Kim, Jae-Joon Kim._ Arxiv 2026.

117. [**Efficient Context Scaling with LongCat ZigZag Attention.**](https://arxiv.org/abs/2512.23966) _Chen Zhang, Yang Bai, Jiahuan Li, Anchun Gui, Keheng Wang, Feifan Liu, Guanyu Wu, Yuwei Jiang, Defei Bu, Li Wei, Haihang Jing, Hongyin Tang, Xin Chen, Xiangzhou Huang, Fengcun Li, Rongxiang Weng, Yulei Qian, Yifan Lu, Yerui Sun, Jingang Wang, Yuchen Xie, Xunliang Cai._ Arxiv 2025.

118. [**Architecture-Aware Reinforcement Learning Makes Sliding-Window Attention Competitive in Math Reasoning.**](https://arxiv.org/abs/2606.11634) _Kai Liu, Peijie Dong, Xinchen Xie, Jianfei Gao, Qipeng Guo, Xiaowen Chu, Shaoting Zhang, Kai Chen._ Arxiv 2026.

119. [**HyScale: Scaling Long-Context Training for Learned Sparse Attention.**](https://arxiv.org/abs/2610.32057) _Yangsheng Deng, Xinjing Huang, Yulong Wang, Yunzhuo Liu, Jun Hu, Shuyong Tang, Junchi Zeng, Mingji Han, Ray Ying, Key Zhang, Luo Mai._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/FlashTopK)](https://github.com/Tencent-Hunyuan/FlashTopK)

120. [**Prism Attention: Proposal-Refined Index Sharing Mechanism for Efficient LLMs Inference.**](https://arxiv.org/abs/2610.22985) _Zhenxu Tian, Kebin Liu, Zhengwu Yang, Yi Su, Qingqing Dang, Yanlin Sha, Kaipeng Deng, Dianhai Yu, Yanjun Ma, Juntao Li, Min Zhang._ NeurIPS 2026.

121. [**CEDAR: Error-Bounded Residual Routing for Efficient Long-Context Attention.**](https://arxiv.org/abs/2609.07237) _Siyu Li, Dong Wang, Jie Zhou, Wei Li, Yang Xu, Sijie Song._ Arxiv 2026.

122. [**On-Demand Attention: Language Models Know When to Recall.**](https://arxiv.org/abs/2609.20734) _Haibo Feng, Ruiqi Liang, Dongyang Jin, Hanyang Peng, Shiqi Yu._ Arxiv 2026.

123. [**Stratified Sparse Attention: Reducing the Sparse-to-Dense Gap at Extreme Sparsity.**](https://arxiv.org/abs/2610.28441) _Sahil Joshi, Prithvi Dixit, Aryan Katiyar, Agniva Chowdhury, Joseph E. Gonzalez, Anshumali Shrivastava, Aditya Desai, Kumar Krishna Agrawal._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/skylight-org/SSA-Paper-Code)](https://github.com/skylight-org/SSA-Paper-Code)

124. [**Subquadratic Attention with a Hierarchical Tree-Structured Indexer.**](https://arxiv.org/abs/2610.42112) _Leon Lufkin, Cutter Dawes, Alexander Speicher, Kamesh Krishnamurthy, Tomás Figliolia, Beren Millidge._ Arxiv 2026.

125. [**Latent Sparse Attention: Towards Subquadratic Ultra-Long Context Attention.**](https://arxiv.org/abs/2610.42147) _Ales Kubicek, Andrea Caciolai, Liangzu Peng, Sukrit Sumant, Benjamin Hoover, Fraser Greenlee, Ruairidh M. Battleday, Radim Urban, Torsten Hoefler, James C. R. Whittington._ Arxiv 2026.

126. [**Multi-layer Indexer: Overlapping Selection and Attention in DeepSeek Sparse Attention.**](https://arxiv.org/abs/2611.03768) _Serdarcan Dilbaz, Arjun Krishna, Kiran Kamble, Daniel M. Bikel._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/ArjunKrishnak/dsa-multi-layer-indexer)](https://github.com/ArjunKrishnak/dsa-multi-layer-indexer)

127. [**Recursive Sparse Attention: Million-Token Length Extrapolation at Logarithmic Cost.**](https://arxiv.org/abs/2611.07232) _Ruitian Wang, Xinyu Yang, Minshen Zhang, Hao Zhang._ Arxiv 2026.

128. [**Coverage-Verified Sparse Attention: Closed-Loop Quality Control for Long-Context LLM Decoding.**](https://arxiv.org/abs/2611.10634) _Yan-Cheng Li, Chun-Yi Lee._ NeurIPS 2026.

129. [**Lost in a Few Heads: Diagnosing and Repairing Block Selection in Sparse Attention.**](https://arxiv.org/abs/2611.21917) _Wenhe Zhang, Boxing Chen._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/zhangwenhe1007/blind-attention-heads)](https://github.com/zhangwenhe1007/blind-attention-heads)

130. [**DTS: Delta-Based Tile Scoring for Efficient Long-Context Sparse Attention.**](https://arxiv.org/abs/2611.25938) _Emre Uğur, Jiawen Qi, Qinyu Chen._ DATE 2027.

131. [**HiSA: Sparsifying the Hidden Dimension of RoPE Attention in LLMs.**](https://arxiv.org/abs/2611.26363) _Ambroise Borbely, Mathieu Salzmann, Olivier Verscheure._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/ambroise-b/hisa)](https://github.com/ambroise-b/hisa)

132. [**LongCat Recall Sparse Attention: Co-Designing Key Organization and Retrieval for Long-Context Inference.**](https://arxiv.org/abs/2611.27233) _Hao Zhang, Bin Xiao, Kefeng Zhang._ Arxiv 2026.

133. [**DisSparse: Pipelined Top-$p$ Sparse Attention for Long-Context LLM Serving.**](https://arxiv.org/abs/2611.28522) _Nurlan Nazaraliyev, Elaheh Sadredini, Nael Abu-Ghazaleh._ NeurIPS 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/nnurlan008/DisSparse)](https://github.com/nnurlan008/DisSparse)

134. [**QASparse: Query-Adaptive Sparse Attention with Tailored Budgets and Tokens.**](https://arxiv.org/abs/2611.29280) _Zhiyuan Chen, Zihao Yang, Quanjiang Li, Haijiang Li, Jiancheng Pan, Qichao Zhao, Zihan Dong, Qiushi Shi, Jinshi Liu._ Arxiv 2026.

135. [**Near-Far Attention: Region-Aware Sparse Retrieval for Long-Context LLM Decoding.**](https://arxiv.org/abs/2611.30554) _YuanShuo Wang, Jianchao Tan, Lei Gong, Teng Wang, Wenqi Lou, Xuehai Zhou._ Arxiv 2026.

136. [**Factorized Context Attention: From Emulated to Native Grid Probing.**](https://arxiv.org/abs/2611.32423) _Mohamed Eltahir, Manar Eyad, Yara Alzahrani, Fatimah Albesher, Duaa M. Tahir, Tanveer Hussain, Naeemullah Khan._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/mohammad2012191/FCA)](https://github.com/mohammad2012191/FCA)

137. [**Sparse Attention with Entropy-Triggered KV Refresh.**](https://arxiv.org/abs/2611.38285) _Yilin Guan, Sungwon Kim, Tianjian Li, Daniel Khashabi._ Arxiv 2026.

138. [**AttnEx: Sparse-Attention Indexing with Per-Layer Head Allocation and Streaming Top-k.**](https://arxiv.org/abs/2612.01233) _Dongfang Zhao._ Arxiv 2026.

139. [**Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation.**](https://arxiv.org/abs/2612.01823) _Zheng Liu, Kaixin Huang, Jiaxi Li, Meng Hao, Weizhe Zhang, Hui He._ Arxiv 2026.

140. [**PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention.**](https://arxiv.org/abs/2612.01902) _Kumar Krishna Agrawal, Vihaan Thaker, Keshaw Ranjan, Prithvi Dixit, Aditya Desai._ Arxiv 2026.

141. [**MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale.**](https://arxiv.org/abs/2612.07395) _Xunhao Lai, Vito Zhang, Yufeng Yang, Weiqi Xu, Xiaoyu He, Xiaolong Li, Yanxi Wu, Haichao Zhu, Qingliang Zhang, Da Chen, Zihang Ma, Xingyi Han, Yulong Ao, Songquan Zhu, Jinkai Hu, Zhaowu Pan, Zekun Li, Jiayao Li, Ziyao Ren, Simin Xiong, Jingkai Zhou, Haohai Sun, Pengyu Zhao._ Arxiv 2026.

142. [**Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs.**](https://arxiv.org/abs/2612.09048) _Yanlin Qi, Jingze Shi, Sijie Dong, Baotong Lu, Guang Liu, Botao Peng, Themis Palpanas._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/amy-77/Scale)](https://github.com/amy-77/Scale)

143. [**Averages Hide Needles: Tilted Chunk Summaries with Exact Outliers for Long-Context Attention.**](https://arxiv.org/abs/2612.09983) _Jianping Hao, Ming Song, Qin Wang, Si Lin, Jian Sun._ Arxiv 2026.

144. [**Tessera: Composing Structured Sparse Attention with Calibrated Coverage for Long-Context Prefilling.**](https://arxiv.org/abs/2612.10092) _Xiaoze Li, Sanye Liu, Ziyan Zhang, Zhi Yang, Yang Wei._ Arxiv 2026.

145. [**Lease: Certified Reuse of Sparse Attention Routes for Long-Context Decoding.**](https://arxiv.org/abs/2612.21489) _Sanjay Desai, Aditi Joshi, Nikhil Bansal, Kavita Sharma, Shreya Kulkarni._ Arxiv 2026.

146. [**Reusing Sparse Attention Routes Across Depth and Position with Hashed Challengers.**](https://arxiv.org/abs/2612.21712) _Zeyu Zhang, Wenhao Chen, Jianping Hao, Jiacheng Liu, Yiming Zhao, Tianyu Wang._ Arxiv 2026.

147. [**Which Evicted Tokens Should a Constant-Memory Model Keep? Heavy-Hitter Guarantees for Streaming Attention.**](https://arxiv.org/abs/2612.23871) _Zhihao Peng, Haotian Liu, Xin Zhang, Jingyi Zhang, Minghao Xu._ Arxiv 2026.

148. [**Certify with Cheap Keys, Attend with Exact Ones: Shadow-Key Mass Certificates for Sparse Attention.**](https://arxiv.org/abs/2612.23910) _Junjie Luo, Zixuan Gao, Wenhao Tang, Yutong He, Sizhe Li, Tianyu Ma, Qing Yang._ Arxiv 2026.

149. [**Facet: Query-Anchored Tangent Summaries of Skipped Chunks for Long-Context Attention.**](https://arxiv.org/abs/2612.23927) _Yuchen Wang, Qisong Li, Xinyi Cao, Zihan Liu, Ming Zhang._ Arxiv 2026.

150. [**RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution.**](https://arxiv.org/abs/2612.25912) _Yaoqi Chen, Baotong Lu, Qianxi Zhang, Qi Chen._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/RetrievalAttention)](https://github.com/microsoft/RetrievalAttention)

151. [**On the Bias of Sparse Attention Prefilling: Where the Question Sits Decides the Score.**](https://arxiv.org/abs/2612.28503) _Quang Nguyen, Cong Tran._ Arxiv 2026.

152. [**MappedAttention: Grouping Similar Keys into Virtual Pages for Sparse Attention.**](https://arxiv.org/abs/2612.30315) _Xiangzhong Ye, Qiuzhen Lin, Xiangtao Li, Ka-Chun Wong._ Arxiv 2026.

153. [**CertK: Distributed Certified Indexing for Sharded Sparse Attention in Long-Context Language Models.**](https://arxiv.org/abs/2612.31652) _Dongfang Zhao._ Arxiv 2026.

154. [**SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee.**](https://arxiv.org/abs/2612.33740) _Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman, Hongjie Chen, Fan Du, Joshua Kimball, Alexey Tumanov._ Arxiv 2026.

155. [**DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving.**](https://arxiv.org/abs/2612.35756) _Chao Fei, Panos Kalnis._ Arxiv 2026.

156. [**GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing.**](https://arxiv.org/abs/2612.37542) _Hong Liu, Junhan Shi, Lin Niu, Yi Su, Yuan Cheng, Guanghua Yu, Jianchen Zhu._ Arxiv 2026.

#### 2.2 Linear Attention

1. [**Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention.**](https://arxiv.org/abs/2006.16236) _Angelos Katharopoulos, Apoorv Vyas, Nikolaos Pappas, François Fleuret._ ICML 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/idiap/fast-transformers)](https://github.com/idiap/fast-transformers)

2. [**Learning Fast Algorithms for Linear Transforms Using Butterfly Factorizations.**](https://arxiv.org/abs/1903.05895) _Tri Dao, Albert Gu, Matthew Eichhorn, Atri Rudra, Christopher Ré._ Arxiv 2019. [![GitHub Repo stars](https://img.shields.io/github/stars/HazyResearch/butterfly)](https://github.com/HazyResearch/butterfly)

3. [**Masked language modeling for proteins via linearly scalable long-context transformers.**](https://arxiv.org/abs/2006.03555) _Krzysztof Choromanski, Valerii Likhosherstov, David Dohan, Xingyou Song, Andreea Gane, Tamas Sarlos, Peter Hawkins, Jared Davis, David Belanger, Lucy Colwell, Adrian Weller._ Arxiv 2020.

4. [**Rethinking attention with performers.**](https://arxiv.org/abs/2009.14794) _Krzysztof Choromanski, Valerii Likhosherstov, David Dohan, Xingyou Song, Andreea Gane, Tamas Sarlos, Peter Hawkins, Jared Davis, Afroz Mohiuddin, Lukasz Kaiser, David Belanger, Lucy Colwell, Adrian Weller._ Arxiv 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/lucidrains/performer-pytorch)](https://github.com/lucidrains/performer-pytorch)

5. [**Linformer: Self-attention with linear complexity.**](https://arxiv.org/abs/2006.04768) _Sinong Wang, Belinda Z. Li, Madian Khabsa, Han Fang, Hao Ma._ Arxiv 2020. [![GitHub Repo stars](https://img.shields.io/github/stars/lucidrains/linear-attention-transformer)](https://github.com/lucidrains/linear-attention-transformer)

6. [**Random Feature Attention.**](https://arxiv.org/abs/2103.02143) _Hao Peng, Nikolaos Pappas, Dani Yogatama, Roy Schwartz, Noah A. Smith, Lingpeng Kong._ Arxiv 2021. [![GitHub Repo stars](https://img.shields.io/github/stars/Noahs-ARK/RFA)](https://github.com/Noahs-ARK/RFA)

7. [**Luna: Linear unified nested attention.**](https://arxiv.org/abs/2106.01540) _Xuezhe Ma, Xiang Kong, Sinong Wang, Chunting Zhou, Jonathan May, Hao Ma, Luke Zettlemoyer._ Arxiv 2021. [![GitHub Repo stars](https://img.shields.io/github/stars/sooftware/luna-transformer)](https://github.com/sooftware/luna-transformer)

8. [**Fnet: Mixing tokens with fourier transforms.**](https://arxiv.org/abs/2105.03824) _James Lee-Thorp, Joshua Ainslie, Ilya Eckstein, Santiago Ontanon._ Arxiv 2021. [![GitHub Repo stars](https://img.shields.io/github/stars/jaketae/fnet)](https://github.com/jaketae/fnet)

9. [**Gated Linear Attention Transformers with Hardware-Efficient Training.**](https://arxiv.org/abs/2312.06635v2) _Songlin Yang, Bailin Wang, Yikang Shen, Rameswar Panda, Yoon Kim._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/berlino/gated_linear_attention)](https://github.com/berlino/gated_linear_attention)

10. [**Latent Attention for Linear Time Transformers.**](https://arxiv.org/abs/2402.17512) _Rares Dolga, Marius Cobzarenco, David Barber._ Arxiv 2024.

11. [**Simple linear attention language models balance the recall-throughput tradeoff.**](https://arxiv.org/abs/2402.18668) _Simran Arora, Sabri Eyuboglu, Michael Zhang, Aman Timalsina, Silas Alberti, Dylan Zinsley, James Zou, Atri Rudra, Christopher Ré._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/HazyResearch/based)](https://github.com/HazyResearch/based)

12. [**Linear Attention Sequence Parallelism.**](https://arxiv.org/abs/2404.02882) _Weigao Sun, Zhen Qin, Dong Li, Xuyang Shen, Yu Qiao, Yiran Zhong._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/OpenNLPLab/LASP)](https://github.com/OpenNLPLab/LASP)

13. [**Softmax Attention with Constant Cost per Token.**](https://arxiv.org/abs/2404.05843) _Franz A. Heinsen._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/glassroom/heinsen_attention)](https://github.com/glassroom/heinsen_attention)

14. [**Megalodon: Efficient LLM Pretraining and Inference with Unlimited Context Length.**](https://arxiv.org/abs/2404.08801) _Xuezhe Ma, Xiaomeng Yang, Wenhan Xiong, Beidi Chen, Lili Yu, Hao Zhang, Jonathan May, Luke Zettlemoyer, Omer Levy, Chunting Zhou._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/XuezheMax/megalodon)](https://github.com/XuezheMax/megalodon)

15. [**Various Lengths, Constant Speed: Efficient Language Modeling with Lightning Attention.**](https://arxiv.org/abs/2405.17381) _Zhen Qin, Weigao Sun, Dong Li, Xuyang Shen, Weixuan Sun, Yiran Zhong._ Arxiv 2024.

16. [**Unlocking the Secrets of Linear Complexity Sequence Model from A Unified Perspective.**](https://arxiv.org/abs/2405.17383) _Zhen Qin, Xuyang Shen, Weigao Sun, Dong Li, Stan Birchfield, Richard Hartley, Yiran Zhong._ Arxiv 2024.

17. [**Attention as an RNN.**](https://arxiv.org/abs/2405.13956) _Leo Feng, Frederick Tung, Hossein Hajimirsadeghi, Mohamed Osama Ahmed, Yoshua Bengio, Greg Mori._ Arxiv 2024.

18. [**You Only Scan Once: Efficient Multi-dimension Sequential Modeling with LightNet.**](https://arxiv.org/abs/2405.21022) _Zhen Qin, Yuxin Mao, Xuyang Shen, Dong Li, Jing Zhang, Yuchao Dai, Yiran Zhong._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/OpenNLPLab/LightNet)](https://github.com/OpenNLPLab/LightNet)

19. [**When Linear Attention Meets Autoregressive Decoding: Towards More Effective and Efficient Linearized Large Language Models.**](https://arxiv.org/abs/2406.07368) _Haoran You, Yichao Fu, Zheng Wang, Amir Yazdanbakhsh, Yingyan (Celine)Lin._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/GATECH-EIC/Linearized-LLM)](https://github.com/GATECH-EIC/Linearized-LLM)

20. [**Learning to (Learn at Test Time): RNNs with Expressive Hidden States.**](https://arxiv.org/abs/2407.04620) _Yu Sun, Xinhao Li, Karan Dalal, Jiarui Xu, Arjun Vikram, Genghan Zhang, Yann Dubois, Xinlei Chen, Xiaolong Wang, Sanmi Koyejo, Tatsunori Hashimoto, Carlos Guestrin._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/test-time-training/ttt-lm-pytorch)](https://github.com/test-time-training/ttt-lm-pytorch)
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![GitHub Repo stars](https://img.shields.io/github/stars/test-time-training/ttt-lm-jax)](https://github.com/test-time-training/ttt-lm-jax)

21. [**Gated Slot Attention for Efficient Linear-Time Sequence Modeling.**](https://arxiv.org/abs/2409.07146) _Yu Zhang, Songlin Yang, Ruijie Zhu, Yue Zhang, Leyang Cui, Yiqiao Wang, Bolun Wang, Freda Shi, Bailin Wang, Wei Bi, Peng Zhou, Guohong Fu._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/sustcsonglin/flash-linear-attention)](https://github.com/sustcsonglin/flash-linear-attention)

22. [**LASP-2: Rethinking Sequence Parallelism for Linear Attention and Its Hybrid.**](https://arxiv.org/abs/2502.07563) _Weigao Sun, Disen Lan, Yiran Zhong, Xiaoye Qu, Yu Cheng._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/OpenSparseLLMs/Linear-MoE)](https://github.com/OpenSparseLLMs/Linear-MoE)

23. [**MoM: Linear Sequence Modeling with Mixture-of-Memories.**](https://arxiv.org/abs/2502.13685) _Jusen Du, Weigao Sun, Disen Lan, Jiaxi Hu, Yu Cheng._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/OpenSparseLLMs/MoM)](https://github.com/OpenSparseLLMs/MoM)

24. [**EDiT: Efficient Diffusion Transformers with Linear Compressed Attention.**](https://arxiv.org/abs/2503.16726) _Philipp Becker, Abhinav Mehrotra, Ruchika Chavhan, Malcolm Chadwick, Luca Morreale, Mehdi Noroozi, Alberto Gil Ramos, Sourav Bhattacharya._ Arxiv 2025.

25. [**LoLA: Low-Rank Linear Attention With Sparse Caching.**](https://arxiv.org/abs/2505.23666) _Luke McDermott, Robert W. Heath Jr., Rahul Parhi._ Arxiv 2025.

26. [**Every Attention Matters: An Efficient Hybrid Architecture for Long-Context Reasoning.**](https://arxiv.org/abs/2510.19338) _Ling Team, Bin Han, Caizhi Tang, Chen Liang, Donghao Zhang, Fan Yuan, Feng Zhu, Jie Gao, Jingyu Hu, Longfei Li, Meng Li, Mingyang Zhang, Peijie Jiang, Peng Jiao, Qian Zhao, Qingyuan Yang, Wenbo Shen, Xinxing Yang, Yalin Zhang, Yankun Ren, Yao Zhao, Yibo Cao, Yixuan Sun, Yue Zhang, Yuchen Fang, Zibin Lin, Zixuan Cheng, Jun Zhou._ Arxiv 2025.

27. [**Alleviating Forgetfulness of Linear Attention by Hybrid Sparse Attention and Contextualized Learnable Token Eviction.**](https://arxiv.org/abs/2510.20787) _Mutian He, Philip N. Garner._ Arxiv 2025.

28. [**MHLA: Restoring Expressivity of Linear Attention via Token-Level Multi-Head.**](https://arxiv.org/abs/2601.07832) _Kewei Zhang, Ye Huang, Yufan Deng, Jincheng Yu, Junsong Chen, Huan Ling, Enze Xie, Daquan Zhou._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/DAGroup-PKU/MHLA)](https://github.com/DAGroup-PKU/MHLA)
29. [**TransNormerLLM: A Faster and Better Large Language Model with Improved TransNormer.**](https://arxiv.org/abs/2307.14995) _Zhen Qin, Dong Li, Weigao Sun, Weixuan Sun, Xuyang Shen, Xiaodong Han, Yunshen Wei, Baohong Lv, Xiao Luo, Yu Qiao, Yiran Zhong._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/OpenNLPLab/TransnormerLLM)](https://github.com/OpenNLPLab/TransnormerLLM)

30. [**Lightning Attention-2: A Free Lunch for Handling Unlimited Sequence Lengths in Large Language Models.**](https://arxiv.org/abs/2401.04695) _Zhen Qin, Weigao Sun, Dong Li, Xuyang Shen, Weixuan Sun, Yiran Zhong._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/OpenNLPLab/lightning-attention)](https://github.com/OpenNLPLab/lightning-attention)

31. [**Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention.**](https://arxiv.org/abs/2605.22791) _Ali Hatamizadeh, Yejin Choi, Jan Kautz._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/NVlabs/GatedDeltaNet-2)](https://github.com/NVlabs/GatedDeltaNet-2)

32. [**Sparse Delta Memory: Scaling the State of Linear RNNs through Sparsity.**](https://arxiv.org/abs/2607.07386) _Loïc Cabannes, Pierre-Emmanuel Mazaré, Gergely Szilvasy, Matthijs Douze, Maria Lomeli, Ilze Amanda Auzina, Justin Carpentier, Gabriel Synnaeve, Hervé Jégou._ Arxiv 2026.

33. [**A Hippocampus for Linear Attention: An Exact Memory for What the Recurrent State Forgets.**](https://arxiv.org/abs/2607.02303) _Wanyun Cui._ Arxiv 2026.

34. [**Erase-then-Delta Attention: Decoupling Erase and Write Addresses in Delta-Rule Linear Attention.**](https://arxiv.org/abs/2606.26560) _Xiao Li, Chengruidong Zhang, Hao Luo, Xi Lin, Zekun Wang, Zihan Qiu, Yunfei Mao, Langshi Chen, Man Yuan, Minmin Sun, Huiqiang Jiang, Siqi Zhang, Rui Men, Wei Hu, Gong Cheng, Bo Zheng, Dayiheng Liu, Jingren Zhou._ Arxiv 2026.

35. [**Taylor-Calibrate: Principled Initialization for Hybrid Linear Attention Distillation.**](https://arxiv.org/abs/2606.16429) _Zhongzhu Zhou, Qingyang Wu, Junxiong Wang, Mayank Mishra, Shuaiwen Leon Song, Ben Athiwaratkun, Chenfeng Xu._ Arxiv 2026.

36. [**Dynamic Linear Attention.**](https://arxiv.org/abs/2606.10650) _Xin Wang, Hui Shen, Boyuan Zheng, Xueshen Liu, Minkyoung Cho, Zhongwei Wan, Zesen Zhao, Zhuoqing Mao, Shen Yan, Mi Zhang._ Arxiv 2026.

37. [**Variational Linear Attention: Stable Associative Memory for Long-Context Transformers.**](https://arxiv.org/abs/2605.11196) _Vishal Pandey, Gopal Singh._ Arxiv 2026.

38. [**Kaczmarz Linear Attention.**](https://arxiv.org/abs/2605.08587) _Jiaxuan Zou, Ruifeng Ren, Yong Liu._ Arxiv 2026.

39. [**Don't Read Everything: A Curvature-Conditioned Query for Linear Attention.**](https://arxiv.org/abs/2606.01294) _et al.._ Arxiv 2026.

40. [**Keyless Attention: Value-Space Routing and Value-Only Caching for Efficient Transformers.**](https://arxiv.org/abs/2606.21848) _Xin Gao._ Arxiv 2026.

41. [**Adaptive Memory Decay for Log-Linear Attention.**](https://arxiv.org/abs/2605.06946) _Yaxita Amin, Helen Zichen Li, Mengfan Zhang, Samet Ayhan._ Arxiv 2026.

42. [**The Query Knows What to Forget: A Second Erase Direction for Linear Attention.**](https://arxiv.org/abs/2608.13668) _Dhruman Gupta, Aritra Das, Debayan Gupta._ Arxiv 2026.

43. [**Massive Activations in Hybrid Linear Attention Large Language Models: Pre-Attention Spikes and Inter-Spike Plateaus.**](https://arxiv.org/abs/2608.12149) _Zunhai Su, Bohan Sun, Xialie Zhuang, Shuibai Zhang, He Xiao, Jing Xiong, Hengyuan Zhang, Zhongzhu Zhou, Tiantian Zhang, Ngai Wong, Chuan-Wei Kuo._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/StartluxLabs/Massive-Activations-HLA)](https://github.com/StartluxLabs/Massive-Activations-HLA)

44. [**MixFormer: Linear Transformer with Mixture of Memory Experts.**](https://arxiv.org/abs/2608.09468) _Yu Guo, Lei Duan._ Arxiv 2026.

45. [**Retrofitting Linear Attention into Diffusion Language Models.**](https://arxiv.org/abs/2608.06628) _Jinha Kim, Younghun Roh, Jaeyeon Kim._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Diuven/LLaDA-Hybrid)](https://github.com/Diuven/LLaDA-Hybrid)

46. [**Kernelized Linear Attention: Breaking the Capacity Wall with Symmetric Cones.**](https://arxiv.org/abs/2607.17419) _Ayoub Ghriss, Sourav Chakraborty._ Arxiv 2026.

47. [**CARVE: Content-Aware Recurrent with Value Efficiency for Chunk-Parallel Linear Attention.**](https://arxiv.org/abs/2606.27229) _Sayak Dutta._ Arxiv 2026.

48. [**Gated Bidirectional Linear Attention for Generative Retrieval.**](https://arxiv.org/abs/2606.07317) _Artem Matveev, Vladislav Tytskiy, Sergei Makeev, Sergei Liamaev._ Arxiv 2026.

49. [**Parallax: Parameterized Local Linear Attention for Language Modeling.**](https://arxiv.org/abs/2605.29157) _Yifei Zuo, Dhruv Pai, Zhichen Zeng, Alec Dewulf, Shuming Hu, Zhaoran Wang._ Arxiv 2026.

50. [**Hybrid Linear Attention Done Right: Efficient Distillation and Effective Architectures for Extremely Long Contexts.**](https://arxiv.org/abs/2601.22156) _Yingfa Chen, Zhen Leng Thai, Zihan Zhou, Zhu Zhang, Xingyu Shen, Shuo Wang, Chaojun Xiao, Xu Han, Zhiyuan Liu._ EMNLP 2026.

51. [**On-Policy Attention Linearization.**](https://arxiv.org/abs/2609.31947) _Arian Raje, Anupam Nayak, Anthony Fei, Akaash Parthasarathy, Mohamed Abdelfattah, Gauri Joshi._ Arxiv 2026.

52. [**How Linear Attention Remembers.**](https://arxiv.org/abs/2609.33093) _Kichang Lee, JaeYeon Park, Songkuk Kim, JeongGil Ko._ Arxiv 2026.

53. [**Gated Slot Attention-2: Two-Sided Associative Memory Correction in Linear Attention.**](https://arxiv.org/abs/2610.02816) _Ruijie Li, Shengnan Ding, Weimin Zhang, Derick Tang, Zhanpeng Zeng, Qinsong Zeng, Ming Chen, Jiaxi Hu, Yuxuan Liang._ Arxiv 2026.

54. [**RunningTensor: Generalizing Linear Attention to Higher-Order Recurrent States.**](https://arxiv.org/abs/2609.12814) _Luca Herranz-Celotti, Vincent Guigue._ Arxiv 2026.

55. [**Reinforced Fast Weights with Next-Sequence Prediction.**](https://arxiv.org/abs/2602.16704) _Hee Seung Hwang, Xindi Wu, Sanghyuk Chun, Olga Russakovsky._ Arxiv 2026.

56. [**Dual DeltaNet: Value-Side Memory Reorganization for Linear Attention.**](https://arxiv.org/abs/2610.38578) _Yixiao Qian, Yaxin Zhang, Song Chen, Jiaxu Liu, Shengze Cai, Chao Xu._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/ReichtumQian/DualDeltaNet)](https://github.com/ReichtumQian/DualDeltaNet)

57. [**Who Asks, Who Answers: Linear Attention Builds the Query in Hybrid Language Models.**](https://arxiv.org/abs/2611.01909) _Wenqi Zeng, Chen Feng, YuAng Chen._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/yuang-chen/LinearQuery)](https://github.com/yuang-chen/LinearQuery)

58. [**Muir: Linear Attention with Sensitivity-Allocated Gating and Matched-Filter Readout.**](https://arxiv.org/abs/2611.08376) _Tushaar Gangavarapu, Gil Tabak, Clemens JS Schaefer._ Arxiv 2026.

59. [**Bilateral Log-Linear Attention.**](https://arxiv.org/abs/2611.18974) _Kazi Ashik Islam, Guojing Cong._ Arxiv 2026.

60. [**Toaster: Nonlinear Memory from Cascaded Linear Memories and Target Propagation.**](https://arxiv.org/abs/2611.23648) _Zeman Li, Ali Behrouz, Yuan Deng, Praneeth Kacham, Rami Al-Rfou, Meisam Razaviyayn, Vahab Mirrokni._ Arxiv 2026.

61. [**Integral DeltaNet: Improved Linear Attention with Adaptive Memory Integration.**](https://arxiv.org/abs/2611.32063) _Junsoo Oh, Jihun Yun, Junhyuck Kim, Hanbaek Lyu._ Arxiv 2026.

62. [**Eliciting the Recall Capacity of Linear Attention.**](https://arxiv.org/abs/2611.32969) _Johan Lindqvist, Antonio Orvieto._ Arxiv 2026.

63. [**One Token, Many Lessons: Sliding-Window Attention within Gated Delta Networks.**](https://arxiv.org/abs/2611.33257) _Yuchen Song, Yangbin Chen._ Arxiv 2026.

64. [**State Space Attention: Learning Context-Dependent Memory Retention.**](https://arxiv.org/abs/2611.33625) _Ege Çakar, Cengiz Pehlevan._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Ege-Cakar/State-Space-Attention)](https://github.com/Ege-Cakar/State-Space-Attention)

65. [**WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs.**](https://arxiv.org/abs/2611.36893) _Zedong Liu, Xinyang Ma, Man Liu, Bing Lu, Chen Yuhan, Dingwen Tao, Guangming Tan._ Arxiv 2026.

66. [**Linear Attention Has Superlinear Capacity.**](https://arxiv.org/abs/2612.03155) _Hao Guo, Sudhaunshu Hardikar, Simon Dennis, Rivaan Patil, Kevin Shabahang._ Arxiv 2026.

67. [**Unwrite: Deleting Records from Linear Attention Memory without Replay.**](https://arxiv.org/abs/2612.04321) _Yihao Qiao, Sihao Hu._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/yihao-qiao/Unwrite)](https://github.com/yihao-qiao/Unwrite) [![Static Badge](https://img.shields.io/badge/Homepage-blue)](https://yihao-qiao.github.io/Unwrite)

68. [**Not Every Token Deserves Softmax.**](https://arxiv.org/abs/2612.06276) _Aviv Bick, Arshia Afzal, Roger Waleffe, Aakash Lahoti, Mostofa Patwary, Mohammad Shoeybi, Bryan Catanzaro, Eric P. Xing, Albert Gu._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/goombalab/ark)](https://github.com/goombalab/ark)

69. [**Solar Delta Attention: Channel-Grouped Decay Gates for Chunkwise Delta-Rule Linear Attention.**](https://arxiv.org/abs/2612.08728) _Sanghoon Kim, Han-Cheol Cho, Sehwan Joo, Seunggu Kang, Taesung Kim, Yunsu Kim, Wonho Song, Seonghoon Yang._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/UpstageAI/FlashSDA)](https://github.com/UpstageAI/FlashSDA)

70. [**Beyond the Calibration Window: Memory-Length-Aware State Pruning for Linear Attention.**](https://arxiv.org/abs/2612.12939) _Sangheon Lee, Hyuk-Jae Lee._ Arxiv 2026.

71. [**Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps.**](https://arxiv.org/abs/2612.18631) _Hikari Otsuka, Daiki Chijiwa, Daichi Fujiki, Susumu Takeuchi, Masato Motomura._ AAAI 2027. [![GitHub Repo stars](https://img.shields.io/github/stars/Hikari43/RF-for-TFL)](https://github.com/Hikari43/RF-for-TFL)

72. [**Multi-Head Signed-Palette Attention: O(T * K) Decayed Linear Sequence Mixing That Outperforms RoPE + FlashAttention with Zero-Shot 8x Length Extrapolation.**](https://arxiv.org/abs/2612.26243) _Shubham Barmase._ Arxiv 2026.

73. [**BLoCS-GDN: Block-Level Streaming and Cooperative Scheduling for Efficient Gated DeltaNet.**](https://arxiv.org/abs/2612.27978) _Jiayi Wang, Minghan Jiang, Chenyu Ni, Yuqi Jiang, Weixin Zhou, Xiaodong Liu, Weihong Xu, Cheng Zhuo, Xunzhao Yin._ Arxiv 2026.

74. [**FastRebase: Online Low-Rank State Compression for Linear-Attention Decoding.**](https://arxiv.org/abs/2612.28739) _Sangheon Lee, Hyuk-Jae Lee._ Arxiv 2026.

75. [**Native Sparse DeltaNet: Scaling Recurrent State via Hardware-Aligned Paging.**](https://arxiv.org/abs/2612.30355) _Lele Yang, Muxi Diao, Zhonghao Yan, Jiankang Chen, Bin Wen, Tingting Gao, Wentao Zhang, Kongming Liang, Zhanyu Ma, Weiran Xu._ Arxiv 2026.

76. [**HALO: Hybrid Attention-Linear Block Diffusion Language Models.**](https://arxiv.org/abs/2612.33231) _Zeyuan Yang, Yuyan Zhou, Yuxuan Song, Hongli Yu, Wei-Ying Ma, Hao Zhou._ Arxiv 2026.

#### 2.3 Memory / IO-Aware Kernels

Memory- and IO-aware exact attention kernels (FlashAttention family, PagedAttention, RingAttention, blockwise / tree attention) and architectural kernel-level decoding optimizations are collected here.

1. [**Blockwise Parallel Transformer for Long Context Large Models.**](https://arxiv.org/abs/2305.19370) _Hao Liu, Pieter Abbeel._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/kyegomez/Blockwise-Parallel-Transformer)](https://github.com/lhao499/llm_large_context)

2. [**Ring Attention with Blockwise Transformers for Near-Infinite Context.**](https://arxiv.org/pdf/2310.01889v1.pdf) _Hao Liu, Matei Zaharia, Pieter Abbeel._ Arxiv 2023.

3. [**Self-attention Does Not Need O(n^2) Memory.**](https://arxiv.org/abs/2112.05682) _Markus N. Rabe, Charles Staats._ Arxiv 2021.

4. [**Faster Causal Attention Over Large Sequences Through Sparse Flash Attention.**](https://arxiv.org/abs/2306.01160) _Matteo Pagliardini, Daniele Paliotta, Martin Jaggi, François Fleuret._ Arxiv 2023.

5. [**FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.**](https://arxiv.org/abs/2205.14135) _Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré._ Arxiv 2022. [![GitHub Repo stars](https://img.shields.io/github/stars/Dao-AILab/flash-attention)](https://github.com/Dao-AILab/flash-attention)

6. [**FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.**](https://arxiv.org/abs/2307.08691) _Tri Dao._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/Dao-AILab/flash-attention)](https://github.com/Dao-AILab/flash-attention)

7. [**Efficient Memory Management for Large Language Model Serving with PagedAttention.**](https://arxiv.org/abs/2309.06180) _Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao Zhang, Ion Stoica._ Arxiv 2023. [![GitHub Repo stars](https://img.shields.io/github/stars/vllm-project/vllm)](https://github.com/vllm-project/vllm)

8. [**Fast Transformer Decoding: One Write-Head is All You Need.**](https://arxiv.org/abs/1911.02150) _Noam Shazeer._ Arxiv 2019.

9. [**FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision.**](https://arxiv.org/abs/2407.08608) _Jay Shah, Ganesh Bikshandi, Ying Zhang, Vijay Thakkar, Pradeep Ramani, Tri Dao._ Arxiv 2024.

10. [**Tree Attention: Topology-aware Decoding for Long-Context Attention on GPU clusters.**](https://arxiv.org/abs/2408.04093) _Vasudev Shyam, Jonathan Pilault, Emily Shepperd, Quentin Anthony, Beren Millidge._ Arxiv 2024. [![GitHub Repo stars](https://img.shields.io/github/stars/Zyphra/tree_attention)](https://github.com/Zyphra/tree_attention)

11. [**AdaSplash: Adaptive Sparse Flash Attention.**](https://arxiv.org/abs/2502.12082) _Nuno Gonçalves, Marcos Treviso, André F. T. Martins._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/deep-spin/adasplash)](https://github.com/deep-spin/adasplash)

12. [**Technical Report: AI-Assisted Gated DeltaNet Optimization on NVIDIA Blackwell.**](https://arxiv.org/abs/2607.16831) _Hyunjun Shin, Jiseung Jang, Jaewoo Maeng, Hyunjun Kim._ Arxiv 2026.

13. [**MassAlloc Attention: Let Attention Allocate Its Own Compute.**](https://arxiv.org/abs/2609.32712) _Jingze Shi, Zhangyang Peng, Xianduo Li, Yanlin Qi, Xiaotian Lin, Haoxian Chen, Liangdong Wang, Guang Liu, Yuyu Luo._ Arxiv 2026.

14. [**cuDNN Linear Attention: Optimized Mamba-2, GDN, GDP, KDA, and GDN-2 Kernels for NVIDIA GPUs.**](https://arxiv.org/abs/2611.36424) _Joshua Park, Jingze Cui, Sherry Jiang, Mengyu Guo, Anerudhan Gopal, Vedaanta Agarwalla, Timmy Liu, Yu-Jung Chen, Yang Xu._ Arxiv 2026.

15. [**Flash-GDN2 (Part 1): Fast and Spectrally Bounded Gated DeltaNet-2 on Blackwell.**](https://arxiv.org/abs/2612.14177) _Aman Urumbekov._ Arxiv 2026.

16. [**FlashAttention Backward Pass on a NoC-Connected Core Grid.**](https://arxiv.org/abs/2612.30497) _Bazyli Klockiewicz._ Arxiv 2026.

17. [**SFFS: Sparse FlashAttention with FP8 Softmax.**](https://arxiv.org/abs/2612.36450) _Hui Dong, Haowei Wen, Yanzhao Li, Zhiyuan Zhang, Mingen Zheng, Hui Wang._ Arxiv 2026.

#### 2.4 Latent / Alternative Attention

1. [**Tensor Product Attention Is All You Need.**](https://arxiv.org/abs/2501.06425) _Yifan Zhang, Yifeng Liu, Huizhuo Yuan, Zhen Qin, Yang Yuan, Quanquan Gu, Andrew Chi-Chih Yao._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/tensorgi/T6)](https://github.com/tensorgi/T6)

2. [**TransMLA: Multi-Head Latent Attention Is All You Need.**](https://arxiv.org/abs/2502.07864) _Fanxu Meng, Zengwei Yao, Muhan Zhang._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/fxmeng/TransMLA)](https://github.com/fxmeng/TransMLA)

3. [**Towards Economical Inference: Enabling DeepSeek's Multi-Head Latent Attention in Any Transformer-based LLMs.**](https://arxiv.org/abs/2502.14837) _Tao Ji, Bin Guo, Yuanbin Wu, Qipeng Guo, Lixing Shen, Zhan Chen, Xipeng Qiu, Qi Zhang, Tao Gui._ Arxiv 2025. [![GitHub Repo stars](https://img.shields.io/github/stars/JT-Ushio/MHA2MLA)](https://github.com/JT-Ushio/MHA2MLA)

4. [**Latent Multi-Head Attention for Small Language Models.**](https://arxiv.org/abs/2506.09342) _Sushant Mehta, Raj Dandekar, Rajat Dandekar, Sreedath Panat._ Arxiv 2025.

5. [**Do Transformers Need Three Projections? Systematic Study of QKV Variants.**](https://arxiv.org/abs/2606.04032) _Ali Kayyam, Anusha Madan Gopal, M Anthony Lewis._ ICML 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/Brainchip-Inc/Do-Transformers-Need-3-Projections)](https://github.com/Brainchip-Inc/Do-Transformers-Need-3-Projections)

6. [**Depth-Attention: Cross-Layer Value Mixing for Language Models.**](https://arxiv.org/abs/2606.05014) _Boyi Zeng, Yiqin Hao, Zitong Wang, Shixiang Song, He Li, Feichen Song, Yifan Liu, Ziwei He, Xinbing Wang, Zhouhan Lin._ Arxiv 2026.

7. [**Hybrid Gated Attention.**](https://arxiv.org/abs/2608.11805) _Zekun Zhou, Ruobing Xie, Lanrui Wang, Weixuan Sun._ Arxiv 2026.

8. [**Training-Free Hashing-Based Attention via Binary Principal Components.**](https://arxiv.org/abs/2608.04405) _Daohai Yu, Zhanpeng Zeng, Keyu Chen, Wenhao Li, Zhifeng Shen, Luxi Lin, Ruizhi Qiao, Xing Sun, Rongrong Ji._ ICML 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/yudaohai666/BPC)](https://github.com/yudaohai666/BPC)

9. [**Direct access attention: associative recall at a fraction of the compute of softmax, linear attention and state-space models.**](https://arxiv.org/abs/2611.38402) _Simon Dennis, Rivaan Patil, Hao Guo, Kevin Shabahang._ Arxiv 2026.

10. [**Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling.**](https://arxiv.org/abs/2612.05460) _Jiaquan Zhang, Yunbo Long, Pengze Li, Zihang Zeng, Xi Chen._ Arxiv 2026.

11. [**Async Attention.**](https://arxiv.org/abs/2612.13771) _Jonas Knupp, Sohir Maskey, Philipp Scholl, Kristian Kersting._ Arxiv 2026.

12. [**Treecode Attention: Multipole Far-Field Approximations for Sub-Linear Long-Context LLM Decoding on GPUs.**](https://arxiv.org/abs/2612.18616) _Berenger Bramas, Clement Flint._ Arxiv 2026. [![Static Badge](https://img.shields.io/badge/Code-blue)](https://gitlab.inria.fr/bramas/treecode-attention)

13. [**Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling.**](https://arxiv.org/abs/2612.20844) _Ping Guo, Tiantian Zhang, Rui Zhang, Xiaotian Song, Xi Lin, Mingxuan Yuan._ Arxiv 2026. [![GitHub Repo stars](https://img.shields.io/github/stars/pgg3/delta-softmax)](https://github.com/pgg3/delta-softmax)

14. [**BCA: Bidirectional Causal Attention.**](https://arxiv.org/abs/2612.22625) _Bailin Wang, Chong Wang._ Arxiv 2026.
