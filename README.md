# Hey, I'm Shreya Kommuri 👋

**Senior AI Engineer at [Propheus](https://shreyakb20.netlify.app/#experience)**, with about 3 years of applied AI: vision models, LLMs, fine-tuning and agents.

I like owning a product's AI end to end, from the data pipeline to fine-tuning to making the model small enough to run offline on a phone. I switch easily between research and shipping. Outside work I explore AI safety and interpretability.

🌐 **[shreyakb20.netlify.app](https://shreyakb20.netlify.app/)** · ✍️ [Blog](https://shreyak.bearblog.dev/) · 💼 [LinkedIn](https://linkedin.com/in/shreyakb20) · 📫 shreyakommuri2000@gmail.com

## What I'm working on

- **At Propheus:** turning 360° street footage into structured city data, such as which businesses are on a street and how clean and walkable it is. This covers signboard detection with RF-DETR plus a fine-tuned Qwen3-VL-2B, LoRA-tuned EmbeddingGemma street scoring, and fully offline deployment on Qualcomm Hexagon phone NPUs.
- **On the side:** LLM safety research, multi-robot search agents and multi-camera 3D tracking.

## Experience

**Senior AI Engineer, Propheus**, Apr 2026 – Present
Data pipeline from 8K 360° drive footage to about 50K labeled images · POI text reading at 85% accuracy, matching a model twice its size · on-device street scoring at about 1 s per photo with an Android app.

**AI Developer, Zikhara AI**, Sep 2023 – Mar 2026
GenAI design automation with multimodal LLMs, which cut manual template creation time by 70% · CV pipelines for visual inspection · LoRA fine-tuning of LLaMA and Mistral for e-commerce content · SVG parsers and a Photoshop plugin.

## Selected projects

**[Medical-Safety Circuit Repair](https://github.com/TashonBraganca/aya-medical-safety)**: Repaired a deliberately misaligned medical fine-tune of Tiny Aya (3.3B) by retraining only layers 9–18. Harmful answers dropped to 10%, compared with 17% when retraining random layers. I also fixed 3 bugs in CircuitKIT, which shipped upstream in v0.2.2.

**[Smoke Rescue](https://github.com/TashonBraganca/smoke-rescue)**: Two quadruped robots search a smoke-filled building with no map in Unity 6, sharing one map over a lossy radio, with an LLM planner and live missions on AWS. Map agreement went from 72% to 97%, and the pair finds 99% of people across unseen floor plans. [▶ Watch a mission](https://main.dyhvyjxo1bz4g.amplifyapp.com)

**[Warehouse Perception](https://github.com/winnie-wildin/warehouse-perception)**: Multi-camera 3D tracking of people, forklifts and pallet trucks. It uses a fine-tuned YOLOv8 and ByteTrack (HOTA from 0.22 to 0.55) and places tracks in 3D with a 0.38 m median error. Cross-camera ID linking reaches 0.83–0.91 F1.

**[QuantEase](https://github.com/winnie-wildin/QuantEase)**: Full-stack platform comparing cloud LLMs against locally quantized GGUF models on speed, quality and size, using BERTScore and an LLM-as-judge. Built with FastAPI, Celery, llama.cpp, React and TypeScript, Postgres, Redis and Docker.

**[MATS: Multi-Agent Task Solver](https://github.com/winnie-wildin/mats)**: Four agents (planner, analyst, executor and chart generator) turn plain-English business questions plus CSV data into validated insights and charts.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)

**Models & tools:** LoRA fine-tuning · Qwen3-VL · RF-DETR · YOLOv8 · DINOv2/v3 · EmbeddingGemma · llama.cpp / GGUF · Qualcomm Hexagon NPU · Unity 6 · Celery · Redis · PostgreSQL

## Writing & talks

- 🎤 **PyCon India 2025**: *Engineering Custom Diffusion Workflows with ComfyUI: A Developer's Guide*
- ✍️ [Why I'm Spending My Weekend Cleaning CSVs](https://shreyak.bearblog.dev/why-im-spending-my-weekend-cleaning-csvs/)
- ✍️ [Notes: Zoom In circuits article](https://shreyak.bearblog.dev/notes-zoom-in-circuits-article/)

---

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=winnie-wildin&layout=compact&theme=vue&hide_border=true)

💬 Open to collaborating on applied AI, on-device models and AI safety.
