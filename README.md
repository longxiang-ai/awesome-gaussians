# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-17 03:52:51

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
- [Acceleration](#acceleration) (97 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (162 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (181 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (34 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (210 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (29 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (174 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (40 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (7 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (53 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (72 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (89 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, survey, gaussian splatting, 3d gaussian, fast, ar, efficient  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: face, survey, gaussian splatting, 3d gaussian, ar, segmentation, geometry  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: face, human, survey, 3d reconstruction, gaussian splatting, medical, 3d gaussian, ar, body  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: survey, 3d gaussian, autonomous driving, ar, head  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: face, survey, ar, gaussian splatting  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: dynamic, survey, gaussian splatting, sparse-view, 3d gaussian, real-time rendering, ar, compression, tracking, mapping, slam, localization  

### Acceleration

*Showing the latest 50 out of 97 papers*

- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, real-time rendering, ar, mapping, geometry  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: dynamic, lighting, neural rendering, real-time rendering, fast, ray tracing, ar  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, autonomous driving, ar, acceleration, high-fidelity  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, survey, gaussian splatting, 3d gaussian, fast, ar, efficient  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, real-time rendering, understanding, efficient, ar, 4d  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: dynamic, face, compact, gaussian splatting, motion, nerf, deformation, fast, ar, 4d, geometry  
- **[From Fitting to Sampling: Fast and Controllable Generative Gaussian Representations for Sparse Cardiac MRI](https://arxiv.org/abs/2612.22206v2)**  
  Authors: Niklas Bubeck, Nil Stolt-Anso, Daniel Rueckert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22206v2.pdf)  
  Keywords: 3d gaussian, fast, ar, compact  
- **[Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes](https://arxiv.org/abs/2612.21437v1)**  
  Authors: Yunqi Gao, Zhanfeng Liao, Jiajun Zhang, Guoqing Zheng, Wei Min, Leyuan Liu, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21437v1.pdf)  
  Keywords: dynamic, compact, gaussian splatting, motion, fast, real-time rendering, efficient, ar, 4d  
- **[Observation-Supported Geometry for Visual Localization with 3D Gaussian Splatting](https://arxiv.org/abs/2612.19778v1)**  
  Authors: Zhaopeng Ma, Yaning Zhang, Wanlong Yu, Yufan Zhang, Pu Wang, Jungang Yang, Longguang Wang, Yingqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19778v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient, efficient rendering, geometry, localization  
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v2)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Yanye Lu, Xiaoguang Han, Chenfanfu Jiang, Hao Zhang, Peter Wonka, Yizhou Yu, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v2.pdf)  
  Keywords: dynamic, autonomous driving, fast, ar, animation, geometry, robotics  

### Applications

*Showing the latest 50 out of 500 papers*

- **[PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation](https://arxiv.org/abs/2612.26339v1)**  
  Authors: Jinrang Jia, Yifeng Shi, Zhenjia Li, Mingwei Xing, Xinliang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26339v1.pdf)  
  Keywords: 3d gaussian, geometry, ar, semantic  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, real-time rendering, ar, mapping, geometry  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: face, lighting, gaussian splatting, relightable, illumination, ar, geometry, relighting  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: dynamic, lighting, neural rendering, real-time rendering, fast, ray tracing, ar  
- **[DeltaTwin-GS for Rate-Constrained Updates to 3D Gaussian Digital Twins](https://arxiv.org/abs/2612.25479v1)**  
  Authors: Jaroslav Venjarski, Gregor Rozinaj, Marek Vančo, Šimon Tibenský  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25479v1.pdf)  
  Keywords: 3d gaussian, ar  
- **[MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.25425v1)**  
  Authors: Yunze Wei, Lily Goli, Alec Jacobson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25425v1.pdf)  
  Keywords: dynamic, compact, motion, ar, efficient, 4d, body  
- **[AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting](https://arxiv.org/abs/2612.25372v1)**  
  Authors: Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25372v1.pdf)  
  Keywords: motion, gaussian splatting, 3d gaussian, ar, mapping  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: face, ar, efficient, lightweight, head, mapping, geometry  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, autonomous driving, ar, acceleration, high-fidelity  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: outdoor, face, nerf, 3d gaussian, ar, geometry  

### Avatar Generation

*Showing the latest 50 out of 162 papers*

- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, real-time rendering, ar, mapping, geometry  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: face, lighting, gaussian splatting, relightable, illumination, ar, geometry, relighting  
- **[MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.25425v1)**  
  Authors: Yunze Wei, Lily Goli, Alec Jacobson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25425v1.pdf)  
  Keywords: dynamic, compact, motion, ar, efficient, 4d, body  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: face, ar, efficient, lightweight, head, mapping, geometry  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: outdoor, face, nerf, 3d gaussian, ar, geometry  
- **[NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation](https://arxiv.org/abs/2612.24126v1)**  
  Authors: Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan, Davide Abati, Daniel Cremers, Amirhossein Habibian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24126v1.pdf)  
  Keywords: 3d gaussian, ar, gaussian splatting, human  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: face, lighting, neural rendering, gaussian splatting, relightable, illumination, ar, light transport, shape reconstruction, geometry, relighting  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: dynamic, face, compact, gaussian splatting, motion, nerf, deformation, fast, ar, 4d, geometry  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: face, gaussian splatting, semantic, nerf, 3d gaussian, illumination, ar  
- **[IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity](https://arxiv.org/abs/2612.20084v1)**  
  Authors: Yu Liu, Bosijin Zhang, Hubert Lim, Xu Liu, Xida Liu, Manni Cui, Zhouhui Lian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20084v1.pdf)  
  Keywords: dynamic, gaussian splatting, ar, geometry, body  

### Dynamic Scene

*Showing the latest 50 out of 181 papers*

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: dynamic, lighting, neural rendering, real-time rendering, fast, ray tracing, ar  
- **[MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.25425v1)**  
  Authors: Yunze Wei, Lily Goli, Alec Jacobson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25425v1.pdf)  
  Keywords: dynamic, compact, motion, ar, efficient, 4d, body  
- **[AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting](https://arxiv.org/abs/2612.25372v1)**  
  Authors: Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25372v1.pdf)  
  Keywords: motion, gaussian splatting, 3d gaussian, ar, mapping  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, autonomous driving, ar, acceleration, high-fidelity  
- **[TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding](https://arxiv.org/abs/2612.23454v1)**  
  Authors: Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23454v1.pdf)  
  Keywords: dynamic, motion, gaussian splatting, 3d gaussian, ar, efficient, compression, lightweight  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: dynamic, compact, motion, gaussian splatting, 3d gaussian, ar, compression, tracking, mapping  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, real-time rendering, understanding, efficient, ar, 4d  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: dynamic, face, compact, gaussian splatting, motion, nerf, deformation, fast, ar, 4d, geometry  
- **[PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering](https://arxiv.org/abs/2612.22300v1)**  
  Authors: Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22300v1.pdf)  
  Keywords: compact, motion, gaussian splatting, ar  
- **[RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626v1)**  
  Authors: Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21626v1.pdf)  
  Keywords: compact, semantic, motion, gaussian splatting, autonomous driving, ar  

### Few-shot

- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, ar, sparse view  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: motion, gaussian splatting, sparse-view, 3d gaussian, ar, sparse view, geometry  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: face, gaussian splatting, sparse-view, ar, sparse view, geometry  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, ar, sparse view  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: face, semantic, sparse-view, ar, segmentation, geometry  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: human, motion, gaussian splatting, 3d gaussian, ar, few-shot, body  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, sparse-view, 3d gaussian, ar, geometry  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: sparse-view, ar, gaussian splatting, segmentation  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: gaussian splatting, nerf, 3d gaussian, sparse-view, ar, efficient, geometry  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: dynamic, motion, gaussian splatting, autonomous driving, ar, lightweight, sparse view, geometry  

### Geometry Reconstruction

*Showing the latest 50 out of 210 papers*

- **[PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation](https://arxiv.org/abs/2612.26339v1)**  
  Authors: Jinrang Jia, Yifeng Shi, Zhenjia Li, Mingwei Xing, Xinliang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26339v1.pdf)  
  Keywords: 3d gaussian, geometry, ar, semantic  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, real-time rendering, ar, mapping, geometry  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: face, lighting, gaussian splatting, relightable, illumination, ar, geometry, relighting  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: face, ar, efficient, lightweight, head, mapping, geometry  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: outdoor, face, nerf, 3d gaussian, ar, geometry  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: face, lighting, neural rendering, gaussian splatting, relightable, illumination, ar, light transport, shape reconstruction, geometry, relighting  
- **[PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views](https://arxiv.org/abs/2612.23577v1)**  
  Authors: Yibin Zhao, Yihan Pan, Wenli Yang, Jun Nan, Jianjun Yi, Fei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23577v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, ar, geometry  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, ar, sparse view  
- **[HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining](https://arxiv.org/abs/2612.22742v1)**  
  Authors: Yuhan Chen, Wenxuan Yu, Kunyang Huang, Guofa Li, Wenbo Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22742v1.pdf)  
  Keywords: geometry, ar, gaussian splatting  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: dynamic, face, compact, gaussian splatting, motion, nerf, deformation, fast, ar, 4d, geometry  

### Large Scene

- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: outdoor, face, nerf, 3d gaussian, ar, geometry  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, survey, gaussian splatting, 3d gaussian, fast, ar, efficient  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: outdoor, vr, gaussian splatting, 3d gaussian, ar, tracking, mapping, high-fidelity, geometry, slam  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: dynamic, outdoor, gaussian splatting, real-time rendering, ar, head, high-fidelity  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: face, gaussian splatting, urban scene, 3d gaussian, ar, geometry  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: outdoor, semantic, 3d reconstruction, understanding, segmentation, ar, geometry  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: outdoor, face, gaussian splatting, 3d gaussian, ar, geometry  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: dynamic, lighting, face, gaussian splatting, semantic, 3d gaussian, urban scene, ar, segmentation  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: large scene, semantic, gaussian splatting, understanding, efficient, ar, compression  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: outdoor, human, motion, gaussian splatting, 3d gaussian, ar, geometry  

### Model Compression

*Showing the latest 50 out of 174 papers*

- **[MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.25425v1)**  
  Authors: Yunze Wei, Lily Goli, Alec Jacobson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25425v1.pdf)  
  Keywords: dynamic, compact, motion, ar, efficient, 4d, body  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: face, ar, efficient, lightweight, head, mapping, geometry  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: large scene, survey, gaussian splatting, 3d gaussian, fast, ar, efficient  
- **[TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding](https://arxiv.org/abs/2612.23454v1)**  
  Authors: Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23454v1.pdf)  
  Keywords: dynamic, motion, gaussian splatting, 3d gaussian, ar, efficient, compression, lightweight  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: dynamic, compact, motion, gaussian splatting, 3d gaussian, ar, compression, tracking, mapping  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, real-time rendering, understanding, efficient, ar, 4d  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: dynamic, face, compact, gaussian splatting, motion, nerf, deformation, fast, ar, 4d, geometry  
- **[PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering](https://arxiv.org/abs/2612.22300v1)**  
  Authors: Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22300v1.pdf)  
  Keywords: compact, motion, gaussian splatting, ar  
- **[From Fitting to Sampling: Fast and Controllable Generative Gaussian Representations for Sparse Cardiac MRI](https://arxiv.org/abs/2612.22206v2)**  
  Authors: Niklas Bubeck, Nil Stolt-Anso, Daniel Rueckert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22206v2.pdf)  
  Keywords: 3d gaussian, fast, ar, compact  
- **[GSIP-QA: Gaussian Structural Information Perception for No-Reference 3D Gaussian Splatting Quality Assessment](https://arxiv.org/abs/2612.21627v1)**  
  Authors: Ruijie Sun, Jian Xiong, Mingkai Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21627v1.pdf)  
  Keywords: compact, gaussian splatting, 3d gaussian, ar, geometry  

### Quality Enhancement

- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, autonomous driving, ar, acceleration, high-fidelity  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: dynamic, gaussian splatting, motion, 3d gaussian, relightable, ar, high-fidelity  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, ar, high-fidelity, geometry  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: dynamic, motion, gaussian splatting, autonomous driving, ar, high-fidelity  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v3)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v3.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: face, gaussian splatting, ar, high-fidelity, geometry  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: dynamic, compact, 3d gaussian, ar, efficient, segmentation, 4d, vr, high-fidelity, geometry  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: 3d reconstruction, gaussian splatting, 3d gaussian, real-time rendering, ar, lightweight, high-fidelity  
- **[DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2612.12538v1)**  
  Authors: Boyu He, Yunfan Ye, Xichen Tan, Zhiping Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12538v1.pdf)  
  Keywords: gaussian splatting, semantic, nerf, 3d gaussian, ar, efficient, high-fidelity, geometry  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: outdoor, vr, gaussian splatting, 3d gaussian, ar, tracking, mapping, high-fidelity, geometry, slam  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: dynamic, outdoor, gaussian splatting, real-time rendering, ar, head, high-fidelity  

### Ray Tracing

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: dynamic, lighting, neural rendering, real-time rendering, fast, ray tracing, ar  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: 3d reconstruction, 3d gaussian, ray tracing, ar, geometry  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar, ray tracing  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: lighting, path tracing, illumination, fast, ar, efficient, light transport, animation, lightweight, global illumination, relighting  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ar, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: lighting, path tracing, gaussian splatting, 3d gaussian, shadow, reflection, ar  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, fast, ray tracing, ar, head  

### Relighting

*Showing the latest 50 out of 53 papers*

- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: face, lighting, gaussian splatting, relightable, illumination, ar, geometry, relighting  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: dynamic, lighting, neural rendering, real-time rendering, fast, ray tracing, ar  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: face, lighting, neural rendering, gaussian splatting, relightable, illumination, ar, light transport, shape reconstruction, geometry, relighting  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: face, gaussian splatting, semantic, nerf, 3d gaussian, illumination, ar  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: face, gaussian splatting, deformation, semantic, relightable, illumination, ar, segmentation, tracking  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: dynamic, gaussian splatting, motion, 3d gaussian, relightable, ar, high-fidelity  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: face, 3d gaussian, illumination, shadow, fast, ar, mapping  
- **[AGT: Amodal 4D Reconstruction from Obstructed Driving Videos](https://arxiv.org/abs/2612.12136v1)**  
  Authors: Bodong Bi, Nuo Chen, Hongyu Xu, Xiaoqiang Kong, Baoru Huang, Anh Nguyen, Yang Zhou, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12136v1.pdf)  
  Keywords: gaussian splatting, reflection, autonomous driving, ar, 4d  
- **[OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling](https://arxiv.org/abs/2612.10359v1)**  
  Authors: Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10359v1.pdf)  
  Keywords: 3d gaussian, ar, lighting  
- **[PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790v3)**  
  Authors: Ke Luo, Wei Zhai, Yang Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08790v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://fateaxs.github.io/PhotoKoopman-ODE)  
  Keywords: dynamic, gaussian splatting, motion, nerf, 3d gaussian, reflection, deformation, fast, ar, lightweight, 4d, vr  

### SLAM

*Showing the latest 50 out of 72 papers*

- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, real-time rendering, ar, mapping, geometry  
- **[AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting](https://arxiv.org/abs/2612.25372v1)**  
  Authors: Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25372v1.pdf)  
  Keywords: motion, gaussian splatting, 3d gaussian, ar, mapping  
- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: face, ar, efficient, lightweight, head, mapping, geometry  
- **[RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation](https://arxiv.org/abs/2612.24555v1)**  
  Authors: Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24555v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, tracking, mapping  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: dynamic, compact, motion, gaussian splatting, 3d gaussian, ar, compression, tracking, mapping  
- **[Observation-Supported Geometry for Visual Localization with 3D Gaussian Splatting](https://arxiv.org/abs/2612.19778v1)**  
  Authors: Zhaopeng Ma, Yaning Zhang, Wanlong Yu, Yufan Zhang, Pu Wang, Jungang Yang, Longguang Wang, Yingqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19778v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient, efficient rendering, geometry, localization  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: face, gaussian splatting, deformation, semantic, relightable, illumination, ar, segmentation, tracking  
- **[Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting](https://arxiv.org/abs/2612.18122v2)**  
  Authors: Kaimin Liao, Luchao Wang, Jing Feng, Zhe Wang, Wei Lin, Yaohua Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18122v2.pdf)  
  Keywords: tracking, ar, gaussian splatting  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: face, 3d gaussian, illumination, shadow, fast, ar, mapping  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: face, semantic, gaussian splatting, 3d gaussian, ar, mapping  

### Scene Understanding

*Showing the latest 50 out of 89 papers*

- **[PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation](https://arxiv.org/abs/2612.26339v1)**  
  Authors: Jinrang Jia, Yifeng Shi, Zhenjia Li, Mingwei Xing, Xinliang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26339v1.pdf)  
  Keywords: 3d gaussian, geometry, ar, semantic  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d gaussian, real-time rendering, understanding, efficient, ar, 4d  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: face, gaussian splatting, semantic, nerf, 3d gaussian, illumination, ar  
- **[RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626v1)**  
  Authors: Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21626v1.pdf)  
  Keywords: compact, semantic, motion, gaussian splatting, autonomous driving, ar  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: face, gaussian splatting, deformation, semantic, relightable, illumination, ar, segmentation, tracking  
- **[Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction](https://arxiv.org/abs/2612.17945v1)**  
  Authors: Wentao Sun, Yiping Chen, Jingxiang Li, Lingfei Ma, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17945v1.pdf)  
  Keywords: 3d gaussian, ar, semantic, segmentation  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, understanding, efficient, ar, lightweight, geometry  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: dynamic, semantic, gaussian splatting, deformation, ar, 4d  
- **[Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](https://arxiv.org/abs/2612.15166v1)**  
  Authors: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15166v1.pdf)  
  Keywords: semantic, ar, understanding, segmentation, head  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: face, semantic, gaussian splatting, 3d gaussian, ar, mapping  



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
