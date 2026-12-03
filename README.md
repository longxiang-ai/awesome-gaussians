# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-03 22:46:52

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

- [3DGS Surveys](#3dgs-surveys) (4 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (93 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (164 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (179 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (31 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (211 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (28 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (181 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (42 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (51 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (64 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (82 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: human, survey, medical, face, ar, gaussian splatting, 3d gaussian, body, 3d reconstruction  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: survey, head, autonomous driving, ar, 3d gaussian  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: ar, gaussian splatting, face, survey  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: compression, tracking, slam, survey, real-time rendering, sparse-view, ar, gaussian splatting, 3d gaussian, mapping, dynamic, localization  

### Acceleration

*Showing the latest 50 out of 93 papers*

- **[LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction](https://arxiv.org/abs/2612.03196v1)**  
  Authors: Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03196v1.pdf)  
  Keywords: fast, ar, gaussian splatting, 3d gaussian  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: dynamic, 4d, real-time rendering, sparse-view, lighting, relightable, ar, compact, geometry, shadow, efficient, relighting  
- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: fast, ar, 3d gaussian, compact  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: 4d, motion, head, fast, ar, vr  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: outdoor, fast, ar, gaussian splatting, 3d gaussian  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: ar, gaussian splatting, fast, sparse-view  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ray tracing, fast, ar, gaussian splatting, 3d gaussian  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: sparse view, motion, fast, ar, gaussian splatting, 3d gaussian, compact  
- **[ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215v1)**  
  Authors: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39215v1.pdf)  
  Keywords: motion, fast, ar, gaussian splatting, 3d gaussian, robotics, efficient  
- **[SimpleTet - A Simple Tetrahedral Mesh Representation for Novel View Synthesis](https://arxiv.org/abs/2611.39165v1)**  
  Authors: Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39165v1.pdf)  
  Keywords: ar, 3d gaussian, efficient rendering, efficient, nerf  

### Applications

*Showing the latest 50 out of 500 papers*

- **[U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.04098v1)**  
  Authors: Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04098v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yang-gwon2.github.io/UMVP)  
  Keywords: ar, gaussian splatting, 3d gaussian, geometry, 3d reconstruction  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: compression, understanding, semantic, large scene, ar, gaussian splatting, efficient  
- **[Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](https://arxiv.org/abs/2612.03734v1)**  
  Authors: Xuqian Ren, Hao Li, Yalun Dai, Fangzhou Hong, Zhaoxi Chen, Kim-Hui Yap, Juho Kannala, Minye Wu, Ziwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03734v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, geometry  
- **[Complete3D: Unified 3D Scene Reconstruction and Completion](https://arxiv.org/abs/2612.03578v1)**  
  Authors: Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03578v1.pdf)  
  Keywords: ar, face, geometry  
- **[EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments](https://arxiv.org/abs/2612.03496v1)**  
  Authors: Zhenyu Liang, Taicong Chen, Luyu Ju, Jack C. P. Cheng, Chi-Keung Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03496v1.pdf)  
  Keywords: ar, gaussian splatting, geometry  
- **[SplatAtlas: A Reusable State-Level Benchmark for Gaussian Splatting](https://arxiv.org/abs/2612.03433v1)**  
  Authors: Xuan Lin, Qingshan Xu, Yuexin Ma, Chang Tang, Kun Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03433v1.pdf)  
  Keywords: ar, gaussian splatting  
- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: 4d, dynamic, ar, geometry  
- **[Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement](https://arxiv.org/abs/2612.03233v1)**  
  Authors: Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03233v1.pdf)  
  Keywords: motion, semantic, ar, gaussian splatting, 3d gaussian  
- **[STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification](https://arxiv.org/abs/2612.03230v1)**  
  Authors: Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03230v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://cmlab-korea.github.io/STLoD-GS)  
  Keywords: 4d, dynamic, ar, gaussian splatting, compact, lightweight  
- **[LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction](https://arxiv.org/abs/2612.03196v1)**  
  Authors: Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03196v1.pdf)  
  Keywords: fast, ar, gaussian splatting, 3d gaussian  

### Avatar Generation

*Showing the latest 50 out of 164 papers*

- **[Complete3D: Unified 3D Scene Reconstruction and Completion](https://arxiv.org/abs/2612.03578v1)**  
  Authors: Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03578v1.pdf)  
  Keywords: ar, face, geometry  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: motion, face, sparse-view, ar, gaussian splatting, 3d gaussian, geometry, nerf  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: human, outdoor, motion, ar, gaussian splatting, 3d gaussian, geometry  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, semantic, lighting, illumination, relightable, 3d gaussian, ar, geometry, relighting  
- **[VersoGS: Editing the Hidden Side of a 3D Gaussian Scene from a Single Image](https://arxiv.org/abs/2612.02267v1)**  
  Authors: Boyu Wei, Chuanzhi Xu, Xuanhua Yin, Yiyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02267v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, face  
- **[LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v2)**  
  Authors: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01678v2.pdf)  
  Keywords: human, motion, ar, gaussian splatting, 3d gaussian, body  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: 4d, motion, head, fast, ar, vr  
- **[KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars](https://arxiv.org/abs/2612.01474v1)**  
  Authors: Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01474v1.pdf)  
  Keywords: head, face, ar, 3d gaussian, avatar, recognition  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: tracking, motion, face, ar, gaussian splatting, 3d reconstruction  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, ar, gaussian splatting, mapping, geometry, efficient, 3d reconstruction  

### Dynamic Scene

*Showing the latest 50 out of 179 papers*

- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: 4d, dynamic, ar, geometry  
- **[Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement](https://arxiv.org/abs/2612.03233v1)**  
  Authors: Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03233v1.pdf)  
  Keywords: motion, semantic, ar, gaussian splatting, 3d gaussian  
- **[STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification](https://arxiv.org/abs/2612.03230v1)**  
  Authors: Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03230v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://cmlab-korea.github.io/STLoD-GS)  
  Keywords: 4d, dynamic, ar, gaussian splatting, compact, lightweight  
- **[TrustGS: Trustworthy 3D Gaussian Splatting via Uncertainty-Modulated Rendering](https://arxiv.org/abs/2612.03164v1)**  
  Authors: Teng Wang, Teng Yan, Zhiyuan Huang, Zhaoyu Yang, Zhenchao Qi, Bingzhuo Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03164v1.pdf)  
  Keywords: motion, ar, gaussian splatting, 3d gaussian, nerf  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: motion, face, sparse-view, ar, gaussian splatting, 3d gaussian, geometry, nerf  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: dynamic, 4d, real-time rendering, sparse-view, lighting, relightable, ar, compact, geometry, shadow, efficient, relighting  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: human, outdoor, motion, ar, gaussian splatting, 3d gaussian, geometry  
- **[ExRaGS: Explaining Radar Observations with Gaussian Splatting for Scene Reconstruction and Synthesis](https://arxiv.org/abs/2612.02961v1)**  
  Authors: Shuocheng Yang, Zikun Xu, Jiahao Wang, Jianqiang Wang, Shaobing Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02961v1.pdf)  
  Keywords: motion, autonomous driving, ar, gaussian splatting, geometry  
- **[LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v2)**  
  Authors: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01678v2.pdf)  
  Keywords: human, motion, ar, gaussian splatting, 3d gaussian, body  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: 4d, motion, head, fast, ar, vr  

### Few-shot

- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: motion, face, sparse-view, ar, gaussian splatting, 3d gaussian, geometry, nerf  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: dynamic, 4d, real-time rendering, sparse-view, lighting, relightable, ar, compact, geometry, shadow, efficient, relighting  
- **[Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views](https://arxiv.org/abs/2612.00753v1)**  
  Authors: Wesley Khademi, Li Fuxin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00753v1.pdf)  
  Keywords: sparse view, sparse-view, ar, gaussian splatting, 3d gaussian, geometry  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: ar, gaussian splatting, fast, sparse-view  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: shape reconstruction, face, sparse-view, illumination, gaussian splatting, ar, shadow  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: sparse view, motion, fast, ar, gaussian splatting, 3d gaussian, compact  
- **[Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models](https://arxiv.org/abs/2611.38785v1)**  
  Authors: Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38785v1.pdf)  
  Keywords: sparse view, ar, gaussian splatting, 3d gaussian, 3d reconstruction  
- **[Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment](https://arxiv.org/abs/2611.35796v1)**  
  Authors: Genyuan Zhang, Xin Lin, Wenqi Huang, Zihao Wang, Fenglin Liu, Hongwei Bran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35796v1.pdf)  
  Keywords: sparse-view, ar, gaussian splatting, geometry  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: fast, sparse-view, ar, gaussian splatting, 3d gaussian, dynamic, efficient, nerf  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: outdoor, face, sparse-view, ar, gaussian splatting, geometry, efficient  

### Geometry Reconstruction

*Showing the latest 50 out of 211 papers*

- **[U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.04098v1)**  
  Authors: Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04098v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yang-gwon2.github.io/UMVP)  
  Keywords: ar, gaussian splatting, 3d gaussian, geometry, 3d reconstruction  
- **[Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](https://arxiv.org/abs/2612.03734v1)**  
  Authors: Xuqian Ren, Hao Li, Yalun Dai, Fangzhou Hong, Zhaoxi Chen, Kim-Hui Yap, Juho Kannala, Minye Wu, Ziwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03734v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, geometry  
- **[Complete3D: Unified 3D Scene Reconstruction and Completion](https://arxiv.org/abs/2612.03578v1)**  
  Authors: Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03578v1.pdf)  
  Keywords: ar, face, geometry  
- **[EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments](https://arxiv.org/abs/2612.03496v1)**  
  Authors: Zhenyu Liang, Taicong Chen, Luyu Ju, Jack C. P. Cheng, Chi-Keung Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03496v1.pdf)  
  Keywords: ar, gaussian splatting, geometry  
- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: 4d, dynamic, ar, geometry  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: motion, face, sparse-view, ar, gaussian splatting, 3d gaussian, geometry, nerf  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: dynamic, 4d, real-time rendering, sparse-view, lighting, relightable, ar, compact, geometry, shadow, efficient, relighting  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: human, outdoor, motion, ar, gaussian splatting, 3d gaussian, geometry  
- **[ExRaGS: Explaining Radar Observations with Gaussian Splatting for Scene Reconstruction and Synthesis](https://arxiv.org/abs/2612.02961v1)**  
  Authors: Shuocheng Yang, Zikun Xu, Jiahao Wang, Jianqiang Wang, Shaobing Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02961v1.pdf)  
  Keywords: motion, autonomous driving, ar, gaussian splatting, geometry  
- **[AGPO: Anchor-guided progressive optimization for enhancing 3D Gaussian representations](https://arxiv.org/abs/2612.02955v1)**  
  Authors: Jiaheng Xu, Rui Zhang, Xuran Zhao, Tao Yang, Yunuo Zou, Yan Tian, Xun Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02955v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://cola012.github.io/AGPO)  
  Keywords: geometry, ar, 3d gaussian, lightweight, efficient  

### Large Scene

- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: compression, understanding, semantic, large scene, ar, gaussian splatting, efficient  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: human, outdoor, motion, ar, gaussian splatting, 3d gaussian, geometry  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: outdoor, fast, ar, gaussian splatting, 3d gaussian  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v2)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v2.pdf)  
  Keywords: outdoor, motion, semantic, ar, gaussian splatting, 3d gaussian, geometry  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: outdoor, high-fidelity, ar, 3d gaussian, 3d reconstruction  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: outdoor, face, sparse-view, ar, gaussian splatting, geometry, efficient  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: outdoor, semantic, ar, gaussian splatting, 3d gaussian, localization  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: outdoor, slam, fast, ar, mapping  
- **[Completion-Aware Compression for Progressive 3D Gaussian Splatting](https://arxiv.org/abs/2611.32628v1)**  
  Authors: Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32628v1.pdf)  
  Keywords: compression, large scene, ar, gaussian splatting, 3d gaussian, compact, 3d reconstruction  
- **[Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs](https://arxiv.org/abs/2611.12319v1)**  
  Authors: Junha Ryu, Hoi-Jun Yoo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.12319v1.pdf)  
  Keywords: real-time rendering, autonomous driving, ar, gaussian splatting, 3d gaussian, lightweight, urban scene  

### Model Compression

*Showing the latest 50 out of 181 papers*

- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: compression, understanding, semantic, large scene, ar, gaussian splatting, efficient  
- **[STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification](https://arxiv.org/abs/2612.03230v1)**  
  Authors: Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03230v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://cmlab-korea.github.io/STLoD-GS)  
  Keywords: 4d, dynamic, ar, gaussian splatting, compact, lightweight  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: dynamic, 4d, real-time rendering, sparse-view, lighting, relightable, ar, compact, geometry, shadow, efficient, relighting  
- **[AGPO: Anchor-guided progressive optimization for enhancing 3D Gaussian representations](https://arxiv.org/abs/2612.02955v1)**  
  Authors: Jiaheng Xu, Rui Zhang, Xuran Zhao, Tao Yang, Yunuo Zou, Yan Tian, Xun Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02955v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://cola012.github.io/AGPO)  
  Keywords: geometry, ar, 3d gaussian, lightweight, efficient  
- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: fast, ar, 3d gaussian, compact  
- **[GyroSplat: Direct and Differentiable Linear Representations of Plasma Turbulence](https://arxiv.org/abs/2612.01444v1)**  
  Authors: Gerald Gutenbrunner, Andreas Radler, Gianluca Galletti, William Hornsby, Lorenzo Zanisi, Naomi Carey, Edoardo Critelli, Stanislas Pamela, Johannes Brandstetter, Fabian Paischer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01444v1.pdf)  
  Keywords: ar, compression, gaussian splatting, efficient  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: semantic, ar, gaussian splatting, 3d gaussian, geometry, efficient  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, ar, gaussian splatting, mapping, geometry, efficient, 3d reconstruction  
- **[TweenGS: Supervising 4D Gaussians Between Captured Frames](https://arxiv.org/abs/2612.00762v1)**  
  Authors: Jingong Chen, Qingwen Zhang, Sanghyeon Jun, Yunhao Cheng, Chulwoo Pack, Kyle Gao, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00762v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/TweenGS)  
  Keywords: human, 4d, compression, motion, ar, gaussian splatting  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: 4d, tracking, motion, high-fidelity, ar, gaussian splatting, compact, dynamic, vr, geometry  

### Quality Enhancement

- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: 4d, tracking, motion, high-fidelity, ar, gaussian splatting, compact, dynamic, vr, geometry  
- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: high-fidelity, face, ar, gaussian splatting, geometry  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: outdoor, high-fidelity, ar, 3d gaussian, 3d reconstruction  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: tracking, motion, high-fidelity, ar, gaussian splatting, 3d gaussian, 3d reconstruction  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: dynamic, high-fidelity, autonomous driving, ar, gaussian splatting, 3d gaussian, lightweight, body  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: high-fidelity, autonomous driving, ar, gaussian splatting, 3d gaussian, dynamic  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: high-fidelity, semantic, ar, gaussian splatting, geometry  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: high-fidelity, face, ar, 3d gaussian, geometry  
- **[Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction](https://arxiv.org/abs/2611.33824v1)**  
  Authors: Di Wu, Jeeeun Kim, Shu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33824v1.pdf)  
  Keywords: motion, high-fidelity, face, ar, gaussian splatting, dynamic  
- **[SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting](https://arxiv.org/abs/2611.28636v1)**  
  Authors: Yingying Shi, Zhong Zhou, Bin Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28636v1.pdf)  
  Keywords: high-fidelity, semantic, ar, gaussian splatting, dynamic, efficient  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ray tracing, fast, ar, gaussian splatting, 3d gaussian  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: light transport, relighting, path tracing, animation, fast, lighting, illumination, ar, lightweight, efficient, global illumination  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: ray tracing, fast, ar, gaussian splatting, 3d gaussian  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: path tracing, reflection, lighting, ar, gaussian splatting, 3d gaussian, shadow  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: ray tracing, fast, head, ar, gaussian splatting, 3d gaussian  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: ray tracing, head, lighting, ar, gaussian splatting, 3d gaussian, efficient  

### Relighting

*Showing the latest 50 out of 51 papers*

- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: dynamic, 4d, real-time rendering, sparse-view, lighting, relightable, ar, compact, geometry, shadow, efficient, relighting  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, semantic, lighting, illumination, relightable, 3d gaussian, ar, geometry, relighting  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: lighting, ar, geometry  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: dynamic, 4d, motion, lighting, autonomous driving, illumination, gaussian splatting, 3d gaussian, ar, geometry  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: shape reconstruction, face, sparse-view, illumination, gaussian splatting, ar, shadow  
- **[JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam](https://arxiv.org/abs/2611.39801v1)**  
  Authors: Guillermo Figueroa-Araneda, Hector Andrade-Loarca, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39801v1.pdf)  
  Keywords: light transport, face, ar, relightable, gaussian splatting  
- **[DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data](https://arxiv.org/abs/2611.39071v1)**  
  Authors: Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39071v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://drivewild3r.github.io)  
  Keywords: head, lighting, ar, gaussian splatting, 3d gaussian, compact, geometry  
- **[Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting](https://arxiv.org/abs/2611.38587v1)**  
  Authors: Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38587v1.pdf)  
  Keywords: reflection, face, lighting, relightable, gaussian splatting, ar, relighting  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: face, semantic, lighting, neural rendering, ar  
- **[Feed-Forward Adaptive Gaussian Splatting for Interactive Medical Volume Rendering](https://arxiv.org/abs/2611.34478v1)**  
  Authors: Zhongpai Gao, Benjamin Planche, Meng Zheng, Anwesa Choudhuri, Chaoyi Zhou, Terrence Chen, Ziyan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34478v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaozhongpai.github.io/renderfmnext)  
  Keywords: medical, head, fast, face, lighting, ar, gaussian splatting  

### SLAM

*Showing the latest 50 out of 64 papers*

- **[VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning](https://arxiv.org/abs/2612.03148v1)**  
  Authors: Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03148v1.pdf)  
  Keywords: localization, ar, gaussian splatting, 3d gaussian  
- **[PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes](https://arxiv.org/abs/2612.01495v1)**  
  Authors: Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01495v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Lab-of-AI-and-Robotics/PhysMap?style=social)](https://github.com/Lab-of-AI-and-Robotics/PhysMap)  
  Keywords: tracking, slam, robotics, ar, gaussian splatting, mapping, geometry  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: tracking, motion, face, ar, gaussian splatting, 3d reconstruction  
- **[PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments](https://arxiv.org/abs/2612.01364v1)**  
  Authors: Fan Guo, Yuhang Lin, Xingyu Zeng, Xinzhu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01364v1.pdf) | [![GitHub](https://img.shields.io/github/stars/guofan98/PersistGS?style=social)](https://github.com/guofan98/PersistGS)  
  Keywords: motion, ar, gaussian splatting, 3d gaussian, mapping, dynamic  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, ar, gaussian splatting, mapping, geometry, efficient, 3d reconstruction  
- **[USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting](https://arxiv.org/abs/2612.01170v1)**  
  Authors: Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01170v1.pdf)  
  Keywords: semantic, ar, gaussian splatting, 3d gaussian, mapping, localization  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: 4d, tracking, motion, high-fidelity, ar, gaussian splatting, compact, dynamic, vr, geometry  
- **[Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting](https://arxiv.org/abs/2611.40152v1)**  
  Authors: Huibin Li, Chul Min Yeum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40152v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://matt-v50.github.io/Warp-2DGS)  
  Keywords: head, face, ar, gaussian splatting, mapping, nerf  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: tracking, motion, high-fidelity, ar, gaussian splatting, 3d gaussian, 3d reconstruction  
- **[Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM](https://arxiv.org/abs/2611.37444v1)**  
  Authors: Phuc Nguyen Xuan, Xiem HoangVan, Huu-Hung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37444v1.pdf)  
  Keywords: tracking, slam, motion, head, ar, gaussian splatting, geometry, efficient  

### Scene Understanding

*Showing the latest 50 out of 82 papers*

- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: compression, understanding, semantic, large scene, ar, gaussian splatting, efficient  
- **[Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement](https://arxiv.org/abs/2612.03233v1)**  
  Authors: Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03233v1.pdf)  
  Keywords: motion, semantic, ar, gaussian splatting, 3d gaussian  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, semantic, lighting, illumination, relightable, 3d gaussian, ar, geometry, relighting  
- **[KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars](https://arxiv.org/abs/2612.01474v1)**  
  Authors: Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01474v1.pdf)  
  Keywords: head, face, ar, 3d gaussian, avatar, recognition  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: semantic, ar, gaussian splatting, 3d gaussian, geometry, efficient  
- **[USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting](https://arxiv.org/abs/2612.01170v1)**  
  Authors: Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01170v1.pdf)  
  Keywords: semantic, ar, gaussian splatting, 3d gaussian, mapping, localization  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v2)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v2.pdf)  
  Keywords: outdoor, motion, semantic, ar, gaussian splatting, 3d gaussian, geometry  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: compression, understanding, face, semantic, ar, 3d gaussian, dynamic  
- **[ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220v1)**  
  Authors: Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36220v1.pdf)  
  Keywords: segmentation, face, semantic, ar, gaussian splatting, 3d gaussian, nerf  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: high-fidelity, semantic, ar, gaussian splatting, geometry  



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
