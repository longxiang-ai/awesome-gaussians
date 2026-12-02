# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-02 19:10:20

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
- [Acceleration](#acceleration) (93 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (167 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (176 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (29 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (207 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (28 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (182 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (44 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (51 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (67 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (86 papers) - Papers about scene understanding and semantic analysis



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
  Keywords: face, gaussian splatting, medical, body, human, 3d reconstruction, survey, ar, 3d gaussian  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: head, autonomous driving, survey, ar, 3d gaussian  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: face, gaussian splatting, survey, ar  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: gaussian splatting, sparse-view, slam, localization, dynamic, survey, tracking, real-time rendering, compression, mapping, ar, 3d gaussian  
- **[OpenFlyScan: A Quality-Guided Aerial Reconstruction System for Consumer Drones](https://arxiv.org/abs/2609.24253v1)**  
  Authors: Zhongrui You, Zhen Li, Junli Liu, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2609.24253v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://openflyscan.github.io)  
  Keywords: face, gaussian splatting, high-fidelity, survey, ar, 3d gaussian  

### Acceleration

*Showing the latest 50 out of 93 papers*

- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: fast, compact, ar, 3d gaussian  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: fast, head, ar, vr, 4d, motion  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: fast, gaussian splatting, outdoor, ar, 3d gaussian  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: fast, gaussian splatting, sparse-view, ar  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: fast, gaussian splatting, ray tracing, ar, 3d gaussian  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: fast, gaussian splatting, ar, sparse view, compact, motion, 3d gaussian  
- **[ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215v1)**  
  Authors: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39215v1.pdf)  
  Keywords: fast, gaussian splatting, ar, robotics, efficient, motion, 3d gaussian  
- **[SimpleTet - A Simple Tetrahedral Mesh Representation for Novel View Synthesis](https://arxiv.org/abs/2611.39165v1)**  
  Authors: Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39165v1.pdf)  
  Keywords: efficient rendering, nerf, efficient, ar, 3d gaussian  
- **[SHrank: A Memory-Efficient Optimizer for Spherical Harmonics in 3D Gaussian Splatting](https://arxiv.org/abs/2611.38391v1)**  
  Authors: Rahul Goel, Ahmed H. Mahmoud, Jonathan Ragan-Kelley, Frédo Durand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38391v1.pdf)  
  Keywords: fast, gaussian splatting, head, efficient, ar, 3d gaussian  
- **[4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids](https://arxiv.org/abs/2611.37956v1)**  
  Authors: Florian Hahlbohm, Linus Franke, Vladislav Golyanik, Martin Eisemann, Marcus Magnor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37956v1.pdf)  
  Keywords: fast, gaussian splatting, ar, dynamic, efficient, 4d, motion, 3d gaussian  

### Applications

*Showing the latest 50 out of 500 papers*

- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: fast, compact, ar, 3d gaussian  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, relighting, illumination, semantic, geometry, lighting, relightable, ar, 3d gaussian  
- **[VersoGS: Editing the Hidden Side of a 3D Gaussian Scene from a Single Image](https://arxiv.org/abs/2612.02267v1)**  
  Authors: Boyu Wei, Chuanzhi Xu, Xuanhua Yin, Yiyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02267v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d gaussian  
- **[LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v1)**  
  Authors: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01678v1.pdf)  
  Keywords: gaussian splatting, ar, body, human, motion, 3d gaussian  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: fast, head, ar, vr, 4d, motion  
- **[PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes](https://arxiv.org/abs/2612.01495v1)**  
  Authors: Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01495v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Lab-of-AI-and-Robotics/PhysMap?style=social)](https://github.com/Lab-of-AI-and-Robotics/PhysMap)  
  Keywords: gaussian splatting, slam, geometry, robotics, tracking, mapping, ar  
- **[KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars](https://arxiv.org/abs/2612.01474v1)**  
  Authors: Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01474v1.pdf)  
  Keywords: face, head, ar, avatar, recognition, 3d gaussian  
- **[GyroSplat: Direct and Differentiable Linear Representations of Plasma Turbulence](https://arxiv.org/abs/2612.01444v1)**  
  Authors: Gerald Gutenbrunner, Andreas Radler, Gianluca Galletti, William Hornsby, Lorenzo Zanisi, Naomi Carey, Edoardo Critelli, Stanislas Pamela, Johannes Brandstetter, Fabian Paischer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01444v1.pdf)  
  Keywords: gaussian splatting, compression, ar, efficient  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: gaussian splatting, semantic, geometry, efficient, ar, 3d gaussian  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d reconstruction, tracking, motion  

### Avatar Generation

*Showing the latest 50 out of 167 papers*

- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, relighting, illumination, semantic, geometry, lighting, relightable, ar, 3d gaussian  
- **[VersoGS: Editing the Hidden Side of a 3D Gaussian Scene from a Single Image](https://arxiv.org/abs/2612.02267v1)**  
  Authors: Boyu Wei, Chuanzhi Xu, Xuanhua Yin, Yiyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02267v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d gaussian  
- **[LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v1)**  
  Authors: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01678v1.pdf)  
  Keywords: gaussian splatting, ar, body, human, motion, 3d gaussian  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: fast, head, ar, vr, 4d, motion  
- **[KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars](https://arxiv.org/abs/2612.01474v1)**  
  Authors: Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01474v1.pdf)  
  Keywords: face, head, ar, avatar, recognition, 3d gaussian  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d reconstruction, tracking, motion  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, gaussian splatting, geometry, 3d reconstruction, efficient, mapping, ar  
- **[TweenGS: Supervising 4D Gaussians Between Captured Frames](https://arxiv.org/abs/2612.00762v1)**  
  Authors: Jingong Chen, Qingwen Zhang, Sanghyeon Jun, Yunhao Cheng, Chulwoo Pack, Kyle Gao, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00762v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/TweenGS)  
  Keywords: gaussian splatting, ar, human, 4d, compression, motion  
- **[EZCAM: Data, Benchmark, and Policy for Embodied Photography](https://arxiv.org/abs/2611.40699v1)**  
  Authors: Guanzhou Lan, Xukun Qin, Pingrui Zhang, Yuqi Yang, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40699v1.pdf)  
  Keywords: gaussian splatting, ar, human, dynamic, motion, 3d gaussian  
- **[Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting](https://arxiv.org/abs/2611.40152v1)**  
  Authors: Huibin Li, Chul Min Yeum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40152v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://matt-v50.github.io/Warp-2DGS)  
  Keywords: face, gaussian splatting, head, nerf, mapping, ar  

### Dynamic Scene

*Showing the latest 50 out of 176 papers*

- **[LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v1)**  
  Authors: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01678v1.pdf)  
  Keywords: gaussian splatting, ar, body, human, motion, 3d gaussian  
- **[Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes](https://arxiv.org/abs/2612.01512v1)**  
  Authors: Jiahao Liu, Yihao Chen, Guo Wang, Lu Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01512v1.pdf)  
  Keywords: fast, head, ar, vr, 4d, motion  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d reconstruction, tracking, motion  
- **[PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments](https://arxiv.org/abs/2612.01364v1)**  
  Authors: Fan Guo, Yuhang Lin, Xingyu Zeng, Xinzhu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01364v1.pdf) | [![GitHub](https://img.shields.io/github/stars/guofan98/PersistGS?style=social)](https://github.com/guofan98/PersistGS)  
  Keywords: gaussian splatting, ar, dynamic, mapping, motion, 3d gaussian  
- **[GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.01342v1)**  
  Authors: Chengzhi Zhao, Hongbo Duan, Yueyang Weng, Xiaopeng Zhang, Yongjin Mu, Bin Qian, Yanjie Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01342v1.pdf)  
  Keywords: gaussian splatting, dynamic, ar, 3d gaussian  
- **[TweenGS: Supervising 4D Gaussians Between Captured Frames](https://arxiv.org/abs/2612.00762v1)**  
  Authors: Jingong Chen, Qingwen Zhang, Sanghyeon Jun, Yunhao Cheng, Chulwoo Pack, Kyle Gao, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00762v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/TweenGS)  
  Keywords: gaussian splatting, ar, human, 4d, compression, motion  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, ar, vr, geometry, dynamic, compact, tracking, 4d, motion  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v2)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v2.pdf)  
  Keywords: gaussian splatting, ar, semantic, geometry, outdoor, motion, 3d gaussian  
- **[Foresight: Post-hoc Predictive Uncertainty for Dynamic Gaussian Splatting at Novel Views and Times](https://arxiv.org/abs/2611.41353v1)**  
  Authors: Chamuditha Jayanga Galappaththige, Peter Stehr, Thomas Gottwald, Edgar Heinert, Niko Suenderhauf, Matthias Rottmann, Dimity Miller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41353v1.pdf)  
  Keywords: gaussian splatting, dynamic, ar  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: gaussian splatting, ar, illumination, autonomous driving, geometry, dynamic, lighting, 4d, motion, 3d gaussian  

### Few-shot

- **[Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views](https://arxiv.org/abs/2612.00753v1)**  
  Authors: Wesley Khademi, Li Fuxin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00753v1.pdf)  
  Keywords: gaussian splatting, sparse-view, sparse view, geometry, ar, 3d gaussian  
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: fast, gaussian splatting, sparse-view, ar  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: face, gaussian splatting, shape reconstruction, shadow, illumination, sparse-view, ar  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: fast, gaussian splatting, ar, sparse view, compact, motion, 3d gaussian  
- **[Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models](https://arxiv.org/abs/2611.38785v1)**  
  Authors: Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38785v1.pdf)  
  Keywords: gaussian splatting, sparse view, 3d reconstruction, ar, 3d gaussian  
- **[Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment](https://arxiv.org/abs/2611.35796v1)**  
  Authors: Genyuan Zhang, Xin Lin, Wenqi Huang, Zihao Wang, Fenglin Liu, Hongwei Bran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35796v1.pdf)  
  Keywords: gaussian splatting, geometry, sparse-view, ar  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: fast, gaussian splatting, sparse-view, nerf, dynamic, efficient, ar, 3d gaussian  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: face, gaussian splatting, sparse-view, geometry, outdoor, efficient, ar  
- **[OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction](https://arxiv.org/abs/2611.34155v1)**  
  Authors: Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34155v1.pdf)  
  Keywords: gaussian splatting, sparse-view, 3d reconstruction, efficient, ar  
- **[SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training](https://arxiv.org/abs/2611.33796v1)**  
  Authors: Ryosuke Watanabe, Tomoaki Konno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33796v1.pdf)  
  Keywords: face, fast, gaussian splatting, sparse-view, dynamic, compact, efficient, ar, 3d gaussian  

### Geometry Reconstruction

*Showing the latest 50 out of 207 papers*

- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, relighting, illumination, semantic, geometry, lighting, relightable, ar, 3d gaussian  
- **[PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes](https://arxiv.org/abs/2612.01495v1)**  
  Authors: Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01495v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Lab-of-AI-and-Robotics/PhysMap?style=social)](https://github.com/Lab-of-AI-and-Robotics/PhysMap)  
  Keywords: gaussian splatting, slam, geometry, robotics, tracking, mapping, ar  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: gaussian splatting, semantic, geometry, efficient, ar, 3d gaussian  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d reconstruction, tracking, motion  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, gaussian splatting, geometry, 3d reconstruction, efficient, mapping, ar  
- **[Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views](https://arxiv.org/abs/2612.00753v1)**  
  Authors: Wesley Khademi, Li Fuxin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00753v1.pdf)  
  Keywords: gaussian splatting, sparse-view, sparse view, geometry, ar, 3d gaussian  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, ar, vr, geometry, dynamic, compact, tracking, 4d, motion  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v2)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v2.pdf)  
  Keywords: gaussian splatting, ar, semantic, geometry, outdoor, motion, 3d gaussian  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: lighting, geometry, ar  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: gaussian splatting, ar, illumination, autonomous driving, geometry, dynamic, lighting, 4d, motion, 3d gaussian  

### Large Scene

- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: fast, gaussian splatting, outdoor, ar, 3d gaussian  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v2)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v2.pdf)  
  Keywords: gaussian splatting, ar, semantic, geometry, outdoor, motion, 3d gaussian  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: high-fidelity, outdoor, 3d reconstruction, ar, 3d gaussian  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: face, gaussian splatting, sparse-view, geometry, outdoor, efficient, ar  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: gaussian splatting, localization, semantic, outdoor, ar, 3d gaussian  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: fast, slam, outdoor, mapping, ar  
- **[Completion-Aware Compression for Progressive 3D Gaussian Splatting](https://arxiv.org/abs/2611.32628v1)**  
  Authors: Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32628v1.pdf)  
  Keywords: gaussian splatting, compact, 3d reconstruction, compression, large scene, ar, 3d gaussian  
- **[Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs](https://arxiv.org/abs/2611.12319v1)**  
  Authors: Junha Ryu, Hoi-Jun Yoo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.12319v1.pdf)  
  Keywords: gaussian splatting, urban scene, autonomous driving, real-time rendering, lightweight, ar, 3d gaussian  
- **[PLS-GS: Probabilistic Lidar Scaffolds for Compact, Surface-Aligned Gaussian Splatting](https://arxiv.org/abs/2611.10699v1)**  
  Authors: Krishnan Harikumar, Alejandro Fontan, Thierry Peynot, Emili Hernández, Niko Sünderhauf  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.10699v1.pdf) | [![GitHub](https://img.shields.io/github/stars/k-harikumar/PLS-GS?style=social)](https://github.com/k-harikumar/PLS-GS)  
  Keywords: face, fast, gaussian splatting, compact, outdoor, robotics, mapping, ar, 3d gaussian  
- **[IGSW: Multi-Weather Urban Scene Reconstruction with Intrinsic-Decoupled Gaussian Splatting](https://arxiv.org/abs/2611.04374v1)**  
  Authors: Zhongquan Wang, Long Cao, Peijia Xie, Senlei Ma, Jie Li, Guofa Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.04374v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://akaxi6.github.io/IGSW)  
  Keywords: gaussian splatting, high-fidelity, illumination, semantic, urban scene, autonomous driving, dynamic, 4d, ar  

### Model Compression

*Showing the latest 50 out of 182 papers*

- **[GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](https://arxiv.org/abs/2612.02454v1)**  
  Authors: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02454v1.pdf)  
  Keywords: fast, compact, ar, 3d gaussian  
- **[GyroSplat: Direct and Differentiable Linear Representations of Plasma Turbulence](https://arxiv.org/abs/2612.01444v1)**  
  Authors: Gerald Gutenbrunner, Andreas Radler, Gianluca Galletti, William Hornsby, Lorenzo Zanisi, Naomi Carey, Edoardo Critelli, Stanislas Pamela, Johannes Brandstetter, Fabian Paischer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01444v1.pdf)  
  Keywords: gaussian splatting, compression, ar, efficient  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: gaussian splatting, semantic, geometry, efficient, ar, 3d gaussian  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, gaussian splatting, geometry, 3d reconstruction, efficient, mapping, ar  
- **[TweenGS: Supervising 4D Gaussians Between Captured Frames](https://arxiv.org/abs/2612.00762v1)**  
  Authors: Jingong Chen, Qingwen Zhang, Sanghyeon Jun, Yunhao Cheng, Chulwoo Pack, Kyle Gao, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00762v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://jingong-chen.github.io/TweenGS)  
  Keywords: gaussian splatting, ar, human, 4d, compression, motion  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, ar, vr, geometry, dynamic, compact, tracking, 4d, motion  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v2)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v2.pdf)  
  Keywords: geometry, ar, autonomous driving, efficient  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: fast, gaussian splatting, ar, sparse view, compact, motion, 3d gaussian  
- **[AoGS: A Freshness Metric for Wireless View Scheduling in Dynamic 3D Gaussian Splatting](https://arxiv.org/abs/2611.39267v1)**  
  Authors: Xu Yang, Branka Vucetic, Yonghui Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39267v1.pdf)  
  Keywords: gaussian splatting, dynamic, compact, efficient, ar, 3d gaussian  
- **[ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215v1)**  
  Authors: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39215v1.pdf)  
  Keywords: fast, gaussian splatting, ar, robotics, efficient, motion, 3d gaussian  

### Quality Enhancement

- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, ar, vr, geometry, dynamic, compact, tracking, 4d, motion  
- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: face, gaussian splatting, high-fidelity, geometry, ar  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: high-fidelity, outdoor, 3d reconstruction, ar, 3d gaussian  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: gaussian splatting, high-fidelity, ar, 3d reconstruction, tracking, motion, 3d gaussian  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, body, autonomous driving, dynamic, lightweight, ar, 3d gaussian  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, autonomous driving, dynamic, ar, 3d gaussian  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, semantic, geometry, ar  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: face, high-fidelity, geometry, ar, 3d gaussian  
- **[Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction](https://arxiv.org/abs/2611.33824v1)**  
  Authors: Di Wu, Jeeeun Kim, Shu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33824v1.pdf)  
  Keywords: face, gaussian splatting, high-fidelity, ar, dynamic, motion  
- **[SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting](https://arxiv.org/abs/2611.28636v1)**  
  Authors: Yingying Shi, Zhong Zhou, Bin Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28636v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, semantic, dynamic, efficient, ar  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: fast, gaussian splatting, ray tracing, ar, 3d gaussian  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: global illumination, fast, relighting, illumination, efficient, animation, path tracing, lighting, lightweight, ar, light transport  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: fast, gaussian splatting, ray tracing, ar, 3d gaussian  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: gaussian splatting, shadow, reflection, path tracing, lighting, ar, 3d gaussian  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: fast, gaussian splatting, head, ray tracing, ar, 3d gaussian  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: gaussian splatting, head, efficient, lighting, ray tracing, ar, 3d gaussian  

### Relighting

*Showing the latest 50 out of 51 papers*

- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, relighting, illumination, semantic, geometry, lighting, relightable, ar, 3d gaussian  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: lighting, geometry, ar  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: gaussian splatting, ar, illumination, autonomous driving, geometry, dynamic, lighting, 4d, motion, 3d gaussian  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: face, gaussian splatting, shape reconstruction, shadow, illumination, sparse-view, ar  
- **[JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam](https://arxiv.org/abs/2611.39801v1)**  
  Authors: Guillermo Figueroa-Araneda, Hector Andrade-Loarca, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39801v1.pdf)  
  Keywords: face, gaussian splatting, relightable, ar, light transport  
- **[DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data](https://arxiv.org/abs/2611.39071v1)**  
  Authors: Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39071v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://drivewild3r.github.io)  
  Keywords: gaussian splatting, head, geometry, compact, lighting, ar, 3d gaussian  
- **[Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting](https://arxiv.org/abs/2611.38587v1)**  
  Authors: Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38587v1.pdf)  
  Keywords: face, gaussian splatting, relighting, reflection, lighting, relightable, ar  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: face, neural rendering, semantic, lighting, ar  
- **[Feed-Forward Adaptive Gaussian Splatting for Interactive Medical Volume Rendering](https://arxiv.org/abs/2611.34478v1)**  
  Authors: Zhongpai Gao, Benjamin Planche, Meng Zheng, Anwesa Choudhuri, Chaoyi Zhou, Terrence Chen, Ziyan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34478v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaozhongpai.github.io/renderfmnext)  
  Keywords: face, fast, gaussian splatting, head, medical, lighting, ar  
- **[WildAnySplat: Feed-Forward 3D Gaussian Splatting in the Wild](https://arxiv.org/abs/2611.31023v1)**  
  Authors: Richard Shaw, Arthur Moreau, Athanasios Papaioannou, Thomas Tanay, Zhensong Zhang, Eduardo Pérez-Pellitero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31023v1.pdf)  
  Keywords: fast, gaussian splatting, head, illumination, ar, 3d gaussian  

### SLAM

*Showing the latest 50 out of 67 papers*

- **[PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes](https://arxiv.org/abs/2612.01495v1)**  
  Authors: Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01495v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Lab-of-AI-and-Robotics/PhysMap?style=social)](https://github.com/Lab-of-AI-and-Robotics/PhysMap)  
  Keywords: gaussian splatting, slam, geometry, robotics, tracking, mapping, ar  
- **[Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images](https://arxiv.org/abs/2612.01372v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Koenraad De Bauw, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01372v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d reconstruction, tracking, motion  
- **[PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments](https://arxiv.org/abs/2612.01364v1)**  
  Authors: Fan Guo, Yuhang Lin, Xingyu Zeng, Xinzhu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01364v1.pdf) | [![GitHub](https://img.shields.io/github/stars/guofan98/PersistGS?style=social)](https://github.com/guofan98/PersistGS)  
  Keywords: gaussian splatting, ar, dynamic, mapping, motion, 3d gaussian  
- **[PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement](https://arxiv.org/abs/2612.01184v1)**  
  Authors: Rongjia Yu, Tong Jia, Yizhe Liu, Kunyang Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01184v1.pdf)  
  Keywords: face, gaussian splatting, geometry, 3d reconstruction, efficient, mapping, ar  
- **[USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting](https://arxiv.org/abs/2612.01170v1)**  
  Authors: Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01170v1.pdf)  
  Keywords: gaussian splatting, localization, semantic, mapping, ar, 3d gaussian  
- **[TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks](https://arxiv.org/abs/2612.00210v1)**  
  Authors: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00210v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, ar, vr, geometry, dynamic, compact, tracking, 4d, motion  
- **[Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting](https://arxiv.org/abs/2611.40152v1)**  
  Authors: Huibin Li, Chul Min Yeum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40152v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://matt-v50.github.io/Warp-2DGS)  
  Keywords: face, gaussian splatting, head, nerf, mapping, ar  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: gaussian splatting, high-fidelity, ar, 3d reconstruction, tracking, motion, 3d gaussian  
- **[Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM](https://arxiv.org/abs/2611.37444v1)**  
  Authors: Phuc Nguyen Xuan, Xiem HoangVan, Huu-Hung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37444v1.pdf)  
  Keywords: gaussian splatting, head, ar, slam, geometry, tracking, efficient, motion  
- **[SplatTether: Tightly Coupled Visual-Inertial Localization with 3D Gaussian Splatting Maps via Learned Correspondence Uncertainty](https://arxiv.org/abs/2611.35452v1)**  
  Authors: Taisei Ando, Kenji Koide, Taku Okawara, Mizuho Aoki, Aoki Takanose, Shuji Oishi, Masashi Yokozuka, Atsushi Yamashita  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35452v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, ar, motion  

### Scene Understanding

*Showing the latest 50 out of 86 papers*

- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, relighting, illumination, semantic, geometry, lighting, relightable, ar, 3d gaussian  
- **[KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars](https://arxiv.org/abs/2612.01474v1)**  
  Authors: Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01474v1.pdf)  
  Keywords: face, head, ar, avatar, recognition, 3d gaussian  
- **[OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380v1)**  
  Authors: Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01380v1.pdf)  
  Keywords: gaussian splatting, semantic, geometry, efficient, ar, 3d gaussian  
- **[USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting](https://arxiv.org/abs/2612.01170v1)**  
  Authors: Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01170v1.pdf)  
  Keywords: gaussian splatting, localization, semantic, mapping, ar, 3d gaussian  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v2)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v2.pdf)  
  Keywords: gaussian splatting, ar, semantic, geometry, outdoor, motion, 3d gaussian  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: face, semantic, dynamic, understanding, compression, ar, 3d gaussian  
- **[ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220v1)**  
  Authors: Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36220v1.pdf)  
  Keywords: face, gaussian splatting, segmentation, semantic, nerf, ar, 3d gaussian  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, semantic, geometry, ar  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: gaussian splatting, ar, slam, semantic, geometry, tracking, mapping, motion, 3d gaussian  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: face, neural rendering, semantic, lighting, ar  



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
