<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Farid%20Igouti&fontSize=52&fontColor=fff&animation=fadeIn&fontAlignY=38&desc=Full-Stack%20AI%20Developer%20%E2%80%94%20NLP%20%C2%B7%20LLMs%20%C2%B7%20RAG%20%C2%B7%20Fine-Tuning&descAlignY=58&descSize=18" />

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faridigouti/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/Farid59)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:faridigouti@gmail.com)
![Location](https://img.shields.io/badge/Lille%20%2F%20Casablanca-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)
![Open to Work](https://img.shields.io/badge/Open%20to%20Work-00B37E?style=for-the-badge&logoColor=white)

</div>

---

```yaml
role        : Full-Stack AI Developer
focus       : NLP · LLMs · RAG Systems · Multi-Agent Architectures · Fine-Tuning
approach    : De l'ingestion de données jusqu'au déploiement en production
languages   : Python, TypeScript, French, English, Darija
location    : Lille, France / Casablanca, Maroc
available   : Freelance & CDI — remote or hybrid
```

---

## Modèle publié

<div align="center">

### [Farid59/nllb-darija-fr_eng](https://huggingface.co/Farid59/nllb-darija-fr_eng)

</div>

Fine-tuning de **Meta NLLB-200 600M** (LoRA) pour la traduction trilingue **Darija ↔ Français ↔ Anglais**.

| | Score BLEU |
|---|---|
| Modèle de base (nllb-200-distilled-600M) | 8.19 |
| **Fine-tuned** | **18.9** |

**+130% de performance** sur un dialecte sous-représenté dans les LLMs.  
Pipeline MLOps complet : GitHub Actions CI/CD avec validation automatique avant déploiement.

```python
from transformers import pipeline, AutoTokenizer, AutoModelForSeq2SeqLM

model = AutoModelForSeq2SeqLM.from_pretrained("Farid59/nllb-darija-fr_eng")
tokenizer = AutoTokenizer.from_pretrained("Farid59/nllb-darija-fr_eng")
translator = pipeline("translation", model=model, tokenizer=tokenizer)

translator("Bonjour, comment ça va ?", src_lang="fra_Latn", tgt_lang="ary_Arab")
```

---

## Stack

**LLM & Agents**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-6929C4?style=flat-square&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-FF6B35?style=flat-square&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-000000?style=flat-square&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude-D97757?style=flat-square&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Backend & Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-FF4B5C?style=flat-square&logoColor=white)

**Frontend & Infra**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)

---

## Projets

| Projet | Description | Stack |
|--------|-------------|-------|
| [accro-sentiment](https://github.com/faridig/accro-sentiment) | Scraping AI-native + analyse de sentiments sur avis e-commerce | Crawl4AI · GPT-4o-mini · Streamlit |
| [theses-deepinsight-rag](https://github.com/faridig/theses-deepinsight-rag) | RAG hybride sur corpus national de thèses — BM25 + vector + Cohere Rerank | Chainlit · Qdrant · Arize Phoenix |
| [graph-rag-rd](https://github.com/faridig/graph-rag-rd) | Graph RAG sur base de connaissances R&D — zéro hallucination, sources citées | Neo4j · Claude · OpenAI |
| [cv-sourcing-ai](https://github.com/faridig/cv-sourcing-ai) | Moteur de sourcing RH avec recherche vectorielle — full-stack | FastAPI · React · Qdrant · MinIO |
| [stt-reunion](https://github.com/faridig/stt-reunion) | Transcription de réunions — WhisperX large-v3, diarisation, Cloud Run GPU | GCP · pyannote · FastAPI |
| [voixtech-stt](https://github.com/faridig/voixtech-stt) | STT industriel push-to-talk — débruitage + structuration Claude, validation humaine | Electron · faster-whisper · RunPod |

---

## Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=faridig&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=faridig&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com/?user=faridig&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

</div>

---

<div align="center">

*Disponible pour missions freelance ou poste CDI — Développement IA*<br/>
**Lille · Casablanca · Remote**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" />

</div>
