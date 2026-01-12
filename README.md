# Natural-Language-Processing
Project in big data analytics, specifically in processing textual data and modelling transformer based models.

**Title:** Retrieval-Based Conversational Agent for Healthcare Question Answering

**Goal:** To create a retrieval-based conversational agent that answers patient queries by retrieving and responding with the most relevant responses from our dataset of patient-doctor interactions.

**Dataset:** https://www.kaggle.com/datasets/divyanshu2000/doctor-healthcare-100k/data?select=Doctor-HealthCare-100k.csv

**Methods:**
1. Load big data (112156, 3)
2. Pre-processing and clean textual data - using NLTK, pytorch
3. Embed queries and resposes into vector representations - using biomedical SBERT model to capture semantic similarity
4. Retrieval Engine - compare query embeddings with response embeddings to find most relevant responses
5. Interactive presentation - basic showcase of interactive chatbot using ipythin.display and gradio
6. Evaluation metrics for NLP projects
