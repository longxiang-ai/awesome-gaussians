# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-23 03:59:08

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

- [3DGS Surveys](#3dgs-surveys) (7 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (100 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (164 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (180 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (32 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (211 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (28 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (173 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (43 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (7 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (49 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (65 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (90 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?](https://arxiv.org/abs/2612.36406v1)**  
  Authors: ZYT AI Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36406v1.pdf)  
  Keywords: ar, 3d gaussian, gaussian splatting, survey  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: face, motion, geometry, ar, shadow, survey, gaussian splatting  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: survey, large scene, 3d gaussian, ar, fast, gaussian splatting, efficient  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: face, geometry, 3d gaussian, ar, survey, segmentation, gaussian splatting  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: human, face, 3d reconstruction, medical, 3d gaussian, body, ar, survey, gaussian splatting  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: autonomous driving, 3d gaussian, ar, survey, head  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: face, ar, gaussian splatting, survey  

### Acceleration

*Showing the latest 50 out of 100 papers*

- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, head, fast, nerf, segmentation, gaussian splatting, efficient  
- **[CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)**  
  Authors: Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35100v1.pdf)  
  Keywords: motion, 3d gaussian, ar, fast, dynamic, gaussian splatting  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: efficient rendering, relighting, semantic, illumination, ar, shadow, lighting, gaussian splatting, efficient  
- **[MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696v1)**  
  Authors: Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33696v1.pdf)  
  Keywords: tracking, ar, slam, fast, gaussian splatting  
- **[VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification](https://arxiv.org/abs/2612.33250v1)**  
  Authors: Xiaobin Deng, Changyu Diao, Min Li, Duanqing Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33250v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xiaobin2001.github.io/VDGS-Web)  
  Keywords: geometry, 3d gaussian, ar, fast, nerf, gaussian splatting  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: geometry, 3d gaussian, ar, fast, outdoor  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: geometry, ar, lightweight, fast, gaussian splatting  
- **[Higher Order Gaussian Splatting](https://arxiv.org/abs/2612.30342v1)**  
  Authors: Finn M. Sherry, Bart M. N. Smets  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30342v1.pdf)  
  Keywords: ar, compression, real-time rendering, gaussian splatting  
- **[Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.30011v1)**  
  Authors: Guoxi Huang, Ge Gao, Zipeng Qi, Haoran Wang, Zeke Xie, Nantheera Anantrasirichai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30011v1.pdf) | [![GitHub](https://img.shields.io/github/stars/BinCVER/Flash4DGS?style=social)](https://github.com/BinCVER/Flash4DGS)  
  Keywords: motion, vr, 4d, ar, compact, fast, dynamic, gaussian splatting, efficient  
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://arxiv.org/abs/2612.29558v1)**  
  Authors: Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29558v1.pdf)  
  Keywords: face, motion, animation, deformation, 3d gaussian, 4d, ar, compact, fast  

### Applications

*Showing the latest 50 out of 500 papers*

- **[DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space](https://arxiv.org/abs/2612.36641v1)**  
  Authors: Yiyuan Liang, Changxin Gao, Nong Sang, Yang Xiao, Honglin Li, Tao Chen, Zhennan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36641v1.pdf)  
  Keywords: ar, 3d gaussian, geometry  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, head, fast, nerf, segmentation, gaussian splatting, efficient  
- **[RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?](https://arxiv.org/abs/2612.36406v1)**  
  Authors: ZYT AI Team  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36406v1.pdf)  
  Keywords: ar, 3d gaussian, gaussian splatting, survey  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: understanding, 3d gaussian, body, 4d, ar, dynamic, gaussian splatting  
- **[RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering](https://arxiv.org/abs/2612.35623v1)**  
  Authors: Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35623v1.pdf)  
  Keywords: face, ar, neural rendering, lighting  
- **[Martel: A Persistent 3D World Generator](https://arxiv.org/abs/2612.35454v1)**  
  Authors: Martel Team, Zixuan Huang, Shreya Sharma, Mandy Xia, Paul Zhang, Jerry Chen, Nikunj Gupta, Eetu Martola, Chongjie Ye, Li Fei-Fei, Justin Johnson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35454v1.pdf)  
  Keywords: ar, 3d gaussian, geometry  
- **[CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)**  
  Authors: Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35100v1.pdf)  
  Keywords: motion, 3d gaussian, ar, fast, dynamic, gaussian splatting  
- **[DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1)**  
  Authors: Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34987v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, efficient  
- **[Latent Bridge Trajectory Distillation for 3D Super-Resolution](https://arxiv.org/abs/2612.34705v1)**  
  Authors: Zhe Xiao, Jun Xiao, Jiarong Lian, Yushen Zuo, Hao Xie, Kin-Man Lam  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34705v1.pdf)  
  Keywords: ar, 3d gaussian, gaussian splatting  
- **[SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595v1)**  
  Authors: Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34595v1.pdf)  
  Keywords: geometry, 3d gaussian, ar, gaussian splatting, efficient  

### Avatar Generation

*Showing the latest 50 out of 164 papers*

- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, head, fast, nerf, segmentation, gaussian splatting, efficient  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: understanding, 3d gaussian, body, 4d, ar, dynamic, gaussian splatting  
- **[RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering](https://arxiv.org/abs/2612.35623v1)**  
  Authors: Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35623v1.pdf)  
  Keywords: face, ar, neural rendering, lighting  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: motion, geometry, tracking, 3d gaussian, 4d, ar, head, dynamic  
- **[HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1)**  
  Authors: Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34292v1.pdf)  
  Keywords: face, geometry, tracking, ar, slam, nerf, gaussian splatting  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: face, geometry, high-fidelity, 3d gaussian, ar, segmentation, gaussian splatting  
- **[Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures](https://arxiv.org/abs/2612.32675v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, Muhammad Tufail  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32675v1.pdf)  
  Keywords: head, ar, gaussian splatting  
- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: face, deformation, ar, compression, gaussian splatting  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: face, geometry, high-fidelity, illumination, 3d gaussian, ar, dynamic, gaussian splatting  
- **[VanishGS: Dual-Path Modeling of Primitive Disappearance for Pruning 3D Gaussian Splatting](https://arxiv.org/abs/2612.30187v1)**  
  Authors: Zhang Chen, Mengting Yu, Shuai Wan, Fuzheng Yang, Junhui Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30187v1.pdf)  
  Keywords: 3d gaussian, ar, compression, head, gaussian splatting, efficient  

### Dynamic Scene

*Showing the latest 50 out of 180 papers*

- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: understanding, 3d gaussian, body, 4d, ar, dynamic, gaussian splatting  
- **[CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)**  
  Authors: Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35100v1.pdf)  
  Keywords: motion, 3d gaussian, ar, fast, dynamic, gaussian splatting  
- **[DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1)**  
  Authors: Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34987v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, efficient  
- **[NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1)**  
  Authors: Yuanhang Lei, Zixuan Wang, BaoFei Liu, Minghao Feng, Caoliwen Wang, Peter Yichen Chen, Siyuan Huang, Ruizhen Hu, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34570v1.pdf)  
  Keywords: deformation, ar, compact, geometry  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: motion, geometry, tracking, 3d gaussian, 4d, ar, head, dynamic  
- **[Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815v1)**  
  Authors: Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33815v1.pdf)  
  Keywords: high-fidelity, 4d, ar, compression, compact, dynamic, gaussian splatting  
- **[On-Demand Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.32778v1)**  
  Authors: Ruxiao Duan, Daniel Wang, Patrick Rim, Qian Zhang, Zhengyang Shen, Eric Turner, Federico Tombari, Alex Wong, Dongxu Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32778v1.pdf)  
  Keywords: motion, ar, 4d, dynamic, gaussian splatting  
- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: face, deformation, ar, compression, gaussian splatting  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: understanding, deformation, 4d, lightweight, compression, compact, ar, dynamic, gaussian splatting  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: face, geometry, high-fidelity, illumination, 3d gaussian, ar, dynamic, gaussian splatting  

### Few-shot

- **[PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)**  
  Authors: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34582v1.pdf)  
  Keywords: ar, sparse-view, geometry  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: 3d reconstruction, 3d gaussian, ar, sparse view, gaussian splatting  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: motion, sparse-view, geometry, 3d gaussian, ar, sparse view, gaussian splatting  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: face, sparse-view, geometry, ar, sparse view, gaussian splatting  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: 3d reconstruction, 3d gaussian, ar, sparse view, gaussian splatting  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: face, sparse-view, semantic, geometry, ar, segmentation  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: human, motion, 3d gaussian, body, ar, gaussian splatting, few-shot  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: sparse-view, 3d reconstruction, geometry, 3d gaussian, ar, gaussian splatting  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: ar, sparse-view, segmentation, gaussian splatting  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: sparse-view, geometry, 3d gaussian, ar, nerf, gaussian splatting, efficient  

### Geometry Reconstruction

*Showing the latest 50 out of 211 papers*

- **[DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space](https://arxiv.org/abs/2612.36641v1)**  
  Authors: Yiyuan Liang, Changxin Gao, Nong Sang, Yang Xiao, Honglin Li, Tao Chen, Zhennan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36641v1.pdf)  
  Keywords: ar, 3d gaussian, geometry  
- **[Martel: A Persistent 3D World Generator](https://arxiv.org/abs/2612.35454v1)**  
  Authors: Martel Team, Zixuan Huang, Shreya Sharma, Mandy Xia, Paul Zhang, Jerry Chen, Nikunj Gupta, Eetu Martola, Chongjie Ye, Li Fei-Fei, Justin Johnson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35454v1.pdf)  
  Keywords: ar, 3d gaussian, geometry  
- **[SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595v1)**  
  Authors: Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34595v1.pdf)  
  Keywords: geometry, 3d gaussian, ar, gaussian splatting, efficient  
- **[PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)**  
  Authors: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34582v1.pdf)  
  Keywords: ar, sparse-view, geometry  
- **[NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1)**  
  Authors: Yuanhang Lei, Zixuan Wang, BaoFei Liu, Minghao Feng, Caoliwen Wang, Peter Yichen Chen, Siyuan Huang, Ruizhen Hu, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34570v1.pdf)  
  Keywords: deformation, ar, compact, geometry  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: motion, geometry, tracking, 3d gaussian, 4d, ar, head, dynamic  
- **[HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1)**  
  Authors: Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34292v1.pdf)  
  Keywords: face, geometry, tracking, ar, slam, nerf, gaussian splatting  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: face, geometry, high-fidelity, 3d gaussian, ar, segmentation, gaussian splatting  
- **[OmniCone: Beyond Dense Depth with Compact Panoramic Geometry for Lightweight Omnidirectional Autonomous Flight](https://arxiv.org/abs/2612.33360v1)**  
  Authors: Jianping Li, Pengfei Wan, Shaonan Yu, Xinhang Xu, Hongmin Shen, Muqing Cao, Lihua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33360v1.pdf) | [![GitHub](https://img.shields.io/github/stars/kafeiyin00/OmniCone?style=social)](https://github.com/kafeiyin00/OmniCone)  
  Keywords: ar, lightweight, compact, geometry  
- **[VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification](https://arxiv.org/abs/2612.33250v1)**  
  Authors: Xiaobin Deng, Changyu Diao, Min Li, Duanqing Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33250v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xiaobin2001.github.io/VDGS-Web)  
  Keywords: geometry, 3d gaussian, ar, fast, nerf, gaussian splatting  

### Large Scene

- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: geometry, 3d gaussian, ar, fast, outdoor  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: urban scene, motion, geometry, body, 4d, ar, dynamic  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: face, geometry, 3d gaussian, ar, nerf, outdoor  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: survey, large scene, 3d gaussian, ar, fast, gaussian splatting, efficient  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: geometry, high-fidelity, vr, tracking, 3d gaussian, ar, slam, mapping, outdoor, gaussian splatting  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: outdoor, high-fidelity, ar, head, dynamic, real-time rendering, gaussian splatting  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: face, urban scene, geometry, 3d gaussian, ar, gaussian splatting  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: 3d reconstruction, semantic, geometry, understanding, ar, outdoor, segmentation  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: face, geometry, 3d gaussian, ar, outdoor, gaussian splatting  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: face, urban scene, semantic, 3d gaussian, ar, dynamic, lighting, segmentation, gaussian splatting  

### Model Compression

*Showing the latest 50 out of 173 papers*

- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, head, fast, nerf, segmentation, gaussian splatting, efficient  
- **[DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1)**  
  Authors: Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34987v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, efficient  
- **[SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595v1)**  
  Authors: Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34595v1.pdf)  
  Keywords: geometry, 3d gaussian, ar, gaussian splatting, efficient  
- **[NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1)**  
  Authors: Yuanhang Lei, Zixuan Wang, BaoFei Liu, Minghao Feng, Caoliwen Wang, Peter Yichen Chen, Siyuan Huang, Ruizhen Hu, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34570v1.pdf)  
  Keywords: deformation, ar, compact, geometry  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: efficient rendering, relighting, semantic, illumination, ar, shadow, lighting, gaussian splatting, efficient  
- **[Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815v1)**  
  Authors: Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33815v1.pdf)  
  Keywords: high-fidelity, 4d, ar, compression, compact, dynamic, gaussian splatting  
- **[OmniCone: Beyond Dense Depth with Compact Panoramic Geometry for Lightweight Omnidirectional Autonomous Flight](https://arxiv.org/abs/2612.33360v1)**  
  Authors: Jianping Li, Pengfei Wan, Shaonan Yu, Xinhang Xu, Hongmin Shen, Muqing Cao, Lihua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33360v1.pdf) | [![GitHub](https://img.shields.io/github/stars/kafeiyin00/OmniCone?style=social)](https://github.com/kafeiyin00/OmniCone)  
  Keywords: ar, lightweight, compact, geometry  
- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: face, deformation, ar, compression, gaussian splatting  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: understanding, deformation, 4d, lightweight, compression, compact, ar, dynamic, gaussian splatting  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: geometry, ar, lightweight, fast, gaussian splatting  

### Quality Enhancement

- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: face, geometry, high-fidelity, 3d gaussian, ar, segmentation, gaussian splatting  
- **[Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815v1)**  
  Authors: Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33815v1.pdf)  
  Keywords: high-fidelity, 4d, ar, compression, compact, dynamic, gaussian splatting  
- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: medical, geometry, high-fidelity, 3d gaussian, ar, gaussian splatting  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: face, geometry, high-fidelity, illumination, 3d gaussian, ar, dynamic, gaussian splatting  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: motion, geometry, high-fidelity, vr, 3d gaussian, robotics, ar, compact, gaussian splatting, efficient  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: relightable, geometry, high-fidelity, illumination, 3d gaussian, ar, compact, lighting, gaussian splatting, efficient  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: autonomous driving, acceleration, high-fidelity, 3d gaussian, ar, dynamic, gaussian splatting  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: motion, relightable, high-fidelity, 3d gaussian, ar, dynamic, gaussian splatting  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: 3d reconstruction, geometry, high-fidelity, 3d gaussian, ar, gaussian splatting  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: autonomous driving, motion, high-fidelity, ar, dynamic, gaussian splatting  

### Ray Tracing

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: neural rendering, ray tracing, ar, fast, dynamic, lighting, real-time rendering  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: 3d reconstruction, geometry, ray tracing, 3d gaussian, ar  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ray tracing, 3d gaussian, ar, fast, gaussian splatting  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: relighting, light transport, global illumination, animation, illumination, path tracing, lightweight, ar, fast, lighting, efficient  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: ray tracing, 3d gaussian, ar, fast, gaussian splatting  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: reflection, 3d gaussian, path tracing, ar, shadow, lighting, gaussian splatting  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: ray tracing, 3d gaussian, ar, fast, head, gaussian splatting  

### Relighting

- **[RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering](https://arxiv.org/abs/2612.35623v1)**  
  Authors: Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35623v1.pdf)  
  Keywords: face, ar, neural rendering, lighting  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: efficient rendering, relighting, semantic, illumination, ar, shadow, lighting, gaussian splatting, efficient  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: face, geometry, high-fidelity, illumination, 3d gaussian, ar, dynamic, gaussian splatting  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: relightable, geometry, high-fidelity, illumination, 3d gaussian, ar, compact, lighting, gaussian splatting, efficient  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: face, motion, geometry, ar, shadow, survey, gaussian splatting  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: face, relighting, relightable, geometry, illumination, ar, lighting, gaussian splatting  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: neural rendering, ray tracing, ar, fast, dynamic, lighting, real-time rendering  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: shape reconstruction, face, neural rendering, relighting, relightable, light transport, geometry, illumination, ar, lighting, gaussian splatting  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: face, semantic, illumination, 3d gaussian, ar, nerf, gaussian splatting  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: face, semantic, relightable, deformation, tracking, illumination, ar, segmentation, gaussian splatting  

### SLAM

*Showing the latest 50 out of 65 papers*

- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: motion, geometry, tracking, 3d gaussian, 4d, ar, head, dynamic  
- **[HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1)**  
  Authors: Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34292v1.pdf)  
  Keywords: face, geometry, tracking, ar, slam, nerf, gaussian splatting  
- **[MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696v1)**  
  Authors: Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33696v1.pdf)  
  Keywords: tracking, ar, slam, fast, gaussian splatting  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: shape reconstruction, motion, semantic, deformation, tracking, 3d gaussian, 4d, ar, gaussian splatting  
- **[Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.27421v1)**  
  Authors: Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27421v1.pdf)  
  Keywords: 3d gaussian, ar, lightweight, compression, compact, mapping, head, dynamic, gaussian splatting, efficient  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: face, geometry, 3d gaussian, ar, mapping, real-time rendering, gaussian splatting  
- **[AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting](https://arxiv.org/abs/2612.25372v1)**  
  Authors: Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25372v1.pdf)  
  Keywords: motion, 3d gaussian, ar, mapping, gaussian splatting  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: face, geometry, ar, lightweight, mapping, head, efficient  
- **[RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation](https://arxiv.org/abs/2612.24555v1)**  
  Authors: Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24555v1.pdf)  
  Keywords: tracking, 3d gaussian, ar, mapping, gaussian splatting  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: motion, tracking, 3d gaussian, ar, compression, compact, mapping, dynamic, gaussian splatting  

### Scene Understanding

*Showing the latest 50 out of 90 papers*

- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, head, fast, nerf, segmentation, gaussian splatting, efficient  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: understanding, 3d gaussian, body, 4d, ar, dynamic, gaussian splatting  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: efficient rendering, relighting, semantic, illumination, ar, shadow, lighting, gaussian splatting, efficient  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: face, geometry, high-fidelity, 3d gaussian, ar, segmentation, gaussian splatting  
- **[Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation](https://arxiv.org/abs/2612.32879v1)**  
  Authors: RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32879v1.pdf)  
  Keywords: semantic, understanding, 3d gaussian, ar, segmentation, gaussian splatting  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: understanding, deformation, 4d, lightweight, compression, compact, ar, dynamic, gaussian splatting  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: shape reconstruction, motion, semantic, deformation, tracking, 3d gaussian, 4d, ar, gaussian splatting  
- **[Graft: Scaling Gaussian Splatting Training through Gradient Factorization](https://arxiv.org/abs/2612.28181v1)**  
  Authors: Sungju Kim, Seongtae Bang, Minho Kim, Jeasuk Woo, Daehoon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28181v1.pdf)  
  Keywords: ar, 3d gaussian, semantic, gaussian splatting  
- **[Pantin: Predicting 3D Articulations From Continuous Representations](https://arxiv.org/abs/2612.27679v1)**  
  Authors: Louis Martinez, Maks Ovsjanikov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27679v1.pdf)  
  Keywords: ar, motion, semantic, geometry  
- **[MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](https://arxiv.org/abs/2612.27264v1)**  
  Authors: Qi Zhu, Deyi Ji, Hanjie Xu, Jun Liao, Lingyu Lu, Haowei Wang, Siqi Li, Pei Liu, Kaiwen Zheng, Shuo Wang, Chengji Qiu, Shanwen Tan, Qiqi Wang, Yuxiang Xu, Xin Zhang, Zihao Xie, Jiale Yang, Yixiang Zhou, Dayi Zhu, Yifan Ye, Cheng Chen, Jiayi Ji, Shaofeng Zhang, Zhihang Zhong, Xue Yang, Yan Wang, Tianrun Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27264v1.pdf)  
  Keywords: 3d reconstruction, semantic, understanding, 3d gaussian, ar, real-time rendering, gaussian splatting  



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
