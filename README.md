# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-12 12:56:24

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
- [Avatar Generation](#avatar-generation) (169 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (180 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (36 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (212 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (29 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (178 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (41 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (6 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (52 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (66 papers) - Papers about SLAM using Gaussian Splatting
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
  Keywords: ar, face, 3d gaussian, segmentation, survey, geometry, gaussian splatting  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: medical, ar, face, 3d gaussian, survey, human, gaussian splatting, body, 3d reconstruction  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: ar, 3d gaussian, survey, head, autonomous driving  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: survey, face, ar, gaussian splatting  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: ar, 3d gaussian, survey, real-time rendering, sparse-view, dynamic, gaussian splatting, compression, slam, tracking, mapping, localization  

### Acceleration

*Showing the latest 50 out of 92 papers*

- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: ar, animation, fast, geometry, dynamic, autonomous driving, robotics  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, dynamic, gaussian splatting, efficient, lightweight  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: ar, shadow, fast, 3d gaussian, face, illumination, mapping  
- **[HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477v1)**  
  Authors: Sewoong Park, Geonhui Lee, Yaesop Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14477v1.pdf)  
  Keywords: ar, 3d gaussian, acceleration, gaussian splatting, head, efficient, nerf  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: ar, fast, 3d gaussian, geometry, avatar  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, high-fidelity, gaussian splatting, lightweight, 3d reconstruction  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, understanding, efficient  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: ar, outdoor, real-time rendering, dynamic, high-fidelity, gaussian splatting, head  
- **[PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824v1)**  
  Authors: Shu Chen, Mengze Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10824v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XTU-PR-LAB/PMVSplat?style=social)](https://github.com/XTU-PR-LAB/PMVSplat)  
  Keywords: ar, fast, 3d gaussian, gaussian splatting  
- **[EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858v1)**  
  Authors: Yue Wang, Yu Zhao, Meishan Zhang, Guohong Fu, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08858v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://egolayout.github.io)  
  Keywords: ar, face, fast, 3d gaussian, human, gaussian splatting, understanding, head, compact, 3d reconstruction  

### Applications

*Showing the latest 50 out of 500 papers*

- **[Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335v1)**  
  Authors: Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, Takuya Narihira, Kazumi Fukuda, Donghwan Shin, Yuki Mitsufuji, Seungryong Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17335v1.pdf)  
  Keywords: ar, 3d gaussian, gaussian splatting  
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: ar, animation, fast, geometry, dynamic, autonomous driving, robotics  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, gaussian splatting, understanding, efficient, lightweight  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, dynamic, gaussian splatting, efficient, lightweight  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: ar, face, geometry, high-fidelity, gaussian splatting  
- **[TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video](https://arxiv.org/abs/2612.16838v1)**  
  Authors: Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16838v1.pdf)  
  Keywords: ar, motion, 3d reconstruction, dynamic, gaussian splatting, 4d  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, dynamic, gaussian splatting, efficient  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: ar, deformation, dynamic, gaussian splatting, semantic, 4d  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: ar, geometry, 3d gaussian  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: ar, shadow, fast, 3d gaussian, face, illumination, mapping  

### Avatar Generation

*Showing the latest 50 out of 169 papers*

- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: ar, face, geometry, high-fidelity, gaussian splatting  
- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: ar, shadow, fast, 3d gaussian, face, illumination, mapping  
- **[Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting](https://arxiv.org/abs/2612.16209v1)**  
  Authors: Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16209v1.pdf)  
  Keywords: ar, 3d gaussian, human, gaussian splatting, efficient  
- **[AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose](https://arxiv.org/abs/2612.15958v1)**  
  Authors: Tarik Reza Toha, Gengwei Zhang, Zhenyu Wang, Tianlong Chen, Shahriar Nirjon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15958v1.pdf)  
  Keywords: ar, 3d gaussian, human, motion, avatar, body  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: ar, face, geometry, sparse-view, gaussian splatting, sparse view  
- **[Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](https://arxiv.org/abs/2612.15166v1)**  
  Authors: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15166v1.pdf)  
  Keywords: ar, segmentation, understanding, semantic, head  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: ar, face, 3d gaussian, gaussian splatting, semantic, mapping  
- **[Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization](https://arxiv.org/abs/2612.14733v1)**  
  Authors: Changmin Lee, Hyeonho Na, Kwan Yun, Junyong Noh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14733v1.pdf)  
  Keywords: ar, animation, geometry, motion, head, avatar, 4d  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: ar, segmentation, face, geometry, sparse-view, semantic  
- **[HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477v1)**  
  Authors: Sewoong Park, Geonhui Lee, Yaesop Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14477v1.pdf)  
  Keywords: ar, 3d gaussian, acceleration, gaussian splatting, head, efficient, nerf  

### Dynamic Scene

*Showing the latest 50 out of 180 papers*

- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: ar, animation, fast, geometry, dynamic, autonomous driving, robotics  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, dynamic, gaussian splatting, efficient, lightweight  
- **[TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video](https://arxiv.org/abs/2612.16838v1)**  
  Authors: Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16838v1.pdf)  
  Keywords: ar, motion, 3d reconstruction, dynamic, gaussian splatting, 4d  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, dynamic, gaussian splatting, efficient  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: ar, deformation, dynamic, gaussian splatting, semantic, 4d  
- **[AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose](https://arxiv.org/abs/2612.15958v1)**  
  Authors: Tarik Reza Toha, Gengwei Zhang, Zhenyu Wang, Tianlong Chen, Shahriar Nirjon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15958v1.pdf)  
  Keywords: ar, 3d gaussian, human, motion, avatar, body  
- **[Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization](https://arxiv.org/abs/2612.14733v1)**  
  Authors: Changmin Lee, Hyeonho Na, Kwan Yun, Junyong Noh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14733v1.pdf)  
  Keywords: ar, animation, geometry, motion, head, avatar, 4d  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, motion, 3d reconstruction, dynamic, efficient, compact, 4d  
- **[PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars](https://arxiv.org/abs/2612.14184v1)**  
  Authors: Zhaoxin Shi, Shutong Zhou, Zhongyi Zhang, Yanpu Yu, Tianyi Wei, Weiming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14184v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ZhaoxinShi-beep/PUG?style=social)](https://github.com/ZhaoxinShi-beep/PUG)  
  Keywords: ar, animation, 3d gaussian, face, geometry, motion, human, deformation, gaussian splatting, avatar, body  
- **[C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots](https://arxiv.org/abs/2612.13812v1)**  
  Authors: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13812v1.pdf)  
  Keywords: ar, motion, slam, gaussian splatting  

### Few-shot

- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: ar, face, geometry, sparse-view, gaussian splatting, sparse view  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: ar, 3d gaussian, gaussian splatting, sparse view, 3d reconstruction  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: ar, segmentation, face, geometry, sparse-view, semantic  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: ar, 3d gaussian, human, motion, gaussian splatting, body, few-shot  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: ar, 3d gaussian, geometry, sparse-view, gaussian splatting, 3d reconstruction  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: ar, sparse-view, segmentation, gaussian splatting  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, sparse-view, gaussian splatting, nerf, efficient  
- **[MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465v1)**  
  Authors: The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05465v1.pdf)  
  Keywords: ar, geometry, motion, dynamic, gaussian splatting, sparse view, autonomous driving, lightweight  
- **[HOD: The Hyperspectral Object Dataset](https://arxiv.org/abs/2612.04602v1)**  
  Authors: Enis Baty, Christopher Thirgood, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04602v1.pdf)  
  Keywords: ar, sparse-view  
- **[CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting](https://arxiv.org/abs/2612.03163v1)**  
  Authors: Yizhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03163v1.pdf) | [![GitHub](https://img.shields.io/github/stars/zqeslwyz/CalibGS?style=social)](https://github.com/zqeslwyz/CalibGS)  
  Keywords: ar, face, 3d gaussian, geometry, motion, sparse-view, gaussian splatting, nerf  

### Geometry Reconstruction

*Showing the latest 50 out of 212 papers*

- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181v1)**  
  Authors: Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17181v1.pdf)  
  Keywords: ar, animation, fast, geometry, dynamic, autonomous driving, robotics  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, gaussian splatting, understanding, efficient, lightweight  
- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: ar, face, geometry, high-fidelity, gaussian splatting  
- **[TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video](https://arxiv.org/abs/2612.16838v1)**  
  Authors: Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16838v1.pdf)  
  Keywords: ar, motion, 3d reconstruction, dynamic, gaussian splatting, 4d  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, dynamic, gaussian splatting, efficient  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: ar, geometry, 3d gaussian  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: ar, face, geometry, sparse-view, gaussian splatting, sparse view  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: ar, 3d gaussian, gaussian splatting, sparse view, 3d reconstruction  
- **[Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization](https://arxiv.org/abs/2612.14733v1)**  
  Authors: Changmin Lee, Hyeonho Na, Kwan Yun, Junyong Noh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14733v1.pdf)  
  Keywords: ar, animation, geometry, motion, head, avatar, 4d  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: ar, segmentation, face, geometry, sparse-view, semantic  

### Large Scene

- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: ar, outdoor, 3d gaussian, vr, geometry, high-fidelity, gaussian splatting, slam, tracking, mapping  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: ar, outdoor, real-time rendering, dynamic, high-fidelity, gaussian splatting, head  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: ar, face, 3d gaussian, geometry, gaussian splatting, urban scene  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: ar, segmentation, outdoor, geometry, understanding, semantic, 3d reconstruction  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: ar, face, 3d gaussian, outdoor, geometry, gaussian splatting  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: ar, face, 3d gaussian, segmentation, dynamic, gaussian splatting, urban scene, semantic, lighting  
- **[EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding](https://arxiv.org/abs/2612.03828v1)**  
  Authors: Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03828v1.pdf)  
  Keywords: large scene, ar, gaussian splatting, understanding, compression, semantic, efficient  
- **[SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)**  
  Authors: Aneesh Chavan, Claudia Castagna, Rohan Chandra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03074v1.pdf)  
  Keywords: ar, 3d gaussian, outdoor, geometry, motion, human, gaussian splatting  
- **[4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution](https://arxiv.org/abs/2612.01299v1)**  
  Authors: Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01299v1.pdf)  
  Keywords: ar, fast, 3d gaussian, outdoor, gaussian splatting  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: ar, outdoor, 3d gaussian, high-fidelity, 3d reconstruction  

### Model Compression

*Showing the latest 50 out of 178 papers*

- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, gaussian splatting, understanding, efficient, lightweight  
- **[MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948v1)**  
  Authors: Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16948v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, dynamic, gaussian splatting, efficient, lightweight  
- **[Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687v1)**  
  Authors: Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16687v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, dynamic, gaussian splatting, efficient  
- **[Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting](https://arxiv.org/abs/2612.16209v1)**  
  Authors: Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16209v1.pdf)  
  Keywords: ar, 3d gaussian, human, gaussian splatting, efficient  
- **[VolGauss: Learning Compact Gaussian Representations for Interactive Volume Visualization](https://arxiv.org/abs/2612.15337v1)**  
  Authors: Yuxuan Wang, Qibiao Li, Youcheng Cai, Ligang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15337v1.pdf)  
  Keywords: medical, ar, 3d gaussian, efficient, compact  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, motion, 3d reconstruction, dynamic, efficient, compact, 4d  
- **[HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477v1)**  
  Authors: Sewoong Park, Geonhui Lee, Yaesop Lee  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14477v1.pdf)  
  Keywords: ar, 3d gaussian, acceleration, gaussian splatting, head, efficient, nerf  
- **[L4Re:Low-Rank Motion Fields for Pose-Free Reconstruction of Editable 4D Gaussian Assets](https://arxiv.org/abs/2612.13131v1)**  
  Authors: Bingbing Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13131v1.pdf)  
  Keywords: ar, motion, deformation, dynamic, compact, 4d  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: ar, segmentation, 3d gaussian, vr, geometry, dynamic, high-fidelity, efficient, compact, 4d  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, high-fidelity, gaussian splatting, lightweight, 3d reconstruction  

### Quality Enhancement

- **[SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16913v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fbzahwy/SculptGS?style=social)](https://github.com/fbzahwy/SculptGS)  
  Keywords: ar, face, geometry, high-fidelity, gaussian splatting  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: ar, segmentation, 3d gaussian, vr, geometry, dynamic, high-fidelity, efficient, compact, 4d  
- **[GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting](https://arxiv.org/abs/2612.12680v1)**  
  Authors: Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12680v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, high-fidelity, gaussian splatting, lightweight, 3d reconstruction  
- **[DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2612.12538v1)**  
  Authors: Boyu He, Yunfan Ye, Xichen Tan, Zhiping Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12538v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, high-fidelity, gaussian splatting, semantic, nerf, efficient  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: ar, outdoor, 3d gaussian, vr, geometry, high-fidelity, gaussian splatting, slam, tracking, mapping  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: ar, outdoor, real-time rendering, dynamic, high-fidelity, gaussian splatting, head  
- **[RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383v1)**  
  Authors: Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10383v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zackh2002.github.io/RoadSplat_HomePage)  
  Keywords: ar, face, 3d gaussian, high-fidelity, gaussian splatting, semantic, autonomous driving  
- **[StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891v1)**  
  Authors: Haiyan Sun, Dan Wang, Xinrui Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06891v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, motion, high-fidelity, gaussian splatting, compact  
- **[D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos](https://arxiv.org/abs/2612.04449v1)**  
  Authors: Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04449v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, motion, dynamic, high-fidelity, gaussian splatting, compression, efficient, 4d  
- **[SwiftEvGS: Efficient Event-Based Pose-Free Gaussian Splatting](https://arxiv.org/abs/2612.08153v1)**  
  Authors: Xin Dong, Wenhao Xu, Yiqing Huang, Shankai Chen, Zixiao Jin, Siyu Zhu, Haisheng Fu, Zhiwei Xiong, Jie Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08153v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, dynamic, high-fidelity, gaussian splatting, head, efficient, compact  

### Ray Tracing

- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: ar, fast, 3d gaussian, ray tracing, gaussian splatting  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: ar, animation, fast, illumination, light transport, global illumination, efficient, path tracing, lighting, relighting, lightweight  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: ar, fast, 3d gaussian, ray tracing, gaussian splatting  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: reflection, ar, shadow, 3d gaussian, gaussian splatting, path tracing, lighting  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: ar, fast, 3d gaussian, ray tracing, gaussian splatting, head  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: ar, 3d gaussian, ray tracing, gaussian splatting, head, efficient, lighting  

### Relighting

*Showing the latest 50 out of 52 papers*

- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: ar, shadow, fast, 3d gaussian, face, illumination, mapping  
- **[AGT: Amodal 4D Reconstruction from Obstructed Driving Videos](https://arxiv.org/abs/2612.12136v1)**  
  Authors: Bodong Bi, Nuo Chen, Hongyu Xu, Xiaoqiang Kong, Baoru Huang, Anh Nguyen, Yang Zhou, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12136v1.pdf)  
  Keywords: reflection, ar, gaussian splatting, autonomous driving, 4d  
- **[OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling](https://arxiv.org/abs/2612.10359v1)**  
  Authors: Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10359v1.pdf)  
  Keywords: ar, lighting, 3d gaussian  
- **[PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790v3)**  
  Authors: Ke Luo, Wei Zhai, Yang Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08790v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://fateaxs.github.io/PhotoKoopman-ODE)  
  Keywords: reflection, ar, fast, 3d gaussian, vr, motion, deformation, gaussian splatting, dynamic, nerf, lightweight, 4d  
- **[A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126v1)**  
  Authors: Benjamin Kahl, Marcus Hebel, Michael Arens  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07126v1.pdf)  
  Keywords: ar, face, 3d gaussian, segmentation, dynamic, gaussian splatting, urban scene, semantic, lighting  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: ar, illumination, geometry, motion, gaussian splatting, slam, tracking, mapping  
- **[VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction](https://arxiv.org/abs/2612.03104v1)**  
  Authors: Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03104v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xieyouchen.github.io/vfom-gs)  
  Keywords: ar, shadow, relightable, real-time rendering, geometry, sparse-view, dynamic, efficient, compact, lighting, relighting, 4d  
- **[Reason2Relight: Relighting Gaussian Scenes with VLM Priors](https://arxiv.org/abs/2612.02417v1)**  
  Authors: Jonathan Schmidt, Simon Giebenhain, Matthias Niessner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02417v1.pdf)  
  Keywords: ar, face, 3d gaussian, illumination, relightable, geometry, semantic, lighting, relighting  
- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**  
  Authors: Ziyang Huang, Kaiming Xu, Yizhao Han, Xuan yang, Xiaoxiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41251v1.pdf)  
  Keywords: geometry, lighting, ar  
- **[MotionPatch: Motion-Aware Adversarial Patch Optimization in 4D Driving Scenes](https://arxiv.org/abs/2611.40836v1)**  
  Authors: Jinlei Wang, Jiahuan Long, Jiacheng Hou, Yuanhao Huang, Mingkai Sun, Ming Wang, Yang Yang, Wei Peng, Xu Liu, Chengyin Hu, Tingsong Jiang, Hongbo Chen, Wen Yao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40836v1.pdf)  
  Keywords: ar, 3d gaussian, illumination, geometry, motion, gaussian splatting, dynamic, autonomous driving, lighting, 4d  

### SLAM

*Showing the latest 50 out of 66 papers*

- **[SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324v1)**  
  Authors: Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16324v1.pdf)  
  Keywords: ar, shadow, fast, 3d gaussian, face, illumination, mapping  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: ar, face, 3d gaussian, gaussian splatting, semantic, mapping  
- **[C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots](https://arxiv.org/abs/2612.13812v1)**  
  Authors: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13812v1.pdf)  
  Keywords: ar, motion, slam, gaussian splatting  
- **[Grassmannian Splatting 2: A Needle Tracker Based on $\Gr(2,4)$ Geometric Rendering](https://arxiv.org/abs/2612.12248v1)**  
  Authors: Shantanu Dave, Aaron Maurice Berman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12248v1.pdf)  
  Keywords: ar, tracking, gaussian splatting  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: ar, outdoor, 3d gaussian, vr, geometry, high-fidelity, gaussian splatting, slam, tracking, mapping  
- **[OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)**  
  Authors: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10940v1.pdf)  
  Keywords: ar, 3d gaussian, human, motion, gaussian splatting, efficient, tracking, body  
- **[CityLoop: Sandbox for Tool-Grounded Urban Navigation](https://arxiv.org/abs/2612.09755v1)**  
  Authors: Gang Yang, Zhiqi Ge, Ziyang Pan, Juncheng Li, Qizhou Wang, Siliang Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09755v1.pdf) | [![GitHub](https://img.shields.io/github/stars/lalayang123456-ctrl/cityloop?style=social)](https://github.com/lalayang123456-ctrl/cityloop)  
  Keywords: ar, face, understanding, gaussian splatting, localization  
- **[EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921v1)**  
  Authors: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06921v1.pdf)  
  Keywords: ar, illumination, geometry, motion, gaussian splatting, slam, tracking, mapping  
- **[Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)**  
  Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06255v1.pdf)  
  Keywords: ar, face, 3d gaussian, motion, gaussian splatting, slam, tracking  
- **[KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization](https://arxiv.org/abs/2612.05821v1)**  
  Authors: Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci, Gabriele Costante, Yiming Wang, Simone Felicioni  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05821v1.pdf)  
  Keywords: ar, 3d gaussian, localization, gaussian splatting  

### Scene Understanding

*Showing the latest 50 out of 90 papers*

- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, gaussian splatting, understanding, efficient, lightweight  
- **[LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541v1)**  
  Authors: Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16541v1.pdf) | [![GitHub](https://img.shields.io/github/stars/loveberryc/LEO-Gaussian?style=social)](https://github.com/loveberryc/LEO-Gaussian)  
  Keywords: ar, deformation, dynamic, gaussian splatting, semantic, 4d  
- **[Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping](https://arxiv.org/abs/2612.15166v1)**  
  Authors: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15166v1.pdf)  
  Keywords: ar, segmentation, understanding, semantic, head  
- **[DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840v1)**  
  Authors: Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14840v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rvp-group.github.io/duo-detailing-unknown-objects)  
  Keywords: ar, face, 3d gaussian, gaussian splatting, semantic, mapping  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: ar, segmentation, face, geometry, sparse-view, semantic  
- **[2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling](https://arxiv.org/abs/2612.13794v1)**  
  Authors: Gaocheng Zhang, Qi Li, Longxi Zheng, Junjie Huang, Jiaxin Cai, Xingsi Xue, Wenxi Liu, Chunhua Shen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13794v1.pdf) | [![GitHub](https://img.shields.io/github/stars/chichengfengxue/GSSeg?style=social)](https://github.com/chichengfengxue/GSSeg)  
  Keywords: ar, segmentation, understanding, gaussian splatting, semantic  
- **[GG4D: Geometry-Guided Dynamic Novel-View Synthesis](https://arxiv.org/abs/2612.12890v1)**  
  Authors: Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12890v1.pdf)  
  Keywords: ar, segmentation, 3d gaussian, vr, geometry, dynamic, high-fidelity, efficient, compact, 4d  
- **[DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2612.12538v1)**  
  Authors: Boyu He, Yunfan Ye, Xichen Tan, Zhiping Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12538v1.pdf)  
  Keywords: ar, 3d gaussian, geometry, high-fidelity, gaussian splatting, semantic, nerf, efficient  
- **[GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094v1)**  
  Authors: Xuyang Tang, Keyu Chen, Yuxiang Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11094v1.pdf)  
  Keywords: ar, 3d gaussian, real-time rendering, understanding, efficient  
- **[RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383v1)**  
  Authors: Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10383v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zackh2002.github.io/RoadSplat_HomePage)  
  Keywords: ar, face, 3d gaussian, high-fidelity, gaussian splatting, semantic, autonomous driving  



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
