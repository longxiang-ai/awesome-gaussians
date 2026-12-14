# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-14 11:31:22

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
- [Acceleration](#acceleration) (92 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (167 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (183 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (36 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (212 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (29 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (174 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (44 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (53 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (67 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (89 papers) - Papers about scene understanding and semantic analysis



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
  Keywords: face, survey, gaussian splatting, 3d gaussian, ar, segmentation, geometry  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: survey, face, body, gaussian splatting, 3d reconstruction, human, 3d gaussian, medical, ar  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: head, survey, 3d gaussian, ar, autonomous driving  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: gaussian splatting, ar, survey, face  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: real-time rendering, slam, survey, mapping, gaussian splatting, tracking, compression, 3d gaussian, ar, localization, sparse-view, dynamic  

### Acceleration

*Showing the latest 50 out of 92 papers*

- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: animation, robotics, ar, fast, autonomous driving, dynamic, geometry  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: real-time rendering, gaussian splatting, 3d gaussian, ar, efficient, lightweight, dynamic  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: shadow, face, mapping, 3d gaussian, ar, illumination, fast  
- **[HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477v1)**  
  Authors: Sewoong Park, Geonhui Lee, Yaesop Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14477v1.pdf)  
  Keywords: head, gaussian splatting, nerf, 3d gaussian, ar, efficient, acceleration  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: 3d gaussian, ar, fast, geometry, avatar  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: real-time rendering, gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity, lightweight  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: real-time rendering, 3d gaussian, ar, understanding, efficient  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: real-time rendering, head, gaussian splatting, ar, high-fidelity, dynamic, outdoor  
- **[PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824v1)**  
  Authors: Shu Chen, Mengze Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10824v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XTU-PR-LAB/PMVSplat?style=social)](https://github.com/XTU-PR-LAB/PMVSplat)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast  
- **[EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858v1)**  
  Authors: Yue Wang, Yu Zhao, Meishan Zhang, Guohong Fu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08858v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://egolayout.github.io)  
  Keywords: head, face, gaussian splatting, 3d reconstruction, human, 3d gaussian, ar, understanding, fast, compact  

### Applications

*Showing the latest 50 out of 500 papers*

- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, relightable, ar, high-fidelity, dynamic, motion  
- **[RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures](https://arxiv.org/abs/2612.18343v1)**  
  Authors: Fengyi Chen, Zhitao Wang, Ziheng Ji, Feng Qiu, Wenguo Hou, Xiaoran Wang, Ming Yang, Tong Qin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18343v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, geometry, motion  
- **[PolySplat: Workload-Regime-Aware Rasterization for 3D Gaussian Splatting](https://arxiv.org/abs/2612.18148v1)**  
  Authors: Longzan Luo, Bin Cui, Xupeng Miao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18148v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar  
- **[Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting](https://arxiv.org/abs/2612.18122v1)**  
  Authors: Kaimin Liao, Luchao Wang, Yaohua Tang, Jing Feng, Zhe Wang, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18122v1.pdf)  
  Keywords: gaussian splatting, tracking, ar  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity, geometry  
- **[Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction](https://arxiv.org/abs/2612.17945v1)**  
  Authors: Wentao Sun, Yiping Chen, Jingxiang Li, Lingfei Ma, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17945v1.pdf)  
  Keywords: 3d gaussian, ar, segmentation, semantic  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: gaussian splatting, ar, high-fidelity, autonomous driving, dynamic, motion  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: sparse view, gaussian splatting, 3d gaussian, ar, sparse-view, geometry, motion  
- **[Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335v1)**  
  Authors: Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, Takuya Narihira, Kazumi Fukuda, Donghwan Shin, Yuki Mitsufuji, Seungryong Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17335v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar  
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: animation, robotics, ar, fast, autonomous driving, dynamic, geometry  

### Avatar Generation

*Showing the latest 50 out of 167 papers*

- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v2)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v2.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: face, gaussian splatting, ar, high-fidelity, geometry  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: shadow, face, mapping, 3d gaussian, ar, illumination, fast  
- **[Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting](https://arxiv.org/abs/2612.16209v1)**  
  Authors: Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16209v1.pdf)  
  Keywords: gaussian splatting, human, 3d gaussian, ar, efficient  
- **[AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose](https://arxiv.org/abs/2612.15958v1)**  
  Authors: Tarik Reza Toha, Gengwei Zhang, Zhenyu Wang, Tianlong Chen, Shahriar Nirjon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15958v1.pdf)  
  Keywords: body, human, motion, 3d gaussian, ar, avatar  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: sparse view, face, gaussian splatting, ar, sparse-view, geometry  
- **[Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](https://arxiv.org/abs/2612.15166v1)**  
  Authors: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15166v1.pdf)  
  Keywords: head, semantic, ar, understanding, segmentation  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: face, mapping, gaussian splatting, semantic, 3d gaussian, ar  
- **[Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization](https://arxiv.org/abs/2612.14733v1)**  
  Authors: Changmin Lee, Hyeonho Na, Kwan Yun, Junyong Noh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14733v1.pdf)  
  Keywords: head, geometry, animation, motion, ar, 4d, avatar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: face, semantic, sparse-view, ar, segmentation, geometry  
- **[HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477v1)**  
  Authors: Sewoong Park, Geonhui Lee, Yaesop Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14477v1.pdf)  
  Keywords: head, gaussian splatting, nerf, 3d gaussian, ar, efficient, acceleration  

### Dynamic Scene

*Showing the latest 50 out of 183 papers*

- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, relightable, ar, high-fidelity, dynamic, motion  
- **[RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures](https://arxiv.org/abs/2612.18343v1)**  
  Authors: Fengyi Chen, Zhitao Wang, Ziheng Ji, Feng Qiu, Wenguo Hou, Xiaoran Wang, Ming Yang, Tong Qin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18343v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, geometry, motion  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: gaussian splatting, ar, high-fidelity, autonomous driving, dynamic, motion  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: sparse view, gaussian splatting, 3d gaussian, ar, sparse-view, geometry, motion  
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: animation, robotics, ar, fast, autonomous driving, dynamic, geometry  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: real-time rendering, gaussian splatting, 3d gaussian, ar, efficient, lightweight, dynamic  
- **[TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video](https://arxiv.org/abs/2612.16838v1)**  
  Authors: Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16838v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d reconstruction, ar, 4d, motion  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient, dynamic, geometry  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: dynamic, gaussian splatting, semantic, ar, deformation, 4d  
- **[AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose](https://arxiv.org/abs/2612.15958v1)**  
  Authors: Tarik Reza Toha, Gengwei Zhang, Zhenyu Wang, Tianlong Chen, Shahriar Nirjon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15958v1.pdf)  
  Keywords: body, human, motion, 3d gaussian, ar, avatar  

### Few-shot

- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: sparse view, gaussian splatting, 3d gaussian, ar, sparse-view, geometry, motion  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: sparse view, face, gaussian splatting, ar, sparse-view, geometry  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: sparse view, gaussian splatting, 3d reconstruction, 3d gaussian, ar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: face, semantic, sparse-view, ar, segmentation, geometry  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: few-shot, body, gaussian splatting, human, 3d gaussian, ar, motion  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, 3d gaussian, ar, sparse-view, geometry  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: gaussian splatting, ar, sparse-view, segmentation  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: gaussian splatting, nerf, 3d gaussian, ar, efficient, sparse-view, geometry  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: sparse view, gaussian splatting, motion, ar, autonomous driving, lightweight, dynamic, geometry  
- **[HOD: The Hyperspectral Object Dataset](https://arxiv.org/abs/2612.04602v1)**  
  Authors: Enis Baty, Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04602v1.pdf)  
  Keywords: ar, sparse-view  

### Geometry Reconstruction

*Showing the latest 50 out of 212 papers*

- **[RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures](https://arxiv.org/abs/2612.18343v1)**  
  Authors: Fengyi Chen, Zhitao Wang, Ziheng Ji, Feng Qiu, Wenguo Hou, Xiaoran Wang, Ming Yang, Tong Qin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18343v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, geometry, motion  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity, geometry  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: sparse view, gaussian splatting, 3d gaussian, ar, sparse-view, geometry, motion  
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: animation, robotics, ar, fast, autonomous driving, dynamic, geometry  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, understanding, efficient, lightweight, geometry  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v2)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v2.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: face, gaussian splatting, ar, high-fidelity, geometry  
- **[TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video](https://arxiv.org/abs/2612.16838v1)**  
  Authors: Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16838v1.pdf)  
  Keywords: dynamic, gaussian splatting, 3d reconstruction, ar, 4d, motion  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient, dynamic, geometry  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: 3d gaussian, ar, geometry  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: sparse view, face, gaussian splatting, ar, sparse-view, geometry  

### Large Scene

- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: slam, mapping, gaussian splatting, tracking, vr, 3d gaussian, ar, high-fidelity, geometry, outdoor  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: real-time rendering, head, gaussian splatting, ar, high-fidelity, dynamic, outdoor  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, ar, urban scene, geometry  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: 3d reconstruction, semantic, ar, understanding, segmentation, geometry, outdoor  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: face, gaussian splatting, 3d gaussian, ar, geometry, outdoor  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: face, gaussian splatting, semantic, 3d gaussian, ar, lighting, urban scene, segmentation, dynamic  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: gaussian splatting, semantic, large scene, ar, understanding, efficient, compression  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: gaussian splatting, motion, human, 3d gaussian, ar, geometry, outdoor  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, outdoor  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: 3d reconstruction, 3d gaussian, ar, high-fidelity, outdoor  

### Model Compression

*Showing the latest 50 out of 174 papers*

- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, understanding, efficient, lightweight, geometry  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: real-time rendering, gaussian splatting, 3d gaussian, ar, efficient, lightweight, dynamic  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient, dynamic, geometry  
- **[Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting](https://arxiv.org/abs/2612.16209v1)**  
  Authors: Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16209v1.pdf)  
  Keywords: gaussian splatting, human, 3d gaussian, ar, efficient  
- **[VolGauss: Learning Compact Gaussian Representations for Interactive Volume Visualization](https://arxiv.org/abs/2612.15337v1)**  
  Authors: Yuxuan Wang, Qibiao Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15337v1.pdf)  
  Keywords: medical, 3d gaussian, ar, efficient, compact  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: dynamic, 3d reconstruction, motion, 3d gaussian, ar, efficient, compact, 4d, geometry  
- **[HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477v1)**  
  Authors: Sewoong Park, Geonhui Lee, Yaesop Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14477v1.pdf)  
  Keywords: head, gaussian splatting, nerf, 3d gaussian, ar, efficient, acceleration  
- **[L4Re:Low-Rank Motion Fields for Pose-Free Reconstruction of Editable 4D Gaussian Assets](https://arxiv.org/abs/2612.13131v1)**  
  Authors: Bingbing Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13131v1.pdf)  
  Keywords: dynamic, ar, deformation, compact, 4d, motion  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: dynamic, vr, 3d gaussian, ar, high-fidelity, efficient, segmentation, compact, 4d, geometry  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: real-time rendering, gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity, lightweight  

### Quality Enhancement

- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, relightable, ar, high-fidelity, dynamic, motion  
- **[3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033v1)**  
  Authors: Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18033v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://janghyun41.github.io/3D-GIFs)  
  Keywords: gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity, geometry  
- **[RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894v1)**  
  Authors: Tung Phan-Minh, Yunhao Ba, Hongyu Xu, Eric M. Wolff, Benjamin Snyder  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17894v1.pdf)  
  Keywords: gaussian splatting, ar, high-fidelity, autonomous driving, dynamic, motion  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v2)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v2.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: face, gaussian splatting, ar, high-fidelity, geometry  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: dynamic, vr, 3d gaussian, ar, high-fidelity, efficient, segmentation, compact, 4d, geometry  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: real-time rendering, gaussian splatting, 3d reconstruction, 3d gaussian, ar, high-fidelity, lightweight  
- **[DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2612.12538v1)**  
  Authors: Boyu He, Yunfan Ye, Xichen Tan, Zhiping Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12538v1.pdf)  
  Keywords: gaussian splatting, nerf, semantic, 3d gaussian, ar, high-fidelity, efficient, geometry  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: slam, mapping, gaussian splatting, tracking, vr, 3d gaussian, ar, high-fidelity, geometry, outdoor  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: real-time rendering, head, gaussian splatting, ar, high-fidelity, dynamic, outdoor  
- **[RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383v1)**  
  Authors: Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10383v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zackh2002.github.io/RoadSplat_HomePage)  
  Keywords: face, gaussian splatting, semantic, 3d gaussian, ar, high-fidelity, autonomous driving  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ray tracing, gaussian splatting, 3d gaussian, ar, fast  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: animation, lightweight, path tracing, relighting, ar, illumination, lighting, fast, efficient, global illumination, light transport  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: ray tracing, gaussian splatting, 3d gaussian, ar, fast  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: shadow, gaussian splatting, reflection, path tracing, 3d gaussian, ar, lighting  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: ray tracing, head, gaussian splatting, 3d gaussian, ar, fast  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: ray tracing, head, gaussian splatting, 3d gaussian, ar, lighting, efficient  

### Relighting

*Showing the latest 50 out of 53 papers*

- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, relightable, ar, high-fidelity, dynamic, motion  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: shadow, face, mapping, 3d gaussian, ar, illumination, fast  
- **[AGT: Amodal 4D Reconstruction from Obstructed Driving Videos](https://arxiv.org/abs/2612.12136v1)**  
  Authors: Bodong Bi, Nuo Chen, Hongyu Xu, Xiaoqiang Kong, Baoru Huang, Anh Nguyen, Yang Zhou, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12136v1.pdf)  
  Keywords: gaussian splatting, reflection, ar, autonomous driving, 4d  
- **[OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling](https://arxiv.org/abs/2612.10359v1)**  
  Authors: Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10359v1.pdf)  
  Keywords: 3d gaussian, ar, lighting  
- **[PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790v3)**  
  Authors: Ke Luo, Wei Zhai, Yang Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08790v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://fateaxs.github.io/PhotoKoopman-ODE)  
  Keywords: gaussian splatting, nerf, reflection, vr, 3d gaussian, ar, fast, 4d, deformation, lightweight, dynamic, motion  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: face, gaussian splatting, semantic, 3d gaussian, ar, lighting, urban scene, segmentation, dynamic  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: slam, mapping, gaussian splatting, tracking, ar, illumination, geometry, motion  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: real-time rendering, shadow, dynamic, relighting, relightable, ar, lighting, 4d, efficient, sparse-view, compact, geometry  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: face, semantic, relighting, 3d gaussian, relightable, ar, illumination, lighting, geometry  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: ar, lighting, geometry  

### SLAM

*Showing the latest 50 out of 67 papers*

- **[Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting](https://arxiv.org/abs/2612.18122v1)**  
  Authors: Kaimin Liao, Luchao Wang, Yaohua Tang, Jing Feng, Zhe Wang, Wei Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18122v1.pdf)  
  Keywords: gaussian splatting, tracking, ar  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: shadow, face, mapping, 3d gaussian, ar, illumination, fast  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: face, mapping, gaussian splatting, semantic, 3d gaussian, ar  
- **[C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots](https://arxiv.org/abs/2612.13812v1)**  
  Authors: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13812v1.pdf)  
  Keywords: gaussian splatting, slam, ar, motion  
- **[Grassmannian Splatting 2: A Needle Tracker Based on $\Gr(2,4)$ Geometric Rendering](https://arxiv.org/abs/2612.12248v1)**  
  Authors: Shantanu Dave, Aaron Maurice Berman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12248v1.pdf)  
  Keywords: gaussian splatting, tracking, ar  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: slam, mapping, gaussian splatting, tracking, vr, 3d gaussian, ar, high-fidelity, geometry, outdoor  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: body, gaussian splatting, tracking, human, 3d gaussian, ar, efficient, motion  
- **[CityLoop: Sandbox for Tool-Grounded Urban Navigation](https://arxiv.org/abs/2612.09755v1)**  
  Authors: Gang Yang, Zhiqi Ge, Ziyang Pan, Juncheng Li, Qizhou Wang, Siliang Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09755v1.pdf) | [![GitHub](https://img.shields.io/github/stars/lalayang123456-ctrl/cityloop?style=social)](https://github.com/lalayang123456-ctrl/cityloop)  
  Keywords: face, gaussian splatting, ar, understanding, localization  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: slam, mapping, gaussian splatting, tracking, ar, illumination, geometry, motion  
- **[Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)**  
  Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06255v1.pdf)  
  Keywords: slam, face, gaussian splatting, tracking, 3d gaussian, ar, motion  

### Scene Understanding

*Showing the latest 50 out of 89 papers*

- **[Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction](https://arxiv.org/abs/2612.17945v1)**  
  Authors: Wentao Sun, Yiping Chen, Jingxiang Li, Lingfei Ma, John S. Zelek, Jonathan Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17945v1.pdf)  
  Keywords: 3d gaussian, ar, segmentation, semantic  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, understanding, efficient, lightweight, geometry  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: dynamic, gaussian splatting, semantic, ar, deformation, 4d  
- **[Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](https://arxiv.org/abs/2612.15166v1)**  
  Authors: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15166v1.pdf)  
  Keywords: head, semantic, ar, understanding, segmentation  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: face, mapping, gaussian splatting, semantic, 3d gaussian, ar  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: face, semantic, sparse-view, ar, segmentation, geometry  
- **[2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling](https://arxiv.org/abs/2612.13794v1)**  
  Authors: Gaocheng Zhang, Qi Li, Longxi Zheng, Junjie Huang, Jiaxin Cai, Xingsi Xue, Wenxi Liu, Chunhua Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13794v1.pdf) | [![GitHub](https://img.shields.io/github/stars/chichengfengxue/GSSeg?style=social)](https://github.com/chichengfengxue/GSSeg)  
  Keywords: gaussian splatting, semantic, ar, understanding, segmentation  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: dynamic, vr, 3d gaussian, ar, high-fidelity, efficient, segmentation, compact, 4d, geometry  
- **[DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2612.12538v1)**  
  Authors: Boyu He, Yunfan Ye, Xichen Tan, Zhiping Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12538v1.pdf)  
  Keywords: gaussian splatting, nerf, semantic, 3d gaussian, ar, high-fidelity, efficient, geometry  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: real-time rendering, 3d gaussian, ar, understanding, efficient  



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
