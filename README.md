### Hi, I'm MJ Park 👋

Business × Computer Science · Korea University · Seoul (KST)

I study Business and Computer Science at Korea University. I work across everything from data analysis to ML and LLMs.

Currently interested in **LLM optimization** — quantization and inference techniques that make models faster and lighter to run.

**[Portfolio](https://sciencemj.github.io/)** · **[Writing](https://sciencemj.github.io/writing.html)** · **[LinkedIn](https://www.linkedin.com/in/%EB%AF%BC%EC%A4%80-%EB%B0%95-438b08420/)** · **[Contact](https://sciencemj.github.io/contact.html)**

---

#### AI & LLM

| Project | What it does | |
|---|---|---|
| [**dotori**](https://github.com/sciencemj/dotori) | Runs Qwen4-35B-A3B (31 GB in 4-bit) on an Apple Silicon Mac in about 7.2 GB of memory at 20–28 tok/s, by keeping the MoE experts on the SSD and only the recently used ones in memory. | [Model](https://huggingface.co/sciencemj/Qwen4-35B-A3B-4bit-on-ssd) |
| [**argos**](https://github.com/sciencemj/argos) | A local-first macOS desk for school and side projects, where chat messages become tasks, events and notes, and AI agents work in the same place through built-in tools and an MCP server. | [Site](https://sciencemj.github.io/argos/) |
| [**moe-compress**](https://github.com/sciencemj/moe-compress) | Prunes routed experts in Qwen1.5-MoE (MLX) by usage, gate-weighted usage or REAP scores, and checks the pruned model against the original with GSM8K accuracy, KL and MMLU. | In progress |
| [**LLM Serving Benchmark**](https://github.com/sciencemj/llm-serving-research) | Benchmarked vLLM, SGLang, llama.cpp and HF transformers serving Qwen3-8B on one L4 with a custom asyncio load generator; at 32 concurrent users vLLM reached 354.7 tok/s vs 14.8 for HF. | [Report (KO)](https://github.com/sciencemj/llm-serving-research/blob/main/docs/blog/report_ko.md) |
| [**llm-distillation**](https://github.com/sciencemj/llm-distillation) | LoRA-tuned Qwen2.5-Coder-3B on Codeforces solution traces with Unsloth; validation loss 1.48 → 0.94 (perplexity 4.40 → 2.56) against the base model. | [Adapter](https://huggingface.co/sciencemj/qwen2.5-coder-3b-codeforces-lora) |
| [**tinyLLM**](https://github.com/sciencemj/tinyLLM) | Pretrained a 29.6M-parameter chat model from scratch in 3 hours on one RTX 3060 Ti. | |
| [**moeviz**](https://github.com/sciencemj/MoE-visualize) | Live viewer that shows which experts each token routes through in OLMoE-1B-7B (MLX), with saved, replayable traces. | |

<details>
<summary><b>More AI projects</b></summary>

- [**Transformer from Scratch**](https://github.com/sciencemj/transformer-from-scratch) — Built a transformer from torch primitives, tested by the properties the paper relies on.
- [**PetVision**](https://github.com/sciencemj/petvision) — Built ResNet and ResNeXt from scratch and compared them parameter-matched on Oxford-IIIT Pet across three GPUs; ResNeXt trained 2.33× slower on average.
- [**llm-vil**](https://github.com/sciencemj/llm-vil) — An LLM-driven pixel-art village where five agents with memory, reflection and relationships live out their days.

</details>

#### Data analysis

| Project | What it does | |
|---|---|---|
| [**LCC Review Sentiment Cluster**](https://github.com/sciencemj/LCC_Review_Sentiment_Cluster) | Prioritized high-intensity, low-cost airline complaint fixes. | [Report](https://sciencemj.github.io/LCC_Review_Sentiment_Cluster/report.html) |
| [**Steam Review**](https://github.com/sciencemj/steam-review) | Separated loud complaints from complaints that actually drive churn. | [Report](https://sciencemj.github.io/steam-review/index.html) |

<details>
<summary><b>More projects</b></summary>

- [**Toronto Airbnb Pricing**](https://github.com/sciencemj/toronto-airbnb-pricing) — Compared what listing features are worth in Toronto's short-term and monthly Airbnb markets. ([Report](https://sciencemj.github.io/toronto-airbnb-pricing/report.html))
- [**deeptool**](https://github.com/sciencemj/deeptool) — A thin helper library for handling PyTorch models object-oriented-style in Jupyter. ([Docs](https://sciencemj.github.io/deeptool/en))
- [**Seoul Bike Analysis**](https://github.com/sciencemj/seoul-bike-analysis) — Mapped station-level demand and supply gaps across Seoul.

All projects → [sciencemj.github.io/projects.html](https://sciencemj.github.io/projects.html)

</details>

#### KUBIG · Korea University Big Data Club

| Project | What it does | |
|---|---|---|
| [**ConflictDynamics**](https://github.com/SeoyeonKoh/ConflictDynamics) | Co-built an LLM multi-agent office simulator where memory and shifting relationships drive conflict, with a Phaser replay viewer. | Collab |
| [**Financial News RAG**](https://github.com/sciencemj/kr_news_rag) | Co-built a Korean financial-news RAG with BGE-M3 + BM25 hybrid retrieval, cited answers and a Streamlit demo; hybrid raised Hit@1 from 0.78 to 0.90 on a 50-question paired eval. | Collab |

#### Recent writing

- 2026-11 · [What Drives Airbnb Prices in Toronto?](https://sciencemj.github.io/toronto-airbnb-pricing/report.html) — Report
- 2026-08 · [Attention Is All You Need 논문 요약](https://sciencemj.github.io/posts/attention-is-all-you-need.html) — Post (KO)
- 2026-08 · [Batch Normalization](https://sciencemj.github.io/posts/batch-normalization.html) — Post (KO)

#### Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

data analysis · NLP · deep learning · LLM serving · LLM optimization
