# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-22 04:49:41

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

- [3DGS Surveys](#3dgs-surveys) (6 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (99 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (167 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (182 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (32 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (213 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (28 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (174 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (43 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (7 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (52 papers) - Papers about relighting and illumination effects in Gaussian Splatting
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

- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: ar, survey, gaussian splatting, motion, shadow, face, geometry  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, fast, ar, survey, gaussian splatting, efficient, 3d gaussian  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: ar, survey, gaussian splatting, 3d gaussian, segmentation, face, geometry  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: ar, survey, gaussian splatting, human, body, 3d reconstruction, 3d gaussian, medical, face  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: ar, survey, 3d gaussian, autonomous driving, head  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: survey, gaussian splatting, face, ar  

### Acceleration

*Showing the latest 50 out of 99 papers*

- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: fast, outdoor, ar, 3d gaussian, geometry  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: fast, ar, gaussian splatting, lightweight, geometry  
- **[Higher Order Gaussian Splatting](https://arxiv.org/abs/2612.30342v1)**  
  Authors: Finn M. Sherry, Bart M. N. Smets  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30342v1.pdf)  
  Keywords: compression, gaussian splatting, real-time rendering, ar  
- **[Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.30011v1)**  
  Authors: Guoxi Huang, Ge Gao, Zipeng Qi, Haoran Wang, Zeke Xie, Nantheera Anantrasirichai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30011v1.pdf) | [![GitHub](https://img.shields.io/github/stars/BinCVER/Flash4DGS?style=social)](https://github.com/BinCVER/Flash4DGS)  
  Keywords: fast, 4d, compact, dynamic, ar, gaussian splatting, efficient, vr, motion  
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://arxiv.org/abs/2612.29558v1)**  
  Authors: Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29558v1.pdf)  
  Keywords: deformation, fast, 4d, compact, ar, 3d gaussian, animation, motion, face  
- **[MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](https://arxiv.org/abs/2612.27264v1)**  
  Authors: Qi Zhu, Deyi Ji, Hanjie Xu, Jun Liao, Lingyu Lu, Haowei Wang, Siqi Li, Pei Liu, Kaiwen Zheng, Shuo Wang, Chengji Qiu, Shanwen Tan, Qiqi Wang, Yuxiang Xu, Xin Zhang, Zihao Xie, Jiale Yang, Yixiang Zhou, Dayi Zhu, Yifan Ye, Cheng Chen, Jiayi Ji, Shaofeng Zhang, Zhihang Zhong, Xue Yang, Yan Wang, Tianrun Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27264v1.pdf)  
  Keywords: real-time rendering, semantic, ar, gaussian splatting, 3d reconstruction, 3d gaussian, understanding  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: real-time rendering, ar, gaussian splatting, 3d gaussian, mapping, face, geometry  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: fast, real-time rendering, ar, dynamic, neural rendering, lighting, ray tracing  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, acceleration, autonomous driving, high-fidelity  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, fast, ar, survey, gaussian splatting, efficient, 3d gaussian  

### Applications

*Showing the latest 50 out of 500 papers*

- **[Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation](https://arxiv.org/abs/2612.32879v1)**  
  Authors: RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32879v1.pdf)  
  Keywords: semantic, ar, gaussian splatting, 3d gaussian, understanding, segmentation  
- **[On-Demand Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.32778v1)**  
  Authors: Ruxiao Duan, Daniel Wang, Patrick Rim, Qian Zhang, Zhengyang Shen, Eric Turner, Federico Tombari, Alex Wong, Dongxu Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32778v1.pdf)  
  Keywords: 4d, ar, dynamic, gaussian splatting, motion  
- **[Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures](https://arxiv.org/abs/2612.32675v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, Muhammad Tufail  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32675v1.pdf)  
  Keywords: gaussian splatting, head, ar  
- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: deformation, ar, gaussian splatting, compression, face  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: fast, outdoor, ar, 3d gaussian, geometry  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: deformation, 4d, compact, dynamic, ar, gaussian splatting, compression, lightweight, understanding  
- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, medical, high-fidelity, geometry  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: fast, ar, gaussian splatting, lightweight, geometry  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, illumination, face, high-fidelity, geometry  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: deformation, semantic, 4d, ar, gaussian splatting, tracking, 3d gaussian, motion, shape reconstruction  

### Avatar Generation

*Showing the latest 50 out of 167 papers*

- **[Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures](https://arxiv.org/abs/2612.32675v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, Muhammad Tufail  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32675v1.pdf)  
  Keywords: gaussian splatting, head, ar  
- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: deformation, ar, gaussian splatting, compression, face  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, illumination, face, high-fidelity, geometry  
- **[VanishGS: Dual-Path Modeling of Primitive Disappearance for Pruning 3D Gaussian Splatting](https://arxiv.org/abs/2612.30187v1)**  
  Authors: Zhang Chen, Mengting Yu, Shuai Wan, Fuzheng Yang, Junhui Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30187v1.pdf)  
  Keywords: ar, gaussian splatting, efficient, 3d gaussian, compression, head  
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://arxiv.org/abs/2612.29558v1)**  
  Authors: Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29558v1.pdf)  
  Keywords: deformation, fast, 4d, compact, ar, 3d gaussian, animation, motion, face  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: 4d, ar, dynamic, body, urban scene, motion, geometry  
- **[Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.27421v1)**  
  Authors: Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27421v1.pdf)  
  Keywords: compact, dynamic, ar, gaussian splatting, efficient, 3d gaussian, compression, lightweight, head, mapping  
- **[RASplat: Reliability-Aware Gaussian Splatting for Generalizable Human Novel View Synthesis](https://arxiv.org/abs/2612.26485v1)**  
  Authors: Tao Wang, He Wang, Liting Ma, Liang Qiao, Jingyu Peng, Yong Chen, Xiuquan Qiao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26485v1.pdf)  
  Keywords: ar, gaussian splatting, human, face, geometry  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: real-time rendering, ar, gaussian splatting, 3d gaussian, mapping, face, geometry  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: ar, survey, gaussian splatting, motion, shadow, face, geometry  

### Dynamic Scene

*Showing the latest 50 out of 182 papers*

- **[On-Demand Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.32778v1)**  
  Authors: Ruxiao Duan, Daniel Wang, Patrick Rim, Qian Zhang, Zhengyang Shen, Eric Turner, Federico Tombari, Alex Wong, Dongxu Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32778v1.pdf)  
  Keywords: 4d, ar, dynamic, gaussian splatting, motion  
- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: deformation, ar, gaussian splatting, compression, face  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: deformation, 4d, compact, dynamic, ar, gaussian splatting, compression, lightweight, understanding  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, illumination, face, high-fidelity, geometry  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: deformation, semantic, 4d, ar, gaussian splatting, tracking, 3d gaussian, motion, shape reconstruction  
- **[Foveated Radar-Camera Fusion for Long-Range Object Detection](https://arxiv.org/abs/2612.31747v1)**  
  Authors: David G. Shatwell, Shaojun Zhu, Mubarak Shah  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31747v1.pdf)  
  Keywords: gaussian splatting, motion, ar  
- **[Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.30011v1)**  
  Authors: Guoxi Huang, Ge Gao, Zipeng Qi, Haoran Wang, Zeke Xie, Nantheera Anantrasirichai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30011v1.pdf) | [![GitHub](https://img.shields.io/github/stars/BinCVER/Flash4DGS?style=social)](https://github.com/BinCVER/Flash4DGS)  
  Keywords: fast, 4d, compact, dynamic, ar, gaussian splatting, efficient, vr, motion  
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://arxiv.org/abs/2612.29558v1)**  
  Authors: Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29558v1.pdf)  
  Keywords: deformation, fast, 4d, compact, ar, 3d gaussian, animation, motion, face  
- **[InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training](https://arxiv.org/abs/2612.29510v1)**  
  Authors: Jongyoon Kim, Jungdam Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29510v1.pdf)  
  Keywords: 4d, ar, dynamic, gaussian splatting, efficient, 3d gaussian  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: robotics, compact, ar, gaussian splatting, efficient, vr, 3d gaussian, motion, high-fidelity, geometry  

### Few-shot

- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: ar, gaussian splatting, 3d reconstruction, 3d gaussian, sparse view  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: ar, gaussian splatting, sparse-view, 3d gaussian, motion, sparse view, geometry  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: ar, gaussian splatting, sparse-view, face, sparse view, geometry  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: ar, gaussian splatting, 3d reconstruction, 3d gaussian, sparse view  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: semantic, ar, sparse-view, segmentation, face, geometry  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: ar, few-shot, gaussian splatting, human, body, 3d gaussian, motion  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: ar, gaussian splatting, sparse-view, 3d reconstruction, 3d gaussian, geometry  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: segmentation, gaussian splatting, sparse-view, ar  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: nerf, ar, gaussian splatting, efficient, sparse-view, 3d gaussian, geometry  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, lightweight, autonomous driving, motion, sparse view, geometry  

### Geometry Reconstruction

*Showing the latest 50 out of 213 papers*

- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: fast, outdoor, ar, 3d gaussian, geometry  
- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, medical, high-fidelity, geometry  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: fast, ar, gaussian splatting, lightweight, geometry  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, illumination, face, high-fidelity, geometry  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: deformation, semantic, 4d, ar, gaussian splatting, tracking, 3d gaussian, motion, shape reconstruction  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: robotics, compact, ar, gaussian splatting, efficient, vr, 3d gaussian, motion, high-fidelity, geometry  
- **[Panode: World Exploration via Incremental Panoramic Node Generation](https://arxiv.org/abs/2612.28675v1)**  
  Authors: Yajiao Xiong, Youyu Luan, Xiaoyu Zhou, Dingwei Xian, Yongtao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28675v1.pdf)  
  Keywords: ar, efficient, 3d gaussian, motion, geometry  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: 4d, ar, dynamic, body, urban scene, motion, geometry  
- **[Pantin: Predicting 3D Articulations From Continuous Representations](https://arxiv.org/abs/2612.27679v1)**  
  Authors: Louis Martinez, Maks Ovsjanikov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27679v1.pdf)  
  Keywords: ar, semantic, motion, geometry  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: compact, ar, gaussian splatting, efficient, lighting, 3d gaussian, relightable, illumination, high-fidelity, geometry  

### Large Scene

- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: fast, outdoor, ar, 3d gaussian, geometry  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: 4d, ar, dynamic, body, urban scene, motion, geometry  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: nerf, outdoor, ar, 3d gaussian, face, geometry  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, fast, ar, survey, gaussian splatting, efficient, 3d gaussian  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: slam, outdoor, ar, gaussian splatting, tracking, vr, 3d gaussian, mapping, high-fidelity, geometry  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: real-time rendering, outdoor, ar, dynamic, gaussian splatting, head, high-fidelity  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, urban scene, face, geometry  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: semantic, outdoor, ar, 3d reconstruction, understanding, segmentation, geometry  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: outdoor, ar, gaussian splatting, 3d gaussian, face, geometry  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, ar, dynamic, gaussian splatting, lighting, 3d gaussian, urban scene, segmentation, face  

### Model Compression

*Showing the latest 50 out of 174 papers*

- **[HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626v1)**  
  Authors: Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32626v1.pdf)  
  Keywords: deformation, ar, gaussian splatting, compression, face  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: deformation, 4d, compact, dynamic, ar, gaussian splatting, compression, lightweight, understanding  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: fast, ar, gaussian splatting, lightweight, geometry  
- **[Higher Order Gaussian Splatting](https://arxiv.org/abs/2612.30342v1)**  
  Authors: Finn M. Sherry, Bart M. N. Smets  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30342v1.pdf)  
  Keywords: compression, gaussian splatting, real-time rendering, ar  
- **[VanishGS: Dual-Path Modeling of Primitive Disappearance for Pruning 3D Gaussian Splatting](https://arxiv.org/abs/2612.30187v1)**  
  Authors: Zhang Chen, Mengting Yu, Shuai Wan, Fuzheng Yang, Junhui Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30187v1.pdf)  
  Keywords: ar, gaussian splatting, efficient, 3d gaussian, compression, head  
- **[Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.30011v1)**  
  Authors: Guoxi Huang, Ge Gao, Zipeng Qi, Haoran Wang, Zeke Xie, Nantheera Anantrasirichai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30011v1.pdf) | [![GitHub](https://img.shields.io/github/stars/BinCVER/Flash4DGS?style=social)](https://github.com/BinCVER/Flash4DGS)  
  Keywords: fast, 4d, compact, dynamic, ar, gaussian splatting, efficient, vr, motion  
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://arxiv.org/abs/2612.29558v1)**  
  Authors: Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29558v1.pdf)  
  Keywords: deformation, fast, 4d, compact, ar, 3d gaussian, animation, motion, face  
- **[InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training](https://arxiv.org/abs/2612.29510v1)**  
  Authors: Jongyoon Kim, Jungdam Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29510v1.pdf)  
  Keywords: 4d, ar, dynamic, gaussian splatting, efficient, 3d gaussian  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: robotics, compact, ar, gaussian splatting, efficient, vr, 3d gaussian, motion, high-fidelity, geometry  
- **[Panode: World Exploration via Incremental Panoramic Node Generation](https://arxiv.org/abs/2612.28675v1)**  
  Authors: Yajiao Xiong, Youyu Luan, Xiaoyu Zhou, Dingwei Xian, Yongtao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28675v1.pdf)  
  Keywords: ar, efficient, 3d gaussian, motion, geometry  

### Quality Enhancement

- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, medical, high-fidelity, geometry  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, illumination, face, high-fidelity, geometry  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: robotics, compact, ar, gaussian splatting, efficient, vr, 3d gaussian, motion, high-fidelity, geometry  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: compact, ar, gaussian splatting, efficient, lighting, 3d gaussian, relightable, illumination, high-fidelity, geometry  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, acceleration, autonomous driving, high-fidelity  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, relightable, motion, high-fidelity  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: ar, gaussian splatting, 3d reconstruction, 3d gaussian, high-fidelity, geometry  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, autonomous driving, motion, high-fidelity  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v3)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v3.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: ar, gaussian splatting, face, high-fidelity, geometry  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: 4d, compact, dynamic, ar, efficient, vr, 3d gaussian, segmentation, high-fidelity, geometry  

### Ray Tracing

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: fast, real-time rendering, ar, dynamic, neural rendering, lighting, ray tracing  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: ar, 3d reconstruction, 3d gaussian, ray tracing, geometry  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: fast, ar, gaussian splatting, 3d gaussian, ray tracing  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: light transport, fast, ar, path tracing, efficient, global illumination, lighting, animation, lightweight, relighting, illumination  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: fast, ar, gaussian splatting, 3d gaussian, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: ar, path tracing, reflection, gaussian splatting, lighting, 3d gaussian, shadow  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: fast, ar, gaussian splatting, 3d gaussian, head, ray tracing  

### Relighting

*Showing the latest 50 out of 52 papers*

- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, illumination, face, high-fidelity, geometry  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: compact, ar, gaussian splatting, efficient, lighting, 3d gaussian, relightable, illumination, high-fidelity, geometry  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: ar, survey, gaussian splatting, motion, shadow, face, geometry  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: ar, gaussian splatting, lighting, relightable, relighting, illumination, face, geometry  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: fast, real-time rendering, ar, dynamic, neural rendering, lighting, ray tracing  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: light transport, ar, gaussian splatting, neural rendering, lighting, relightable, relighting, illumination, shape reconstruction, face, geometry  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: semantic, nerf, ar, gaussian splatting, 3d gaussian, illumination, face  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: deformation, semantic, ar, gaussian splatting, tracking, relightable, illumination, segmentation, face  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: ar, dynamic, gaussian splatting, 3d gaussian, relightable, motion, high-fidelity  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: fast, ar, mapping, 3d gaussian, illumination, shadow, face  

### SLAM

*Showing the latest 50 out of 65 papers*

- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: deformation, semantic, 4d, ar, gaussian splatting, tracking, 3d gaussian, motion, shape reconstruction  
- **[Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.27421v1)**  
  Authors: Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27421v1.pdf)  
  Keywords: compact, dynamic, ar, gaussian splatting, efficient, 3d gaussian, compression, lightweight, head, mapping  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: real-time rendering, ar, gaussian splatting, 3d gaussian, mapping, face, geometry  
- **[AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting](https://arxiv.org/abs/2612.25372v1)**  
  Authors: Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25372v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, motion, mapping  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: ar, efficient, lightweight, head, mapping, face, geometry  
- **[RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation](https://arxiv.org/abs/2612.24555v1)**  
  Authors: Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24555v1.pdf)  
  Keywords: ar, gaussian splatting, tracking, 3d gaussian, mapping  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: compact, dynamic, ar, gaussian splatting, tracking, 3d gaussian, compression, motion, mapping  
- **[Observation-Supported Geometry for Visual Localization with 3D Gaussian Splatting](https://arxiv.org/abs/2612.19778v1)**  
  Authors: Zhaopeng Ma, Yaning Zhang, Wanlong Yu, Yufan Zhang, Pu Wang, Jungang Yang, Longguang Wang, Yingqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19778v1.pdf)  
  Keywords: efficient rendering, ar, gaussian splatting, efficient, localization, 3d gaussian, geometry  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: deformation, semantic, ar, gaussian splatting, tracking, relightable, illumination, segmentation, face  
- **[Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting](https://arxiv.org/abs/2612.18122v2)**  
  Authors: Kaimin Liao, Luchao Wang, Jing Feng, Zhe Wang, Wei Lin, Yaohua Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18122v2.pdf)  
  Keywords: ar, gaussian splatting, tracking  

### Scene Understanding

*Showing the latest 50 out of 90 papers*

- **[Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation](https://arxiv.org/abs/2612.32879v1)**  
  Authors: RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32879v1.pdf)  
  Keywords: semantic, ar, gaussian splatting, 3d gaussian, understanding, segmentation  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: deformation, 4d, compact, dynamic, ar, gaussian splatting, compression, lightweight, understanding  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: deformation, semantic, 4d, ar, gaussian splatting, tracking, 3d gaussian, motion, shape reconstruction  
- **[Graft: Scaling Gaussian Splatting Training through Gradient Factorization](https://arxiv.org/abs/2612.28181v1)**  
  Authors: Sungju Kim, Seongtae Bang, Minho Kim, Jeasuk Woo, Daehoon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.28181v1.pdf)  
  Keywords: 3d gaussian, gaussian splatting, semantic, ar  
- **[Pantin: Predicting 3D Articulations From Continuous Representations](https://arxiv.org/abs/2612.27679v1)**  
  Authors: Louis Martinez, Maks Ovsjanikov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27679v1.pdf)  
  Keywords: ar, semantic, motion, geometry  
- **[MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](https://arxiv.org/abs/2612.27264v1)**  
  Authors: Qi Zhu, Deyi Ji, Hanjie Xu, Jun Liao, Lingyu Lu, Haowei Wang, Siqi Li, Pei Liu, Kaiwen Zheng, Shuo Wang, Chengji Qiu, Shanwen Tan, Qiqi Wang, Yuxiang Xu, Xin Zhang, Zihao Xie, Jiale Yang, Yixiang Zhou, Dayi Zhu, Yifan Ye, Cheng Chen, Jiayi Ji, Shaofeng Zhang, Zhihang Zhong, Xue Yang, Yan Wang, Tianrun Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27264v1.pdf)  
  Keywords: real-time rendering, semantic, ar, gaussian splatting, 3d reconstruction, 3d gaussian, understanding  
- **[PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation](https://arxiv.org/abs/2612.26339v1)**  
  Authors: Jinrang Jia, Yifeng Shi, Zhenjia Li, Mingwei Xing, Xinliang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26339v1.pdf)  
  Keywords: ar, 3d gaussian, semantic, geometry  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: real-time rendering, 4d, ar, dynamic, gaussian splatting, efficient, 3d gaussian, understanding  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: semantic, nerf, ar, gaussian splatting, 3d gaussian, illumination, face  
- **[RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626v1)**  
  Authors: Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21626v1.pdf)  
  Keywords: semantic, compact, ar, gaussian splatting, autonomous driving, motion  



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
