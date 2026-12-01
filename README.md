# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-01 12:57:45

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
- [Acceleration](#acceleration) (93 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (167 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (174 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (31 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (206 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (29 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (184 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (46 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (51 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (67 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (83 papers) - Papers about scene understanding and semantic analysis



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
  Keywords: body, face, ar, gaussian splatting, 3d gaussian, 3d reconstruction, medical, human, survey  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: ar, 3d gaussian, autonomous driving, head, survey  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: survey, face, ar, gaussian splatting  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, tracking, localization, slam, sparse-view, real-time rendering, survey, compression, mapping  
- **[OpenFlyScan: A Quality-Guided Aerial Reconstruction System for Consumer Drones](https://arxiv.org/abs/2609.24253v1)**  
  Authors: Zhongrui You, Zhen Li, Junli Liu, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2609.24253v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://openflyscan.github.io)  
  Keywords: face, ar, gaussian splatting, high-fidelity, 3d gaussian, survey  
- **[Quality Assessment of 3D Gaussian Splatting: Distortions, Benchmarks, and Open Challenges](https://arxiv.org/abs/2609.23027v1)**  
  Authors: Shuai Liu, Binqiang Liu, Qingyu Mao, Jiacong Chen, Yongsheng Liang, Youneng Bao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2609.23027v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, survey, compression  

### Acceleration

*Showing the latest 50 out of 93 papers*

- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: ar, fast, gaussian splatting, sparse-view  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, ray tracing  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: ar, gaussian splatting, sparse view, 3d gaussian, fast, motion, compact  
- **[ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215v1)**  
  Authors: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39215v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, robotics, fast, motion, efficient  
- **[SimpleTet - A Simple Tetrahedral Mesh Representation for Novel View Synthesis](https://arxiv.org/abs/2611.39165v1)**  
  Authors: Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39165v1.pdf)  
  Keywords: nerf, ar, 3d gaussian, efficient, efficient rendering  
- **[SHrank: A Memory-Efficient Optimizer for Spherical Harmonics in 3D Gaussian Splatting](https://arxiv.org/abs/2611.38391v1)**  
  Authors: Rahul Goel, Ahmed H. Mahmoud, Jonathan Ragan-Kelley, Frédo Durand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38391v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, head, efficient  
- **[4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids](https://arxiv.org/abs/2611.37956v1)**  
  Authors: Florian Hahlbohm, Linus Franke, Vladislav Golyanik, Martin Eisemann, Marcus Magnor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37956v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, fast, motion, efficient, 4d  
- **[Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes](https://arxiv.org/abs/2611.37103v1)**  
  Authors: Siying Li, Yuhang Chen, An Xie, Yujia Zhao, Yuanbiao Cao, Ying Ni, Jie Sun, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37103v1.pdf) | [![GitHub](https://img.shields.io/github/stars/siyingli99/EvRoot?style=social)](https://github.com/siyingli99/EvRoot)  
  Keywords: dynamic, ar, 3d gaussian, autonomous driving, fast, vr  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: nerf, dynamic, ar, gaussian splatting, 3d gaussian, fast, efficient, sparse-view  
- **[A Mesh for Every Moment](https://arxiv.org/abs/2611.34939v1)**  
  Authors: Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34939v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://memo-4d.github.io)  
  Keywords: face, dynamic, ar, gaussian splatting, fast, motion, geometry, 4d  

### Applications

*Showing the latest 50 out of 500 papers*

- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: ar, fast, gaussian splatting, sparse-view  
- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, motion, geometry, semantic  
- **[Foresight: Post-hoc Predictive Uncertainty for Dynamic Gaussian Splatting at Novel Views and Times](https://arxiv.org/abs/2611.41353v1)**  
  Authors: Chamuditha Jayanga Galappaththige, Peter Stehr, Thomas Gottwald, Edgar Heinert, Niko Suenderhauf, Matthias Rottmann, Dimity Miller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41353v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: ar, lighting, geometry  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, illumination, 3d gaussian, autonomous driving, lighting, motion, geometry, 4d  
- **[Short Paper: Rendering the Field, Obeying the Physics: Scene-Aware 3D Gaussian Splatting for Wireless Radiation Fields](https://arxiv.org/abs/2611.40706v1)**  
  Authors: Jingzhou Shen, Xuyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40706v1.pdf)  
  Keywords: ar, geometry, gaussian splatting, 3d gaussian  
- **[EZCAM: Data, Benchmark, and Policy for Embodied Photography](https://arxiv.org/abs/2611.40699v1)**  
  Authors: Guanzhou Lan, Xukun Qin, Pingrui Zhang, Yuqi Yang, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40699v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, motion, human  
- **[CASSI-GS: Explicit Gaussian Splatting for Unsupervised Spectral Snapshot Compressive Imaging](https://arxiv.org/abs/2611.40615v1)**  
  Authors: Yutaro Iwamoto, Xian-Hua Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40615v1.pdf)  
  Keywords: ar, gaussian splatting  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, geometry, ar, efficient  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, ray tracing  

### Avatar Generation

*Showing the latest 50 out of 167 papers*

- **[EZCAM: Data, Benchmark, and Policy for Embodied Photography](https://arxiv.org/abs/2611.40699v1)**  
  Authors: Guanzhou Lan, Xukun Qin, Pingrui Zhang, Yuqi Yang, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40699v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, motion, human  
- **[Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting](https://arxiv.org/abs/2611.40152v1)**  
  Authors: Huibin Li, Chul Min Yeum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40152v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://matt-v50.github.io/Warp-2DGS)  
  Keywords: nerf, face, ar, gaussian splatting, head, mapping  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: face, ar, gaussian splatting, illumination, shape reconstruction, sparse-view, shadow  
- **[JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam](https://arxiv.org/abs/2611.39801v1)**  
  Authors: Guillermo Figueroa-Araneda, Hector Andrade-Loarca, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39801v1.pdf)  
  Keywords: face, ar, gaussian splatting, relightable, light transport  
- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: face, ar, gaussian splatting, high-fidelity, geometry  
- **[RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes](https://arxiv.org/abs/2611.39573v1)**  
  Authors: Yizhao Han, Xuan Yang, Kai Liu, Yifei Tong, Tianxing Shi, Ziyang Huang, Hao Zhu, Xiao-Xiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39573v1.pdf)  
  Keywords: face, dynamic, ar, motion, human, geometry, 4d  
- **[From Pair to Scene: Free-View Infrared-Visible Fusion from Misaligned RGB-IR Observations](https://arxiv.org/abs/2611.39262v1)**  
  Authors: Shengjie Hu, Xiaogang Zhang, Hua Chen, Zhengzhao Pan, Xiaoyu Zhu, Jiuye Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39262v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PopC4N/FreeIVF-3D?style=social)](https://github.com/PopC4N/FreeIVF-3D)  
  Keywords: face, geometry, ar, 3d gaussian  
- **[DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data](https://arxiv.org/abs/2611.39071v1)**  
  Authors: Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39071v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://drivewild3r.github.io)  
  Keywords: ar, gaussian splatting, 3d gaussian, lighting, head, geometry, compact  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: lightweight, body, dynamic, ar, gaussian splatting, high-fidelity, 3d gaussian, autonomous driving  
- **[Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting](https://arxiv.org/abs/2611.38587v1)**  
  Authors: Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38587v1.pdf)  
  Keywords: face, relighting, gaussian splatting, ar, lighting, relightable, reflection  

### Dynamic Scene

*Showing the latest 50 out of 174 papers*

- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, motion, geometry, semantic  
- **[Foresight: Post-hoc Predictive Uncertainty for Dynamic Gaussian Splatting at Novel Views and Times](https://arxiv.org/abs/2611.41353v1)**  
  Authors: Chamuditha Jayanga Galappaththige, Peter Stehr, Thomas Gottwald, Edgar Heinert, Niko Suenderhauf, Matthias Rottmann, Dimity Miller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41353v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, illumination, 3d gaussian, autonomous driving, lighting, motion, geometry, 4d  
- **[EZCAM: Data, Benchmark, and Policy for Embodied Photography](https://arxiv.org/abs/2611.40699v1)**  
  Authors: Guanzhou Lan, Xukun Qin, Pingrui Zhang, Yuqi Yang, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40699v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, motion, human  
- **[RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes](https://arxiv.org/abs/2611.39573v1)**  
  Authors: Yizhao Han, Xuan Yang, Kai Liu, Yifei Tong, Tianxing Shi, Ziyang Huang, Hao Zhu, Xiao-Xiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39573v1.pdf)  
  Keywords: face, dynamic, ar, motion, human, geometry, 4d  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: ar, gaussian splatting, sparse view, 3d gaussian, fast, motion, compact  
- **[AoGS: A Freshness Metric for Wireless View Scheduling in Dynamic 3D Gaussian Splatting](https://arxiv.org/abs/2611.39267v1)**  
  Authors: Xu Yang, Branka Vucetic, Yonghui Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39267v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, efficient, compact  
- **[ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215v1)**  
  Authors: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39215v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, robotics, fast, motion, efficient  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: ar, gaussian splatting, high-fidelity, 3d gaussian, 3d reconstruction, motion, tracking  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: lightweight, body, dynamic, ar, gaussian splatting, high-fidelity, 3d gaussian, autonomous driving  

### Few-shot

- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41893v1.pdf)  
  Keywords: ar, fast, gaussian splatting, sparse-view  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: face, ar, gaussian splatting, illumination, shape reconstruction, sparse-view, shadow  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: ar, gaussian splatting, sparse view, 3d gaussian, fast, motion, compact  
- **[Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models](https://arxiv.org/abs/2611.38785v1)**  
  Authors: Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38785v1.pdf)  
  Keywords: ar, sparse view, gaussian splatting, 3d gaussian, 3d reconstruction  
- **[Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment](https://arxiv.org/abs/2611.35796v1)**  
  Authors: Genyuan Zhang, Xin Lin, Wenqi Huang, Zihao Wang, Fenglin Liu, Hongwei Bran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35796v1.pdf)  
  Keywords: ar, geometry, gaussian splatting, sparse-view  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: nerf, dynamic, ar, gaussian splatting, 3d gaussian, fast, efficient, sparse-view  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: face, ar, gaussian splatting, outdoor, efficient, geometry, sparse-view  
- **[OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction](https://arxiv.org/abs/2611.34155v1)**  
  Authors: Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34155v1.pdf)  
  Keywords: ar, gaussian splatting, 3d reconstruction, efficient, sparse-view  
- **[SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training](https://arxiv.org/abs/2611.33796v1)**  
  Authors: Ryosuke Watanabe, Tomoaki Konno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33796v1.pdf)  
  Keywords: face, dynamic, ar, gaussian splatting, 3d gaussian, fast, efficient, sparse-view, compact  
- **[Enhancing Sparse-View Gaussian Splatting with Feed-Forward Priors via Spectral Fusion and Distillation](https://arxiv.org/abs/2611.31428v1)**  
  Authors: Weikai Lin, Jun Dai, Sheng Zhao, Junjie Zhao, Yuhao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31428v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://linwk20.github.io/spectral-fusion-gs)  
  Keywords: ar, sparse-view, gaussian splatting  

### Geometry Reconstruction

*Showing the latest 50 out of 206 papers*

- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, motion, geometry, semantic  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: ar, lighting, geometry  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, illumination, 3d gaussian, autonomous driving, lighting, motion, geometry, 4d  
- **[Short Paper: Rendering the Field, Obeying the Physics: Scene-Aware 3D Gaussian Splatting for Wireless Radiation Fields](https://arxiv.org/abs/2611.40706v1)**  
  Authors: Jingzhou Shen, Xuyu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40706v1.pdf)  
  Keywords: ar, geometry, gaussian splatting, 3d gaussian  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, geometry, ar, efficient  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: face, ar, gaussian splatting, illumination, shape reconstruction, sparse-view, shadow  
- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: face, ar, gaussian splatting, high-fidelity, geometry  
- **[RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes](https://arxiv.org/abs/2611.39573v1)**  
  Authors: Yizhao Han, Xuan Yang, Kai Liu, Yifei Tong, Tianxing Shi, Ziyang Huang, Hao Zhu, Xiao-Xiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39573v1.pdf)  
  Keywords: face, dynamic, ar, motion, human, geometry, 4d  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: ar, high-fidelity, 3d gaussian, outdoor, 3d reconstruction  
- **[From Pair to Scene: Free-View Infrared-Visible Fusion from Misaligned RGB-IR Observations](https://arxiv.org/abs/2611.39262v1)**  
  Authors: Shengjie Hu, Xiaogang Zhang, Hua Chen, Zhengzhao Pan, Xiaoyu Zhu, Jiuye Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39262v1.pdf) | [![GitHub](https://img.shields.io/github/stars/PopC4N/FreeIVF-3D?style=social)](https://github.com/PopC4N/FreeIVF-3D)  
  Keywords: face, geometry, ar, 3d gaussian  

### Large Scene

- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, motion, geometry, semantic  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: ar, high-fidelity, 3d gaussian, outdoor, 3d reconstruction  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: face, ar, gaussian splatting, outdoor, efficient, geometry, sparse-view  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, localization, semantic  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: ar, outdoor, fast, slam, mapping  
- **[Completion-Aware Compression for Progressive 3D Gaussian Splatting](https://arxiv.org/abs/2611.32628v1)**  
  Authors: Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32628v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, 3d reconstruction, large scene, compression, compact  
- **[Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs](https://arxiv.org/abs/2611.12319v1)**  
  Authors: Junha Ryu, Hoi-Jun Yoo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.12319v1.pdf)  
  Keywords: lightweight, ar, gaussian splatting, 3d gaussian, autonomous driving, urban scene, real-time rendering  
- **[PLS-GS: Probabilistic Lidar Scaffolds for Compact, Surface-Aligned Gaussian Splatting](https://arxiv.org/abs/2611.10699v1)**  
  Authors: Krishnan Harikumar, Alejandro Fontan, Thierry Peynot, Emili Hernández, Niko Sünderhauf  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.10699v1.pdf) | [![GitHub](https://img.shields.io/github/stars/k-harikumar/PLS-GS?style=social)](https://github.com/k-harikumar/PLS-GS)  
  Keywords: face, ar, gaussian splatting, 3d gaussian, robotics, outdoor, fast, compact, mapping  
- **[IGSW: Multi-Weather Urban Scene Reconstruction with Intrinsic-Decoupled Gaussian Splatting](https://arxiv.org/abs/2611.04374v1)**  
  Authors: Zhongquan Wang, Long Cao, Peijia Xie, Senlei Ma, Jie Li, Guofa Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.04374v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://akaxi6.github.io/IGSW)  
  Keywords: dynamic, ar, gaussian splatting, high-fidelity, illumination, autonomous driving, urban scene, 4d, semantic  
- **[DomeGS: Perceptually Consistent Background Completion for Unbounded 3D Gaussian Splatting in Virtual Reality](https://arxiv.org/abs/2610.37172v1)**  
  Authors: Anastasiya Pechko, Agata Szymańska, Piotr Borycki, Joanna Szelewska, Michał Mnich, Sławomir Tadeja, Przemysław Spurek  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37172v1.pdf)  
  Keywords: ar, gaussian splatting, high-fidelity, 3d gaussian, outdoor, vr, geometry  

### Model Compression

*Showing the latest 50 out of 184 papers*

- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, geometry, ar, efficient  
- **[PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362v1)**  
  Authors: Seokhyun Youn, Weeyoung Kwon, Junho Kim, Jihyong Oh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39362v1.pdf)  
  Keywords: ar, gaussian splatting, sparse view, 3d gaussian, fast, motion, compact  
- **[AoGS: A Freshness Metric for Wireless View Scheduling in Dynamic 3D Gaussian Splatting](https://arxiv.org/abs/2611.39267v1)**  
  Authors: Xu Yang, Branka Vucetic, Yonghui Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39267v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, efficient, compact  
- **[ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215v1)**  
  Authors: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39215v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, robotics, fast, motion, efficient  
- **[SimpleTet - A Simple Tetrahedral Mesh Representation for Novel View Synthesis](https://arxiv.org/abs/2611.39165v1)**  
  Authors: Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39165v1.pdf)  
  Keywords: nerf, ar, 3d gaussian, efficient, efficient rendering  
- **[DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data](https://arxiv.org/abs/2611.39071v1)**  
  Authors: Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39071v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://drivewild3r.github.io)  
  Keywords: ar, gaussian splatting, 3d gaussian, lighting, head, geometry, compact  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: lightweight, body, dynamic, ar, gaussian splatting, high-fidelity, 3d gaussian, autonomous driving  
- **[SHrank: A Memory-Efficient Optimizer for Spherical Harmonics in 3D Gaussian Splatting](https://arxiv.org/abs/2611.38391v1)**  
  Authors: Rahul Goel, Ahmed H. Mahmoud, Jonathan Ragan-Kelley, Frédo Durand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38391v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, head, efficient  
- **[4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids](https://arxiv.org/abs/2611.37956v1)**  
  Authors: Florian Hahlbohm, Linus Franke, Vladislav Golyanik, Martin Eisemann, Marcus Magnor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37956v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, fast, motion, efficient, 4d  
- **[Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM](https://arxiv.org/abs/2611.37444v1)**  
  Authors: Phuc Nguyen Xuan, Xiem HoangVan, Huu-Hung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37444v1.pdf)  
  Keywords: ar, gaussian splatting, motion, tracking, head, efficient, slam, geometry  

### Quality Enhancement

- **[TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction](https://arxiv.org/abs/2611.39665v1)**  
  Authors: Tengkai Wang, Daochang Liu, Saeed Anwar, Ajmal Saeed Mian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39665v1.pdf)  
  Keywords: face, ar, gaussian splatting, high-fidelity, geometry  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: ar, high-fidelity, 3d gaussian, outdoor, 3d reconstruction  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: ar, gaussian splatting, high-fidelity, 3d gaussian, 3d reconstruction, motion, tracking  
- **[Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians](https://arxiv.org/abs/2611.38675v1)**  
  Authors: Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38675v1.pdf)  
  Keywords: lightweight, body, dynamic, ar, gaussian splatting, high-fidelity, 3d gaussian, autonomous driving  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, high-fidelity, 3d gaussian, autonomous driving  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: ar, gaussian splatting, high-fidelity, geometry, semantic  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: face, ar, high-fidelity, 3d gaussian, geometry  
- **[Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction](https://arxiv.org/abs/2611.33824v1)**  
  Authors: Di Wu, Jeeeun Kim, Shu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33824v1.pdf)  
  Keywords: face, dynamic, ar, gaussian splatting, high-fidelity, motion  
- **[SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting](https://arxiv.org/abs/2611.28636v1)**  
  Authors: Yingying Shi, Zhong Zhou, Bin Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28636v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, high-fidelity, efficient, semantic  
- **[DOOM-GS: Dynamic Out-of-core Optimization for Massive Gaussian Splatting](https://arxiv.org/abs/2611.22805v1)**  
  Authors: Doğa Yılmaz, Jialin Zhu, Binglun Wang, He Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22805v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, fast, high quality  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, ray tracing  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: path tracing, lightweight, relighting, ar, illumination, fast, lighting, efficient, light transport, animation, global illumination  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: path tracing, ar, gaussian splatting, 3d gaussian, lighting, reflection, shadow  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, fast, head, ray tracing  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, lighting, efficient, head, ray tracing  

### Relighting

*Showing the latest 50 out of 51 papers*

- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: ar, lighting, geometry  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, illumination, 3d gaussian, autonomous driving, lighting, motion, geometry, 4d  
- **[PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction](https://arxiv.org/abs/2611.39885v1)**  
  Authors: Xin-Yu Xiao, Fei He, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39885v1.pdf)  
  Keywords: face, ar, gaussian splatting, illumination, shape reconstruction, sparse-view, shadow  
- **[JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam](https://arxiv.org/abs/2611.39801v1)**  
  Authors: Guillermo Figueroa-Araneda, Hector Andrade-Loarca, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39801v1.pdf)  
  Keywords: face, ar, gaussian splatting, relightable, light transport  
- **[DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data](https://arxiv.org/abs/2611.39071v1)**  
  Authors: Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39071v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://drivewild3r.github.io)  
  Keywords: ar, gaussian splatting, 3d gaussian, lighting, head, geometry, compact  
- **[Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting](https://arxiv.org/abs/2611.38587v1)**  
  Authors: Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38587v1.pdf)  
  Keywords: face, relighting, gaussian splatting, ar, lighting, relightable, reflection  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: face, ar, lighting, neural rendering, semantic  
- **[Feed-Forward Adaptive Gaussian Splatting for Interactive Medical Volume Rendering](https://arxiv.org/abs/2611.34478v1)**  
  Authors: Zhongpai Gao, Benjamin Planche, Meng Zheng, Anwesa Choudhuri, Chaoyi Zhou, Terrence Chen, Ziyan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34478v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaozhongpai.github.io/renderfmnext)  
  Keywords: face, ar, gaussian splatting, lighting, fast, medical, head  
- **[WildAnySplat: Feed-Forward 3D Gaussian Splatting in the Wild](https://arxiv.org/abs/2611.31023v1)**  
  Authors: Richard Shaw, Arthur Moreau, Athanasios Papaioannou, Thomas Tanay, Zhensong Zhang, Eduardo Pérez-Pellitero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31023v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, illumination, fast, head  
- **[NNS-GS: Non-Local Neural Scattering for Relightable Gaussian Splatting](https://arxiv.org/abs/2611.30351v1)**  
  Authors: Shiyu Liang, Yang Gao, Lili Wang, Aimin Hao, Beibei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30351v1.pdf)  
  Keywords: face, ar, gaussian splatting, illumination, lighting, relightable, geometry, reflection, shadow  

### SLAM

*Showing the latest 50 out of 67 papers*

- **[Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting](https://arxiv.org/abs/2611.40152v1)**  
  Authors: Huibin Li, Chul Min Yeum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40152v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://matt-v50.github.io/Warp-2DGS)  
  Keywords: nerf, face, ar, gaussian splatting, head, mapping  
- **[Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting](https://arxiv.org/abs/2611.39035v1)**  
  Authors: Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39035v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://narcissusex.github.io/AssemblyGS)  
  Keywords: ar, gaussian splatting, high-fidelity, 3d gaussian, 3d reconstruction, motion, tracking  
- **[Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM](https://arxiv.org/abs/2611.37444v1)**  
  Authors: Phuc Nguyen Xuan, Xiem HoangVan, Huu-Hung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37444v1.pdf)  
  Keywords: ar, gaussian splatting, motion, tracking, head, efficient, slam, geometry  
- **[SplatTether: Tightly Coupled Visual-Inertial Localization with 3D Gaussian Splatting Maps via Learned Correspondence Uncertainty](https://arxiv.org/abs/2611.35452v1)**  
  Authors: Taisei Ando, Kenji Koide, Taku Okawara, Mizuho Aoki, Aoki Takanose, Shuji Oishi, Masashi Yokozuka, Atsushi Yamashita  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35452v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, motion, localization  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, motion, tracking, slam, geometry, semantic, mapping  
- **[MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References](https://arxiv.org/abs/2611.34932v1)**  
  Authors: Michael Baumgartner, Dario Mylonopoulos, Sammy Christen, Markus Gross, Moritz Bacher  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34932v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, 3d gaussian, motion, localization  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, localization, semantic  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: ar, outdoor, fast, slam, mapping  
- **[GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM](https://arxiv.org/abs/2611.32335v2)**  
  Authors: Weicong Zhang, Yuan Huang, Yu Zheng, Lin Chenxiao, Yingying Li, Lilong Fan, Liangdong Zhuang, Yufan Chen, Ruiping Liu, Junwei Zheng, Jiaming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32335v2.pdf)  
  Keywords: face, dynamic, ar, gaussian splatting, tracking, slam, geometry, mapping  
- **[View Management with Gaussian Placement and Opacity Regularization for Online 3DGS](https://arxiv.org/abs/2611.32025v1)**  
  Authors: Dong Hwi Kim, Park Sangwon, Chaehyeon Song, Ayoung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32025v1.pdf)  
  Keywords: face, ar, gaussian splatting, 3d gaussian, localization, slam, geometry, mapping  

### Scene Understanding

*Showing the latest 50 out of 83 papers*

- **[Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729v1)**  
  Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41729v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, motion, geometry, semantic  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: face, dynamic, understanding, ar, 3d gaussian, compression, semantic  
- **[ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220v1)**  
  Authors: Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36220v1.pdf)  
  Keywords: nerf, face, ar, gaussian splatting, 3d gaussian, segmentation, semantic  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: ar, gaussian splatting, high-fidelity, geometry, semantic  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, motion, tracking, slam, geometry, semantic, mapping  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: face, ar, lighting, neural rendering, semantic  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: ar, gaussian splatting, 3d gaussian, outdoor, localization, semantic  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: 3d reconstruction, motion, ar, segmentation  
- **[Tornado4D: Physics-Guided 4D Gaussian Reconstruction of a Laboratory Tornado from Sparse One-Sided Videos](https://arxiv.org/abs/2611.31435v1)**  
  Authors: Yucheng Zhu, Maria J. Molina, Christopher Metzler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31435v1.pdf)  
  Keywords: understanding, ar, 3d reconstruction, motion, geometry, 4d  
- **[SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting](https://arxiv.org/abs/2611.28636v1)**  
  Authors: Yingying Shi, Zhong Zhou, Bin Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28636v1.pdf)  
  Keywords: dynamic, ar, gaussian splatting, high-fidelity, efficient, semantic  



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
