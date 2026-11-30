# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-11-30 05:05:11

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
- [Acceleration](#acceleration) (89 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (165 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (175 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (31 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (207 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (30 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (183 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (45 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (5 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (50 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (69 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (91 papers) - Papers about scene understanding and semantic analysis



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
  Keywords: gaussian splatting, 3d gaussian, 3d reconstruction, ar, human, survey, body, face, medical  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: autonomous driving, 3d gaussian, ar, head, survey  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: survey, gaussian splatting, ar, face  
- **[Gaussian Splatting for Real-Time Scene Reconstruction: Methods, Systems, and Trade-offs](https://arxiv.org/abs/2610.17513v1)**  
  Authors: Ashim Dahal, Rabab Abdelfattah, Nick Rahimi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.17513v1.pdf)  
  Keywords: tracking, gaussian splatting, compression, 3d gaussian, localization, ar, dynamic, sparse-view, slam, survey, real-time rendering, mapping  
- **[OpenFlyScan: A Quality-Guided Aerial Reconstruction System for Consumer Drones](https://arxiv.org/abs/2609.24253v1)**  
  Authors: Zhongrui You, Zhen Li, Junli Liu, Zhigang Wang, Bin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2609.24253v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://openflyscan.github.io)  
  Keywords: gaussian splatting, high-fidelity, 3d gaussian, ar, survey, face  
- **[Quality Assessment of 3D Gaussian Splatting: Distortions, Benchmarks, and Open Challenges](https://arxiv.org/abs/2609.23027v1)**  
  Authors: Shuai Liu, Binqiang Liu, Qingyu Mao, Jiacong Chen, Yongsheng Liang, Youneng Bao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2609.23027v1.pdf)  
  Keywords: gaussian splatting, compression, 3d gaussian, ar, survey  

### Acceleration

*Showing the latest 50 out of 89 papers*

- **[Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes](https://arxiv.org/abs/2611.37103v1)**  
  Authors: Siying Li, Yuhang Chen, An Xie, Yujia Zhao, Yuanbiao Cao, Ying Ni, Jie Sun, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37103v1.pdf) | [![GitHub](https://img.shields.io/github/stars/siyingli99/EvRoot?style=social)](https://github.com/siyingli99/EvRoot)  
  Keywords: autonomous driving, 3d gaussian, ar, dynamic, fast, vr  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, dynamic, sparse-view, nerf, efficient  
- **[A Mesh for Every Moment](https://arxiv.org/abs/2611.34939v1)**  
  Authors: Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34939v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://memo-4d.github.io)  
  Keywords: gaussian splatting, geometry, ar, fast, dynamic, motion, face, 4d  
- **[WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion](https://arxiv.org/abs/2611.34810v1)**  
  Authors: Yuyang Yin, Chenjie Cao, Xuhui Zuo, Yuning Gong, Pengfei Wang, Junta Wu, Zhenwei Wang, Yao Zhao, Tengfei Wang, Yunchao Wei, Chunchao Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34810v1.pdf)  
  Keywords: 3d reconstruction, ar, fast  
- **[Feed-Forward Adaptive Gaussian Splatting for Interactive Medical Volume Rendering](https://arxiv.org/abs/2611.34478v1)**  
  Authors: Zhongpai Gao, Benjamin Planche, Meng Zheng, Anwesa Choudhuri, Chaoyi Zhou, Terrence Chen, Ziyan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34478v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaozhongpai.github.io/renderfmnext)  
  Keywords: lighting, gaussian splatting, ar, fast, head, face, medical  
- **[UPP-Gauss: Ultrasound Propagation Physics-informed Gaussian Splatting for B-mode Novel-View Synthesis](https://arxiv.org/abs/2611.33920v1)**  
  Authors: Guil Jung, Seok-Hwan Oh, Myeong-Gee Kim, Young-Min Kim, Hyeon-Jik Lee, Sang-Yun Kim, Hyeok-Jun Kwon, Hyuk-Sool Kwon, Hyeon-Min Bae  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33920v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient rendering, efficient  
- **[SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training](https://arxiv.org/abs/2611.33796v1)**  
  Authors: Ryosuke Watanabe, Tomoaki Konno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33796v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, compact, dynamic, fast, sparse-view, face, efficient  
- **[SplatWAM: Splatting World Action Models for Real-Time 3D Imagination](https://arxiv.org/abs/2611.33467v1)**  
  Authors: Frank Tsu-Fang Lu, Karthik Sundar Senthilkumar, Christopher Thirgood, Oscar Mendez, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33467v1.pdf)  
  Keywords: 3d gaussian, ar, compact, dynamic, fast, head, lightweight  
- **[FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots](https://arxiv.org/abs/2611.33380v1)**  
  Authors: Mario Gomez Andreu, Carlos Martinez Cuenca, Maximum Wilder-Smith, Victor Klemm, Vaishakh Patil, Marco Hutter, Jesus Tordesillas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33380v1.pdf) | [![GitHub](https://img.shields.io/github/stars/leggedrobotics/foci?style=social)](https://github.com/leggedrobotics/foci)  
  Keywords: gaussian splatting, 3d gaussian, 3d reconstruction, ar, fast, dynamic, robotics, nerf  
- **[VersionGS: Compact and Motion-Robust Dynamic Gaussian Splatting via Versioned Gaussians](https://arxiv.org/abs/2611.33374v1)**  
  Authors: Shihang Wei, Yichi Zhang, Fengqing Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33374v1.pdf)  
  Keywords: gaussian splatting, ar, compact, dynamic, fast, motion  

### Applications

*Showing the latest 50 out of 500 papers*

- **[Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes](https://arxiv.org/abs/2611.37103v1)**  
  Authors: Siying Li, Yuhang Chen, An Xie, Yujia Zhao, Yuanbiao Cao, Ying Ni, Jie Sun, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37103v1.pdf) | [![GitHub](https://img.shields.io/github/stars/siyingli99/EvRoot?style=social)](https://github.com/siyingli99/EvRoot)  
  Keywords: autonomous driving, 3d gaussian, ar, dynamic, fast, vr  
- **[UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting](https://arxiv.org/abs/2611.37087v1)**  
  Authors: Shunyuan Zheng, Boyao Zhou, Chenyang Wang, Kunyi Xie, Jiajun Zhang, Boning Liu, Xin Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37087v1.pdf)  
  Keywords: gaussian splatting, geometry, ar, human, body, lightweight  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: compression, 3d gaussian, semantic, ar, dynamic, face, understanding  
- **[Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning](https://arxiv.org/abs/2611.36978v1)**  
  Authors: Moniruzzaman Akash, Sujosh Nag, Sajay Arthanat, Momotaz Begum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36978v1.pdf)  
  Keywords: face, ar, human, motion  
- **[When 3DGS Meets Narrow Baselines](https://arxiv.org/abs/2611.36925v1)**  
  Authors: Xiao Zhang, Yulun Guo, Junze Zhu, Yanlin Qian, Hua Wu, Yue Ma, Chen Guoyin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36925v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, geometry, ar, motion  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, autonomous driving, 3d gaussian, ar, dynamic  
- **[ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220v1)**  
  Authors: Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36220v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, semantic, segmentation, ar, nerf, face  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, geometry, semantic, ar  
- **[GazeSplat: Binding Instantaneous Gaze to Persistent Object Instances for Out-of-View Mobile Manipulation](https://arxiv.org/abs/2611.36051v1)**  
  Authors: Changyu Liu, Qijin Song, Jingya Wang, Weibang Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36051v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d gaussian  
- **[Chaos Gaussian Splatting: Polynomial Regression with Gaussian Splats for Chaotic Maps with Gradient Discontinuities](https://arxiv.org/abs/2611.35989v1)**  
  Authors: Daniel Ortiz Valete, Gonzalo Travieso, Odemir Martinez Bruno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35989v1.pdf)  
  Keywords: ar, gaussian splatting, compact  

### Avatar Generation

*Showing the latest 50 out of 165 papers*

- **[UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting](https://arxiv.org/abs/2611.37087v1)**  
  Authors: Shunyuan Zheng, Boyao Zhou, Chenyang Wang, Kunyi Xie, Jiajun Zhang, Boning Liu, Xin Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37087v1.pdf)  
  Keywords: gaussian splatting, geometry, ar, human, body, lightweight  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: compression, 3d gaussian, semantic, ar, dynamic, face, understanding  
- **[Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning](https://arxiv.org/abs/2611.36978v1)**  
  Authors: Moniruzzaman Akash, Sujosh Nag, Sajay Arthanat, Momotaz Begum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36978v1.pdf)  
  Keywords: face, ar, human, motion  
- **[ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220v1)**  
  Authors: Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36220v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, semantic, segmentation, ar, nerf, face  
- **[GazeSplat: Binding Instantaneous Gaze to Persistent Object Instances for Out-of-View Mobile Manipulation](https://arxiv.org/abs/2611.36051v1)**  
  Authors: Changyu Liu, Qijin Song, Jingya Wang, Weibang Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36051v1.pdf)  
  Keywords: face, gaussian splatting, ar, 3d gaussian  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, 3d reconstruction, ar, human, survey, body, face, medical  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: high-fidelity, 3d gaussian, geometry, ar, face  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: gaussian splatting, geometry, ar, sparse-view, outdoor, face, efficient  
- **[A Mesh for Every Moment](https://arxiv.org/abs/2611.34939v1)**  
  Authors: Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34939v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://memo-4d.github.io)  
  Keywords: gaussian splatting, geometry, ar, fast, dynamic, motion, face, 4d  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: lighting, semantic, ar, neural rendering, face  

### Dynamic Scene

*Showing the latest 50 out of 175 papers*

- **[Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes](https://arxiv.org/abs/2611.37103v1)**  
  Authors: Siying Li, Yuhang Chen, An Xie, Yujia Zhao, Yuanbiao Cao, Ying Ni, Jie Sun, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37103v1.pdf) | [![GitHub](https://img.shields.io/github/stars/siyingli99/EvRoot?style=social)](https://github.com/siyingli99/EvRoot)  
  Keywords: autonomous driving, 3d gaussian, ar, dynamic, fast, vr  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: compression, 3d gaussian, semantic, ar, dynamic, face, understanding  
- **[Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning](https://arxiv.org/abs/2611.36978v1)**  
  Authors: Moniruzzaman Akash, Sujosh Nag, Sajay Arthanat, Momotaz Begum  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36978v1.pdf)  
  Keywords: face, ar, human, motion  
- **[When 3DGS Meets Narrow Baselines](https://arxiv.org/abs/2611.36925v1)**  
  Authors: Xiao Zhang, Yulun Guo, Junze Zhu, Yanlin Qian, Hua Wu, Yue Ma, Chen Guoyin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36925v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, geometry, ar, motion  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, autonomous driving, 3d gaussian, ar, dynamic  
- **[SplatTether: Tightly Coupled Visual-Inertial Localization with 3D Gaussian Splatting Maps via Learned Correspondence Uncertainty](https://arxiv.org/abs/2611.35452v1)**  
  Authors: Taisei Ando, Kenji Koide, Taku Okawara, Mizuho Aoki, Aoki Takanose, Shuji Oishi, Masashi Yokozuka, Atsushi Yamashita  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35452v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, ar, motion  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, dynamic, sparse-view, nerf, efficient  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: tracking, gaussian splatting, 3d gaussian, geometry, semantic, ar, slam, motion, mapping  
- **[A Mesh for Every Moment](https://arxiv.org/abs/2611.34939v1)**  
  Authors: Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34939v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://memo-4d.github.io)  
  Keywords: gaussian splatting, geometry, ar, fast, dynamic, motion, face, 4d  
- **[MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References](https://arxiv.org/abs/2611.34932v1)**  
  Authors: Michael Baumgartner, Dario Mylonopoulos, Sammy Christen, Markus Gross, Moritz Bacher  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34932v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, ar, dynamic, motion  

### Few-shot

- **[Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment](https://arxiv.org/abs/2611.35796v1)**  
  Authors: Genyuan Zhang, Xin Lin, Wenqi Huang, Zihao Wang, Fenglin Liu, Hongwei Bran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35796v1.pdf)  
  Keywords: geometry, ar, gaussian splatting, sparse-view  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, dynamic, sparse-view, nerf, efficient  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: gaussian splatting, geometry, ar, sparse-view, outdoor, face, efficient  
- **[OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction](https://arxiv.org/abs/2611.34155v1)**  
  Authors: Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34155v1.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, ar, sparse-view, efficient  
- **[SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training](https://arxiv.org/abs/2611.33796v1)**  
  Authors: Ryosuke Watanabe, Tomoaki Konno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33796v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, compact, dynamic, fast, sparse-view, face, efficient  
- **[Enhancing Sparse-View Gaussian Splatting with Feed-Forward Priors via Spectral Fusion and Distillation](https://arxiv.org/abs/2611.31428v1)**  
  Authors: Weikai Lin, Jun Dai, Sheng Zhao, Junjie Zhao, Yuhao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31428v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://linwk20.github.io/spectral-fusion-gs)  
  Keywords: ar, gaussian splatting, sparse-view  
- **[Not All Directions Are Flat: Decomposed-Gradient Flatness for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2611.28802v1)**  
  Authors: Ungbae Yoon, Kwanyoung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28802v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, robotics, sparse-view, sparse view  
- **[Stage-wise Lineage-aware Dropout for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2611.17752v1)**  
  Authors: Yan Xing, Zhi Chen, Fanglue Zhang, Junhong Zhao, Bing Xue, Mengjie Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17752v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, geometry, ar, sparse-view, nerf  
- **[ThermalSplat: Generalizable Pose-Free Gaussian Splatting for Sparse-View Thermal 3D Reconstruction](https://arxiv.org/abs/2611.15435v1)**  
  Authors: Prasanna S, Gopi Raju Matta, Divya Madhuri Vemunuri, Kaushik Mitra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.15435v1.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, ar, sparse-view, efficient  
- **[A Reproducible Reconstruction and Evaluation Framework for Photorealistic Lunar Analog Scene Reconstruction Toward Digital Twins](https://arxiv.org/abs/2611.00870v1)**  
  Authors: Antar Mazumder, Ryan Hartzell, Luke Boyd, Alexander Robinson, Neha Sharma, Chance Carnival, Frances Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.00870v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://rose-lab-admin.github.io/rose-lunar-dt-rec)  
  Keywords: gaussian splatting, 3d gaussian, geometry, ar, sparse view, human, motion  

### Geometry Reconstruction

*Showing the latest 50 out of 207 papers*

- **[UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting](https://arxiv.org/abs/2611.37087v1)**  
  Authors: Shunyuan Zheng, Boyao Zhou, Chenyang Wang, Kunyi Xie, Jiajun Zhang, Boning Liu, Xin Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37087v1.pdf)  
  Keywords: gaussian splatting, geometry, ar, human, body, lightweight  
- **[When 3DGS Meets Narrow Baselines](https://arxiv.org/abs/2611.36925v1)**  
  Authors: Xiao Zhang, Yulun Guo, Junze Zhu, Yanlin Qian, Hua Wu, Yue Ma, Chen Guoyin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36925v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, geometry, ar, motion  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, geometry, semantic, ar  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, 3d reconstruction, ar, human, survey, body, face, medical  
- **[Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment](https://arxiv.org/abs/2611.35796v1)**  
  Authors: Genyuan Zhang, Xin Lin, Wenqi Huang, Zihao Wang, Fenglin Liu, Hongwei Bran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35796v1.pdf)  
  Keywords: geometry, ar, gaussian splatting, sparse-view  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: high-fidelity, 3d gaussian, geometry, ar, face  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: gaussian splatting, geometry, ar, sparse-view, outdoor, face, efficient  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: tracking, gaussian splatting, 3d gaussian, geometry, semantic, ar, slam, motion, mapping  
- **[A Mesh for Every Moment](https://arxiv.org/abs/2611.34939v1)**  
  Authors: Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34939v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://memo-4d.github.io)  
  Keywords: gaussian splatting, geometry, ar, fast, dynamic, motion, face, 4d  
- **[WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion](https://arxiv.org/abs/2611.34810v1)**  
  Authors: Yuyang Yin, Chenjie Cao, Xuhui Zuo, Yuning Gong, Pengfei Wang, Junta Wu, Zhenwei Wang, Yao Zhao, Tengfei Wang, Yunchao Wei, Chunchao Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34810v1.pdf)  
  Keywords: 3d reconstruction, ar, fast  

### Large Scene

- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: gaussian splatting, geometry, ar, sparse-view, outdoor, face, efficient  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, semantic, ar, outdoor  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: ar, fast, slam, outdoor, mapping  
- **[Completion-Aware Compression for Progressive 3D Gaussian Splatting](https://arxiv.org/abs/2611.32628v1)**  
  Authors: Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32628v1.pdf)  
  Keywords: gaussian splatting, compression, 3d gaussian, 3d reconstruction, ar, compact, large scene  
- **[Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs](https://arxiv.org/abs/2611.12319v1)**  
  Authors: Junha Ryu, Hoi-Jun Yoo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.12319v1.pdf)  
  Keywords: urban scene, gaussian splatting, 3d gaussian, autonomous driving, ar, real-time rendering, lightweight  
- **[PLS-GS: Probabilistic Lidar Scaffolds for Compact, Surface-Aligned Gaussian Splatting](https://arxiv.org/abs/2611.10699v1)**  
  Authors: Krishnan Harikumar, Alejandro Fontan, Thierry Peynot, Emili Hernández, Niko Sünderhauf  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.10699v1.pdf) | [![GitHub](https://img.shields.io/github/stars/k-harikumar/PLS-GS?style=social)](https://github.com/k-harikumar/PLS-GS)  
  Keywords: gaussian splatting, 3d gaussian, ar, compact, fast, robotics, outdoor, face, mapping  
- **[IGSW: Multi-Weather Urban Scene Reconstruction with Intrinsic-Decoupled Gaussian Splatting](https://arxiv.org/abs/2611.04374v1)**  
  Authors: Zhongquan Wang, Long Cao, Peijia Xie, Senlei Ma, Jie Li, Guofa Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.04374v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://akaxi6.github.io/IGSW)  
  Keywords: gaussian splatting, high-fidelity, autonomous driving, semantic, ar, dynamic, illumination, urban scene, 4d  
- **[DomeGS: Perceptually Consistent Background Completion for Unbounded 3D Gaussian Splatting in Virtual Reality](https://arxiv.org/abs/2610.37172v1)**  
  Authors: Anastasiya Pechko, Agata Szymańska, Piotr Borycki, Joanna Szelewska, Michał Mnich, Sławomir Tadeja, Przemysław Spurek  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37172v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, 3d gaussian, geometry, ar, vr, outdoor  
- **[D4GS: Efficient Gaussian Splatting SLAM with Depth Priors](https://arxiv.org/abs/2610.36853v2)**  
  Authors: Da Li, Yihan Zang, Ivan Viola, Zeyu Wang, Dominik Engel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36853v2.pdf)  
  Keywords: tracking, gaussian splatting, ar, fast, slam, outdoor, efficient  
- **[SG^2SLAM: Spatial Geometry-Informed 3D Gaussian Splatting SLAM for Monocular Outdoor Navigation](https://arxiv.org/abs/2610.36312v1)**  
  Authors: Ziang Guo, Didar Seyidov, Yixiao Zhou, Xuefeng Zhang, Ali Alridha Abdulkarim, Chen Min, Zufeng Zhang, Dzmitry Tsetserukou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36312v1.pdf)  
  Keywords: tracking, gaussian splatting, 3d gaussian, geometry, ar, slam, outdoor, motion, mapping  

### Model Compression

*Showing the latest 50 out of 183 papers*

- **[UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting](https://arxiv.org/abs/2611.37087v1)**  
  Authors: Shunyuan Zheng, Boyao Zhou, Chenyang Wang, Kunyi Xie, Jiajun Zhang, Boning Liu, Xin Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37087v1.pdf)  
  Keywords: gaussian splatting, geometry, ar, human, body, lightweight  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: compression, 3d gaussian, semantic, ar, dynamic, face, understanding  
- **[Chaos Gaussian Splatting: Polynomial Regression with Gaussian Splats for Chaotic Maps with Gradient Discontinuities](https://arxiv.org/abs/2611.35989v1)**  
  Authors: Daniel Ortiz Valete, Gonzalo Travieso, Odemir Martinez Bruno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35989v1.pdf)  
  Keywords: ar, gaussian splatting, compact  
- **[SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382v1)**  
  Authors: Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35382v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, dynamic, sparse-view, nerf, efficient  
- **[Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287v1)**  
  Authors: César Díaz Blanco, Zehao Yu, Haofei Xu, Andreas Geiger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35287v1.pdf) | [![GitHub](https://img.shields.io/github/stars/blancocd/GAFFGSUS?style=social)](https://github.com/blancocd/GAFFGSUS)  
  Keywords: gaussian splatting, geometry, ar, sparse-view, outdoor, face, efficient  
- **[OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction](https://arxiv.org/abs/2611.34155v1)**  
  Authors: Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34155v1.pdf)  
  Keywords: gaussian splatting, 3d reconstruction, ar, sparse-view, efficient  
- **[UPP-Gauss: Ultrasound Propagation Physics-informed Gaussian Splatting for B-mode Novel-View Synthesis](https://arxiv.org/abs/2611.33920v1)**  
  Authors: Guil Jung, Seok-Hwan Oh, Myeong-Gee Kim, Young-Min Kim, Hyeon-Jik Lee, Sang-Yun Kim, Hyeok-Jun Kwon, Hyuk-Sool Kwon, Hyeon-Min Bae  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33920v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, efficient rendering, efficient  
- **[SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training](https://arxiv.org/abs/2611.33796v1)**  
  Authors: Ryosuke Watanabe, Tomoaki Konno  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33796v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, compact, dynamic, fast, sparse-view, face, efficient  
- **[Efficient Scene-Distribution-Aware Second-Order Optimization for 3D Gaussian Splatting](https://arxiv.org/abs/2611.33698v1)**  
  Authors: Hyunseung Son, Young Sun Choi, Youngsik Yun, Kibeom Hong, Youngjung Uh  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33698v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, head, efficient  
- **[SplatWAM: Splatting World Action Models for Real-Time 3D Imagination](https://arxiv.org/abs/2611.33467v1)**  
  Authors: Frank Tsu-Fang Lu, Karthik Sundar Senthilkumar, Christopher Thirgood, Oscar Mendez, Simon Hadfield  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33467v1.pdf)  
  Keywords: 3d gaussian, ar, compact, dynamic, fast, head, lightweight  

### Quality Enhancement

- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, autonomous driving, 3d gaussian, ar, dynamic  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, geometry, semantic, ar  
- **[MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens](https://arxiv.org/abs/2611.35307v1)**  
  Authors: Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen, Baoquan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35307v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://illusive-chase.github.io/MeRM-Homepage)  
  Keywords: high-fidelity, 3d gaussian, geometry, ar, face  
- **[Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction](https://arxiv.org/abs/2611.33824v1)**  
  Authors: Di Wu, Jeeeun Kim, Shu Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33824v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, ar, dynamic, motion, face  
- **[SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting](https://arxiv.org/abs/2611.28636v1)**  
  Authors: Yingying Shi, Zhong Zhou, Bin Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28636v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, semantic, ar, dynamic, efficient  
- **[DOOM-GS: Dynamic Out-of-core Optimization for Massive Gaussian Splatting](https://arxiv.org/abs/2611.22805v1)**  
  Authors: Doğa Yılmaz, Jialin Zhu, Binglun Wang, He Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22805v1.pdf)  
  Keywords: gaussian splatting, ar, dynamic, fast, high quality  
- **[RF3DGS: Reflection-Free 3D Gaussian Splatting with Self-Priors](https://arxiv.org/abs/2611.13772v2)**  
  Authors: Qiang Wen, Guotao Meng, Junhong Ruan, Hongyu Liu, Chenyang Lei, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.13772v2.pdf)  
  Keywords: gaussian splatting, high-fidelity, 3d gaussian, ar, reflection  
- **[Plant Orbiter: 3D Plant Reconstruction and Generation with Video Diffusion Orbit Cameras and 3D Gaussian Splatting](https://arxiv.org/abs/2611.12739v1)**  
  Authors: Zane K. J. Hartley, Yong En Kok, Lewis A. G. Stuart, Andrew P. French, Michael P. Pound  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.12739v1.pdf)  
  Keywords: ar, gaussian splatting, high quality, 3d gaussian  
- **[URL-Sim: Unified and Regulated LiDAR Simulation for High-Fidelity Reconstruction of Dynamic Driving Scenes](https://arxiv.org/abs/2611.12932v1)**  
  Authors: Kefei Qian, Xipeng Feng, Jie Li, Long Cao, Yuhan Chen, Xiangfei Huang, Guofa Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.12932v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, 3d gaussian, geometry, autonomous driving, ar, dynamic, nerf  
- **[Perception Over Geometry: Rethinking Gaussian Allocation in Mesh-based Splatting](https://arxiv.org/abs/2611.07979v1)**  
  Authors: Yuting Wang, Yang Zhao, Shanding Diao, Penglin Wang, Yuan Chen, Wei Jia, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.07979v1.pdf)  
  Keywords: gaussian splatting, deformation, 3d gaussian, geometry, ar, compact, high quality, face  

### Ray Tracing

- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: lighting, ar, fast, illumination, global illumination, light transport, path tracing, animation, relighting, efficient, lightweight  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: lighting, gaussian splatting, shadow, 3d gaussian, ar, reflection, path tracing  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, head, ray tracing  
- **[A Hybrid and Hierarchical Ray Tracing Method for Efficient 3D Gaussian Rendering](https://arxiv.org/abs/2610.13498v1)**  
  Authors: Tiancheng Zhao, Sixu Li, Yuzhou Chen, Hengyu Ding, Zhiming Pan, Chaojian Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.13498v1.pdf)  
  Keywords: lighting, gaussian splatting, 3d gaussian, ar, head, ray tracing, efficient  

### Relighting

- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: lighting, semantic, ar, neural rendering, face  
- **[Feed-Forward Adaptive Gaussian Splatting for Interactive Medical Volume Rendering](https://arxiv.org/abs/2611.34478v1)**  
  Authors: Zhongpai Gao, Benjamin Planche, Meng Zheng, Anwesa Choudhuri, Chaoyi Zhou, Terrence Chen, Ziyan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34478v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gaozhongpai.github.io/renderfmnext)  
  Keywords: lighting, gaussian splatting, ar, fast, head, face, medical  
- **[WildAnySplat: Feed-Forward 3D Gaussian Splatting in the Wild](https://arxiv.org/abs/2611.31023v1)**  
  Authors: Richard Shaw, Arthur Moreau, Athanasios Papaioannou, Thomas Tanay, Zhensong Zhang, Eduardo Pérez-Pellitero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31023v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, fast, illumination, head  
- **[NNS-GS: Non-Local Neural Scattering for Relightable Gaussian Splatting](https://arxiv.org/abs/2611.30351v1)**  
  Authors: Shiyu Liang, Yang Gao, Lili Wang, Aimin Hao, Beibei Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30351v1.pdf)  
  Keywords: lighting, gaussian splatting, shadow, geometry, ar, relightable, illumination, reflection, face  
- **[VeilGS: Solving Darkness as a Veil of 2D Basis Maps over Retinex 3DGS](https://arxiv.org/abs/2611.27719v1)**  
  Authors: Mohab Kishawy, Chengzhou Tang, Shahram Shirani, Jun Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27719v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, 3d reconstruction, ar, illumination, face, efficient  
- **[BladeR: Scalable, Shape-Guided 3D Reconstruction of Wind Turbine Blades from UAV Imagery](https://arxiv.org/abs/2611.27407v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27407v1.pdf)  
  Keywords: gaussian splatting, lighting, localization, 3d reconstruction, ar, efficient  
- **[Multi-View Relighting with Mergeable Radiance Fields](https://arxiv.org/abs/2611.25523v1)**  
  Authors: Yinan Wang, Rohan Kadkol, Hyunjin Yoo, Jean-François Lalonde, James J. Clark  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25523v1.pdf)  
  Keywords: gaussian splatting, lighting, 3d gaussian, geometry, ar, light transport, relighting, nerf, efficient  
- **[VideoRNG: Relightable Neural Gaussians from Generative Video Models](https://arxiv.org/abs/2611.25338v1)**  
  Authors: Bowen Xue, Saeed Hadadan, Fabrice Rousselle, Ravi Ramamoorthi, Zahra Montazeri, Miloš Hašan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25338v1.pdf)  
  Keywords: geometry, ar, compact, relightable, illumination, light transport, face  
- **[Beyond Appearance: Evidence-Guided Programmatic 3D Scene Reconstruction with Agentic Lighting Reasoning](https://arxiv.org/abs/2611.24565v1)**  
  Authors: Zeting Luo, Yifan Li, Shuai Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24565v1.pdf)  
  Keywords: lighting, shadow, geometry, ar, illumination, reflection, relighting  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: lighting, ar, fast, illumination, global illumination, light transport, path tracing, animation, relighting, efficient, lightweight  

### SLAM

*Showing the latest 50 out of 69 papers*

- **[SplatTether: Tightly Coupled Visual-Inertial Localization with 3D Gaussian Splatting Maps via Learned Correspondence Uncertainty](https://arxiv.org/abs/2611.35452v1)**  
  Authors: Taisei Ando, Kenji Koide, Taku Okawara, Mizuho Aoki, Aoki Takanose, Shuji Oishi, Masashi Yokozuka, Atsushi Yamashita  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35452v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, ar, motion  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: tracking, gaussian splatting, 3d gaussian, geometry, semantic, ar, slam, motion, mapping  
- **[MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References](https://arxiv.org/abs/2611.34932v1)**  
  Authors: Michael Baumgartner, Dario Mylonopoulos, Sammy Christen, Markus Gross, Moritz Bacher  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34932v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, ar, dynamic, motion  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, semantic, ar, outdoor  
- **[Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation](https://arxiv.org/abs/2611.32718v1)**  
  Authors: Itai Mizlish, Boaz Ben-Moshe  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32718v1.pdf) | [![GitHub](https://img.shields.io/github/stars/itaim18/DANIEL?style=social)](https://github.com/itaim18/DANIEL)  
  Keywords: ar, fast, slam, outdoor, mapping  
- **[GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM](https://arxiv.org/abs/2611.32335v2)**  
  Authors: Weicong Zhang, Yuan Huang, Yu Zheng, Lin Chenxiao, Yingying Li, Lilong Fan, Liangdong Zhuang, Yufan Chen, Ruiping Liu, Junwei Zheng, Jiaming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32335v2.pdf)  
  Keywords: tracking, gaussian splatting, geometry, ar, dynamic, slam, face, mapping  
- **[View Management with Gaussian Placement and Opacity Regularization for Online 3DGS](https://arxiv.org/abs/2611.32025v1)**  
  Authors: Dong Hwi Kim, Park Sangwon, Chaehyeon Song, Ayoung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32025v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, geometry, localization, ar, slam, face, mapping  
- **[BladeR: Scalable, Shape-Guided 3D Reconstruction of Wind Turbine Blades from UAV Imagery](https://arxiv.org/abs/2611.27407v1)**  
  Authors: Jonathan Sterckx, Michiel Vlaminck, Hiep Luong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27407v1.pdf)  
  Keywords: gaussian splatting, lighting, localization, 3d reconstruction, ar, efficient  
- **[Facet-SLAM: Real-Time Triangle Splatting SLAM](https://arxiv.org/abs/2611.23935v1)**  
  Authors: Edward Beng Wai Tan, Siew-Kei Lam  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23935v1.pdf) | [![GitHub](https://img.shields.io/github/stars/edward62740/Facet-SLAM?style=social)](https://github.com/edward62740/Facet-SLAM)  
  Keywords: tracking, gaussian splatting, 3d gaussian, geometry, localization, ar, fast, slam, face  
- **[ReTouchGS: Ultralight Render-free Aesthetic Color Enhancement and Transfer for 3D Gaussian Splatting](https://arxiv.org/abs/2611.23054v1)**  
  Authors: Chuanzhi Xu, Boyu Wei, Chengkun Yue, Xuanhua Yin, Yiyang Li, Haodong Chen, Qiang Qu, Weidong Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23054v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, geometry, ar, mapping  

### Scene Understanding

*Showing the latest 50 out of 91 papers*

- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: compression, 3d gaussian, semantic, ar, dynamic, face, understanding  
- **[ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220v1)**  
  Authors: Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36220v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, semantic, segmentation, ar, nerf, face  
- **[Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting](https://arxiv.org/abs/2611.36186v1)**  
  Authors: Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36186v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, geometry, semantic, ar  
- **[$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM](https://arxiv.org/abs/2611.35174v1)**  
  Authors: Karthik Shaji, Zelin Zhao, Yongxin Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35174v1.pdf)  
  Keywords: tracking, gaussian splatting, 3d gaussian, geometry, semantic, ar, slam, motion, mapping  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: lighting, semantic, ar, neural rendering, face  
- **[Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild](https://arxiv.org/abs/2611.33145v1)**  
  Authors: Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33145v1.pdf)  
  Keywords: gaussian splatting, localization, 3d gaussian, semantic, ar, outdoor  
- **[NRG-Twins: Pixel-Level Ground Truth for Rigidity Violations in Generated Videos](https://arxiv.org/abs/2611.32431v1)**  
  Authors: Chenrui Fan, Qiyang Hu, Luca Scharr, Paolo Favaro  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32431v1.pdf)  
  Keywords: 3d reconstruction, ar, segmentation, motion  
- **[Tornado4D: Physics-Guided 4D Gaussian Reconstruction of a Laboratory Tornado from Sparse One-Sided Videos](https://arxiv.org/abs/2611.31435v1)**  
  Authors: Yucheng Zhu, Maria J. Molina, Christopher Metzler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31435v1.pdf)  
  Keywords: understanding, geometry, 3d reconstruction, ar, motion, 4d  
- **[SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting](https://arxiv.org/abs/2611.28636v1)**  
  Authors: Yingying Shi, Zhong Zhou, Bin Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28636v1.pdf)  
  Keywords: gaussian splatting, high-fidelity, semantic, ar, dynamic, efficient  
- **[A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments](https://arxiv.org/abs/2611.23930v1)**  
  Authors: Yuze Wu, Mo Zhu, Xingxing Li, Yuheng Du, Zhaoqi Wang, Yuxin Fan, Wenjun Li, Kenghou Hoi, Zhichao Han, Xin Zhou, Fei Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23930v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wyz000.github.io/VLN-AR)  
  Keywords: gaussian splatting, 3d gaussian, semantic, ar, dynamic, lightweight  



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
