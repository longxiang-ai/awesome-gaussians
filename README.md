# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-31 04:17:02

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

- [3DGS Surveys](#3dgs-surveys) (9 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (100 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (177 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (190 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (33 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (216 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (26 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (177 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (43 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (5 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (53 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (76 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (85 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[How Small a Change Can We Trust in the Dark? Differential Gaussian Splatting for Deformation Monitoring](https://arxiv.org/abs/2612.42733v1)**  
  Authors: Shaoqiu Lyu, Yuanhang Yan, Bingze Li, Hanyang Xu, Muzhi Wang, Guofang Lyu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42733v1.pdf)  
  Keywords: illumination, survey, deformation, gaussian splatting, face, ar  
- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, illumination, relightable, survey, lighting, motion, gaussian splatting, relighting, shadow, face, ar  
- **[RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?](https://arxiv.org/abs/2612.36406v2)**  
  Authors: Jinghang Li, Yang Liu, Ziqi Gao, Zihan Huang, Dunbo Ning, Jintao Zhao, Xiangjun Deng, Gang Wang, Xuejiao Xu, Jiajin Su, Haiwei Kuang, Rong Tang, Haoqin Ji, Chuangrong Chen, Weijie Fu, Peiliang Li, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36406v2.pdf)  
  Keywords: gaussian splatting, 3d gaussian, survey, ar  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: geometry, survey, motion, gaussian splatting, shadow, face, ar  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, efficient, survey, gaussian splatting, fast, 3d gaussian, ar  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: geometry, survey, segmentation, gaussian splatting, 3d gaussian, face, ar  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: survey, human, gaussian splatting, medical, 3d gaussian, body, 3d reconstruction, face, ar  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: survey, 3d gaussian, head, autonomous driving, ar  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: face, gaussian splatting, survey, ar  

### Acceleration

*Showing the latest 50 out of 100 papers*

- **[Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)**  
  Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48734v1.pdf)  
  Keywords: geometry, semantic, motion, gaussian splatting, 3d gaussian, face, ar, real-time rendering  
- **[OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525v2)**  
  Authors: Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46525v2.pdf)  
  Keywords: geometry, semantic, motion, fast, head, autonomous driving, 4d, lightweight, ar  
- **[Vernier3D: Beyond Human-Centric 3D Segmentation Toward Agent-Centric 3D Metrology](https://arxiv.org/abs/2612.45964v1)**  
  Authors: Wentao Sun, Yiping Chen, Zhengsen Xu, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45964v1.pdf)  
  Keywords: segmentation, human, compact, fast, face, ar  
- **[SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing](https://arxiv.org/abs/2612.45777v1)**  
  Authors: Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45777v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zhenzhongcao/SurfInst-GS?style=social)](https://github.com/zhenzhongcao/SurfInst-GS)  
  Keywords: semantic, gaussian splatting, slam, compact, localization, fast, 3d gaussian, head, mapping, understanding, face, lightweight, ar  
- **[VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos](https://arxiv.org/abs/2612.45341v1)**  
  Authors: Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, Guan-Ming Su, Jia-Bin Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45341v1.pdf)  
  Keywords: dynamic, efficient, motion, gaussian splatting, compact, fast, face, 4d, ar  
- **[Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second](https://arxiv.org/abs/2612.45186v1)**  
  Authors: Hao Xuan Zhang, Zhengbo Zou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45186v1.pdf) | [![GitHub](https://img.shields.io/github/stars/harryzhangzhx/FlashSfM?style=social)](https://github.com/harryzhangzhx/FlashSfM)  
  Keywords: motion, gaussian splatting, fast, 3d gaussian, nerf, ar  
- **[TAC-4DGS: Trajectory-Aware Compression for Rate-Distortion Optimized 4D Gaussian Splatting](https://arxiv.org/abs/2612.44502v1)**  
  Authors: Stefan Schulz, Fernando Edelstein, Hannah Dröge, Reinhard Klein, Markus Plack  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44502v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://stefanmschulz.github.io/TAC4DGS)  
  Keywords: dynamic, efficient, gaussian splatting, fast, compression, 4d, ar, real-time rendering  
- **[OrthoSpin-GS: Non-Coaxial Event-RGB 3D Reconstruction and Conditional Color Recovery under Fast Rotation](https://arxiv.org/abs/2612.42952v1)**  
  Authors: Shizheng Zhou, Zixun Gao, Qingyin Wang, Yitong Chen, Yanke Jiang, Chengcai Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42952v1.pdf)  
  Keywords: motion, fast, 3d gaussian, 3d reconstruction, face, nerf, ar  
- **[Hybrid Mesh and Gaussian Representations for Efficient Rendering of Radiance Fields](https://arxiv.org/abs/2612.42598v1)**  
  Authors: Victor Rong, Nicholas Milef, Yang Zhou, Frank Yang, Sanchit Garg, Dario Seyb, Todd Keeler, Carl Marshall  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42598v1.pdf)  
  Keywords: efficient, gaussian splatting, efficient rendering, face, ar  
- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v2)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v2.pdf)  
  Keywords: high-fidelity, dynamic, efficient, gaussian splatting, compact, head, compression, 4d, ar, real-time rendering  

### Applications

*Showing the latest 50 out of 500 papers*

- **[CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1)**  
  Authors: Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48844v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, sparse view, face, ar  
- **[Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)**  
  Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48734v1.pdf)  
  Keywords: geometry, semantic, motion, gaussian splatting, 3d gaussian, face, ar, real-time rendering  
- **[Hiding in Plain Sight: Test-Time Invisible Watermark Attack in Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.48688v1)**  
  Authors: Yang Chen, Yi Yu, Jiaming He, Chenqi Kong, Yueqi Duan, Yap-Peng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48688v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar  
- **[GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement](https://arxiv.org/abs/2612.48566v1)**  
  Authors: Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48566v1.pdf)  
  Keywords: illumination, lighting, relighting, 3d gaussian, outdoor, ar, light transport  
- **[DriveWeave: Feed-Forward Dynamic Scene Geometry for Autonomous Driving](https://arxiv.org/abs/2612.48186v1)**  
  Authors: Jiyang Xu, Teng Chen, Yuechuan Pu, Fangzhen Li, Bing Wang, Zehan Zhang, Guang Chen, Hangjun Ye, Heng Qu, Bo Du, Hang Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48186v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jyxxxxu.github.io/Driveweave)  
  Keywords: geometry, dynamic, efficient, motion, 3d gaussian, autonomous driving, 4d, ar  
- **[ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting](https://arxiv.org/abs/2612.48076v1)**  
  Authors: Jinqian Yang, Yichen Wu, Zhiwu Wang, Wanhua Li, Renzhen Wang, Xiangchu Feng, Xixi Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48076v1.pdf)  
  Keywords: geometry, gaussian splatting, localization, face, ar  
- **[Multi-Light Relightable Gaussian Splatting with Phong Reflectance from in-the-wild images](https://arxiv.org/abs/2612.47945v1)**  
  Authors: Duy-Khanh Ngo, Huu-Phu Do, Ching-Chun Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47945v1.pdf)  
  Keywords: illumination, relightable, lighting, gaussian splatting, relighting, nerf, ar  
- **[HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting](https://arxiv.org/abs/2612.47900v1)**  
  Authors: Yidan Fan, Yihan Cao, Renjiao Yi, Kai Xu, Chenyang Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47900v1.pdf)  
  Keywords: dynamic, deformation, gaussian splatting, 3d gaussian, ar  
- **[Self-Supervised Object-Centric Cross-View Reasoning from a Single Image](https://arxiv.org/abs/2612.47774v1)**  
  Authors: SeungHyup Baek, Tal Daniel, Chanyoung Ko, Junseok Kim, Jae Won Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47774v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://baekseunghyup.github.io/PORT-website)  
  Keywords: gaussian splatting, ar  
- **[MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting](https://arxiv.org/abs/2612.47768v1)**  
  Authors: Chao He, Bruce X. B. Yu, YuHao Guo, Yun Peng, ChuangWei Liu, Bo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47768v1.pdf)  
  Keywords: geometry, dynamic, deformation, motion, gaussian splatting, face, ar  

### Avatar Generation

*Showing the latest 50 out of 177 papers*

- **[CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1)**  
  Authors: Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48844v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, sparse view, face, ar  
- **[Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)**  
  Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48734v1.pdf)  
  Keywords: geometry, semantic, motion, gaussian splatting, 3d gaussian, face, ar, real-time rendering  
- **[ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting](https://arxiv.org/abs/2612.48076v1)**  
  Authors: Jinqian Yang, Yichen Wu, Zhiwu Wang, Wanhua Li, Renzhen Wang, Xiangchu Feng, Xixi Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48076v1.pdf)  
  Keywords: geometry, gaussian splatting, localization, face, ar  
- **[MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting](https://arxiv.org/abs/2612.47768v1)**  
  Authors: Chao He, Bruce X. B. Yu, YuHao Guo, Yun Peng, ChuangWei Liu, Bo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47768v1.pdf)  
  Keywords: geometry, dynamic, deformation, motion, gaussian splatting, face, ar  
- **[Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting](https://arxiv.org/abs/2612.47729v1)**  
  Authors: Yifan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47729v1.pdf) | [![GitHub](https://img.shields.io/github/stars/liuyifan22/shadow?style=social)](https://github.com/liuyifan22/shadow)  
  Keywords: geometry, lighting, gaussian splatting, shadow, 3d gaussian, face, lightweight, ar  
- **[WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting](https://arxiv.org/abs/2612.47329v1)**  
  Authors: Weiying Chen, Hongliang Li, Hang Li, Zhitang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47329v1.pdf)  
  Keywords: geometry, illumination, lighting, gaussian splatting, relighting, face, ar  
- **[OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525v2)**  
  Authors: Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46525v2.pdf)  
  Keywords: geometry, semantic, motion, fast, head, autonomous driving, 4d, lightweight, ar  
- **[Vernier3D: Beyond Human-Centric 3D Segmentation Toward Agent-Centric 3D Metrology](https://arxiv.org/abs/2612.45964v1)**  
  Authors: Wentao Sun, Yiping Chen, Zhengsen Xu, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45964v1.pdf)  
  Keywords: segmentation, human, compact, fast, face, ar  
- **[SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing](https://arxiv.org/abs/2612.45777v1)**  
  Authors: Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45777v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zhenzhongcao/SurfInst-GS?style=social)](https://github.com/zhenzhongcao/SurfInst-GS)  
  Keywords: semantic, gaussian splatting, slam, compact, localization, fast, 3d gaussian, head, mapping, understanding, face, lightweight, ar  
- **[VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos](https://arxiv.org/abs/2612.45341v1)**  
  Authors: Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, Guan-Ming Su, Jia-Bin Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45341v1.pdf)  
  Keywords: dynamic, efficient, motion, gaussian splatting, compact, fast, face, 4d, ar  

### Dynamic Scene

*Showing the latest 50 out of 190 papers*

- **[Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)**  
  Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48734v1.pdf)  
  Keywords: geometry, semantic, motion, gaussian splatting, 3d gaussian, face, ar, real-time rendering  
- **[DriveWeave: Feed-Forward Dynamic Scene Geometry for Autonomous Driving](https://arxiv.org/abs/2612.48186v1)**  
  Authors: Jiyang Xu, Teng Chen, Yuechuan Pu, Fangzhen Li, Bing Wang, Zehan Zhang, Guang Chen, Hangjun Ye, Heng Qu, Bo Du, Hang Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48186v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jyxxxxu.github.io/Driveweave)  
  Keywords: geometry, dynamic, efficient, motion, 3d gaussian, autonomous driving, 4d, ar  
- **[HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting](https://arxiv.org/abs/2612.47900v1)**  
  Authors: Yidan Fan, Yihan Cao, Renjiao Yi, Kai Xu, Chenyang Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47900v1.pdf)  
  Keywords: dynamic, deformation, gaussian splatting, 3d gaussian, ar  
- **[MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting](https://arxiv.org/abs/2612.47768v1)**  
  Authors: Chao He, Bruce X. B. Yu, YuHao Guo, Yun Peng, ChuangWei Liu, Bo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47768v1.pdf)  
  Keywords: geometry, dynamic, deformation, motion, gaussian splatting, face, ar  
- **[OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525v2)**  
  Authors: Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46525v2.pdf)  
  Keywords: geometry, semantic, motion, fast, head, autonomous driving, 4d, lightweight, ar  
- **[VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos](https://arxiv.org/abs/2612.45341v1)**  
  Authors: Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, Guan-Ming Su, Jia-Bin Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45341v1.pdf)  
  Keywords: dynamic, efficient, motion, gaussian splatting, compact, fast, face, 4d, ar  
- **[Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second](https://arxiv.org/abs/2612.45186v1)**  
  Authors: Hao Xuan Zhang, Zhengbo Zou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45186v1.pdf) | [![GitHub](https://img.shields.io/github/stars/harryzhangzhx/FlashSfM?style=social)](https://github.com/harryzhangzhx/FlashSfM)  
  Keywords: motion, gaussian splatting, fast, 3d gaussian, nerf, ar  
- **[TAC-4DGS: Trajectory-Aware Compression for Rate-Distortion Optimized 4D Gaussian Splatting](https://arxiv.org/abs/2612.44502v1)**  
  Authors: Stefan Schulz, Fernando Edelstein, Hannah Dröge, Reinhard Klein, Markus Plack  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44502v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://stefanmschulz.github.io/TAC4DGS)  
  Keywords: dynamic, efficient, gaussian splatting, fast, compression, 4d, ar, real-time rendering  
- **[OrthoSpin-GS: Non-Coaxial Event-RGB 3D Reconstruction and Conditional Color Recovery under Fast Rotation](https://arxiv.org/abs/2612.42952v1)**  
  Authors: Shizheng Zhou, Zixun Gao, Qingyin Wang, Yitong Chen, Yanke Jiang, Chengcai Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42952v1.pdf)  
  Keywords: motion, fast, 3d gaussian, 3d reconstruction, face, nerf, ar  
- **[RenderSync: Streaming FLAME-to-Gaussian Avatars with Renderer-Guided Audio-Driven Motion](https://arxiv.org/abs/2612.42936v1)**  
  Authors: Mu-Ruei Tseng, Samir Patro, Xin Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42936v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://morris88826.github.io/RenderSync)  
  Keywords: neural rendering, avatar, motion, animation, 3d gaussian, head, face, ar  

### Few-shot

- **[CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1)**  
  Authors: Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48844v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, sparse view, face, ar  
- **[Layer-Based Gaussian Splatting with 3D Error Guidance for Sparse-View CT Reconstruction](https://arxiv.org/abs/2612.44019v1)**  
  Authors: Artem Merinov, Xia Li, Alessandro Torcinovich, Oswald Lanz  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44019v1.pdf)  
  Keywords: geometry, gaussian splatting, sparse-view, ar  
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)**  
  Authors: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39578v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://world-verse.github.io)  
  Keywords: gaussian splatting, sparse-view, sparse view, 3d gaussian, ar  
- **[EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS](https://arxiv.org/abs/2612.39566v1)**  
  Authors: Florian Hahlbohm, Linus Franke, Lukas Radl, Darius Rückert, Tim Weyrich, Martin Eisemann, Marcus Magnor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39566v1.pdf)  
  Keywords: gaussian splatting, sparse-view, sparse view, 3d gaussian, ar  
- **[PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)**  
  Authors: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34582v1.pdf)  
  Keywords: geometry, sparse-view, ar  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: gaussian splatting, sparse view, 3d gaussian, 3d reconstruction, ar  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: geometry, motion, gaussian splatting, sparse-view, sparse view, 3d gaussian, ar  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: geometry, gaussian splatting, sparse-view, sparse view, face, ar  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: gaussian splatting, sparse view, 3d gaussian, 3d reconstruction, ar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: geometry, segmentation, semantic, sparse-view, face, ar  

### Geometry Reconstruction

*Showing the latest 50 out of 216 papers*

- **[CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1)**  
  Authors: Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48844v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, sparse view, face, ar  
- **[Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)**  
  Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48734v1.pdf)  
  Keywords: geometry, semantic, motion, gaussian splatting, 3d gaussian, face, ar, real-time rendering  
- **[DriveWeave: Feed-Forward Dynamic Scene Geometry for Autonomous Driving](https://arxiv.org/abs/2612.48186v1)**  
  Authors: Jiyang Xu, Teng Chen, Yuechuan Pu, Fangzhen Li, Bing Wang, Zehan Zhang, Guang Chen, Hangjun Ye, Heng Qu, Bo Du, Hang Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48186v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jyxxxxu.github.io/Driveweave)  
  Keywords: geometry, dynamic, efficient, motion, 3d gaussian, autonomous driving, 4d, ar  
- **[ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting](https://arxiv.org/abs/2612.48076v1)**  
  Authors: Jinqian Yang, Yichen Wu, Zhiwu Wang, Wanhua Li, Renzhen Wang, Xiangchu Feng, Xixi Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48076v1.pdf)  
  Keywords: geometry, gaussian splatting, localization, face, ar  
- **[MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting](https://arxiv.org/abs/2612.47768v1)**  
  Authors: Chao He, Bruce X. B. Yu, YuHao Guo, Yun Peng, ChuangWei Liu, Bo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47768v1.pdf)  
  Keywords: geometry, dynamic, deformation, motion, gaussian splatting, face, ar  
- **[Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting](https://arxiv.org/abs/2612.47729v1)**  
  Authors: Yifan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47729v1.pdf) | [![GitHub](https://img.shields.io/github/stars/liuyifan22/shadow?style=social)](https://github.com/liuyifan22/shadow)  
  Keywords: geometry, lighting, gaussian splatting, shadow, 3d gaussian, face, lightweight, ar  
- **[What Honest Evaluation Changes in Few-View Gaussian Splatting: Poses, Protocols and Geometry](https://arxiv.org/abs/2612.47553v1)**  
  Authors: Kunal Chavan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47553v1.pdf)  
  Keywords: geometry, gaussian splatting, nerf, ar  
- **[WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting](https://arxiv.org/abs/2612.47329v1)**  
  Authors: Weiying Chen, Hongliang Li, Hang Li, Zhitang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47329v1.pdf)  
  Keywords: geometry, illumination, lighting, gaussian splatting, relighting, face, ar  
- **[OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525v2)**  
  Authors: Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46525v2.pdf)  
  Keywords: geometry, semantic, motion, fast, head, autonomous driving, 4d, lightweight, ar  
- **[SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting](https://arxiv.org/abs/2612.44729v1)**  
  Authors: Junyi Zhang, Yuanchuan Wang, Qichao Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44729v1.pdf)  
  Keywords: geometry, semantic, gaussian splatting, compact, face, ar  

### Large Scene

- **[GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement](https://arxiv.org/abs/2612.48566v1)**  
  Authors: Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48566v1.pdf)  
  Keywords: illumination, lighting, relighting, 3d gaussian, outdoor, ar, light transport  
- **[PanoGS-SLAM: Globally Consistent 3D Gaussian SLAM for Panoramic Streams](https://arxiv.org/abs/2612.43588v1)**  
  Authors: Boyang Lan, Wenhao Zhang, Lai Jiang, Yichen Guo, Fei Li, Sixuan Dong, Yufeng Wang, Mai Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43588v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, slam, tracking, robotics, 3d gaussian, outdoor, ar  
- **[Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction](https://arxiv.org/abs/2612.40857v2)**  
  Authors: Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40857v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://humansensinglab.github.io/amps)  
  Keywords: geometry, human, gaussian splatting, 3d gaussian, outdoor, ar  
- **[SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction](https://arxiv.org/abs/2612.39900v1)**  
  Authors: Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39900v1.pdf)  
  Keywords: efficient, gaussian splatting, 3d gaussian, ar, urban scene, real-time rendering  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: semantic, tracking, compact, localization, outdoor, face, ar  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v2)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v2.pdf)  
  Keywords: geometry, fast, 3d gaussian, outdoor, ar  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: geometry, dynamic, motion, body, 4d, urban scene, ar  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: geometry, 3d gaussian, outdoor, face, nerf, ar  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, efficient, survey, gaussian splatting, fast, 3d gaussian, ar  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: geometry, high-fidelity, gaussian splatting, slam, tracking, mapping, 3d gaussian, vr, outdoor, ar  

### Model Compression

*Showing the latest 50 out of 177 papers*

- **[CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction](https://arxiv.org/abs/2612.48844v1)**  
  Authors: Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48844v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, sparse view, face, ar  
- **[DriveWeave: Feed-Forward Dynamic Scene Geometry for Autonomous Driving](https://arxiv.org/abs/2612.48186v1)**  
  Authors: Jiyang Xu, Teng Chen, Yuechuan Pu, Fangzhen Li, Bing Wang, Zehan Zhang, Guang Chen, Hangjun Ye, Heng Qu, Bo Du, Hang Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48186v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jyxxxxu.github.io/Driveweave)  
  Keywords: geometry, dynamic, efficient, motion, 3d gaussian, autonomous driving, 4d, ar  
- **[Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting](https://arxiv.org/abs/2612.47729v1)**  
  Authors: Yifan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47729v1.pdf) | [![GitHub](https://img.shields.io/github/stars/liuyifan22/shadow?style=social)](https://github.com/liuyifan22/shadow)  
  Keywords: geometry, lighting, gaussian splatting, shadow, 3d gaussian, face, lightweight, ar  
- **[Imagine a World with an Evolving Panoramic Memory](https://arxiv.org/abs/2612.47188v1)**  
  Authors: Sibo Wu, Binbin Huang, Shenhan Qian, Huachen Gao, Anpei Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47188v1.pdf)  
  Keywords: 3d gaussian, ar, compact  
- **[OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525v2)**  
  Authors: Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46525v2.pdf)  
  Keywords: geometry, semantic, motion, fast, head, autonomous driving, 4d, lightweight, ar  
- **[Vernier3D: Beyond Human-Centric 3D Segmentation Toward Agent-Centric 3D Metrology](https://arxiv.org/abs/2612.45964v1)**  
  Authors: Wentao Sun, Yiping Chen, Zhengsen Xu, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45964v1.pdf)  
  Keywords: segmentation, human, compact, fast, face, ar  
- **[SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing](https://arxiv.org/abs/2612.45777v1)**  
  Authors: Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45777v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zhenzhongcao/SurfInst-GS?style=social)](https://github.com/zhenzhongcao/SurfInst-GS)  
  Keywords: semantic, gaussian splatting, slam, compact, localization, fast, 3d gaussian, head, mapping, understanding, face, lightweight, ar  
- **[VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos](https://arxiv.org/abs/2612.45341v1)**  
  Authors: Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, Guan-Ming Su, Jia-Bin Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45341v1.pdf)  
  Keywords: dynamic, efficient, motion, gaussian splatting, compact, fast, face, 4d, ar  
- **[SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting](https://arxiv.org/abs/2612.44729v1)**  
  Authors: Junyi Zhang, Yuanchuan Wang, Qichao Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44729v1.pdf)  
  Keywords: geometry, semantic, gaussian splatting, compact, face, ar  
- **[PanoFix: Scaffold-Conditioned Restoration for Poisson-Rendered Panoramas](https://arxiv.org/abs/2612.44574v1)**  
  Authors: Yuntian Wang, Chunyu Lin, Jiyuan Wang, Zhijie Shen, Jiawei Jiang, Jianfeng Xuan, Linyuan Li, Xi Li, Tong Rao, Cihui Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44574v1.pdf)  
  Keywords: geometry, efficient, ar  

### Quality Enhancement

- **[PACE: Proxy-Assisted Continuous Exploration for UAV Active Scene Reconstruction](https://arxiv.org/abs/2612.41679v1)**  
  Authors: Yixuan Han, Guo Pu, Zhouhui Lian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41679v1.pdf)  
  Keywords: high-fidelity, efficient, motion, gaussian splatting, mapping, lightweight, ar  
- **[Compact and Unified Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.40687v2)**  
  Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40687v2.pdf)  
  Keywords: high-fidelity, dynamic, efficient, gaussian splatting, compact, head, compression, 4d, ar, real-time rendering  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: geometry, high-fidelity, face, gaussian splatting, head, autonomous driving, compression, 4d, ar  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: geometry, high-fidelity, dynamic, semantic, gaussian splatting, 3d gaussian, compression, ar  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: geometry, high-fidelity, segmentation, gaussian splatting, 3d gaussian, face, ar  
- **[Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815v1)**  
  Authors: Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33815v1.pdf)  
  Keywords: high-fidelity, dynamic, gaussian splatting, compact, compression, 4d, ar  
- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: geometry, high-fidelity, gaussian splatting, medical, 3d gaussian, ar  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: geometry, high-fidelity, illumination, dynamic, gaussian splatting, 3d gaussian, face, ar  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: geometry, high-fidelity, efficient, motion, gaussian splatting, compact, robotics, 3d gaussian, vr, ar  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: geometry, high-fidelity, illumination, relightable, lighting, efficient, gaussian splatting, compact, 3d gaussian, ar  

### Ray Tracing

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: neural rendering, dynamic, lighting, fast, ray tracing, ar, real-time rendering  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: geometry, 3d gaussian, 3d reconstruction, ray tracing, ar  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: gaussian splatting, fast, 3d gaussian, ray tracing, ar  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: illumination, lighting, efficient, global illumination, ar, animation, relighting, fast, lightweight, path tracing, light transport  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: gaussian splatting, fast, 3d gaussian, ray tracing, ar  

### Relighting

*Showing the latest 50 out of 53 papers*

- **[GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement](https://arxiv.org/abs/2612.48566v1)**  
  Authors: Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48566v1.pdf)  
  Keywords: illumination, lighting, relighting, 3d gaussian, outdoor, ar, light transport  
- **[Multi-Light Relightable Gaussian Splatting with Phong Reflectance from in-the-wild images](https://arxiv.org/abs/2612.47945v1)**  
  Authors: Duy-Khanh Ngo, Huu-Phu Do, Ching-Chun Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47945v1.pdf)  
  Keywords: illumination, relightable, lighting, gaussian splatting, relighting, nerf, ar  
- **[Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting](https://arxiv.org/abs/2612.47729v1)**  
  Authors: Yifan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47729v1.pdf) | [![GitHub](https://img.shields.io/github/stars/liuyifan22/shadow?style=social)](https://github.com/liuyifan22/shadow)  
  Keywords: geometry, lighting, gaussian splatting, shadow, 3d gaussian, face, lightweight, ar  
- **[WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting](https://arxiv.org/abs/2612.47329v1)**  
  Authors: Weiying Chen, Hongliang Li, Hang Li, Zhitang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.47329v1.pdf)  
  Keywords: geometry, illumination, lighting, gaussian splatting, relighting, face, ar  
- **[How Small a Change Can We Trust in the Dark? Differential Gaussian Splatting for Deformation Monitoring](https://arxiv.org/abs/2612.42733v1)**  
  Authors: Shaoqiu Lyu, Yuanhang Yan, Bingze Li, Hanyang Xu, Muzhi Wang, Guofang Lyu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42733v1.pdf)  
  Keywords: illumination, survey, deformation, gaussian splatting, face, ar  
- **[AGE: Agentic Gaussian Editing in 3D Scenarios](https://arxiv.org/abs/2612.42191v1)**  
  Authors: Hao Qin, Tesi Lin, Mingwei Wei, Yukai Sun, Mengxu Lu, Ming Kong, Qiang Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42191v1.pdf)  
  Keywords: gaussian splatting, tracking, reflection, 3d gaussian, understanding, ar  
- **[S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461v1)**  
  Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39461v1.pdf)  
  Keywords: geometry, illumination, relightable, survey, lighting, motion, gaussian splatting, relighting, shadow, face, ar  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: geometry, illumination, semantic, gaussian splatting, shadow, mapping, face, ar  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: motion, shadow, face, 4d, ar  
- **[3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1)**  
  Authors: Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37198v1.pdf)  
  Keywords: lighting, gaussian splatting, compact, 3d gaussian, face, nerf, lightweight, ar  

### SLAM

*Showing the latest 50 out of 76 papers*

- **[ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting](https://arxiv.org/abs/2612.48076v1)**  
  Authors: Jinqian Yang, Yichen Wu, Zhiwu Wang, Wanhua Li, Renzhen Wang, Xiangchu Feng, Xixi Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48076v1.pdf)  
  Keywords: geometry, gaussian splatting, localization, face, ar  
- **[SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing](https://arxiv.org/abs/2612.45777v1)**  
  Authors: Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45777v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zhenzhongcao/SurfInst-GS?style=social)](https://github.com/zhenzhongcao/SurfInst-GS)  
  Keywords: semantic, gaussian splatting, slam, compact, localization, fast, 3d gaussian, head, mapping, understanding, face, lightweight, ar  
- **[PanoGS-SLAM: Globally Consistent 3D Gaussian SLAM for Panoramic Streams](https://arxiv.org/abs/2612.43588v1)**  
  Authors: Boyang Lan, Wenhao Zhang, Lai Jiang, Yichen Guo, Fei Li, Sixuan Dong, Yufeng Wang, Mai Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.43588v1.pdf)  
  Keywords: geometry, efficient, gaussian splatting, slam, tracking, robotics, 3d gaussian, outdoor, ar  
- **[TerraWeld: Persistent 3D Worlds from Imperfect Generated Views](https://arxiv.org/abs/2612.42213v1)**  
  Authors: Yuning Gong, Chenjie Cao, Tengfei Wang, Yisu Zhang, Xuhui Zuo, Junta Wu, Zhenwei Wang, Yuanyuan Gao, Yangfu Li, Hao Yu, Yanci Zhang, Chunchao Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42213v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ealicesora.github.io/TerraWeld)  
  Keywords: geometry, tracking, 3d gaussian, 3d reconstruction, face, ar  
- **[AGE: Agentic Gaussian Editing in 3D Scenarios](https://arxiv.org/abs/2612.42191v1)**  
  Authors: Hao Qin, Tesi Lin, Mingwei Wei, Yukai Sun, Mengxu Lu, Ming Kong, Qiang Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42191v1.pdf)  
  Keywords: gaussian splatting, tracking, reflection, 3d gaussian, understanding, ar  
- **[Impact of Viewpoint Optimality and Localization Accuracy on UAV-based 3D Gaussian Splatting](https://arxiv.org/abs/2612.42018v1)**  
  Authors: Joan Bernaus Casadesús, Daniel Johannes Bugelnig, Xavier Costa-Pérez, Bernhard Rinner, Filip Lemic  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42018v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, 3d reconstruction, ar  
- **[PACE: Proxy-Assisted Continuous Exploration for UAV Active Scene Reconstruction](https://arxiv.org/abs/2612.41679v1)**  
  Authors: Yixuan Han, Guo Pu, Zhouhui Lian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41679v1.pdf)  
  Keywords: high-fidelity, efficient, motion, gaussian splatting, mapping, lightweight, ar  
- **[Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)**  
  Authors: Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41358v1.pdf)  
  Keywords: segmentation, gaussian splatting, tracking, 3d gaussian, ar  
- **[HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122v1)**  
  Authors: Junxiang Pang, Lipu Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41122v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://geneta2580.github.io/HyViGS-SLAM.io)  
  Keywords: efficient, gaussian splatting, slam, localization, mapping, ar  
- **[Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v2)**  
  Authors: Wanyun Li, Zipeng Xu, Yiwei Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40864v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://semantic-atdom.pages.dev)  
  Keywords: segmentation, semantic, gaussian splatting, mapping, 3d gaussian, ar  

### Scene Understanding

*Showing the latest 50 out of 85 papers*

- **[Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis](https://arxiv.org/abs/2612.48734v1)**  
  Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.48734v1.pdf)  
  Keywords: geometry, semantic, motion, gaussian splatting, 3d gaussian, face, ar, real-time rendering  
- **[OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525v2)**  
  Authors: Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.46525v2.pdf)  
  Keywords: geometry, semantic, motion, fast, head, autonomous driving, 4d, lightweight, ar  
- **[Vernier3D: Beyond Human-Centric 3D Segmentation Toward Agent-Centric 3D Metrology](https://arxiv.org/abs/2612.45964v1)**  
  Authors: Wentao Sun, Yiping Chen, Zhengsen Xu, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45964v1.pdf)  
  Keywords: segmentation, human, compact, fast, face, ar  
- **[SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing](https://arxiv.org/abs/2612.45777v1)**  
  Authors: Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.45777v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zhenzhongcao/SurfInst-GS?style=social)](https://github.com/zhenzhongcao/SurfInst-GS)  
  Keywords: semantic, gaussian splatting, slam, compact, localization, fast, 3d gaussian, head, mapping, understanding, face, lightweight, ar  
- **[SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting](https://arxiv.org/abs/2612.44729v1)**  
  Authors: Junyi Zhang, Yuanchuan Wang, Qichao Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.44729v1.pdf)  
  Keywords: geometry, semantic, gaussian splatting, compact, face, ar  
- **[AeroGround: Language Grounding in Large-Scale Aerial Gaussian Scenes](https://arxiv.org/abs/2612.42302v1)**  
  Authors: Yuxiang Zhong, Yushan Liu, Quanzhi Kong, Qirui Huang, Jun Wei, Hui Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42302v1.pdf)  
  Keywords: segmentation, semantic, gaussian splatting, 3d gaussian, ar  
- **[AGE: Agentic Gaussian Editing in 3D Scenarios](https://arxiv.org/abs/2612.42191v1)**  
  Authors: Hao Qin, Tesi Lin, Mingwei Wei, Yukai Sun, Mengxu Lu, Ming Kong, Qiang Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.42191v1.pdf)  
  Keywords: gaussian splatting, tracking, reflection, 3d gaussian, understanding, ar  
- **[ACGaussian: Atlas-Compressed Object Semantics for 3D Gaussian Splatting](https://arxiv.org/abs/2612.41929v1)**  
  Authors: Xu Wang, Haojie Chen, Lingzhuo Liu, Qiudan Zhang, Yun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41929v1.pdf)  
  Keywords: geometry, efficient, semantic, gaussian splatting, compact, 3d gaussian, head, compression, face, ar  
- **[Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)**  
  Authors: Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.41358v1.pdf)  
  Keywords: segmentation, gaussian splatting, tracking, 3d gaussian, ar  
- **[Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery](https://arxiv.org/abs/2612.40864v2)**  
  Authors: Wanyun Li, Zipeng Xu, Yiwei Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.40864v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://semantic-atdom.pages.dev)  
  Keywords: segmentation, semantic, gaussian splatting, mapping, 3d gaussian, ar  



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
