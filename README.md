
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:112D4E,100:00D9FF&height=220&section=header&text=Chinmay%20Mhatre&fontSize=48&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=AI%20Engineer%20%7C%20Software%20Engineer%20%7C%20Researcher&descAlignY=60&descSize=18"/>

<a href="https://github.com/codeC02003">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=650&lines=Engineering+Intelligent+Systems;Exploring+Neural+Network+Interpretability;Building+Multi-Agent+Architectures;Optimizing+Software+Performance;Turning+Research+into+Engineering" alt="Typing animation"/>
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=vercel&logoColor=00D9FF)](https://my-portfolio-mu-ten-24.vercel.app/)
[![Email](https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=00D9FF)](mailto:chinmaymhatre@arizona.edu)
[![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=00D9FF)](https://github.com/codeC02003)

![Availability](https://img.shields.io/badge/Full--Time%20Opportunities-May%202027-00D9FF?style=flat-square)

</div>

---

## `01` — About Me

```python
class Engineer:
    def __init__(self):
        self.name = "Chinmay Mhatre"
        self.education = "MS Computer Science @ University of Arizona"
        self.graduation = "May 2027"
        self.focus = [
            "Agentic AI & Multi-Agent Systems",
            "Neural Network Interpretability",
            "High-Performance Software Systems",
            "Multimodal AI & Information Retrieval"
        ]
        self.currently = "Researching intelligent system failures"
        self.open_to = ["AI Engineering", "Software Engineering"]

    def mission(self):
        return "Build. Understand. Optimize. Repeat."
```

I build and investigate intelligent systems at the intersection of artificial intelligence, software engineering, and experimental research.

My current graduate research focuses on understanding, diagnosing, and optimizing multi-agent scientific workflows, with research collaboration involving **Argonne National Laboratory**.

---

## `02` — Engineering & Research at a Glance

<div align="center">

| **31** | **2,480** | **40K+** | **860K** |
|:---:|:---:|:---:|:---:|
| LLMs Evaluated | Agent Runs Analyzed | Agent Messages Processed | Documents Indexed |

| **16×** | **3.58×** | **40.4%** | **92%+** |
|:---:|:---:|:---:|:---:|
| Causal Discovery Efficiency | Indexing Speedup | Query Latency Reduction | Gait Detection Accuracy |

<sub>Results from individual and collaborative research and engineering projects. See repositories for methodology, baselines, and limitations.</sub>

</div>

---

## `03` — Featured Projects

### 🧠 Neural Anatomy

**Automated Neural Network Interpretability**

![PyTorch](https://img.shields.io/badge/PyTorch-0D1117?style=flat-square&logo=pytorch)
![Research](https://img.shields.io/badge/Independent-Research-00D9FF?style=flat-square)
![Transformers](https://img.shields.io/badge/Transformers-0D1117?style=flat-square&logo=huggingface)

Can one neural network learn to understand another?

An experimental framework for discovering causally important neural features through sparse representation learning, active intervention selection, and controlled activation ablations.

- Trained a character-level Transformer on Python source code.
- Achieved **16× higher causal feature discovery efficiency** than random search.
- Identified features with **3.50× greater intervention impact** than magnitude-matched random directions.
- Replicated findings across two independently trained models.

<details>
<summary><b>Explore experimental architecture</b></summary>

<br/>

```mermaid
flowchart LR
    A[Source Code] --> B[Transformer]
    B --> C[Activation Extraction]
    C --> D[Sparse Autoencoder]
    D --> E[Feature Discovery]
    E --> F[Active Intervention Selection]
    F --> G[Causal Ablation]
    G --> H[Statistical Validation]
    G -. Feedback .-> F
```

The framework investigates causal feature importance. Correspondence with the model's underlying reasoning algorithm remains an open research question.

</details>

[![Repository](https://img.shields.io/badge/Explore_Research-00D9FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/codeC02003/Nueral_study)

---

### ⚡ High-Performance Information Retrieval Engine

**Parallel Indexing & Query Optimization**

![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python)
![C++](https://img.shields.io/badge/C++17-0D1117?style=flat-square&logo=cplusplus)
![Parallel Computing](https://img.shields.io/badge/Parallel_Computing-00D9FF?style=flat-square)

A high-performance Boolean retrieval engine built by a four-member engineering team, combining Python-based document indexing with a C++ query execution engine.

**My contribution:** Complete Python indexing pipeline.

| Benchmark | Team Result |
|:---|---:|
| Documents indexed | 859,955 |
| Indexing speedup | 3.58× |
| Initialization speedup | 3.80× |
| Complex query latency reduction | 40.4% |
| Query throughput improvement | 31.8% |

<details>
<summary><b>Explore system architecture</b></summary>

<br/>

```mermaid
flowchart LR
    A[Document Corpus] --> B[Python Preprocessing]
    B --> C[Parallel Sharding]
    C --> D[Compressed Inverted Indexes]
    D --> E[Binary Index Storage]
    E --> F[C++ Memory-Mapped Engine]
    F --> G[Parallel Query Execution]
    G --> H[Search Results]
```

</details>

[![Repository](https://img.shields.io/badge/Explore_Engine-00D9FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/vedant-jad99/CSC583-Query-Optimization-by-Sharding-and-Parallelization)

---

### 🔍 FinRAG

**Multimodal Financial Document Intelligence**

![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi)
![React](https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker)
![Status](https://img.shields.io/badge/Status-Deployed-238636?style=flat-square)

An independently developed multimodal RAG application for financial document reasoning.

- Hybrid sparse and dense retrieval using BM25 and FAISS.
- Reciprocal Rank Fusion and cross-encoder reranking.
- Adaptive routing between vision-language and extractive QA models.
- Dynamic PDF table extraction and conversational state management.
- Docker-based deployment on Hugging Face Spaces.

<details>
<summary><b>Explore retrieval architecture</b></summary>

<br/>

```mermaid
flowchart TD
    A[User Query] --> B[BM25 Retrieval]
    A --> C[FAISS Semantic Search]
    B --> D[Reciprocal Rank Fusion]
    C --> D
    D --> E[Cross-Encoder Reranking]
    E --> F{Query Router}
    F --> G[Vision Language Model]
    F --> H[Extractive QA Model]
    G --> I[Answer]
    H --> I
```

</details>

[![Repository](https://img.shields.io/badge/Explore_FinRAG-00D9FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/codeC02003/Financial-report-RAG)

---

### 🦿 IMU Gait Analysis

**Wearable Sensing & Applied Machine Learning**

![TensorFlow](https://img.shields.io/badge/TensorFlow-0D1117?style=flat-square&logo=tensorflow)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-0D1117?style=flat-square&logo=raspberrypi)
![Research](https://img.shields.io/badge/Research-Team_Lead-00D9FF?style=flat-square)

Led a three-member research team developing a real-time motion analysis system.

- Multi-IMU sensor integration using Raspberry Pi.
- Python and TensorFlow data processing and ML pipelines.
- Over **92% experimentally validated gait event detection accuracy**.
- OpenSim-based 3D musculoskeletal simulations.

[![Repository](https://img.shields.io/badge/Explore_Project-00D9FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/codeC02003/Gait-Analysis-using-IMU-Sensors)

---

## `04` — Research Lab

```text
RESEARCH AREA                      STATUS
──────────────────────────────────────────────
Multi-Agent Workflow Diagnostics   [ACTIVE]
Neural Network Interpretability    [EXPERIMENTAL]
Scientific Chart Understanding     [ACTIVE]
```

<details>
<summary><b>Multi-Agent Systems & Workflow Observability</b></summary>

Researching failure propagation, agent communication, orchestration reliability, and performance bottlenecks in scientific multi-agent systems.

- 31 language models
- 2,480 execution runs
- 40,254 agent messages
- Statistical evaluation and failure attribution
- Interactive D3.js diagnostic visualizations

</details>

<details>
<summary><b>Neural Network Interpretability</b></summary>

Investigating automated causal feature discovery, sparse activation decomposition, and intervention-effect prediction.

</details>

<details>
<summary><b>Multimodal AI & Scientific Chart Understanding</b></summary>

Investigating scientific chart reconstruction, line tracking, visual reasoning, and structured information extraction from chart images.

</details>

---

## `05` — Technology Arsenal

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=python,cpp,c,js,ts&theme=dark"/>

**Artificial Intelligence & Machine Learning**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow&theme=dark"/>

<br/>

![Transformers](https://img.shields.io/badge/Transformers-0D1117?style=for-the-badge&logo=huggingface)
![NumPy](https://img.shields.io/badge/NumPy-0D1117?style=for-the-badge&logo=numpy)
![Pandas](https://img.shields.io/badge/Pandas-0D1117?style=for-the-badge&logo=pandas)
![SciPy](https://img.shields.io/badge/SciPy-0D1117?style=for-the-badge&logo=scipy)

**Backend & Frontend Engineering**

<img src="https://skillicons.dev/icons?i=fastapi,nodejs,react,vite,html,css&theme=dark"/>

**Infrastructure & Developer Tools**

<img src="https://skillicons.dev/icons?i=docker,git,github,mysql,sqlite,linux&theme=dark"/>

</div>

---

## `06` — Live GitHub Telemetry

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=codeC02003&show_icons=true&hide_border=true&bg_color=0D1117&title_color=00D9FF&icon_color=00D9FF&text_color=C9D1D9&hide_rank=true"/>

<img width="40%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=codeC02003&layout=compact&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=C9D1D9&langs_count=8"/>

<br/>

<img width="85%" src="https://streak-stats.demolab.com?user=codeC02003&theme=github-dark-blue&hide_border=true&background=0D1117&ring=00D9FF&fire=00D9FF&currStreakLabel=00D9FF"/>

<br/>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=codeC02003&bg_color=0D1117&color=00D9FF&line=00D9FF&point=FFFFFF&area=true&hide_border=true"/>

</div>

---

## `07` — Contribution Matrix

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codeC02003/codeC02003/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/codeC02003/codeC02003/output/github-snake.svg"/>
  <img alt="Animated GitHub contribution graph" src="https://raw.githubusercontent.com/codeC02003/codeC02003/output/github-snake-dark.svg"/>
</picture>

</div>

---

<div align="center">

### Build systems. Question assumptions. Measure everything.

**Open to AI Engineering & Software Engineering opportunities — May 2027**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:112D4E,100:00D9FF&height=120&section=footer"/>

</div>
