---
layout: page
title: CourseCite
description: Cited answers to Rutgers computer science course and degree questions
importance: 3
summary: A retrieval-augmented generation (RAG) app that answers Rutgers CS course and degree questions from 56 public pages, links the source of each answer, and says so when the pages don't have one.
tech:
  - Python
  - LangGraph
  - Chroma
  - sentence-transformers
  - Claude API
  - Streamlit
---

**Python, LangGraph, Chroma, sentence-transformers, Claude API, Streamlit** · [Source on GitHub](https://github.com/nithin-sai-ega/CourseCite)

{% include figure.liquid loading="eager" path="assets/img/coursecite-answer.png" alt="CourseCite answering which courses cover machine learning, with numbered links to four course pages" class="img-fluid rounded z-depth-1" %}

- Built a retrieval-augmented generation (RAG) app that answers questions about Rutgers New Brunswick computer science courses and degree rules from 56 public pages, with a numbered link to the page behind each fact.
- Split the pages by heading into 174 chunks and indexed them in Chroma with `bge-small-en-v1.5` embeddings, which run on a laptop.
- Modeled the answer flow in LangGraph: if the search finds too little evidence, it rewords the question and tries once more, then says it couldn't find an answer.
- Added a code check that rejects any answer with missing or made-up source numbers.
- Wrote 30 evaluation questions before building the search and kept 20 for a single final test, where the app handled **19 of 20** correctly: 16 of 17 factual questions, and all 3 that it should refuse.
- Compared it with a version given every page in the prompt: accuracy was the same, with about **85% fewer input tokens** per question (5,106 instead of 34,723). Adding keyword search made no clear difference, so the app uses the simpler version.
- Wrote 44 automated tests that run in CI with made-up course pages and a fake answer model, so they need no API key.
- It's an unofficial student project, not connected to Rutgers, and it has no live data such as open seats.
