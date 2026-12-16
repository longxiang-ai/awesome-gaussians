# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-16 10:36:59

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
- [Acceleration](#acceleration) (96 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (163 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (183 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (35 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (210 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (30 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (174 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (43 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (51 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (72 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (91 papers) - Papers about scene understanding and semantic analysis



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
  Keywords: fast, large scene, efficient, gaussian splatting, 3d gaussian, ar, survey  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: segmentation, geometry, face, gaussian splatting, 3d gaussian, ar, survey  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: face, medical, gaussian splatting, 3d reconstruction, ar, human, 3d gaussian, body, survey  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: survey, autonomous driving, 3d gaussian, ar, head  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: face, gaussian splatting, ar, survey  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: slam, gaussian splatting, ar, mapping, sparse-view, 3d gaussian, localization, compression, real-time rendering, tracking, dynamic, survey  

### Acceleration

*Showing the latest 50 out of 96 papers*

- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: high-fidelity, autonomous driving, gaussian splatting, 3d gaussian, ar, acceleration, dynamic  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: fast, large scene, efficient, gaussian splatting, 3d gaussian, ar, survey  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: understanding, 4d, efficient, gaussian splatting, 3d gaussian, ar, real-time rendering, dynamic  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: motion, fast, geometry, face, 4d, nerf, gaussian splatting, compact, ar, deformation, dynamic  
- **[From Fitting to Sampling: Fast and Controllable Generative Gaussian Representations for Sparse Cardiac MRI](https://arxiv.org/abs/2612.22206v2)**  
  Authors: Niklas Bubeck, Nil Stolt-Anso, Daniel Rueckert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22206v2.pdf)  
  Keywords: compact, fast, 3d gaussian, ar  
- **[Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes](https://arxiv.org/abs/2612.21437v1)**  
  Authors: Yunqi Gao, Zhanfeng Liao, Jiajun Zhang, Guoqing Zheng, Wei Min, Leyuan Liu, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21437v1.pdf)  
  Keywords: motion, fast, 4d, efficient, gaussian splatting, compact, ar, real-time rendering, dynamic  
- **[Observation-Supported Geometry for Visual Localization with 3D Gaussian Splatting](https://arxiv.org/abs/2612.19778v1)**  
  Authors: Zhaopeng Ma, Yaning Zhang, Wanlong Yu, Yufan Zhang, Pu Wang, Jungang Yang, Longguang Wang, Yingqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19778v1.pdf)  
  Keywords: geometry, efficient rendering, efficient, gaussian splatting, ar, 3d gaussian, localization  
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v2)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Yanye Lu, Xiaoguang Han, Chenfanfu Jiang, Hao Zhang, Peter Wonka, Yizhou Yu, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v2.pdf)  
  Keywords: robotics, fast, geometry, autonomous driving, animation, ar, dynamic  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: lightweight, efficient, gaussian splatting, 3d gaussian, ar, real-time rendering, dynamic  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: fast, face, illumination, mapping, 3d gaussian, ar, shadow  

### Applications

*Showing the latest 50 out of 500 papers*

- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: geometry, lightweight, face, efficient, mapping, ar, head  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: high-fidelity, autonomous driving, gaussian splatting, 3d gaussian, ar, acceleration, dynamic  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: geometry, face, nerf, outdoor, 3d gaussian, ar  
- **[RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation](https://arxiv.org/abs/2612.24555v1)**  
  Authors: Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24555v1.pdf)  
  Keywords: gaussian splatting, mapping, 3d gaussian, ar, tracking  
- **[Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition](https://arxiv.org/abs/2612.24290v1)**  
  Authors: Xi Jiang, Zesheng Yang, Bingzhang Hu, Feng Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24290v1.pdf)  
  Keywords: 3d gaussian, ar  
- **[NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation](https://arxiv.org/abs/2612.24126v1)**  
  Authors: Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan, Davide Abati, Daniel Cremers, Amirhossein Habibian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24126v1.pdf)  
  Keywords: human, gaussian splatting, 3d gaussian, ar  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: geometry, face, gaussian splatting, illumination, relightable, shape reconstruction, light transport, ar, neural rendering, relighting, lighting  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: fast, large scene, efficient, gaussian splatting, 3d gaussian, ar, survey  
- **[PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views](https://arxiv.org/abs/2612.23577v1)**  
  Authors: Yibin Zhao, Yihan Pan, Wenli Yang, Jun Nan, Jianjun Yi, Fei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23577v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d reconstruction, 3d gaussian, ar  
- **[TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding](https://arxiv.org/abs/2612.23454v1)**  
  Authors: Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23454v1.pdf)  
  Keywords: motion, lightweight, efficient, gaussian splatting, 3d gaussian, ar, compression, dynamic  

### Avatar Generation

*Showing the latest 50 out of 163 papers*

- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: geometry, lightweight, face, efficient, mapping, ar, head  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: geometry, face, nerf, outdoor, 3d gaussian, ar  
- **[NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation](https://arxiv.org/abs/2612.24126v1)**  
  Authors: Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan, Davide Abati, Daniel Cremers, Amirhossein Habibian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24126v1.pdf)  
  Keywords: human, gaussian splatting, 3d gaussian, ar  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: geometry, face, gaussian splatting, illumination, relightable, shape reconstruction, light transport, ar, neural rendering, relighting, lighting  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: motion, fast, geometry, face, 4d, nerf, gaussian splatting, compact, ar, deformation, dynamic  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: semantic, face, nerf, gaussian splatting, illumination, 3d gaussian, ar  
- **[IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity](https://arxiv.org/abs/2612.20084v1)**  
  Authors: Yu Liu, Bosijin Zhang, Hubert Lim, Xu Liu, Xida Liu, Manni Cui, Zhouhui Lian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20084v1.pdf)  
  Keywords: geometry, gaussian splatting, body, ar, dynamic  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: semantic, segmentation, face, gaussian splatting, illumination, relightable, ar, deformation, tracking  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v3)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v3.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: geometry, face, gaussian splatting, ar, high-fidelity  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: fast, face, illumination, mapping, 3d gaussian, ar, shadow  

### Dynamic Scene

*Showing the latest 50 out of 183 papers*

- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: high-fidelity, autonomous driving, gaussian splatting, 3d gaussian, ar, acceleration, dynamic  
- **[TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding](https://arxiv.org/abs/2612.23454v1)**  
  Authors: Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23454v1.pdf)  
  Keywords: motion, lightweight, efficient, gaussian splatting, 3d gaussian, ar, compression, dynamic  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: motion, gaussian splatting, compact, mapping, 3d gaussian, ar, compression, tracking, dynamic  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: understanding, 4d, efficient, gaussian splatting, 3d gaussian, ar, real-time rendering, dynamic  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: motion, fast, geometry, face, 4d, nerf, gaussian splatting, compact, ar, deformation, dynamic  
- **[PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering](https://arxiv.org/abs/2612.22300v1)**  
  Authors: Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22300v1.pdf)  
  Keywords: motion, gaussian splatting, compact, ar  
- **[RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626v1)**  
  Authors: Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21626v1.pdf)  
  Keywords: semantic, motion, autonomous driving, gaussian splatting, compact, ar  
- **[Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes](https://arxiv.org/abs/2612.21437v1)**  
  Authors: Yunqi Gao, Zhanfeng Liao, Jiajun Zhang, Guoqing Zheng, Wei Min, Leyuan Liu, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21437v1.pdf)  
  Keywords: motion, fast, 4d, efficient, gaussian splatting, compact, ar, real-time rendering, dynamic  
- **[IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity](https://arxiv.org/abs/2612.20084v1)**  
  Authors: Yu Liu, Bosijin Zhang, Hubert Lim, Xu Liu, Xida Liu, Manni Cui, Zhouhui Lian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20084v1.pdf)  
  Keywords: geometry, gaussian splatting, body, ar, dynamic  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: semantic, segmentation, face, gaussian splatting, illumination, relightable, ar, deformation, tracking  

### Few-shot

- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, sparse view, 3d gaussian, ar  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: motion, geometry, gaussian splatting, sparse-view, sparse view, 3d gaussian, ar  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: geometry, face, gaussian splatting, sparse-view, sparse view, ar  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, sparse view, 3d gaussian, ar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: semantic, segmentation, geometry, face, sparse-view, ar  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: motion, gaussian splatting, ar, human, few-shot, 3d gaussian, body  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: geometry, gaussian splatting, 3d reconstruction, sparse-view, 3d gaussian, ar  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: segmentation, sparse-view, gaussian splatting, ar  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: geometry, nerf, efficient, gaussian splatting, sparse-view, 3d gaussian, ar  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: motion, geometry, lightweight, autonomous driving, gaussian splatting, sparse view, ar, dynamic  

### Geometry Reconstruction

*Showing the latest 50 out of 210 papers*

- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: geometry, lightweight, face, efficient, mapping, ar, head  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: geometry, face, nerf, outdoor, 3d gaussian, ar  
- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: geometry, face, gaussian splatting, illumination, relightable, shape reconstruction, light transport, ar, neural rendering, relighting, lighting  
- **[PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views](https://arxiv.org/abs/2612.23577v1)**  
  Authors: Yibin Zhao, Yihan Pan, Wenli Yang, Jun Nan, Jianjun Yi, Fei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23577v1.pdf)  
  Keywords: geometry, gaussian splatting, 3d reconstruction, 3d gaussian, ar  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, sparse view, 3d gaussian, ar  
- **[HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining](https://arxiv.org/abs/2612.22742v1)**  
  Authors: Yuhan Chen, Wenxuan Yu, Kunyang Huang, Guofa Li, Wenbo Chu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22742v1.pdf)  
  Keywords: geometry, gaussian splatting, ar  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: motion, fast, geometry, face, 4d, nerf, gaussian splatting, compact, ar, deformation, dynamic  
- **[GSIP-QA: Gaussian Structural Information Perception for No-Reference 3D Gaussian Splatting Quality Assessment](https://arxiv.org/abs/2612.21627v1)**  
  Authors: Ruijie Sun, Jian Xiong, Mingkai Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21627v1.pdf)  
  Keywords: geometry, gaussian splatting, compact, 3d gaussian, ar  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: geometry, 3d reconstruction, 3d gaussian, ar, ray tracing  
- **[IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity](https://arxiv.org/abs/2612.20084v1)**  
  Authors: Yu Liu, Bosijin Zhang, Hubert Lim, Xu Liu, Xida Liu, Manni Cui, Zhouhui Lian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20084v1.pdf)  
  Keywords: geometry, gaussian splatting, body, ar, dynamic  

### Large Scene

- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: geometry, face, nerf, outdoor, 3d gaussian, ar  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: fast, large scene, efficient, gaussian splatting, 3d gaussian, ar, survey  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: slam, geometry, vr, outdoor, gaussian splatting, mapping, 3d gaussian, ar, tracking, high-fidelity  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, ar, real-time rendering, dynamic, head  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: geometry, face, urban scene, gaussian splatting, 3d gaussian, ar  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: semantic, segmentation, geometry, understanding, outdoor, 3d reconstruction, ar  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: geometry, face, outdoor, gaussian splatting, 3d gaussian, ar  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, segmentation, face, urban scene, gaussian splatting, 3d gaussian, ar, dynamic, lighting  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: semantic, understanding, large scene, efficient, gaussian splatting, ar, compression  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: motion, geometry, outdoor, gaussian splatting, human, 3d gaussian, ar  

### Model Compression

*Showing the latest 50 out of 174 papers*

- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: geometry, lightweight, face, efficient, mapping, ar, head  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: fast, large scene, efficient, gaussian splatting, 3d gaussian, ar, survey  
- **[TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding](https://arxiv.org/abs/2612.23454v1)**  
  Authors: Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23454v1.pdf)  
  Keywords: motion, lightweight, efficient, gaussian splatting, 3d gaussian, ar, compression, dynamic  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: motion, gaussian splatting, compact, mapping, 3d gaussian, ar, compression, tracking, dynamic  
- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: understanding, 4d, efficient, gaussian splatting, 3d gaussian, ar, real-time rendering, dynamic  
- **[DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321v1)**  
  Authors: Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22321v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://mahtaabdn.github.io/damn-gs-page)  
  Keywords: motion, fast, geometry, face, 4d, nerf, gaussian splatting, compact, ar, deformation, dynamic  
- **[PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering](https://arxiv.org/abs/2612.22300v1)**  
  Authors: Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22300v1.pdf)  
  Keywords: motion, gaussian splatting, compact, ar  
- **[From Fitting to Sampling: Fast and Controllable Generative Gaussian Representations for Sparse Cardiac MRI](https://arxiv.org/abs/2612.22206v2)**  
  Authors: Niklas Bubeck, Nil Stolt-Anso, Daniel Rueckert  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22206v2.pdf)  
  Keywords: compact, fast, 3d gaussian, ar  
- **[GSIP-QA: Gaussian Structural Information Perception for No-Reference 3D Gaussian Splatting Quality Assessment](https://arxiv.org/abs/2612.21627v1)**  
  Authors: Ruijie Sun, Jian Xiong, Mingkai Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21627v1.pdf)  
  Keywords: geometry, gaussian splatting, compact, 3d gaussian, ar  
- **[RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626v1)**  
  Authors: Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21626v1.pdf)  
  Keywords: semantic, motion, autonomous driving, gaussian splatting, compact, ar  

### Quality Enhancement

- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: high-fidelity, autonomous driving, gaussian splatting, 3d gaussian, ar, acceleration, dynamic  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: motion, high-fidelity, gaussian splatting, relightable, 3d gaussian, ar, dynamic  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: geometry, gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: motion, high-fidelity, autonomous driving, gaussian splatting, ar, dynamic  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v3)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v3.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: geometry, face, gaussian splatting, ar, high-fidelity  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: segmentation, geometry, high-fidelity, 4d, vr, efficient, compact, 3d gaussian, ar, dynamic  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: lightweight, gaussian splatting, 3d reconstruction, 3d gaussian, ar, real-time rendering, high-fidelity  
- **[DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2612.12538v1)**  
  Authors: Boyu He, Yunfan Ye, Xichen Tan, Zhiping Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12538v1.pdf)  
  Keywords: semantic, geometry, nerf, efficient, gaussian splatting, 3d gaussian, ar, high-fidelity  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: slam, geometry, vr, outdoor, gaussian splatting, mapping, 3d gaussian, ar, tracking, high-fidelity  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: high-fidelity, outdoor, gaussian splatting, ar, real-time rendering, dynamic, head  

### Ray Tracing

- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: geometry, 3d reconstruction, 3d gaussian, ar, ray tracing  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: fast, gaussian splatting, 3d gaussian, ar, ray tracing  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: fast, lightweight, global illumination, efficient, illumination, path tracing, animation, light transport, ar, relighting, lighting  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: fast, gaussian splatting, 3d gaussian, ar, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: gaussian splatting, path tracing, reflection, 3d gaussian, ar, shadow, lighting  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: fast, gaussian splatting, 3d gaussian, ar, ray tracing, head  

### Relighting

*Showing the latest 50 out of 51 papers*

- **[ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039v1)**  
  Authors: Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24039v1.pdf)  
  Keywords: geometry, face, gaussian splatting, illumination, relightable, shape reconstruction, light transport, ar, neural rendering, relighting, lighting  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: semantic, face, nerf, gaussian splatting, illumination, 3d gaussian, ar  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: semantic, segmentation, face, gaussian splatting, illumination, relightable, ar, deformation, tracking  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: motion, high-fidelity, gaussian splatting, relightable, 3d gaussian, ar, dynamic  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: fast, face, illumination, mapping, 3d gaussian, ar, shadow  
- **[AGT: Amodal 4D Reconstruction from Obstructed Driving Videos](https://arxiv.org/abs/2612.12136v1)**  
  Authors: Bodong Bi, Nuo Chen, Hongyu Xu, Xiaoqiang Kong, Baoru Huang, Anh Nguyen, Yang Zhou, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12136v1.pdf)  
  Keywords: 4d, autonomous driving, gaussian splatting, reflection, ar  
- **[OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling](https://arxiv.org/abs/2612.10359v1)**  
  Authors: Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10359v1.pdf)  
  Keywords: ar, 3d gaussian, lighting  
- **[PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790v3)**  
  Authors: Ke Luo, Wei Zhai, Yang Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08790v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://fateaxs.github.io/PhotoKoopman-ODE)  
  Keywords: motion, fast, lightweight, 4d, vr, nerf, gaussian splatting, reflection, 3d gaussian, ar, deformation, dynamic  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: semantic, segmentation, face, urban scene, gaussian splatting, 3d gaussian, ar, dynamic, lighting  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: motion, geometry, slam, gaussian splatting, illumination, mapping, ar, tracking  

### SLAM

*Showing the latest 50 out of 72 papers*

- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)**  
  Authors: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25145v1.pdf)  
  Keywords: geometry, lightweight, face, efficient, mapping, ar, head  
- **[RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation](https://arxiv.org/abs/2612.24555v1)**  
  Authors: Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24555v1.pdf)  
  Keywords: gaussian splatting, mapping, 3d gaussian, ar, tracking  
- **[Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390v1)**  
  Authors: Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23390v1.pdf)  
  Keywords: motion, gaussian splatting, compact, mapping, 3d gaussian, ar, compression, tracking, dynamic  
- **[Observation-Supported Geometry for Visual Localization with 3D Gaussian Splatting](https://arxiv.org/abs/2612.19778v1)**  
  Authors: Zhaopeng Ma, Yaning Zhang, Wanlong Yu, Yufan Zhang, Pu Wang, Jungang Yang, Longguang Wang, Yingqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19778v1.pdf)  
  Keywords: geometry, efficient rendering, efficient, gaussian splatting, ar, 3d gaussian, localization  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: semantic, segmentation, face, gaussian splatting, illumination, relightable, ar, deformation, tracking  
- **[Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting](https://arxiv.org/abs/2612.18122v2)**  
  Authors: Kaimin Liao, Luchao Wang, Jing Feng, Zhe Wang, Wei Lin, Yaohua Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18122v2.pdf)  
  Keywords: tracking, gaussian splatting, ar  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: fast, face, illumination, mapping, 3d gaussian, ar, shadow  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: semantic, face, gaussian splatting, mapping, 3d gaussian, ar  
- **[C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots](https://arxiv.org/abs/2612.13812v1)**  
  Authors: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13812v1.pdf)  
  Keywords: motion, gaussian splatting, slam, ar  
- **[Grassmannian Splatting 2: A Needle Tracker Based on $\Gr(2,4)$ Geometric Rendering](https://arxiv.org/abs/2612.12248v1)**  
  Authors: Shantanu Dave, Aaron Maurice Berman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12248v1.pdf)  
  Keywords: tracking, gaussian splatting, ar  

### Scene Understanding

*Showing the latest 50 out of 91 papers*

- **[MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444v1)**  
  Authors: Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22444v1.pdf)  
  Keywords: understanding, 4d, efficient, gaussian splatting, 3d gaussian, ar, real-time rendering, dynamic  
- **[RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736v1)**  
  Authors: Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21736v1.pdf)  
  Keywords: semantic, face, nerf, gaussian splatting, illumination, 3d gaussian, ar  
- **[RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626v1)**  
  Authors: Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.21626v1.pdf)  
  Keywords: semantic, motion, autonomous driving, gaussian splatting, compact, ar  
- **[LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)**  
  Authors: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.19636v1.pdf)  
  Keywords: semantic, segmentation, face, gaussian splatting, illumination, relightable, ar, deformation, tracking  
- **[Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction](https://arxiv.org/abs/2612.17945v1)**  
  Authors: Wentao Sun, Yiping Chen, Jingxiang Li, Lingfei Ma, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17945v1.pdf)  
  Keywords: semantic, segmentation, 3d gaussian, ar  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: geometry, lightweight, understanding, efficient, gaussian splatting, 3d gaussian, ar  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: semantic, 4d, gaussian splatting, ar, deformation, dynamic  
- **[Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](https://arxiv.org/abs/2612.15166v1)**  
  Authors: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15166v1.pdf)  
  Keywords: semantic, segmentation, understanding, ar, head  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: semantic, face, gaussian splatting, mapping, 3d gaussian, ar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: semantic, segmentation, geometry, face, sparse-view, ar  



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
