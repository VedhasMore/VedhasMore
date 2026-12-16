# Vedhas More

I’m based in Mumbai and focused on **data engineering**. I build Python pipelines for reporting and search, and I practise SQL with PostgreSQL.

![Python](https://img.shields.io/badge/Python-125e60?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-264663?style=flat-square) ![Neo4j](https://img.shields.io/badge/Neo4j-435778?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-126557?style=flat-square)

## Projects

### [NutriBot](https://github.com/VedhasMore/nutribot-calorie-tracker) · Weekly reporting

I store meal logs in Qdrant and group them by date to calculate daily totals. If someone logs meals on six days and meets their goal on four, the report shows **6 days logged** and **4 of 7 days on target**. That keeps gaps in the data visible.

[See how the weekly report is calculated](https://github.com/VedhasMore/nutribot-calorie-tracker/blob/main/tools/daily_summary.py)

### [Hybrid RAG](https://github.com/VedhasMore/hybrid-rag-cyber-security) · Document ingestion and search

I built a Python pipeline that splits PDFs into passages, generates embeddings and links papers through shared concepts in Neo4j. The search combines vector and graph rankings and returns the sources behind each answer.

[Follow the ingestion pipeline](https://github.com/VedhasMore/hybrid-rag-cyber-security/blob/main/ingestion/pipeline.py) · [Inspect the ranking logic](https://github.com/VedhasMore/hybrid-rag-cyber-security/blob/main/retrieval/hybrid_rag.py)

### [Road Trip Planner](https://github.com/VedhasMore/Road-Trip-Planner) · Cost estimation

I kept the budget calculation separate from itinerary generation. Python estimates fuel, accommodation and food costs from distance and duration, so each estimate can be recalculated.

[Check the cost model](https://github.com/VedhasMore/Road-Trip-Planner/blob/main/app/agents.py)

[Connect on LinkedIn](https://www.linkedin.com/in/vedhas-more-a13378240)
