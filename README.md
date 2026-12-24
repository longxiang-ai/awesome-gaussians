# Awesome Gaussian Splatting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Gaussian Splatting. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-gaussians/)**: an interactive paper map, monthly trends, topic network and co-author network of every tracked paper.

> Last Update: 2026-12-24 04:03:26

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

- [3DGS Surveys](#3dgs-surveys) (7 papers) - Survey papers and benchmarks about 3D Gaussian Splatting
- [Acceleration](#acceleration) (99 papers) - Papers about speeding up rendering or training
- [Applications](#applications) (500 papers) - Papers about specific applications
- [Avatar Generation](#avatar-generation) (170 papers) - Papers about human avatar generation
- [Dynamic Scene](#dynamic-scene) (181 papers) - Papers about dynamic scene reconstruction and rendering
- [Few-shot](#few-shot) (32 papers) - Papers about few-shot or sparse view reconstruction
- [Geometry Reconstruction](#geometry-reconstruction) (213 papers) - Papers about 3D geometry reconstruction
- [Large Scene](#large-scene) (28 papers) - Papers about large-scale scene reconstruction
- [Model Compression](#model-compression) (177 papers) - Papers about model compression and optimization
- [Quality Enhancement](#quality-enhancement) (45 papers) - Papers focusing on improving rendering quality
- [Ray Tracing](#ray-tracing) (7 papers) - Papers about ray tracing and ray casting in Gaussian Splatting
- [Relighting](#relighting) (51 papers) - Papers about relighting and illumination effects in Gaussian Splatting
- [SLAM](#slam) (69 papers) - Papers about SLAM using Gaussian Splatting
- [Scene Understanding](#scene-understanding) (88 papers) - Papers about scene understanding and semantic analysis



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3DGS Surveys

- **[RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?](https://arxiv.org/abs/2612.36406v2)**  
  Authors: Jinghang Li, Yang Liu, Ziqi Gao, Zihan Huang, Dunbo Ning, Jintao Zhao, Xiangjun Deng, Gang Wang, Xuejiao Xu, Jiajin Su, Haiwei Kuang, Rong Tang, Haoqin Ji, Chuangrong Chen, Weijie Fu, Peiliang Li, Xiaozhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36406v2.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, survey  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: ar, survey, gaussian splatting, motion, shadow, geometry, face  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: 3d gaussian, ar, fast, survey, efficient, gaussian splatting, large scene  
- **[3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166v1)**  
  Authors: Niels Bartels, Urs Riedlinger, Georgios Toubekis, Philipp Hagedorn, Patrick Herbers, Fabio Pinto da Silva, Carlos Berta Dohrn, Lorenz Krefft, Ludwig Hoegner, Cornelius Preidel, Philipp Schäfer, Florian Schill, Arnulph Fuhrmann  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07166v1.pdf)  
  Keywords: 3d gaussian, ar, survey, segmentation, gaussian splatting, geometry, face  
- **[Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962v1)**  
  Authors: Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35962v1.pdf)  
  Keywords: 3d gaussian, medical, ar, face, survey, body, gaussian splatting, 3d reconstruction, human  
- **[Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks](https://arxiv.org/abs/2611.28129v1)**  
  Authors: Binay Kumar Singh, Niels Da Vitoria Lobo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28129v1.pdf) | [![GitHub](https://img.shields.io/github/stars/binayksingh/Awesome-Urban-State-Representation?style=social)](https://github.com/binayksingh/Awesome-Urban-State-Representation)  
  Keywords: 3d gaussian, ar, autonomous driving, survey, head  
- **[Spectro-Spatial Survey Fusion](https://arxiv.org/abs/2611.21798v1)**  
  Authors: Georgios N. Vassilakis, Miles Cranmer, Vasily Belokurov  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21798v1.pdf)  
  Keywords: gaussian splatting, survey, ar, face  

### Acceleration

*Showing the latest 50 out of 99 papers*

- **[Painter's GS: Progressive Residual Learning for Gaussian Splatting](https://arxiv.org/abs/2612.37777v1)**  
  Authors: Jongyoon Kim, Hyunbae Kim, Jungdam Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37777v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, real-time rendering  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, compression, efficient rendering, localization  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, fast, segmentation, head, efficient, gaussian splatting, nerf  
- **[CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)**  
  Authors: Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35100v1.pdf)  
  Keywords: 3d gaussian, ar, fast, dynamic, gaussian splatting, motion  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: ar, lighting, efficient, gaussian splatting, efficient rendering, illumination, shadow, semantic, relighting  
- **[MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696v1)**  
  Authors: Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33696v1.pdf)  
  Keywords: ar, fast, slam, gaussian splatting, tracking  
- **[VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification](https://arxiv.org/abs/2612.33250v1)**  
  Authors: Xiaobin Deng, Changyu Diao, Min Li, Duanqing Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33250v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://xiaobin2001.github.io/VDGS-Web)  
  Keywords: 3d gaussian, ar, fast, gaussian splatting, nerf, geometry  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: 3d gaussian, ar, fast, outdoor, geometry  
- **[GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930v1)**  
  Authors: Xiangyu Mu, Haijun Zhang, Dongliang Zhou, Wandong Zhang, Zhao Zhang, Yahong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31930v1.pdf) | [![GitHub](https://img.shields.io/github/stars/MML-Group/GaussianTryOn?style=social)](https://github.com/MML-Group/GaussianTryOn)  
  Keywords: ar, lightweight, fast, gaussian splatting, geometry  
- **[Higher Order Gaussian Splatting](https://arxiv.org/abs/2612.30342v1)**  
  Authors: Finn M. Sherry, Bart M. N. Smets  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.30342v1.pdf)  
  Keywords: gaussian splatting, compression, real-time rendering, ar  

### Applications

*Showing the latest 50 out of 500 papers*

- **[Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning](https://arxiv.org/abs/2612.39232v1)**  
  Authors: Qi Shao, Guangyan Chen, Pengyu Shen, Zichen Zhou, Xiaofan Li, Mingyu Zhang, Yi Yang, Yufeng Yue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39232v1.pdf)  
  Keywords: ar, dynamic, motion, 4d, human  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: ar, autonomous driving, high-fidelity, head, compression, gaussian splatting, 4d, geometry, face  
- **[VCSplat: Learning Geometry through View-Consistent Color Estimation for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.38456v1)**  
  Authors: Joonsik Nam, Suwoong Yeom, Seunggyu Choi, Geonho Cha, Dongyoon Wee, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38456v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, geometry  
- **[ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455v1)**  
  Authors: Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38455v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://lhmd.top/zpressorpp)  
  Keywords: 3d gaussian, ar, gaussian splatting, compression, face  
- **[SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting](https://arxiv.org/abs/2612.38340v1)**  
  Authors: Yukun Shi, Zhentao Huang, Minglun Gong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38340v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ricky-S/SelfFence?style=social)](https://github.com/Ricky-S/SelfFence)  
  Keywords: gaussian splatting, ar, face  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: ar, mapping, gaussian splatting, semantic, illumination, shadow, geometry, face  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: ar, motion, shadow, 4d, face  
- **[4DCVS: Feed-Forward 4D Reconstruction of High-Speed Scenes via Complementary Vision Sensors](https://arxiv.org/abs/2612.38305v1)**  
  Authors: Xuezhen Wang, Yapeng Meng, Li Ma, Yuguo Chen, Xiangru Chen, Yihan Lin, Zheyu Yang, Pedro V. Sander, Rong Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38305v1.pdf)  
  Keywords: 3d gaussian, ar, dynamic, motion, 4d  
- **[Painter's GS: Progressive Residual Learning for Gaussian Splatting](https://arxiv.org/abs/2612.37777v1)**  
  Authors: Jongyoon Kim, Hyunbae Kim, Jungdam Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37777v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, real-time rendering  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, compression, efficient rendering, localization  

### Avatar Generation

*Showing the latest 50 out of 170 papers*

- **[Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning](https://arxiv.org/abs/2612.39232v1)**  
  Authors: Qi Shao, Guangyan Chen, Pengyu Shen, Zichen Zhou, Xiaofan Li, Mingyu Zhang, Yi Yang, Yufeng Yue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39232v1.pdf)  
  Keywords: ar, dynamic, motion, 4d, human  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: ar, autonomous driving, high-fidelity, head, compression, gaussian splatting, 4d, geometry, face  
- **[ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455v1)**  
  Authors: Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38455v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://lhmd.top/zpressorpp)  
  Keywords: 3d gaussian, ar, gaussian splatting, compression, face  
- **[SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting](https://arxiv.org/abs/2612.38340v1)**  
  Authors: Yukun Shi, Zhentao Huang, Minglun Gong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38340v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ricky-S/SelfFence?style=social)](https://github.com/Ricky-S/SelfFence)  
  Keywords: gaussian splatting, ar, face  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: ar, mapping, gaussian splatting, semantic, illumination, shadow, geometry, face  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: ar, motion, shadow, 4d, face  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: compact, ar, outdoor, semantic, localization, tracking, face  
- **[3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1)**  
  Authors: Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37198v1.pdf)  
  Keywords: 3d gaussian, compact, ar, lightweight, lighting, gaussian splatting, nerf, face  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, fast, segmentation, head, efficient, gaussian splatting, nerf  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: 3d gaussian, ar, body, dynamic, gaussian splatting, 4d, understanding  

### Dynamic Scene

*Showing the latest 50 out of 181 papers*

- **[Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning](https://arxiv.org/abs/2612.39232v1)**  
  Authors: Qi Shao, Guangyan Chen, Pengyu Shen, Zichen Zhou, Xiaofan Li, Mingyu Zhang, Yi Yang, Yufeng Yue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.39232v1.pdf)  
  Keywords: ar, dynamic, motion, 4d, human  
- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: ar, autonomous driving, high-fidelity, head, compression, gaussian splatting, 4d, geometry, face  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: ar, motion, shadow, 4d, face  
- **[4DCVS: Feed-Forward 4D Reconstruction of High-Speed Scenes via Complementary Vision Sensors](https://arxiv.org/abs/2612.38305v1)**  
  Authors: Xuezhen Wang, Yapeng Meng, Li Ma, Yuguo Chen, Xiangru Chen, Yihan Lin, Zheyu Yang, Pedro V. Sander, Rong Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38305v1.pdf)  
  Keywords: 3d gaussian, ar, dynamic, motion, 4d  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, compression, semantic, geometry  
- **[SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1)**  
  Authors: Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37051v1.pdf)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, motion, geometry  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: 3d gaussian, ar, body, dynamic, gaussian splatting, 4d, understanding  
- **[CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100v1)**  
  Authors: Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35100v1.pdf)  
  Keywords: 3d gaussian, ar, fast, dynamic, gaussian splatting, motion  
- **[DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1)**  
  Authors: Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34987v1.pdf)  
  Keywords: gaussian splatting, ar, efficient, dynamic  
- **[NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1)**  
  Authors: Yuanhang Lei, Zixuan Wang, BaoFei Liu, Minghao Feng, Caoliwen Wang, Peter Yichen Chen, Siyuan Huang, Ruizhen Hu, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34570v1.pdf)  
  Keywords: deformation, compact, ar, geometry  

### Few-shot

- **[PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)**  
  Authors: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34582v1.pdf)  
  Keywords: ar, sparse-view, geometry  
- **[Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924v1)**  
  Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.22924v1.pdf)  
  Keywords: 3d gaussian, ar, gaussian splatting, 3d reconstruction, sparse view  
- **[Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828v1)**  
  Authors: Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17828v1.pdf)  
  Keywords: 3d gaussian, ar, gaussian splatting, motion, sparse-view, sparse view, geometry  
- **[UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805v1)**  
  Authors: Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15805v1.pdf)  
  Keywords: ar, gaussian splatting, sparse-view, sparse view, geometry, face  
- **[Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426v1)**  
  Authors: Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15426v1.pdf)  
  Keywords: 3d gaussian, ar, gaussian splatting, 3d reconstruction, sparse view  
- **[PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645v1)**  
  Authors: Zuan Gu, Boyang Li, Tianhan Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14645v1.pdf)  
  Keywords: ar, segmentation, semantic, sparse-view, geometry, face  
- **[Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)**  
  Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11498v1.pdf)  
  Keywords: 3d gaussian, ar, body, few-shot, gaussian splatting, motion, human  
- **[GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438v2)**  
  Authors: Tanushree Banerjee, Inbum Park, Pranav Asthana, Abhinav Shrivastava, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08438v2.pdf)  
  Keywords: 3d gaussian, ar, gaussian splatting, 3d reconstruction, sparse-view, geometry  
- **[Anatomical Support in Sparse-View X-ray-to-CT Reconstruction: A Controlled Gaussian Splatting Study](https://arxiv.org/abs/2612.08175v1)**  
  Authors: Dohyun Kweon, Kyeonghun Kim, Jungwoo Suh, Daeun Lee, Minhyuk Kang, Yoonsu Kim, Taekgyu Lee, Yului Jeong, Ken Ying-Kai Liao, Pa Hong, Hyuk-Jae Lee, Nam-Joon Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08175v1.pdf)  
  Keywords: gaussian splatting, segmentation, ar, sparse-view  
- **[EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541v1)**  
  Authors: Tanveer Younis, Zhanglin Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05541v1.pdf)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, nerf, sparse-view, geometry  

### Geometry Reconstruction

*Showing the latest 50 out of 213 papers*

- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: ar, autonomous driving, high-fidelity, head, compression, gaussian splatting, 4d, geometry, face  
- **[VCSplat: Learning Geometry through View-Consistent Color Estimation for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.38456v1)**  
  Authors: Joonsik Nam, Suwoong Yeom, Seunggyu Choi, Geonho Cha, Dongyoon Wee, Suk-Ju Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38456v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, geometry  
- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: ar, mapping, gaussian splatting, semantic, illumination, shadow, geometry, face  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, compression, semantic, geometry  
- **[SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1)**  
  Authors: Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37051v1.pdf)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, motion, geometry  
- **[DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space](https://arxiv.org/abs/2612.36641v1)**  
  Authors: Yiyuan Liang, Changxin Gao, Nong Sang, Yang Xiao, Honglin Li, Tao Chen, Zhennan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36641v1.pdf)  
  Keywords: 3d gaussian, ar, geometry  
- **[Martel: A Persistent 3D World Generator](https://arxiv.org/abs/2612.35454v1)**  
  Authors: Martel Team, Zixuan Huang, Shreya Sharma, Mandy Xia, Paul Zhang, Jerry Chen, Nikunj Gupta, Eetu Martola, Chongjie Ye, Li Fei-Fei, Justin Johnson  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35454v1.pdf)  
  Keywords: 3d gaussian, ar, geometry  
- **[SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595v1)**  
  Authors: Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34595v1.pdf)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, geometry  
- **[PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582v1)**  
  Authors: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song, Wenjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34582v1.pdf)  
  Keywords: ar, sparse-view, geometry  
- **[NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation](https://arxiv.org/abs/2612.34570v1)**  
  Authors: Yuanhang Lei, Zixuan Wang, BaoFei Liu, Minghao Feng, Caoliwen Wang, Peter Yichen Chen, Siyuan Huang, Ruizhen Hu, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34570v1.pdf)  
  Keywords: deformation, compact, ar, geometry  

### Large Scene

- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: compact, ar, outdoor, semantic, localization, tracking, face  
- **[Caladan: Multimodal 3D World Generation](https://arxiv.org/abs/2612.32502v1)**  
  Authors: Amogh Joshi, Julian Ost, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32502v1.pdf)  
  Keywords: 3d gaussian, ar, fast, outdoor, geometry  
- **[RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727v1)**  
  Authors: Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27727v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Irautak/Panoramic_rec4D?style=social)](https://github.com/Irautak/Panoramic_rec4D)  
  Keywords: ar, urban scene, body, dynamic, motion, 4d, geometry  
- **[PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)**  
  Authors: Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24706v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://elezou.github.io/PNFSurf)  
  Keywords: 3d gaussian, ar, outdoor, nerf, geometry, face  
- **[LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870v1)**  
  Authors: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.23870v1.pdf)  
  Keywords: 3d gaussian, ar, fast, survey, efficient, gaussian splatting, large scene  
- **[RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255v1)**  
  Authors: Pengchong Hu, Zhizhong Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11255v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)  
  Keywords: vr, 3d gaussian, ar, slam, high-fidelity, outdoor, mapping, gaussian splatting, tracking, geometry  
- **[VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951v1)**  
  Authors: Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10951v1.pdf) | [![GitHub](https://img.shields.io/github/stars/pulangk97/VoLoDSplat?style=social)](https://github.com/pulangk97/VoLoDSplat)  
  Keywords: ar, high-fidelity, outdoor, dynamic, head, gaussian splatting, real-time rendering  
- **[SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655v1)**  
  Authors: Yixiao Wang, Xuejun Huang, Yi Wan, Yongjun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10655v1.pdf)  
  Keywords: 3d gaussian, ar, urban scene, gaussian splatting, geometry, face  
- **[ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524v1)**  
  Authors: Tianchi Luan, Yuze Wang, Yue Qi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09524v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uan021112.github.io/ParS3R)  
  Keywords: ar, segmentation, outdoor, semantic, 3d reconstruction, understanding, geometry  
- **[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286v2)**  
  Authors: Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino, Martin R. Oswald, Giorgio Grisetti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08286v2.pdf)  
  Keywords: 3d gaussian, ar, outdoor, gaussian splatting, geometry, face  

### Model Compression

*Showing the latest 50 out of 177 papers*

- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: ar, autonomous driving, high-fidelity, head, compression, gaussian splatting, 4d, geometry, face  
- **[ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455v1)**  
  Authors: Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38455v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://lhmd.top/zpressorpp)  
  Keywords: 3d gaussian, ar, gaussian splatting, compression, face  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, compression, efficient rendering, localization  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, compression, semantic, geometry  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: compact, ar, outdoor, semantic, localization, tracking, face  
- **[3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1)**  
  Authors: Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37198v1.pdf)  
  Keywords: 3d gaussian, compact, ar, lightweight, lighting, gaussian splatting, nerf, face  
- **[SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051v1)**  
  Authors: Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37051v1.pdf)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, motion, geometry  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, fast, segmentation, head, efficient, gaussian splatting, nerf  
- **[DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987v1)**  
  Authors: Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34987v1.pdf)  
  Keywords: gaussian splatting, ar, efficient, dynamic  
- **[SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595v1)**  
  Authors: Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34595v1.pdf)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, geometry  

### Quality Enhancement

- **[GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685v1)**  
  Authors: Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38685v1.pdf)  
  Keywords: ar, autonomous driving, high-fidelity, head, compression, gaussian splatting, 4d, geometry, face  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, compression, semantic, geometry  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: 3d gaussian, ar, segmentation, high-fidelity, gaussian splatting, geometry, face  
- **[Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815v1)**  
  Authors: Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33815v1.pdf)  
  Keywords: compact, ar, high-fidelity, dynamic, compression, gaussian splatting, 4d  
- **[GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084v1)**  
  Authors: Difu Tan, Chengkun Li, Binzhu Xie, Yuqi Tong, Qi Dou, Shi Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32084v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, gaussian splatting, geometry, medical  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, illumination, geometry, face  
- **[Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009v1)**  
  Authors: Pingping Cai, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.29009v1.pdf)  
  Keywords: vr, 3d gaussian, compact, ar, high-fidelity, efficient, gaussian splatting, motion, robotics, geometry  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: 3d gaussian, compact, ar, high-fidelity, lighting, efficient, gaussian splatting, illumination, relightable, geometry  
- **[Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle](https://arxiv.org/abs/2612.24753v1)**  
  Authors: Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.24753v1.pdf)  
  Keywords: 3d gaussian, ar, autonomous driving, high-fidelity, dynamic, acceleration, gaussian splatting  
- **[EmbodiChain: Generative Simulation and Model Learning for Physical AI](https://arxiv.org/abs/2612.18550v1)**  
  Authors: Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18550v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, motion, relightable  

### Ray Tracing

- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: ar, fast, lighting, dynamic, ray tracing, neural rendering, real-time rendering  
- **[Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292v1)**  
  Authors: Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.20292v1.pdf)  
  Keywords: 3d gaussian, ar, ray tracing, 3d reconstruction, geometry  
- **[Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction](https://arxiv.org/abs/2611.40342v1)**  
  Authors: Miguel Lemus, Yohan Poirier-Ginter, Jean-François Lalonde  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40342v1.pdf)  
  Keywords: 3d gaussian, ar, fast, gaussian splatting, ray tracing  
- **[Neural Render Proxies for Interactive and Differentiable Lighting](https://arxiv.org/abs/2611.17185v1)**  
  Authors: Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Derek Nowrouzezahrai, Markus Gross, Marios Papas  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17185v1.pdf)  
  Keywords: path tracing, ar, lightweight, fast, lighting, efficient, light transport, illumination, relighting, animation, global illumination  
- **[FastGRT: Accelerating Training of 3D Gaussian Ray Tracing](https://arxiv.org/abs/2611.11586v1)**  
  Authors: Meet Banthia, Xiaoteng Liu, Hexu Zhao, Aurojit Panda, Jinyang Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11586v1.pdf)  
  Keywords: 3d gaussian, ar, fast, gaussian splatting, ray tracing  
- **[GraftRay: Physically Based Mesh Insertion into Gaussian Splatting Scenes via Path Tracing](https://arxiv.org/abs/2610.37036v3)**  
  Authors: Jinxin Ai, Matthias Nießner  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.37036v3.pdf)  
  Keywords: path tracing, 3d gaussian, ar, lighting, gaussian splatting, reflection, shadow  
- **[Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach](https://arxiv.org/abs/2610.36880v1)**  
  Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36880v1.pdf)  
  Keywords: 3d gaussian, ar, fast, head, gaussian splatting, ray tracing  

### Relighting

*Showing the latest 50 out of 51 papers*

- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: ar, mapping, gaussian splatting, semantic, illumination, shadow, geometry, face  
- **[4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats](https://arxiv.org/abs/2612.38326v1)**  
  Authors: Haruki Fukuda, Tadashi Hosoya  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38326v1.pdf)  
  Keywords: ar, motion, shadow, 4d, face  
- **[3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198v1)**  
  Authors: Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37198v1.pdf)  
  Keywords: 3d gaussian, compact, ar, lightweight, lighting, gaussian splatting, nerf, face  
- **[RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering](https://arxiv.org/abs/2612.35623v1)**  
  Authors: Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35623v1.pdf)  
  Keywords: neural rendering, lighting, ar, face  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: ar, lighting, efficient, gaussian splatting, efficient rendering, illumination, shadow, semantic, relighting  
- **[R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838v1)**  
  Authors: Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu, Zhangji Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31838v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, illumination, geometry, face  
- **[Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission](https://arxiv.org/abs/2612.27441v1)**  
  Authors: Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27441v1.pdf)  
  Keywords: 3d gaussian, compact, ar, high-fidelity, lighting, efficient, gaussian splatting, illumination, relightable, geometry  
- **[GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745v1)**  
  Authors: Fariborz Taherkhani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32745v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Ulteraa/GaugeLock-GS?style=social)](https://github.com/Ulteraa/GaugeLock-GS)  
  Keywords: ar, survey, gaussian splatting, motion, shadow, geometry, face  
- **[ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685v1)**  
  Authors: Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25685v1.pdf)  
  Keywords: ar, lighting, gaussian splatting, illumination, relighting, relightable, geometry, face  
- **[Inferred Shading: GPU-Guided Neural Rendering](https://arxiv.org/abs/2612.25612v1)**  
  Authors: Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.25612v1.pdf)  
  Keywords: ar, fast, lighting, dynamic, ray tracing, neural rendering, real-time rendering  

### SLAM

*Showing the latest 50 out of 69 papers*

- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: ar, mapping, gaussian splatting, semantic, illumination, shadow, geometry, face  
- **[Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525v2)**  
  Authors: Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37525v2.pdf) | [![GitHub](https://img.shields.io/github/stars/ZizhuoLi/ReCoLoc?style=social)](https://github.com/ZizhuoLi/ReCoLoc)  
  Keywords: 3d gaussian, ar, efficient, gaussian splatting, compression, efficient rendering, localization  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: compact, ar, outdoor, semantic, localization, tracking, face  
- **[EARMS: Exploring Unknown Radio Fields via 3DGS-Guided Active Data Acquisition](https://arxiv.org/abs/2612.36877v1)**  
  Authors: Zijun Che, Junning Liang, Jiashen Chen, Xiaobo Liu, Chao Shen, Ximin Lyu, Ye Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36877v1.pdf)  
  Keywords: gaussian splatting, 3d gaussian, ar, mapping  
- **[PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562v1)**  
  Authors: Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34562v1.pdf)  
  Keywords: 3d gaussian, ar, head, dynamic, motion, tracking, 4d, geometry  
- **[HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM](https://arxiv.org/abs/2612.34292v1)**  
  Authors: Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34292v1.pdf)  
  Keywords: ar, slam, gaussian splatting, tracking, nerf, geometry, face  
- **[MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696v1)**  
  Authors: Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33696v1.pdf)  
  Keywords: ar, fast, slam, gaussian splatting, tracking  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: 3d gaussian, ar, shape reconstruction, gaussian splatting, motion, deformation, semantic, 4d, tracking  
- **[Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.27421v1)**  
  Authors: Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.27421v1.pdf)  
  Keywords: 3d gaussian, compact, ar, lightweight, head, mapping, dynamic, efficient, gaussian splatting, compression  
- **[PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152v1)**  
  Authors: Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.26152v1.pdf)  
  Keywords: 3d gaussian, ar, mapping, gaussian splatting, real-time rendering, geometry, face  

### Scene Understanding

*Showing the latest 50 out of 88 papers*

- **[SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330v1)**  
  Authors: Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma, In Kee Kim, Suchendra M. Bhandarkar, Lakshmish Ramaswamy, Deepak R. Mishra, Nancy K. O'Hare  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.38330v1.pdf)  
  Keywords: ar, mapping, gaussian splatting, semantic, illumination, shadow, geometry, face  
- **[DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418v1)**  
  Authors: Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37418v1.pdf)  
  Keywords: 3d gaussian, ar, high-fidelity, dynamic, gaussian splatting, compression, semantic, geometry  
- **[LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273v1)**  
  Authors: Yuan Tang, Kaiwen Zhang, Chonglin Sun, Haibo Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.37273v1.pdf)  
  Keywords: compact, ar, outdoor, semantic, localization, tracking, face  
- **[OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625v1)**  
  Authors: Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.36625v1.pdf)  
  Keywords: 3d gaussian, ar, fast, segmentation, head, efficient, gaussian splatting, nerf  
- **[StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960v1)**  
  Authors: Matthew Strong, James Brown, John Paul Francis  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.35960v1.pdf)  
  Keywords: 3d gaussian, ar, body, dynamic, gaussian splatting, 4d, understanding  
- **[3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372v1)**  
  Authors: Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.34372v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YouJ-SEU/3DIS?style=social)](https://github.com/YouJ-SEU/3DIS)  
  Keywords: ar, lighting, efficient, gaussian splatting, efficient rendering, illumination, shadow, semantic, relighting  
- **[The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904v1)**  
  Authors: Jinwoo Lee, Suin Lee, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.33904v1.pdf)  
  Keywords: 3d gaussian, ar, segmentation, high-fidelity, gaussian splatting, geometry, face  
- **[Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation](https://arxiv.org/abs/2612.32879v1)**  
  Authors: RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32879v1.pdf)  
  Keywords: 3d gaussian, ar, segmentation, semantic, gaussian splatting, understanding  
- **[Spend Bits Where the Renderer Looks: Observability-Guided Rate-Distortion Optimization for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.32499v1)**  
  Authors: Simo Zhu, Hengyu Zhou, Hao Pan, Weikai Chen, Hui Zhang, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.32499v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://sim233.github.io/ORDO-GS)  
  Keywords: compact, ar, lightweight, dynamic, gaussian splatting, compression, deformation, 4d, understanding  
- **[4DSplatTracker: Self-Supervised Image-Conditioned 4D Gaussian Splatting for Behavioral Tracking of Freely Moving Animals](https://arxiv.org/abs/2612.31825v1)**  
  Authors: Kyung Chul Lee, Yuchen Wang, Vu Trung Nghia Nguyen, Roarke Horstmeyer, Kevin C. Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.31825v1.pdf)  
  Keywords: 3d gaussian, ar, shape reconstruction, gaussian splatting, motion, deformation, semantic, 4d, tracking  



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
