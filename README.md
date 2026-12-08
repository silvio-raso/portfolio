## Hi, I'm Silvio Raso

**PhD student at the University of Calabria**, where I also earned my MSc in Computer Engineering.

[![Website](https://img.shields.io/badge/website-silvio--raso.github.io-1D68C7?logo=githubpages&logoColor=white)](https://silvio-raso.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Silvio%20Raso-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/silvio-raso-4aa496339)
[![Email](https://img.shields.io/badge/email-silvio.raso%40dimes.unical.it-555?logo=maildotru&logoColor=white)](mailto:silvio.raso@dimes.unical.it)

---

### Selected projects
My MSc thesis and the projects from my MSc in Computer Engineering. Each repository explains how the project works and how to run it. Projects marked 🔒 are not public yet: the thesis, and the group projects.

#### MSc thesis
| | Project | Highlights | Stack |
|---|---|---|---|
| 🔒 | **graph-transformers-msc-thesis** | Four ways of combining **GNNs and Transformers** for node classification, on IMDb graphs of TV series and on ogbn-arxiv. After graduating I went back to the code and the data to check them, and I am re-running the experiments with the problems I found fixed | PyTorch Geometric |

#### Machine learning & deep learning
| | Project | Highlights | Stack |
|---|---|---|---|
| 🔒 | **graph-transformer-imdb-genres** | **Graph Transformer** that predicts the genre of 3,033 IMDb TV series from their plots and from the actors and directors they share; compared with a GCN and a plot-only network over 5 runs: 94.0% test accuracy, against 93.4% from the plot alone | DGL, PyTorch |
| 🔒 | **conditional-ddpm** | Diffusion model that turns random noise into 64×64 faces with **5 controllable attributes** (bangs, eyeglasses, beard, smiling, young); conditional U-Net with self-attention, classifier-free guidance and EMA weights | PyTorch |
| | **[negative-learning-anomaly-detection](https://github.com/silvio-raso/negative-learning-anomaly-detection)** | Autoencoders trained to **fail on known anomalies** (Negative Learning); a 450-run experimental study reaching ROC-AUC 0.80–0.99 with only 8 labelled anomalies | TensorFlow, Keras |
| 🔒 | **covid-mortality-classifier** | COVID-19 mortality prediction on **1M patient records**: data cleaning, imputation and class balancing, then 15 classifiers and two neural networks compared | scikit-learn, XGBoost, Keras |

#### Big data & distributed systems
| | Project | Highlights | Stack |
|---|---|---|---|
| | **[p2p-file-sharing](https://github.com/silvio-raso/p2p-file-sharing)** | Peer-to-peer file sharing over **raw sockets and threads**: an index server tracks who is online, and every peer searches and downloads files directly from the others; deployed on Azure with one Docker container per node | Java, Docker |
| 🔒 | **harvey-tweets-spark** | Analytics and an interactive dashboard on **~3M Hurricane Harvey tweets**: activity over time, hashtags, AIDR crisis labels, VADER sentiment and MLlib classifiers | PySpark, Streamlit |

#### High-performance computing
| | Project | Highlights | Stack |
|---|---|---|---|
| 🔒 | **fish-school-search-simd** | Fish School Search optimisation with **16 hand-written SIMD kernels** and OpenMP multithreading, **8–10× faster** than plain C | C, x86 assembly (SSE/AVX), OpenMP |

#### AI for games
| | Project | Highlights | Stack |
|---|---|---|---|
| 🔒 | **hadron-negascout-player** | Game-playing agent for Hadron with iterative-deepening **NegaScout** search and a parity heuristic; includes a local referee that speaks the tournament protocol | Java, Python |

---

### Tools
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Apache Spark](https://img.shields.io/badge/-Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/-C%20%2F%20x86%20SIMD-A8B9CC?logo=c&logoColor=black)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white)
