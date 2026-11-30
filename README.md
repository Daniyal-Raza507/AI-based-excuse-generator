# 🌍 Ultimate Excuse Generator (Multi-Modal LLM & NLP Pipeline)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Daniyal-Raza507/AI-based-excuse-generator/blob/main/LaunchED_Polished.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Transformers](https://img.shields.io/badge/Hugging%20Face-Qwen2.5--1.5B-yellow?logo=huggingface&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-FP16%20GPU-ee4c2c?logo=pytorch&logoColor=white)

An interactive, end-to-end Generative AI and NLP pipeline powered by **Qwen/Qwen2.5-1.5B-Instruct**, **Google Translator**, and **gTTS (Google Text-to-Speech)**. Given a context, urgency tier, sentiment profile, and target language, the system generates complete, multi-modal excuse packages—including urgent SMS alerts, tone-matched apologies, structured synthetic evidence (formal letters, chat transcripts, and GPS logs), playable voice notes, and a feedback-driven effectiveness leaderboard.

---

## ✨ Key Features & Engineering Highlights

* **Local Open-Weights LLM Inference:** Deploys `Qwen/Qwen2.5-1.5B-Instruct` via Hugging Face `transformers` using half-precision (`torch.float16`) and automatic GPU device mapping (`device_map="auto"`).
* **Multi-Dimensional Prompt Conditioning:** Dynamically constructs system prompts across four axes:
  * **Context:** `WORK`, `SCHOOL`, `SOCIAL`, `FAMILY`
  * **Urgency:** `LOW`, `MEDIUM`, `HIGH`
  * **Believability / Sentiment:** `1` (Chaotic/Creative), `2` (Grounded/Professional), `3` (Dramatic/Guilt-Driven)
  * **Apology Tone:** 5 selectable modes ranging from *Professional & Respectful* to *Relationship-Saving*
* **Multi-Lingual Translation & Audio Synthesis:** Translates generated scenarios into **6 languages** (`EN`, `ES`, `FR`, `DE`, `JA`, `HI`) using `deep-translator` and synthesizes `.mp3` voice playback via `gTTS`.
* **Schema-Enforced Evidence Generation:** Uses strict prompt constraints and stateful line parsing to separate generated supporting artifacts into `DOCUMENT`, `CHAT`, and `LOCATION` logs.
* **Session Analytics, Ranking & Export:** Tracks all generated runs in memory, supports instant reloading (`load <id>`), scores real-world effectiveness (`rate <id> <1-5>`), ranks top performers (`rank`), recommends winning patterns (`predict`), and exports structured logs to `excuse_history.csv`.

---

## 📂 Repository Structure

```text
AI-based-excuse-generator/
├── LaunchED_Polished.ipynb   # Main interactive notebook with full pipeline & outputs
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

---

## 🚀 Quickstart

### Option 1: Run in Google Colab (Recommended)
1. Click the **Open in Colab** badge at the top of this page.
2. Enable a GPU runtime (**Runtime > Change runtime type > T4 GPU**).
3. Run all cells sequentially (`Ctrl + F9`).

### Option 2: Local Installation
```bash
git clone https://github.com/Daniyal-Raza507/AI-based-excuse-generator.git
cd AI-based-excuse-generator
pip install -r requirements.txt
jupyter notebook LaunchED_Polished.ipynb
```

---

## 💻 CLI Usage & Commands

Once the interactive loop starts in Section 7, enter a scenario prompt or management command:

```text
Format: <context> <urgency> <sentiment> <language> <reason>
Example: SCHOOL HIGH 2 EN I missed the exam because
```

| Command | Description |
| :--- | :--- |
| `history` | View all saved excuses from the current session along with their ratings |
| `load <id>` | Instantly retrieve a saved excuse package and replay its audio without re-running inference |
| `rate <id> <1-5>` | Score an excuse from 1 to 5 stars based on real-world effectiveness |
| `rank` | Display the Top 5 highest-rated excuses leaderboard |
| `predict` | Recommend the highest-rated or most frequently preferred scenario pattern |
| `quit` | Exit the interactive CLI session |

---

## 🛠️ Tech Stack

* **LLM & Inference:** `transformers`, `torch` (`float16`), `accelerate` (`Qwen/Qwen2.5-1.5B-Instruct`)
* **Localization & Audio:** `deep-translator` (`GoogleTranslator`), `gTTS`, `IPython.display`
* **Data Handling & Persistence:** `pandas` (DataFrame inspection & CSV export)
