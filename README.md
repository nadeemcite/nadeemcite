# Nadeem Sajjad

**Lead Software Engineer · AI & LLM Systems · 12+ years**

<p align="center">
  <a href="https://devnadeem.com">Website</a> ·
  <a href="https://www.linkedin.com/in/nadeem-sajjad/">LinkedIn</a> ·
  <a href="https://x.com/nadym_sazad">X</a> ·
  <a href="mailto:nadeem.sajjad.1991@gmail.com">Email</a> ·
  <a href="https://www.youtube.com/@BackpropDaily">YouTube (Backprop Daily)</a>
</p>

---

Lead engineer with 12+ years shipping production systems. For the last three years I've been building production GenAI and agentic systems end to end: multi-agent platforms, LLM orchestration, and the Kubernetes infrastructure that runs them.

📍 India · Open to Senior / Lead roles, relocation or remote

### Side projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[Video Factory](https://video-factory.devnadeem.com)** | Submit an idea and a 7-stage pipeline generates transcript, audio, images, subtitles, and the final video, with YouTube upload built in | Next.js · Cloud Run · YouTube API |
| **[google-health-sync](https://github.com/nadeemcite/google-health-sync)** | Self-hosted personal health assistant that syncs Fitbit/Pixel Watch data from the Google Health API, with a chat assistant that remembers you, a diet planner, and a weekly report | Python · LiteLLM · Docker · Raspberry Pi |
| **[AI Learner](https://devnadeem.com/docs/ai-learner)** | Turns any PDF, page, or video into a daily reinforcement-based study loop delivered over Discord with AI feedback | LangChain · Python · Next.js |
| **[NewsFlow](https://news.devnadeem.com)** | Reel-style news reader that turns RSS feeds into swipeable, image-rich cards | Next.js · RSS · Mobile-first |
| **[TravellerTip](https://travellertip.com)** | Travel hub covering visa requirements, political relations, common scams, and destinations | Next.js · Postgres |
| **[Chess Arena](https://devnadeem.com/docs/chess-arena)** | Benchmark engine that runs LLMs against each other in chess matches and knockout tournaments, logging legality, retries, tokens, and cost for every move | Next.js · Python · Postgres · Cloud Run |

### Weekend projects

I ship one small project every weekend. Latest below, full list at **[devnadeem.com/weekend-projects](https://devnadeem.com/weekend-projects)**.

<!-- weekend:start -->
| # | Date | Project | What it does |
| --- | --- | --- | --- |
| 07 | 27 Dec 2026 | **[Daily Reader](https://github.com/nadeemcite/daily-readout)** · [live demo](https://read.devnadeem.com) | I built Daily Reader to teach everyday English in a few minutes a day. It is made for people who speak Hinglish, Hindi or Thai. Each day brings a page of small cards to read, listen to, answer and play with: a vocabulary word where you write a sentence and a model marks it, a short story to read aloud where you can tap a word for its meaning, puzzles, and a three-panel comic. You can also turn on idioms, short dialogues, common mistakes, and optional cards on AI engineering words, interview questions, famous AI papers and curious facts. Words you answer come back later for revision, and a Curiosity Inbox lets you ask a question that gets a private card the next day. You sign in with Google. |
| 05 | 13 Dec 2026 | **[Paperbrief](https://github.com/nadeemcite/paperbrief)** · [live demo](https://paperbrief.devnadeem.com) | I built Paperbrief to make a research paper easier to learn. You upload the PDF, or paste an arXiv or DOI link for an open-access paper, and it turns the paper into animated explainer slides, flash cards and a quiz. It checks claims against quotes from the paper, and flags a claim it cannot back up. You sign in with Google, and your library stays private. |
| 04 | 6 Dec 2026 | **[Plainread](https://github.com/nadeemcite/plainread)** · [live demo](https://plainread.devnadeem.com) | It takes an English PDF or EPUB and rewrites it at your reading level (CEFR A2, B1 or B2). You get the same story in simpler words, or a translation if you want one. It works with any OpenAI-compatible model, including a free local one on Ollama, and it's open source. |
<!-- weekend:end -->

### Studying in public

- **[research-papers](https://github.com/nadeemcite/research-papers)**: 100 landmark deep-learning papers, complete, reimplemented from scratch: Word2Vec, Dropout, Adam, VGGNet, GoogLeNet, Batch Norm, ResNet, seq2seq, Neural Turing Machines, Transformer, VAE, and more. Each paper gets a runnable `solution.ipynb`, an architecture breakdown, and an [Open in Kaggle](https://www.kaggle.com/code/nadymsazad/word2vec-word-representations) notebook linked back to the original arXiv publication.
- **[Backprop Daily](https://www.youtube.com/@BackpropDaily)**: short videos that walk through the same 100 papers, one paper at a time.
- **[llm-research-papers](https://github.com/nadeemcite/llm-research-papers)**: Season 2, with 100 LLM-era papers from RMSNorm (2019) to 2026, reimplemented from scratch *(in progress)*.
- **[jev-crash-course](https://github.com/nadeemcite/jev-crash-course)**: an 11-level crash course on Jev, TypeSafe AI's System One decision model. Runnable examples against the real API, plus a capstone ticket-triage project with unit tests and evals. Provider-agnostic via LiteLLM.

### Open source

- **[LangChain](https://github.com/langchain-ai/langchain/pull/29225)**: added `page_label` metadata to `PyPDFLoader` so PDFs with front matter map to real page numbers *(merged)*
- **[LangFlow](https://github.com/langflow-ai/langflow/pull/7635)**: fixed duplicate primary-key indexes in database migrations *(merged)*
- **[9router](https://github.com/decolua/9router)**: added Ollama support for System One decision models (clef, clef-flash), routed through the `/v1/systemone` endpoint for cloud and local *(proposed in [PR #5118](https://github.com/decolua/9router/pull/5118), merged in commit [bc4a3cc](https://github.com/decolua/9router/commit/bc4a3cc7342104172a150735b991e11982323e75))*
- **[ai-scan-job](https://hub.docker.com/r/nady5730642/ai-scan-job)**: LLM-powered GitHub PR reviewer that posts review comments straight into your workflow
- **[py-cron](https://hub.docker.com/r/nady5730642/py-cron)**: lightweight image for running Python scripts on a cron schedule

### Toolbox

**AI & Automation**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)

**Frontend**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend & Data**  
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Temporal](https://img.shields.io/badge/Temporal-000000?style=flat-square&logo=temporal&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)

**Cloud & DevOps**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

---

Resume, experience, and contact: **[devnadeem.com](https://devnadeem.com)**

<sub>![Profile views](https://komarev.com/ghpvc/?username=nadeemcite&color=blue&style=flat-square&label=views&abbreviated=true)</sub>
