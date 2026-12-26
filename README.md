# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-26 03:47:46

## 📰 Latest Updates

🗺️ **[2026-09-30] Paper Atlas on GitHub Pages**
- New [interactive site](https://longxiang-ai.github.io/awesome-gaussians/) built from all daily snapshots, rebuilt after every update

🔧 **[2026-08-08] Resilient arXiv Updates**
- Switched the crawler to the official HTTPS export API endpoint
- Added bounded retries for rate limits, server errors, and network timeouts
- Temporary arXiv outages now preserve existing data and finish scheduled runs with a warning
- Added atomic, non-empty JSON writes and fallback to the latest valid data when generating README

📚 **[2026-08-08] Community Paper Added**
- Added the HDR Gaussian Splatting paper suggested in [Issue #3](https://github.com/longxiang-ai/awesome-gaussians/issues/3)

🚀 **[2026-02] Major Feature Update — v2.0**
- **Unified CLI**: Single entry point `python main.py` with subcommands: `init`, `search`, `suggest`, `export-bib`, `readme`
- **Interactive Configuration Wizard**: Run `python main.py init` to set up keywords, domains, time range, and API keys step-by-step
- **Custom Time Range Filtering**: Support relative periods (`6m`, `1y`, `2y`) and absolute date ranges (`2024-01-01` to `2025-06-01`)
- **Smart Link Extraction**: Automatically extracts and classifies GitHub, project page, dataset, video, demo, and HuggingFace links from paper abstracts
- **BibTeX Export**: Fetch BibTeX from arXiv and export to `.bib` files with category/date filters
- **LLM Keyword Suggestion**: Paste a few paper titles or arXiv IDs, and an LLM automatically generates optimized search keywords
- **arXiv Domain Filtering**: Restrict searches to specific arXiv categories (e.g., `cs.CV`, `cs.GR`)

🔧 **[2025-06-26] Configurable Search Keywords Added**
- You can now customize search keywords by modifying `data/search_config.json`

- View detailed updates: [News.md](News.md) 📋

---

## Categories

- [3DGS Surveys](#3dgs-surveys) (8 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (99 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (168 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (183 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (33 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (210 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (29 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (176 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (45 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (7 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (51 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (70 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (83 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, relightable, relighting, lighting, survey, motion, face, gaussian splatting, shadow, ar, illumination  
- **[RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?](https://arxiv.org/abs/2612.36406v2)**  
  Authors: Jinghang Li, Yang Liu, Ziqi Gao, Zihan Huang, Dunbo Ning, Jintao Zhao, Xiangjun Deng, Gang Wang, Xuejiao Xu, Jiajin Su, Haiwei Kuang, Rong Tang, Haoqin Ji, Chuangrong Chen, Weijie Fu, Peiliang Li, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36406v2.pdf)  
  Keywords: 3d gaussian, survey, ar, gaussian splatting  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: geometry, survey, motion, face, gaussian splatting, shadow, ar  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, 3d gaussian, efficient, survey, gaussian splatting, ar, fast  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: geometry, segmentation, 3d gaussian, survey, face, gaussian splatting, ar  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: 3d gaussian, 3d reconstruction, survey, face, gaussian splatting, ar, human, body, medical  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: 3d gaussian, survey, autonomous driving, head, ar  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: survey, ar, face, gaussian splatting  

### Acceleration

*Showing the latest 50 out of 99 papers*

- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v1.pdf)  
  Keywords: real-time rendering, efficient, 4d, gaussian splatting, head, compression, dynamic, ar, compact, high-fidelity  
- **[SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction](https://arxiv.org/abs/2612.39900v1)**  
  Authors: Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39900v1.pdf)  
  Keywords: 3d gaussian, efficient, real-time rendering, gaussian splatting, urban scene, ar  
- **[Painter's GS: Progressive Residual Learning for Gaussian Splatting](https://arxiv.org/abs/2612.37777v1)**  
  Authors: Jongyoon Kim, Hyunbae Kim, Jungdam Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37777v1.pdf)  
  Keywords: 3d gaussian, ar, real-time rendering, gaussian splatting  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, efficient, efficient rendering, gaussian splatting, localization, compression, ar  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: segmentation, 3d gaussian, nerf, efficient, gaussian splatting, head, ar, fast  
- **[CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)**  
  Authors: Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35100v1.pdf)  
  Keywords: 3d gaussian, motion, gaussian splatting, dynamic, ar, fast  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: relighting, lighting, efficient, efficient rendering, gaussian splatting, semantic, shadow, ar, illumination  
- **[MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696v1)**  
  Authors: Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33696v1.pdf)  
  Keywords: tracking, slam, gaussian splatting, ar, fast  
- **[VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification](https://arxiv.org/abs/2612.33250v1)**  
  Authors: Xiaobin Deng, Changyu Diao, Min Li, Duanqing Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33250v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xiaobin2001.github.io/VDGS-Web)  
  Keywords: geometry, 3d gaussian, nerf, gaussian splatting, ar, fast  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: geometry, 3d gaussian, outdoor, ar, fast  

### Applications

*Showing the latest 50 out of 500 papers*

- **[Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)**  
  Authors: Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41358v1.pdf)  
  Keywords: tracking, segmentation, 3d gaussian, gaussian splatting, ar  
- **[C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.41138v1)**  
  Authors: Jiazhen Dong, Lei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41138v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, compression, ar, compact  
- **[HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122v1)**  
  Authors: Junxiang Pang, Lipu Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41122v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://geneta2580.github.io/HyViGS-SLAM.io)  
  Keywords: efficient, slam, mapping, gaussian splatting, localization, ar  
- **[SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948v1)**  
  Authors: Wenzhi He, Yang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40948v1.pdf)  
  Keywords: 3d gaussian, efficient, gaussian splatting, dynamic, ar  
- **[Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v1)**  
  Authors: Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40864v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://semantic-atdom.pages.dev)  
  Keywords: segmentation, 3d gaussian, mapping, gaussian splatting, semantic, ar  
- **[Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction](https://arxiv.org/abs/2612.40857v1)**  
  Authors: Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40857v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://humansensinglab.github.io/amps)  
  Keywords: geometry, 3d gaussian, gaussian splatting, outdoor, human, ar  
- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v1.pdf)  
  Keywords: real-time rendering, efficient, 4d, gaussian splatting, head, compression, dynamic, ar, compact, high-fidelity  
- **[Motion from Doppler: Evaluating and Correcting Vehicle Motion in Dynamic Gaussian Splatting of Driving Scenes](https://arxiv.org/abs/2612.40339v1)**  
  Authors: Jianyu Wang, Junchen Liu, Yinhe Li, Xuyuan Lin, Zeyu Li, Mingxuan Song, Kaizhi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40339v1.pdf)  
  Keywords: ar, motion, dynamic, gaussian splatting  
- **[SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction](https://arxiv.org/abs/2612.39900v1)**  
  Authors: Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39900v1.pdf)  
  Keywords: 3d gaussian, efficient, real-time rendering, gaussian splatting, urban scene, ar  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: 3d gaussian, gaussian splatting, sparse view, ar, sparse-view  

### Avatar Generation

*Showing the latest 50 out of 168 papers*

- **[Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction](https://arxiv.org/abs/2612.40857v1)**  
  Authors: Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40857v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://humansensinglab.github.io/amps)  
  Keywords: geometry, 3d gaussian, gaussian splatting, outdoor, human, ar  
- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v1.pdf)  
  Keywords: real-time rendering, efficient, 4d, gaussian splatting, head, compression, dynamic, ar, compact, high-fidelity  
- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, relightable, relighting, lighting, survey, motion, face, gaussian splatting, shadow, ar, illumination  
- **[Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning](https://arxiv.org/abs/2612.39232v1)**  
  Authors: Qi Shao, Guangyan Chen, Pengyu Shen, Zichen Zhou, Xiaofan Li, Mingyu Zhang, Yi Yang, Yufeng Yue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39232v1.pdf)  
  Keywords: motion, 4d, dynamic, human, ar  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: geometry, 4d, gaussian splatting, face, autonomous driving, head, compression, ar, high-fidelity  
- **[ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455v1)**  
  Authors: Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38455v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://lhmd.top/zpressorpp)  
  Keywords: 3d gaussian, face, gaussian splatting, compression, ar  
- **[SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting](https://arxiv.org/abs/2612.38340v1)**  
  Authors: Yukun Shi, Zhentao Huang, Minglun Gong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38340v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ricky-S/SelfFence?style=social)](https://github.com/Ricky-S/SelfFence)  
  Keywords: ar, face, gaussian splatting  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: geometry, mapping, face, gaussian splatting, semantic, shadow, ar, illumination  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: motion, face, 4d, shadow, ar  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: tracking, face, outdoor, localization, semantic, ar, compact  

### Dynamic Scene

*Showing the latest 50 out of 183 papers*

- **[SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948v1)**  
  Authors: Wenzhi He, Yang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40948v1.pdf)  
  Keywords: 3d gaussian, efficient, gaussian splatting, dynamic, ar  
- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v1.pdf)  
  Keywords: real-time rendering, efficient, 4d, gaussian splatting, head, compression, dynamic, ar, compact, high-fidelity  
- **[Motion from Doppler: Evaluating and Correcting Vehicle Motion in Dynamic Gaussian Splatting of Driving Scenes](https://arxiv.org/abs/2612.40339v1)**  
  Authors: Jianyu Wang, Junchen Liu, Yinhe Li, Xuyuan Lin, Zeyu Li, Mingxuan Song, Kaizhi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40339v1.pdf)  
  Keywords: ar, motion, dynamic, gaussian splatting  
- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, relightable, relighting, lighting, survey, motion, face, gaussian splatting, shadow, ar, illumination  
- **[Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning](https://arxiv.org/abs/2612.39232v1)**  
  Authors: Qi Shao, Guangyan Chen, Pengyu Shen, Zichen Zhou, Xiaofan Li, Mingyu Zhang, Yi Yang, Yufeng Yue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39232v1.pdf)  
  Keywords: motion, 4d, dynamic, human, ar  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: geometry, 4d, gaussian splatting, face, autonomous driving, head, compression, ar, high-fidelity  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: motion, face, 4d, shadow, ar  
- **[4DCVS: Feed-Forward 4D Reconstruction of High-Speed Scenes via Complementary Vision Sensors](https://arxiv.org/abs/2612.38305v1)**  
  Authors: Xuezhen Wang, Yapeng Meng, Li Ma, Yuguo Chen, Xiangru Chen, Yihan Lin, Zheyu Yang, Pedro V. Sander, Rong Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38305v1.pdf)  
  Keywords: 3d gaussian, motion, 4d, dynamic, ar  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, semantic, compression, dynamic, ar, high-fidelity  
- **[SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1)**  
  Authors: Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37051v1.pdf)  
  Keywords: geometry, 3d gaussian, efficient, motion, gaussian splatting, ar  

### Few-shot

- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: 3d gaussian, gaussian splatting, sparse view, ar, sparse-view  
- **[EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS](https://arxiv.org/abs/2612.39566v1)**  
  Authors: Florian Hahlbohm, Linus Franke, Lukas Radl, Darius Rückert, Tim Weyrich, Martin Eisemann, Marcus Magnor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39566v1.pdf)  
  Keywords: 3d gaussian, gaussian splatting, sparse view, ar, sparse-view  
- **[PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)**  
  Authors: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34582v1.pdf)  
  Keywords: geometry, sparse-view, ar  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: 3d gaussian, 3d reconstruction, gaussian splatting, sparse view, ar  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: geometry, 3d gaussian, motion, gaussian splatting, sparse view, ar, sparse-view  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: geometry, face, gaussian splatting, sparse view, ar, sparse-view  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: 3d gaussian, 3d reconstruction, gaussian splatting, sparse view, ar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: geometry, segmentation, face, semantic, ar, sparse-view  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: 3d gaussian, motion, gaussian splatting, ar, human, few-shot, body  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: geometry, 3d gaussian, 3d reconstruction, gaussian splatting, ar, sparse-view  

### Geometry Reconstruction

*Showing the latest 50 out of 210 papers*

- **[C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.41138v1)**  
  Authors: Jiazhen Dong, Lei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41138v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, compression, ar, compact  
- **[Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction](https://arxiv.org/abs/2612.40857v1)**  
  Authors: Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40857v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://humansensinglab.github.io/amps)  
  Keywords: geometry, 3d gaussian, gaussian splatting, outdoor, human, ar  
- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, relightable, relighting, lighting, survey, motion, face, gaussian splatting, shadow, ar, illumination  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: geometry, 4d, gaussian splatting, face, autonomous driving, head, compression, ar, high-fidelity  
- **[VCSplat: Learning Geometry through View-Consistent Color Estimation for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.38456v1)**  
  Authors: Joonsik Nam, Suwoong Yeom, Seunggyu Choi, Geonho Cha, Dongyoon Wee, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38456v1.pdf)  
  Keywords: geometry, 3d gaussian, ar, gaussian splatting  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: geometry, mapping, face, gaussian splatting, semantic, shadow, ar, illumination  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, semantic, compression, dynamic, ar, high-fidelity  
- **[SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1)**  
  Authors: Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37051v1.pdf)  
  Keywords: geometry, 3d gaussian, efficient, motion, gaussian splatting, ar  
- **[DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space](https://arxiv.org/abs/2612.36641v1)**  
  Authors: Yiyuan Liang, Changxin Gao, Nong Sang, Yang Xiao, Honglin Li, Tao Chen, Zhennan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36641v1.pdf)  
  Keywords: geometry, 3d gaussian, ar  
- **[Martel: A Persistent 3D World Generator](https://arxiv.org/abs/2612.35454v1)**  
  Authors: Martel Team, Zixuan Huang, Shreya Sharma, Mandy Xia, Paul Zhang, Jerry Chen, Nikunj Gupta, Eetu Martola, Chongjie Ye, Li Fei-Fei, Justin Johnson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35454v1.pdf)  
  Keywords: geometry, 3d gaussian, ar  

### Large Scene

- **[Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction](https://arxiv.org/abs/2612.40857v1)**  
  Authors: Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40857v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://humansensinglab.github.io/amps)  
  Keywords: geometry, 3d gaussian, gaussian splatting, outdoor, human, ar  
- **[SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction](https://arxiv.org/abs/2612.39900v1)**  
  Authors: Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39900v1.pdf)  
  Keywords: 3d gaussian, efficient, real-time rendering, gaussian splatting, urban scene, ar  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: tracking, face, outdoor, localization, semantic, ar, compact  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: geometry, 3d gaussian, outdoor, ar, fast  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: geometry, motion, 4d, urban scene, dynamic, ar, body  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: geometry, 3d gaussian, nerf, face, outdoor, ar  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, 3d gaussian, efficient, survey, gaussian splatting, ar, fast  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: tracking, geometry, 3d gaussian, slam, vr, mapping, gaussian splatting, outdoor, ar, high-fidelity  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: real-time rendering, gaussian splatting, outdoor, head, dynamic, ar, high-fidelity  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: geometry, 3d gaussian, face, gaussian splatting, urban scene, ar  

### Model Compression

*Showing the latest 50 out of 176 papers*

- **[C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.41138v1)**  
  Authors: Jiazhen Dong, Lei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41138v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, compression, ar, compact  
- **[HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122v1)**  
  Authors: Junxiang Pang, Lipu Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41122v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://geneta2580.github.io/HyViGS-SLAM.io)  
  Keywords: efficient, slam, mapping, gaussian splatting, localization, ar  
- **[SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948v1)**  
  Authors: Wenzhi He, Yang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40948v1.pdf)  
  Keywords: 3d gaussian, efficient, gaussian splatting, dynamic, ar  
- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v1.pdf)  
  Keywords: real-time rendering, efficient, 4d, gaussian splatting, head, compression, dynamic, ar, compact, high-fidelity  
- **[SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction](https://arxiv.org/abs/2612.39900v1)**  
  Authors: Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39900v1.pdf)  
  Keywords: 3d gaussian, efficient, real-time rendering, gaussian splatting, urban scene, ar  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: geometry, 4d, gaussian splatting, face, autonomous driving, head, compression, ar, high-fidelity  
- **[ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455v1)**  
  Authors: Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38455v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://lhmd.top/zpressorpp)  
  Keywords: 3d gaussian, face, gaussian splatting, compression, ar  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, efficient, efficient rendering, gaussian splatting, localization, compression, ar  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, semantic, compression, dynamic, ar, high-fidelity  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: tracking, face, outdoor, localization, semantic, ar, compact  

### Quality Enhancement

- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v1)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v1.pdf)  
  Keywords: real-time rendering, efficient, 4d, gaussian splatting, head, compression, dynamic, ar, compact, high-fidelity  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: geometry, 4d, gaussian splatting, face, autonomous driving, head, compression, ar, high-fidelity  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, semantic, compression, dynamic, ar, high-fidelity  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: geometry, segmentation, 3d gaussian, face, gaussian splatting, ar, high-fidelity  
- **[Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815v1)**  
  Authors: Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33815v1.pdf)  
  Keywords: 4d, gaussian splatting, compression, dynamic, ar, compact, high-fidelity  
- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, ar, medical, high-fidelity  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: geometry, 3d gaussian, face, gaussian splatting, dynamic, ar, high-fidelity, illumination  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: geometry, 3d gaussian, robotics, efficient, vr, motion, gaussian splatting, ar, compact, high-fidelity  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: geometry, relightable, 3d gaussian, lighting, efficient, gaussian splatting, ar, compact, high-fidelity, illumination  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: 3d gaussian, acceleration, gaussian splatting, autonomous driving, dynamic, ar, high-fidelity  

### Ray Tracing

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: lighting, real-time rendering, ray tracing, neural rendering, dynamic, ar, fast  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: geometry, 3d gaussian, 3d reconstruction, ray tracing, ar  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: 3d gaussian, ray tracing, gaussian splatting, ar, fast  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: relighting, path tracing, lighting, efficient, animation, lightweight, global illumination, ar, fast, light transport, illumination  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: 3d gaussian, ray tracing, gaussian splatting, ar, fast  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: 3d gaussian, path tracing, lighting, gaussian splatting, reflection, shadow, ar  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: 3d gaussian, ray tracing, gaussian splatting, head, ar, fast  

### Relighting

*Showing the latest 50 out of 51 papers*

- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, relightable, relighting, lighting, survey, motion, face, gaussian splatting, shadow, ar, illumination  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: geometry, mapping, face, gaussian splatting, semantic, shadow, ar, illumination  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: motion, face, 4d, shadow, ar  
- **[3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1)**  
  Authors: Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37198v1.pdf)  
  Keywords: 3d gaussian, nerf, lighting, face, gaussian splatting, lightweight, ar, compact  
- **[RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering](https://arxiv.org/abs/2612.35623v1)**  
  Authors: Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35623v1.pdf)  
  Keywords: neural rendering, face, lighting, ar  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: relighting, lighting, efficient, efficient rendering, gaussian splatting, semantic, shadow, ar, illumination  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: geometry, 3d gaussian, face, gaussian splatting, dynamic, ar, high-fidelity, illumination  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: geometry, relightable, 3d gaussian, lighting, efficient, gaussian splatting, ar, compact, high-fidelity, illumination  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: geometry, survey, motion, face, gaussian splatting, shadow, ar  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: geometry, relightable, relighting, lighting, face, gaussian splatting, ar, illumination  

### SLAM

*Showing the latest 50 out of 70 papers*

- **[Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)**  
  Authors: Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41358v1.pdf)  
  Keywords: tracking, segmentation, 3d gaussian, gaussian splatting, ar  
- **[HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122v1)**  
  Authors: Junxiang Pang, Lipu Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41122v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://geneta2580.github.io/HyViGS-SLAM.io)  
  Keywords: efficient, slam, mapping, gaussian splatting, localization, ar  
- **[Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v1)**  
  Authors: Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40864v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://semantic-atdom.pages.dev)  
  Keywords: segmentation, 3d gaussian, mapping, gaussian splatting, semantic, ar  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: geometry, mapping, face, gaussian splatting, semantic, shadow, ar, illumination  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, efficient, efficient rendering, gaussian splatting, localization, compression, ar  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: tracking, face, outdoor, localization, semantic, ar, compact  
- **[EARMS: Exploring Unknown Radio Fields via 3DGS-Guided Active Data Acquisition](https://arxiv.org/abs/2612.36877v1)**  
  Authors: Zijun Che, Junning Liang, Jiashen Chen, Xiaobo Liu, Chao Shen, Ximin Lyu, Ye Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36877v1.pdf)  
  Keywords: ar, 3d gaussian, mapping, gaussian splatting  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: tracking, geometry, 3d gaussian, motion, 4d, head, dynamic, ar  
- **[HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1)**  
  Authors: Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34292v1.pdf)  
  Keywords: tracking, geometry, nerf, slam, face, gaussian splatting, ar  
- **[MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696v1)**  
  Authors: Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33696v1.pdf)  
  Keywords: tracking, slam, gaussian splatting, ar, fast  

### Scene Understanding

*Showing the latest 50 out of 83 papers*

- **[Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)**  
  Authors: Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41358v1.pdf)  
  Keywords: tracking, segmentation, 3d gaussian, gaussian splatting, ar  
- **[Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v1)**  
  Authors: Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40864v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://semantic-atdom.pages.dev)  
  Keywords: segmentation, 3d gaussian, mapping, gaussian splatting, semantic, ar  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: geometry, mapping, face, gaussian splatting, semantic, shadow, ar, illumination  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: geometry, 3d gaussian, gaussian splatting, semantic, compression, dynamic, ar, high-fidelity  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: tracking, face, outdoor, localization, semantic, ar, compact  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: segmentation, 3d gaussian, nerf, efficient, gaussian splatting, head, ar, fast  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: 3d gaussian, understanding, 4d, gaussian splatting, dynamic, ar, body  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: relighting, lighting, efficient, efficient rendering, gaussian splatting, semantic, shadow, ar, illumination  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: geometry, segmentation, 3d gaussian, face, gaussian splatting, ar, high-fidelity  
- **[Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation](https://arxiv.org/abs/2612.32879v1)**  
  Authors: RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32879v1.pdf)  
  Keywords: segmentation, 3d gaussian, understanding, gaussian splatting, semantic, ar  



## Classic Papers
- **[3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)** (SIGGRAPH 2023)  
  Authors: Bernhard Kerbl, Georgios Kopanas, Thomas Leimkühler, George Drettakis  
  Code: 🔗 [GitHub](https://github.com/graphdeco-inria/gaussian-splatting)  
  Keywords: Real-time Rendering, Neural Rendering, Point-based Graphics

- **[A Study on the Use of High Dynamic Range Imaging for Gaussian Splatting Methods: Are 8 Bits Enough?](https://doi.org/10.2312/stag.20241341)** (STAG 2024)  
  Authors: Valentina Piras, Amedeo F. Bonatti, Carmelo De Maria, Paolo Cignoni, Francesco Banterle  
  Paper: 📄 [PDF](https://iris.cnr.it/bitstream/20.500.14243/513755/3/Piras-Cignoni-Banterle_STAG20241341.pdf)  
  Keywords: High Dynamic Range, HDR, Tone Mapping, 3D Gaussian Splatting, Neural Radiance Fields

- **[Instruct-4DGS: Efficient Dynamic Scene Editing via 4D Gaussian-based Static-Dynamic Separation](https://hanbyelcho.info/instruct-4dgs/)** (CVPR 2025)  
  Authors: Hanbyel Cho, Juhyeon Kwon, et al.  
  Paper: 📄 [arXiv](https://arxiv.org/abs/2502.02091)  
  Code: 🔗 [GitHub](https://github.com/juhyeon-kwon/efficient_4d_gaussian_editing)  
  Keywords: Dynamic Scene Editing, 4D Gaussian Splatting, Static-Dynamic Separation

## Open Source Projects
- [gaussian-splatting](https://github.com/graphdeco-inria/gaussian-splatting) - Original implementation of 3D Gaussian Splatting
- [taichi-3d-gaussian-splatting](https://github.com/wanmeihuali/taichi-3d-gaussian-splatting) - 3D Gaussian Splatting implemented in Taichi

## Applications
- [3D Gaussian Splatting for Real-Time Radiance Field Rendering Demo](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) - Online Demo

## Tutorials & Blogs
- [Introduction to 3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) - Official Tutorial

## 📋 Project Features

### 🛠️ Core Features
- **Unified CLI** (`main.py`): Single entry point with `init`, `search`, `suggest`, `export-bib`, `readme` subcommands
- **Interactive Config Wizard**: Guided setup for keywords, domains, time range, and API keys via `python main.py init`
- **Custom Search Keywords**: Configure keywords for title, abstract, or both; with arXiv domain filtering (`cs.CV`, `cs.GR`, etc.)
- **Time Range Filtering**: Relative periods (`30d`, `6m`, `1y`, `2y`) or absolute date ranges (`YYYY-MM-DD` to `YYYY-MM-DD`)
- **Smart Link Extraction**: Auto-classifies URLs from abstracts into GitHub, project page, dataset, video, demo, HuggingFace links
- **BibTeX Export**: Fetch BibTeX from arXiv official API; export to `.bib` files with category and date filters
- **LLM Keyword Suggestion**: Input paper titles or arXiv IDs to auto-generate optimized search keywords via OpenAI-compatible API
- **Automated Paper Collection**: Daily automatic crawling with GitHub Actions
- **Intelligent Classification**: Auto-categorize papers into 14+ topics (Acceleration, Dynamic Scenes, SLAM, etc.)

### 🛠️ Technical Features
- **Robust Error Handling**: Multi-layer retry and fallback strategies ensure stable operation
- **GitHub Actions Integration**: Automated CI/CD workflows for daily updates
- **Multi-type Link Badges**: README entries display PDF, GitHub (with stars), Project, Dataset, Video, Demo, HuggingFace, and Citation badges
- **Detailed Logging**: Comprehensive logging for debugging and monitoring
- **Cross-Platform**: Support for Windows/Linux/macOS

### 📚 Data Output
- **Paper JSON files** (`data/papers_YYYY-MM-DD.json`): Full paper metadata with title, authors, abstract, links, keywords, BibTeX
- **BibTeX files** (`output/*.bib`): Ready-to-use bibliography files for LaTeX
- **Auto-generated README**: Categorized and formatted paper listings

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Interactive Setup (Recommended)

```bash
python main.py init
```

This wizard walks you through:
- Setting search keywords (for title, abstract, or both)
- Selecting arXiv domains (e.g., `cs.CV`, `cs.GR`, `cs.AI`)
- Configuring time range (relative like `6m`/`1y`, or absolute dates)
- Setting max results
- Optionally configuring an OpenAI-compatible API key for keyword suggestion

### 3. Search Papers

```bash
# Search with settings from user_config.json
python main.py search

# Override: fetch 200 papers from the last 6 months, include BibTeX
python main.py search --max-results 200 --recent 6m --bibtex

# Search with absolute date range
python main.py search --date-from 2024-01-01 --date-to 2025-01-01

# Include citation counts from Semantic Scholar
python main.py search --citations
```

### 4. Export BibTeX

```bash
# Export all papers from the latest data file
python main.py export-bib --output output/references.bib

# Export only "Dynamic Scene" papers
python main.py export-bib --category "Dynamic Scene" --output output/dynamic.bib

# Export papers from a specific date range
python main.py export-bib --date-from 2024-06-01 --date-to 2025-01-01 --output output/recent.bib
```

### 5. LLM Keyword Suggestion

```bash
# Generate keywords from paper titles
python main.py suggest --titles "3D Gaussian Splatting for Real-Time Rendering" "Dynamic 3D Gaussians"

# Generate from arXiv IDs (auto-fetches titles)
python main.py suggest --arxiv-ids 2308.04079 2311.12897

# Auto-write suggested keywords to config
python main.py suggest --titles "NeRF" "Gaussian Splatting" --apply

# Use a custom API endpoint (e.g., DeepSeek)
python main.py suggest --titles "Paper Title" --base-url https://api.deepseek.com/v1 --api-key sk-xxx --model deepseek-chat
```

### 6. Generate README

```bash
# Basic README
python main.py readme

# Include latest papers section and abstracts
python main.py readme --show-latest --show-abstracts
```

### Configuration File

All settings are stored in `data/user_config.json`:

```json
{
  "search": {
    "keywords": {
      "both_abstract_and_title": ["gaussian splatting", "3d gaussian"],
      "abstract_only": ["neural radiance field gaussian"],
      "title_only": ["3D scene reconstruction"]
    },
    "domains": ["cs.CV", "cs.GR"],
    "time_range": {
      "mode": "relative",
      "relative": "1y"
    },
    "max_results": 500
  },
  "api_keys": {
    "openai_api_key": "",
    "openai_base_url": "https://api.openai.com/v1",
    "openai_model": "gpt-4o-mini"
  }
}
```

## Contribution Guidelines
Feel free to submit Pull Requests to improve this list! Please follow these formats:
- Paper entry format: `**[Paper Title](link)** - Brief description`
- Project entry format: `[Project Name](link) - Project description`

## License
[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/) 
