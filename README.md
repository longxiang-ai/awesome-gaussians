# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-08 08:59:04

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

- [3DGS Surveys](#3dgs-surveys) (5 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (91 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (174 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (177 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (35 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (209 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (29 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (177 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (44 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (53 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (67 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (90 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: segmentation, face, survey, 3d gaussian, geometry, ar, gaussian splatting  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: 3d reconstruction, face, human, survey, 3d gaussian, body, medical, ar, gaussian splatting  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: autonomous driving, survey, 3d gaussian, head, ar  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: ar, face, survey, gaussian splatting  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: slam, sparse-view, localization, gaussian splatting, compression, mapping, survey, 3d gaussian, tracking, ar, dynamic, real-time rendering  

### Acceleration

*Showing the latest 50 out of 91 papers*

- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, understanding, 3d gaussian, ar, real-time rendering  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, head, ar, dynamic, real-time rendering  
- **[PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824v1)**  
  Authors: Shu Chen, Mengze Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10824v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XTU-PR-LAB/PMVSplat?style=social)](https://github.com/XTU-PR-LAB/PMVSplat)  
  Keywords: fast, ar, 3d gaussian, gaussian splatting  
- **[EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858v1)**  
  Authors: Yue Wang, Yu Zhao, Meishan Zhang, Guohong Fu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08858v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://egolayout.github.io)  
  Keywords: 3d reconstruction, face, understanding, human, 3d gaussian, compact, head, fast, ar, gaussian splatting  
- **[GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback](https://arxiv.org/abs/2612.07225v1)**  
  Authors: Minh-Quan Viet Bui, Jaeho Moon, Jeonghwan Yun, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07225v1.pdf)  
  Keywords: 3d gaussian, fast, geometry, ar, gaussian splatting  
- **[ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics](https://arxiv.org/abs/2612.05695v1)**  
  Authors: Simon Tibensky, Marek Vanco, Gregor Rozinaj, Radoslav Vargic  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05695v1.pdf)  
  Keywords: efficient, gaussian splatting, compact, ar, dynamic, real-time rendering  
- **[GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos](https://arxiv.org/abs/2612.04905v1)**  
  Authors: Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang, Juntong Fang, Zequn Chen, Donglin Di, Yu-Shen Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://weiqi-zhang.github.io/GAMMA)  
  Keywords: motion, gaussian splatting, 4d, geometry, ar, dynamic, real-time rendering  
- **[LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction](https://arxiv.org/abs/2612.03196v1)**  
  Authors: Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03196v1.pdf)  
  Keywords: fast, ar, 3d gaussian, gaussian splatting  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: shadow, relighting, sparse-view, lighting, efficient, relightable, 4d, compact, geometry, ar, dynamic, real-time rendering  
- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: fast, ar, 3d gaussian, compact  

### Applications

*Showing the latest 50 out of 500 papers*

- **[PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.11717v1)**  
  Authors: Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11717v1.pdf)  
  Keywords: face, 4d, compact, ar, dynamic  
- **[Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy](https://arxiv.org/abs/2612.11546v1)**  
  Authors: Van Bang Nguyen, Duc Manh Do, Xiem HoangVan, Thanh Nguyen Canh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11546v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pairs-lab/colonGS?style=social)](https://github.com/pairs-lab/colonGS)  
  Keywords: deformation, face, gaussian splatting, 3d gaussian, ar, dynamic, motion  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: gaussian splatting, human, 3d gaussian, body, ar, few-shot, motion  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: high-fidelity, slam, outdoor, mapping, 3d gaussian, vr, geometry, ar, tracking, gaussian splatting  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, understanding, 3d gaussian, ar, real-time rendering  
- **[VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image](https://arxiv.org/abs/2612.11034v1)**  
  Authors: Tianyi Zhang, Jinxi Li, Jianing Chen, Yafei Yang, Dongsheng Wang, Zihui Zhang, Shenxing Wei, Bo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11034v1.pdf)  
  Keywords: face, ar  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, head, ar, dynamic, real-time rendering  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: efficient, gaussian splatting, human, 3d gaussian, body, tracking, ar, motion  
- **[DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion](https://arxiv.org/abs/2612.10864v1)**  
  Authors: Shu Chen, Wanli He, Jianbiao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10864v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XTU-PR-LAB/DMVA-GS?style=social)](https://github.com/XTU-PR-LAB/DMVA-GS)  
  Keywords: nerf, face, 3d gaussian, ar, gaussian splatting  
- **[PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824v1)**  
  Authors: Shu Chen, Mengze Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10824v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XTU-PR-LAB/PMVSplat?style=social)](https://github.com/XTU-PR-LAB/PMVSplat)  
  Keywords: fast, ar, 3d gaussian, gaussian splatting  

### Avatar Generation

*Showing the latest 50 out of 174 papers*

- **[PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.11717v1)**  
  Authors: Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11717v1.pdf)  
  Keywords: face, 4d, compact, ar, dynamic  
- **[Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy](https://arxiv.org/abs/2612.11546v1)**  
  Authors: Van Bang Nguyen, Duc Manh Do, Xiem HoangVan, Thanh Nguyen Canh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11546v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pairs-lab/colonGS?style=social)](https://github.com/pairs-lab/colonGS)  
  Keywords: deformation, face, gaussian splatting, 3d gaussian, ar, dynamic, motion  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: gaussian splatting, human, 3d gaussian, body, ar, few-shot, motion  
- **[VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image](https://arxiv.org/abs/2612.11034v1)**  
  Authors: Tianyi Zhang, Jinxi Li, Jianing Chen, Yafei Yang, Dongsheng Wang, Zihui Zhang, Shenxing Wei, Bo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11034v1.pdf)  
  Keywords: face, ar  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, head, ar, dynamic, real-time rendering  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: efficient, gaussian splatting, human, 3d gaussian, body, tracking, ar, motion  
- **[DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion](https://arxiv.org/abs/2612.10864v1)**  
  Authors: Shu Chen, Wanli He, Jianbiao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10864v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XTU-PR-LAB/DMVA-GS?style=social)](https://github.com/XTU-PR-LAB/DMVA-GS)  
  Keywords: nerf, face, 3d gaussian, ar, gaussian splatting  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: urban scene, face, 3d gaussian, geometry, ar, gaussian splatting  
- **[RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383v1)**  
  Authors: Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10383v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zackh2002.github.io/RoadSplat_HomePage)  
  Keywords: high-fidelity, semantic, autonomous driving, face, 3d gaussian, ar, gaussian splatting  
- **[CityLoop: Sandbox for Tool-Grounded Urban Navigation](https://arxiv.org/abs/2612.09755v1)**  
  Authors: Gang Yang, Zhiqi Ge, Ziyang Pan, Juncheng Li, Qizhou Wang, Siliang Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09755v1.pdf) | [![GitHub](https://img.shields.io/github/stars/lalayang123456-ctrl/cityloop?style=social)](https://github.com/lalayang123456-ctrl/cityloop)  
  Keywords: localization, face, understanding, ar, gaussian splatting  

### Dynamic Scene

*Showing the latest 50 out of 177 papers*

- **[PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.11717v1)**  
  Authors: Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11717v1.pdf)  
  Keywords: face, 4d, compact, ar, dynamic  
- **[Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy](https://arxiv.org/abs/2612.11546v1)**  
  Authors: Van Bang Nguyen, Duc Manh Do, Xiem HoangVan, Thanh Nguyen Canh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11546v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pairs-lab/colonGS?style=social)](https://github.com/pairs-lab/colonGS)  
  Keywords: deformation, face, gaussian splatting, 3d gaussian, ar, dynamic, motion  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: gaussian splatting, human, 3d gaussian, body, ar, few-shot, motion  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, head, ar, dynamic, real-time rendering  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: efficient, gaussian splatting, human, 3d gaussian, body, tracking, ar, motion  
- **[PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790v1)**  
  Authors: Ke Luo, Wei Zhai, Yang Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08790v1.pdf)  
  Keywords: reflection, nerf, motion, 3d gaussian, vr, ar, dynamic, gaussian splatting  
- **[DYNAMITE: An Audio-Driven Talking Head Dataset with Natural Head Pose and Gaze](https://arxiv.org/abs/2612.07516v1)**  
  Authors: Xiangwei Shi, Jan van Gemert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07516v1.pdf)  
  Keywords: deformation, face, gaussian splatting, 3d gaussian, head, ar, dynamic, motion  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, segmentation, urban scene, lighting, face, 3d gaussian, ar, dynamic, gaussian splatting  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: slam, illumination, gaussian splatting, mapping, geometry, ar, tracking, motion  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: high-fidelity, gaussian splatting, 3d gaussian, compact, geometry, ar, motion  

### Few-shot

- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: gaussian splatting, human, 3d gaussian, body, ar, few-shot, motion  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v1)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v1.pdf)  
  Keywords: 3d reconstruction, sparse-view, 3d gaussian, geometry, ar, gaussian splatting  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: segmentation, ar, sparse-view, gaussian splatting  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: sparse-view, efficient, nerf, 3d gaussian, geometry, ar, gaussian splatting  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: sparse view, autonomous driving, gaussian splatting, lightweight, geometry, ar, dynamic, motion  
- **[HOD: The Hyperspectral Object Dataset](https://arxiv.org/abs/2612.04602v1)**  
  Authors: Enis Baty, Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04602v1.pdf)  
  Keywords: ar, sparse-view  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: sparse-view, nerf, face, gaussian splatting, 3d gaussian, geometry, ar, motion  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: shadow, relighting, sparse-view, lighting, efficient, relightable, 4d, compact, geometry, ar, dynamic, real-time rendering  
- **[Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views](https://arxiv.org/abs/2612.00753v1)**  
  Authors: Wesley Khademi, Li Fuxin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00753v1.pdf)  
  Keywords: sparse-view, sparse view, 3d gaussian, geometry, ar, gaussian splatting  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: fast, ar, sparse-view, gaussian splatting  

### Geometry Reconstruction

*Showing the latest 50 out of 209 papers*

- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: high-fidelity, slam, outdoor, mapping, 3d gaussian, vr, geometry, ar, tracking, gaussian splatting  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: urban scene, face, 3d gaussian, geometry, ar, gaussian splatting  
- **[3D Consistency Tokens: Explicit Geometric Anchors for Feedforward 3D Gaussian Splatting](https://arxiv.org/abs/2612.09874v1)**  
  Authors: Seungtae Nam, Jungwoo Kim, Gyeongjin Kang, Younggeun Lee, Seungkwon Yang, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09874v1.pdf)  
  Keywords: efficient, nerf, 3d gaussian, compact, geometry, ar, gaussian splatting  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: 3d reconstruction, semantic, segmentation, outdoor, understanding, geometry, ar  
- **[From Unified Scene Tokens to Adaptive Gaussians for Compact 3D Reconstruction and Understanding](https://arxiv.org/abs/2612.09495v1)**  
  Authors: Renhe Zhang, Jiabao Xu, Jie Sun, Lizhuang Ma, Xin Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09495v1.pdf)  
  Keywords: 3d reconstruction, semantic, face, understanding, 3d gaussian, compact, geometry, ar  
- **[EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858v1)**  
  Authors: Yue Wang, Yu Zhao, Meishan Zhang, Guohong Fu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08858v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://egolayout.github.io)  
  Keywords: 3d reconstruction, face, understanding, human, 3d gaussian, compact, head, fast, ar, gaussian splatting  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v1)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v1.pdf)  
  Keywords: 3d reconstruction, sparse-view, 3d gaussian, geometry, ar, gaussian splatting  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v1)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v1.pdf)  
  Keywords: outdoor, face, 3d gaussian, geometry, ar, gaussian splatting  
- **[GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback](https://arxiv.org/abs/2612.07225v1)**  
  Authors: Minh-Quan Viet Bui, Jaeho Moon, Jeonghwan Yun, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07225v1.pdf)  
  Keywords: 3d gaussian, fast, geometry, ar, gaussian splatting  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: segmentation, face, survey, 3d gaussian, geometry, ar, gaussian splatting  

### Large Scene

- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: high-fidelity, slam, outdoor, mapping, 3d gaussian, vr, geometry, ar, tracking, gaussian splatting  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, head, ar, dynamic, real-time rendering  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: urban scene, face, 3d gaussian, geometry, ar, gaussian splatting  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: 3d reconstruction, semantic, segmentation, outdoor, understanding, geometry, ar  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v1)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v1.pdf)  
  Keywords: outdoor, face, 3d gaussian, geometry, ar, gaussian splatting  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, segmentation, urban scene, lighting, face, 3d gaussian, ar, dynamic, gaussian splatting  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: semantic, efficient, large scene, compression, understanding, ar, gaussian splatting  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: outdoor, gaussian splatting, human, 3d gaussian, geometry, ar, motion  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: outdoor, 3d gaussian, fast, ar, gaussian splatting  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: 3d reconstruction, high-fidelity, outdoor, 3d gaussian, ar  

### Model Compression

*Showing the latest 50 out of 177 papers*

- **[PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.11717v1)**  
  Authors: Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11717v1.pdf)  
  Keywords: face, 4d, compact, ar, dynamic  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, understanding, 3d gaussian, ar, real-time rendering  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: efficient, gaussian splatting, human, 3d gaussian, body, tracking, ar, motion  
- **[3D Consistency Tokens: Explicit Geometric Anchors for Feedforward 3D Gaussian Splatting](https://arxiv.org/abs/2612.09874v1)**  
  Authors: Seungtae Nam, Jungwoo Kim, Gyeongjin Kang, Younggeun Lee, Seungkwon Yang, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09874v1.pdf)  
  Keywords: efficient, nerf, 3d gaussian, compact, geometry, ar, gaussian splatting  
- **[From Unified Scene Tokens to Adaptive Gaussians for Compact 3D Reconstruction and Understanding](https://arxiv.org/abs/2612.09495v1)**  
  Authors: Renhe Zhang, Jiabao Xu, Jie Sun, Lizhuang Ma, Xin Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09495v1.pdf)  
  Keywords: 3d reconstruction, semantic, face, understanding, 3d gaussian, compact, geometry, ar  
- **[3DGS Compression Framework: A Tutorial for the curious](https://arxiv.org/abs/2612.09004v1)**  
  Authors: Hamed Rezazadegan Tavakoli  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09004v1.pdf) | [![GitHub](https://img.shields.io/github/stars/hrtavakoli/3DGSComp?style=social)](https://github.com/hrtavakoli/3DGSComp)  
  Keywords: compression, ar, 3d gaussian, gaussian splatting  
- **[EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858v1)**  
  Authors: Yue Wang, Yu Zhao, Meishan Zhang, Guohong Fu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08858v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://egolayout.github.io)  
  Keywords: 3d reconstruction, face, understanding, human, 3d gaussian, compact, head, fast, ar, gaussian splatting  
- **[Frugal-GS: Democratizing Large-Scale 3DGS Training via Locality-Diversity Aware Image Reordering and Attribute-wise Sparse Adam](https://arxiv.org/abs/2612.06914v1)**  
  Authors: Dawoon Jeong, Donghyun Lee, Soonho Kim, Jaesik Park, Jae W. Lee, Hongil Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06914v1.pdf)  
  Keywords: efficient, 3d gaussian, head, ar, gaussian splatting  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: high-fidelity, gaussian splatting, 3d gaussian, compact, geometry, ar, motion  
- **[GraLagGS: Physics-Aware Graph Lagrangian Dynamics for Predictive 3D Gaussian Splatting](https://arxiv.org/abs/2612.06543v1)**  
  Authors: Shogo Sato, Shoichiro Takeda, Takuhiro Kaneko, Tomoyasu Shimada, Riku Inoue, Kazuhiko Murasaki, Takashi Sano, Ryuichi Tanida  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06543v1.pdf)  
  Keywords: lightweight, 3d gaussian, ar, dynamic, gaussian splatting  

### Quality Enhancement

- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: high-fidelity, slam, outdoor, mapping, 3d gaussian, vr, geometry, ar, tracking, gaussian splatting  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, head, ar, dynamic, real-time rendering  
- **[RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383v1)**  
  Authors: Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10383v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zackh2002.github.io/RoadSplat_HomePage)  
  Keywords: high-fidelity, semantic, autonomous driving, face, 3d gaussian, ar, gaussian splatting  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: high-fidelity, gaussian splatting, 3d gaussian, compact, geometry, ar, motion  
- **[D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos](https://arxiv.org/abs/2612.04449v1)**  
  Authors: Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04449v1.pdf)  
  Keywords: high-fidelity, efficient, motion, compression, 3d gaussian, 4d, geometry, ar, dynamic, gaussian splatting  
- **[SwiftEvGS: Efficient Event-Based Pose-Free Gaussian Splatting](https://arxiv.org/abs/2612.08153v1)**  
  Authors: Xin Dong, Wenhao Xu, Yiqing Huang, Shankai Chen, Zixiao Jin, Siyu Zhu, Haisheng Fu, Zhiwei Xiong, Jie Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08153v1.pdf)  
  Keywords: high-fidelity, efficient, 3d gaussian, compact, head, geometry, ar, dynamic, gaussian splatting  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: high-fidelity, motion, 4d, compact, vr, geometry, ar, dynamic, tracking, gaussian splatting  
- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: high-fidelity, face, geometry, ar, gaussian splatting  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: 3d reconstruction, high-fidelity, outdoor, 3d gaussian, ar  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: 3d reconstruction, high-fidelity, gaussian splatting, 3d gaussian, tracking, ar, motion  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ray tracing, 3d gaussian, fast, ar, gaussian splatting  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: global illumination, relighting, lighting, efficient, illumination, light transport, animation, lightweight, path tracing, fast, ar  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: ray tracing, 3d gaussian, fast, ar, gaussian splatting  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: shadow, reflection, lighting, 3d gaussian, path tracing, ar, gaussian splatting  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: ray tracing, 3d gaussian, head, fast, ar, gaussian splatting  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: ray tracing, efficient, lighting, 3d gaussian, head, ar, gaussian splatting  

### Relighting

*Showing the latest 50 out of 53 papers*

- **[OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling](https://arxiv.org/abs/2612.10359v1)**  
  Authors: Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10359v1.pdf)  
  Keywords: ar, 3d gaussian, lighting  
- **[PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790v1)**  
  Authors: Ke Luo, Wei Zhai, Yang Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08790v1.pdf)  
  Keywords: reflection, nerf, motion, 3d gaussian, vr, ar, dynamic, gaussian splatting  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, segmentation, urban scene, lighting, face, 3d gaussian, ar, dynamic, gaussian splatting  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: slam, illumination, gaussian splatting, mapping, geometry, ar, tracking, motion  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: shadow, relighting, sparse-view, lighting, efficient, relightable, 4d, compact, geometry, ar, dynamic, real-time rendering  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: semantic, relighting, lighting, illumination, face, relightable, 3d gaussian, geometry, ar  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: geometry, ar, lighting  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: lighting, autonomous driving, illumination, motion, 3d gaussian, 4d, geometry, ar, dynamic, gaussian splatting  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: shadow, shape reconstruction, sparse-view, illumination, face, ar, gaussian splatting  
- **[JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam](https://arxiv.org/abs/2611.39801v1)**  
  Authors: Guillermo Figueroa-Araneda, Hector Andrade-Loarca, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39801v1.pdf)  
  Keywords: face, light transport, relightable, ar, gaussian splatting  

### SLAM

*Showing the latest 50 out of 67 papers*

- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: high-fidelity, slam, outdoor, mapping, 3d gaussian, vr, geometry, ar, tracking, gaussian splatting  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: efficient, gaussian splatting, human, 3d gaussian, body, tracking, ar, motion  
- **[CityLoop: Sandbox for Tool-Grounded Urban Navigation](https://arxiv.org/abs/2612.09755v1)**  
  Authors: Gang Yang, Zhiqi Ge, Ziyang Pan, Juncheng Li, Qizhou Wang, Siliang Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09755v1.pdf) | [![GitHub](https://img.shields.io/github/stars/lalayang123456-ctrl/cityloop?style=social)](https://github.com/lalayang123456-ctrl/cityloop)  
  Keywords: localization, face, understanding, ar, gaussian splatting  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: slam, illumination, gaussian splatting, mapping, geometry, ar, tracking, motion  
- **[Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)**  
  Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06255v1.pdf)  
  Keywords: slam, face, gaussian splatting, 3d gaussian, tracking, ar, motion  
- **[KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization](https://arxiv.org/abs/2612.05821v1)**  
  Authors: Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci, Gabriele Costante, Yiming Wang, Simone Felicioni  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05821v1.pdf)  
  Keywords: ar, 3d gaussian, localization, gaussian splatting  
- **[UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822v1)**  
  Authors: Jimin Song, Yongsik Jin, Sang Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04822v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, compact, tracking, ar, motion  
- **[VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning](https://arxiv.org/abs/2612.03148v1)**  
  Authors: Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03148v1.pdf)  
  Keywords: ar, 3d gaussian, localization, gaussian splatting  
- **[PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes](https://arxiv.org/abs/2612.01495v1)**  
  Authors: Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01495v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Lab-of-AI-and-Robotics/PhysMap?style=social)](https://github.com/Lab-of-AI-and-Robotics/PhysMap)  
  Keywords: slam, robotics, mapping, geometry, ar, tracking, gaussian splatting  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: 3d reconstruction, face, gaussian splatting, tracking, ar, motion  

### Scene Understanding

*Showing the latest 50 out of 90 papers*

- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: efficient, understanding, 3d gaussian, ar, real-time rendering  
- **[RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383v1)**  
  Authors: Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10383v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zackh2002.github.io/RoadSplat_HomePage)  
  Keywords: high-fidelity, semantic, autonomous driving, face, 3d gaussian, ar, gaussian splatting  
- **[CityLoop: Sandbox for Tool-Grounded Urban Navigation](https://arxiv.org/abs/2612.09755v1)**  
  Authors: Gang Yang, Zhiqi Ge, Ziyang Pan, Juncheng Li, Qizhou Wang, Siliang Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09755v1.pdf) | [![GitHub](https://img.shields.io/github/stars/lalayang123456-ctrl/cityloop?style=social)](https://github.com/lalayang123456-ctrl/cityloop)  
  Keywords: localization, face, understanding, ar, gaussian splatting  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: 3d reconstruction, semantic, segmentation, outdoor, understanding, geometry, ar  
- **[From Unified Scene Tokens to Adaptive Gaussians for Compact 3D Reconstruction and Understanding](https://arxiv.org/abs/2612.09495v1)**  
  Authors: Renhe Zhang, Jiabao Xu, Jie Sun, Lizhuang Ma, Xin Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09495v1.pdf)  
  Keywords: 3d reconstruction, semantic, face, understanding, 3d gaussian, compact, geometry, ar  
- **[OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling](https://arxiv.org/abs/2612.09231v1)**  
  Authors: Jason Toskov, Oriol Barbany, Rishubh Singh, Jinya Sakurai, Efe Tarhan, Oğuzhan Fatih Kar, Roman Bachmann, Amir Zadeh, Jesse Allardice, Chuan Li, Carme Torras, Afshin Dehghan, Amir Zamir  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09231v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://omnidimm.epfl.ch)  
  Keywords: nerf, face, ar, understanding  
- **[EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858v1)**  
  Authors: Yue Wang, Yu Zhao, Meishan Zhang, Guohong Fu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08858v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://egolayout.github.io)  
  Keywords: 3d reconstruction, face, understanding, human, 3d gaussian, compact, head, fast, ar, gaussian splatting  
- **[UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes](https://arxiv.org/abs/2612.07585v1)**  
  Authors: Yuchen Xie, Weijie Wang, Zihui Gao, Qihang Cao, Jinghao Guo, Donny Y. Chen, Jiawang Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07585v1.pdf)  
  Keywords: semantic, segmentation, face, understanding, 3d gaussian, ar  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: segmentation, face, survey, 3d gaussian, geometry, ar, gaussian splatting  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, segmentation, urban scene, lighting, face, 3d gaussian, ar, dynamic, gaussian splatting  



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
