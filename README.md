<h1 align="center">Farhan Akhtar</h1>
<p align="center"><strong>Applied AI &amp; Backend Engineering</strong> · Final-year B.Tech CSE student at MAKAUT</p>
<p align="center">
  <a href="https://uniai.imfarhan-kol.workers.dev/"><strong>Try UniAI ↗</strong></a> ·
  <a href="https://farhan-portfolio-wheat.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/farhan-akhtar-7050b92b5/">LinkedIn</a> ·
  <a href="mailto:imfarhan.kol@gmail.com">Email</a>
</p>

I build tools that help people find and verify information buried in documents. I’m looking for **AI/ML and backend engineering roles** where I can work on retrieval, model evaluation, and APIs.

## [UniAI](https://github.com/FarhaN400/UniAi) · Ask a question, check the original notice

> *“Has the exam form deadline been extended? Show me the latest circular.”*

At my university, a deadline can change across several PDFs. Some are scans. I built UniAI so students can ask a question in plain English and open the official notice behind the answer.

[![UniAI chat interface](https://raw.githubusercontent.com/FarhaN400/UniAi/main/assets/frontend-preview.png)](https://uniai.imfarhan-kol.workers.dev/)

| Engineering challenge | How I approached it |
| --- | --- |
| Scanned circulars | Combined [PDF text extraction and Tesseract OCR](https://github.com/FarhaN400/UniAi/blob/main/backend/Module2/ocr.py) to handle both digital and scanned notices. |
| Finding evidence | Built a [retrieval pipeline](https://github.com/FarhaN400/UniAi/blob/main/docs/architecture.md) with MongoDB and Pinecone, connected to a React client through FastAPI. |
| Checking answers | Created a [50-question evaluation](https://github.com/FarhaN400/UniAi/tree/main/backend/evaluation) covering nine categories, including follow-ups and questions where evidence is missing. |

## More of my work

- **[Complaint intake assistant](https://github.com/FarhaN400/Intern)** · For a product engineering assignment, I built a [LangGraph workflow](https://github.com/FarhaN400/Intern/blob/main/backend/app/agents/graph.py) that turns incoming documents into a draft for a quality reviewer. It flags missing fields and possible duplicates before review.
- **[GPT from scratch](https://github.com/FarhaN400/UniAi/tree/main/llm)** · I’m studying how language models work by implementing a decoder in PyTorch, from [attention](https://github.com/FarhaN400/UniAi/blob/main/llm/model/attention.py) to [next-token predictions](https://github.com/FarhaN400/UniAi/blob/main/llm/model/gpt_model.py). This experiment runs separately from UniAI’s chat backend.
- **[WhatsApp Chat Analyzer](https://github.com/FarhaN400/WhatsApp_Chat_Analyzer)** · Built a Streamlit dashboard that turns exported chats into daily timelines, activity heatmaps, and word and emoji frequency charts.

**Algorithms in Java** · [My solutions](https://github.com/FarhaN400/Leet_Code_Solutions) · [LeetCode profile](https://leetcode.com/u/imfarhan_/)
