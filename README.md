# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-07 05:08:13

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
- [Acceleration](#acceleration) (94 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (167 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (181 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (34 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (215 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (26 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (181 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (43 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (53 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (67 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (85 papers) - Papers about scene understanding and semantic analysis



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
  Keywords: geometry, gaussian splatting, 3d gaussian, face, survey, segmentation, ar  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, face, human, survey, ar, medical, body  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: 3d gaussian, survey, ar, head, autonomous driving  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: face, gaussian splatting, survey, ar  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, compression, slam, survey, mapping, tracking, ar, real-time rendering, dynamic, sparse-view, localization  

### Acceleration

*Showing the latest 50 out of 94 papers*

- **[GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback](https://arxiv.org/abs/2612.07225v1)**  
  Authors: Minh-Quan Viet Bui, Jaeho Moon, Jeonghwan Yun, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07225v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, fast, ar  
- **[ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics](https://arxiv.org/abs/2612.05695v1)**  
  Authors: Simon Tibensky, Marek Vanco, Gregor Rozinaj, Radoslav Vargic  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05695v1.pdf)  
  Keywords: gaussian splatting, efficient, compact, ar, real-time rendering, dynamic  
- **[GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos](https://arxiv.org/abs/2612.04905v1)**  
  Authors: Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang, Juntong Fang, Zequn Chen, Donglin Di, Yu-Shen Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://weiqi-zhang.github.io/GAMMA)  
  Keywords: geometry, gaussian splatting, ar, motion, 4d, real-time rendering, dynamic  
- **[LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction](https://arxiv.org/abs/2612.03196v1)**  
  Authors: Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03196v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: geometry, shadow, dynamic, efficient, relightable, compact, lighting, 4d, ar, real-time rendering, relighting, sparse-view  
- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: ar, 3d gaussian, fast, compact  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: fast, ar, motion, 4d, head, vr  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, outdoor, fast, ar  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: sparse-view, gaussian splatting, fast, ar  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar, ray tracing  

### Applications

*Showing the latest 50 out of 500 papers*

- **[UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes](https://arxiv.org/abs/2612.07585v1)**  
  Authors: Yuchen Xie, Weijie Wang, Zihui Gao, Qihang Cao, Jinghao Guo, Donny Y. Chen, Jiawang Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07585v1.pdf)  
  Keywords: 3d gaussian, face, segmentation, ar, understanding, semantic  
- **[DYNAMITE: An Audio-Driven Talking Head Dataset with Natural Head Pose and Gaze](https://arxiv.org/abs/2612.07516v1)**  
  Authors: Xiangwei Shi, Jan van Gemert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07516v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, face, ar, motion, head, deformation, dynamic  
- **[GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback](https://arxiv.org/abs/2612.07225v1)**  
  Authors: Minh-Quan Viet Bui, Jaeho Moon, Jeonghwan Yun, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07225v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, fast, ar  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, face, survey, segmentation, ar  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: gaussian splatting, dynamic, 3d gaussian, face, urban scene, segmentation, ar, lighting, semantic  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: illumination, geometry, gaussian splatting, slam, mapping, tracking, ar, motion  
- **[Frugal-GS: Democratizing Large-Scale 3DGS Training via Locality-Diversity Aware Image Reordering and Attribute-wise Sparse Adam](https://arxiv.org/abs/2612.06914v1)**  
  Authors: Dawoon Jeong, Donghyun Lee, Soonho Kim, Jaesik Park, Jae W. Lee, Hongil Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06914v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, efficient, ar, head  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, high-fidelity, compact, motion, ar  
- **[Chaos Gaussian splatting for forecasting high-dimensional chaotic maps](https://arxiv.org/abs/2612.06645v1)**  
  Authors: Daniel Ortiz Valete, Gonzalo Travieso, Odemir Martinez Bruno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06645v1.pdf)  
  Keywords: gaussian splatting, ar  
- **[GraLagGS: Physics-Aware Graph Lagrangian Dynamics for Predictive 3D Gaussian Splatting](https://arxiv.org/abs/2612.06543v1)**  
  Authors: Shogo Sato, Shoichiro Takeda, Takuhiro Kaneko, Tomoyasu Shimada, Riku Inoue, Kazuhiko Murasaki, Takashi Sano, Ryuichi Tanida  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06543v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, dynamic, lightweight  

### Avatar Generation

*Showing the latest 50 out of 167 papers*

- **[UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes](https://arxiv.org/abs/2612.07585v1)**  
  Authors: Yuchen Xie, Weijie Wang, Zihui Gao, Qihang Cao, Jinghao Guo, Donny Y. Chen, Jiawang Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07585v1.pdf)  
  Keywords: 3d gaussian, face, segmentation, ar, understanding, semantic  
- **[DYNAMITE: An Audio-Driven Talking Head Dataset with Natural Head Pose and Gaze](https://arxiv.org/abs/2612.07516v1)**  
  Authors: Xiangwei Shi, Jan van Gemert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07516v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, face, ar, motion, head, deformation, dynamic  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, face, survey, segmentation, ar  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: gaussian splatting, dynamic, 3d gaussian, face, urban scene, segmentation, ar, lighting, semantic  
- **[Frugal-GS: Democratizing Large-Scale 3DGS Training via Locality-Diversity Aware Image Reordering and Attribute-wise Sparse Adam](https://arxiv.org/abs/2612.06914v1)**  
  Authors: Dawoon Jeong, Donghyun Lee, Soonho Kim, Jaesik Park, Jae W. Lee, Hongil Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06914v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, efficient, ar, head  
- **[Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)**  
  Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06255v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, face, slam, tracking, ar, motion  
- **[Complete3D: Unified 3D Scene Reconstruction and Completion](https://arxiv.org/abs/2612.03578v1)**  
  Authors: Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03578v1.pdf)  
  Keywords: geometry, face, ar  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: geometry, gaussian splatting, 3d gaussian, face, nerf, ar, motion, sparse-view  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, outdoor, human, ar, motion  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: illumination, geometry, 3d gaussian, face, relightable, ar, lighting, relighting, semantic  

### Dynamic Scene

*Showing the latest 50 out of 181 papers*

- **[DYNAMITE: An Audio-Driven Talking Head Dataset with Natural Head Pose and Gaze](https://arxiv.org/abs/2612.07516v1)**  
  Authors: Xiangwei Shi, Jan van Gemert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07516v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, face, ar, motion, head, deformation, dynamic  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: gaussian splatting, dynamic, 3d gaussian, face, urban scene, segmentation, ar, lighting, semantic  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: illumination, geometry, gaussian splatting, slam, mapping, tracking, ar, motion  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, high-fidelity, compact, motion, ar  
- **[GraLagGS: Physics-Aware Graph Lagrangian Dynamics for Predictive 3D Gaussian Splatting](https://arxiv.org/abs/2612.06543v1)**  
  Authors: Shogo Sato, Shoichiro Takeda, Takuhiro Kaneko, Tomoyasu Shimada, Riku Inoue, Kazuhiko Murasaki, Takashi Sano, Ryuichi Tanida  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06543v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, dynamic, lightweight  
- **[Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)**  
  Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06255v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, face, slam, tracking, ar, motion  
- **[ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics](https://arxiv.org/abs/2612.05695v1)**  
  Authors: Simon Tibensky, Marek Vanco, Gregor Rozinaj, Radoslav Vargic  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05695v1.pdf)  
  Keywords: gaussian splatting, efficient, compact, ar, real-time rendering, dynamic  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: geometry, gaussian splatting, sparse view, ar, motion, dynamic, autonomous driving, lightweight  
- **[StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting](https://arxiv.org/abs/2612.05243v1)**  
  Authors: Ye Wu, Ruiqi Song, Nanxin Zeng, Junjie Cheng, Ximiao Li, Yunfeng Ai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05243v1.pdf)  
  Keywords: gaussian splatting, ar, motion, 4d, semantic  
- **[GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos](https://arxiv.org/abs/2612.04905v1)**  
  Authors: Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang, Juntong Fang, Zequn Chen, Donglin Di, Yu-Shen Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://weiqi-zhang.github.io/GAMMA)  
  Keywords: geometry, gaussian splatting, ar, motion, 4d, real-time rendering, dynamic  

### Few-shot

- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, nerf, ar, sparse-view  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: geometry, gaussian splatting, sparse view, ar, motion, dynamic, autonomous driving, lightweight  
- **[HOD: The Hyperspectral Object Dataset](https://arxiv.org/abs/2612.04602v1)**  
  Authors: Enis Baty, Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04602v1.pdf)  
  Keywords: sparse-view, ar  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: geometry, gaussian splatting, 3d gaussian, face, nerf, ar, motion, sparse-view  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: geometry, shadow, dynamic, efficient, relightable, compact, lighting, 4d, ar, real-time rendering, relighting, sparse-view  
- **[Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views](https://arxiv.org/abs/2612.00753v1)**  
  Authors: Wesley Khademi, Li Fuxin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00753v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, sparse view, ar, sparse-view  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: sparse-view, gaussian splatting, fast, ar  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: illumination, gaussian splatting, shadow, shape reconstruction, face, ar, sparse-view  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, sparse view, compact, motion, ar  
- **[Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models](https://arxiv.org/abs/2611.38785v1)**  
  Authors: Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38785v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, sparse view, ar  

### Geometry Reconstruction

*Showing the latest 50 out of 215 papers*

- **[GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback](https://arxiv.org/abs/2612.07225v1)**  
  Authors: Minh-Quan Viet Bui, Jaeho Moon, Jeonghwan Yun, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07225v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, fast, ar  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, face, survey, segmentation, ar  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: illumination, geometry, gaussian splatting, slam, mapping, tracking, ar, motion  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, high-fidelity, compact, motion, ar  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, nerf, ar, sparse-view  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: geometry, gaussian splatting, sparse view, ar, motion, dynamic, autonomous driving, lightweight  
- **[Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927v1)**  
  Authors: Jialiang Wang, Runmin Zhang, Wuhao Tan, Zhu Yu, Qi Zhang, Ying Feng, Si-Yuan Cao, Huaqi Zhang, Hui-Liang Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04927v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, compact, ar, neural rendering, lightweight  
- **[GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos](https://arxiv.org/abs/2612.04905v1)**  
  Authors: Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang, Juntong Fang, Zequn Chen, Donglin Di, Yu-Shen Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04905v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://weiqi-zhang.github.io/GAMMA)  
  Keywords: geometry, gaussian splatting, ar, motion, 4d, real-time rendering, dynamic  
- **[U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.04098v1)**  
  Authors: Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04098v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yang-gwon2.github.io/UMVP)  
  Keywords: 3d reconstruction, geometry, gaussian splatting, 3d gaussian, ar  
- **[D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos](https://arxiv.org/abs/2612.04449v1)**  
  Authors: Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04449v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, high-fidelity, compression, ar, motion, 4d, dynamic  

### Large Scene

- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: gaussian splatting, dynamic, 3d gaussian, face, urban scene, segmentation, ar, lighting, semantic  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: gaussian splatting, efficient, large scene, compression, ar, understanding, semantic  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, outdoor, human, ar, motion  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, outdoor, fast, ar  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v3)**  
  Authors: Hongjin Chen, Liangwei Qin, Weicheng Feng, Shaojie Ren, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v3.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, outdoor, ar, motion, semantic  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: 3d reconstruction, 3d gaussian, outdoor, high-fidelity, ar  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: geometry, gaussian splatting, efficient, outdoor, face, ar, sparse-view  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: semantic, gaussian splatting, 3d gaussian, outdoor, ar, localization  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: outdoor, fast, slam, mapping, ar  
- **[Completion-Aware Compression for Progressive 3D Gaussian Splatting](https://arxiv.org/abs/2611.32628v1)**  
  Authors: Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32628v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, large scene, compression, compact, ar  

### Model Compression

*Showing the latest 50 out of 181 papers*

- **[Frugal-GS: Democratizing Large-Scale 3DGS Training via Locality-Diversity Aware Image Reordering and Attribute-wise Sparse Adam](https://arxiv.org/abs/2612.06914v1)**  
  Authors: Dawoon Jeong, Donghyun Lee, Soonho Kim, Jaesik Park, Jae W. Lee, Hongil Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06914v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, efficient, ar, head  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, high-fidelity, compact, motion, ar  
- **[GraLagGS: Physics-Aware Graph Lagrangian Dynamics for Predictive 3D Gaussian Splatting](https://arxiv.org/abs/2612.06543v1)**  
  Authors: Shogo Sato, Shoichiro Takeda, Takuhiro Kaneko, Tomoyasu Shimada, Riku Inoue, Kazuhiko Murasaki, Takashi Sano, Ryuichi Tanida  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06543v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, dynamic, lightweight  
- **[ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics](https://arxiv.org/abs/2612.05695v1)**  
  Authors: Simon Tibensky, Marek Vanco, Gregor Rozinaj, Radoslav Vargic  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05695v1.pdf)  
  Keywords: gaussian splatting, efficient, compact, ar, real-time rendering, dynamic  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, nerf, ar, sparse-view  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: geometry, gaussian splatting, sparse view, ar, motion, dynamic, autonomous driving, lightweight  
- **[Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927v1)**  
  Authors: Jialiang Wang, Runmin Zhang, Wuhao Tan, Zhu Yu, Qi Zhang, Ying Feng, Si-Yuan Cao, Huaqi Zhang, Hui-Liang Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04927v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, compact, ar, neural rendering, lightweight  
- **[UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822v1)**  
  Authors: Jimin Song, Yongsik Jin, Sang Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04822v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, tracking, compact, motion, ar  
- **[D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos](https://arxiv.org/abs/2612.04449v1)**  
  Authors: Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04449v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, high-fidelity, compression, ar, motion, 4d, dynamic  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: gaussian splatting, efficient, large scene, compression, ar, understanding, semantic  

### Quality Enhancement

- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, high-fidelity, compact, motion, ar  
- **[D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos](https://arxiv.org/abs/2612.04449v1)**  
  Authors: Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04449v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, high-fidelity, compression, ar, motion, 4d, dynamic  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: geometry, gaussian splatting, high-fidelity, tracking, compact, motion, 4d, ar, vr, dynamic  
- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: geometry, gaussian splatting, face, high-fidelity, ar  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: 3d reconstruction, 3d gaussian, outdoor, high-fidelity, ar  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, high-fidelity, tracking, ar, motion  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, high-fidelity, ar, dynamic, autonomous driving, lightweight, body  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, high-fidelity, ar, dynamic, autonomous driving  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: geometry, gaussian splatting, high-fidelity, ar, semantic  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: geometry, 3d gaussian, face, high-fidelity, ar  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar, ray tracing  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: illumination, efficient, fast, lightweight, ar, lighting, relighting, animation, path tracing, global illumination, light transport  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: gaussian splatting, 3d gaussian, shadow, ar, lighting, path tracing, reflection  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar, head, ray tracing  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, efficient, ar, lighting, head, ray tracing  

### Relighting

*Showing the latest 50 out of 53 papers*

- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: gaussian splatting, dynamic, 3d gaussian, face, urban scene, segmentation, ar, lighting, semantic  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: illumination, geometry, gaussian splatting, slam, mapping, tracking, ar, motion  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: geometry, shadow, dynamic, efficient, relightable, compact, lighting, 4d, ar, real-time rendering, relighting, sparse-view  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: illumination, geometry, 3d gaussian, face, relightable, ar, lighting, relighting, semantic  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: lighting, geometry, ar  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: illumination, geometry, gaussian splatting, 3d gaussian, dynamic, ar, motion, 4d, lighting, autonomous driving  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: illumination, gaussian splatting, shadow, shape reconstruction, face, ar, sparse-view  
- **[JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam](https://arxiv.org/abs/2611.39801v1)**  
  Authors: Guillermo Figueroa-Araneda, Hector Andrade-Loarca, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39801v1.pdf)  
  Keywords: gaussian splatting, face, relightable, ar, light transport  
- **[DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data](https://arxiv.org/abs/2611.39071v1)**  
  Authors: Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39071v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://drivewild3r.github.io)  
  Keywords: geometry, gaussian splatting, 3d gaussian, compact, ar, head, lighting  
- **[Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting](https://arxiv.org/abs/2611.38587v1)**  
  Authors: Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38587v1.pdf)  
  Keywords: gaussian splatting, face, relightable, ar, lighting, relighting, reflection  

### SLAM

*Showing the latest 50 out of 67 papers*

- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: illumination, geometry, gaussian splatting, slam, mapping, tracking, ar, motion  
- **[Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)**  
  Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06255v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, face, slam, tracking, ar, motion  
- **[KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization](https://arxiv.org/abs/2612.05821v1)**  
  Authors: Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci, Gabriele Costante, Yiming Wang, Simone Felicioni  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05821v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, localization  
- **[UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822v1)**  
  Authors: Jimin Song, Yongsik Jin, Sang Jun Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04822v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, tracking, compact, motion, ar  
- **[VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning](https://arxiv.org/abs/2612.03148v1)**  
  Authors: Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03148v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, localization  
- **[PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes](https://arxiv.org/abs/2612.01495v1)**  
  Authors: Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01495v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Lab-of-AI-and-Robotics/PhysMap?style=social)](https://github.com/Lab-of-AI-and-Robotics/PhysMap)  
  Keywords: geometry, gaussian splatting, robotics, slam, mapping, tracking, ar  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, face, tracking, ar, motion  
- **[PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments](https://arxiv.org/abs/2612.01364v1)**  
  Authors: Fan Guo, Yuhang Lin, Xingyu Zeng, Xinzhu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01364v1.pdf) | [![GitHub](https://img.shields.io/github/stars/guofan98/PersistGS?style=social)](https://github.com/guofan98/PersistGS)  
  Keywords: gaussian splatting, 3d gaussian, mapping, ar, motion, dynamic  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: 3d reconstruction, geometry, gaussian splatting, efficient, face, mapping, ar  
- **[USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting](https://arxiv.org/abs/2612.01170v1)**  
  Authors: Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01170v1.pdf)  
  Keywords: semantic, gaussian splatting, 3d gaussian, mapping, ar, localization  

### Scene Understanding

*Showing the latest 50 out of 85 papers*

- **[UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes](https://arxiv.org/abs/2612.07585v1)**  
  Authors: Yuchen Xie, Weijie Wang, Zihui Gao, Qihang Cao, Jinghao Guo, Donny Y. Chen, Jiawang Bian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07585v1.pdf)  
  Keywords: 3d gaussian, face, segmentation, ar, understanding, semantic  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, face, survey, segmentation, ar  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: gaussian splatting, dynamic, 3d gaussian, face, urban scene, segmentation, ar, lighting, semantic  
- **[StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting](https://arxiv.org/abs/2612.05243v1)**  
  Authors: Ye Wu, Ruiqi Song, Nanxin Zeng, Junjie Cheng, Ximiao Li, Yunfeng Ai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05243v1.pdf)  
  Keywords: gaussian splatting, ar, motion, 4d, semantic  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: gaussian splatting, efficient, large scene, compression, ar, understanding, semantic  
- **[Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement](https://arxiv.org/abs/2612.03233v1)**  
  Authors: Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03233v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, motion, semantic  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: illumination, geometry, 3d gaussian, face, relightable, ar, lighting, relighting, semantic  
- **[KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars](https://arxiv.org/abs/2612.01474v1)**  
  Authors: Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01474v1.pdf)  
  Keywords: recognition, 3d gaussian, face, ar, head, avatar  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d gaussian, efficient, ar, semantic  
- **[USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting](https://arxiv.org/abs/2612.01170v1)**  
  Authors: Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01170v1.pdf)  
  Keywords: semantic, gaussian splatting, 3d gaussian, mapping, ar, localization  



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
