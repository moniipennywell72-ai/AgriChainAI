# AgriChainAI

📌 Overview
AgriChain AI is an intelligent, end‑to‑end complaint resolution platform designed for the agricultural supply chain industry. It automates complaint classification, knowledge retrieval, severity analysis, resolution planning, and customer communication using modern AI technologies.

The system integrates:
ANN Machine Learning Classifier
FAISS‑based RAG Knowledge Base
LangGraph Multi‑Agent Workflow
Streamlit Dashboards
Docker Deployment

AgriChain AI transforms complaint handling from slow, manual processes into fast, consistent, AI‑assisted resolution.

🎯 Objectives
Automatically classify incoming complaints into 8 predefined categories
Retrieve relevant SOPs, policies, and historical resolutions using semantic search
Use agentic AI to analyze severity, investigate context, plan resolutions, and draft responses
Provide interactive dashboards for monitoring and decision support
Deploy the entire system using Docker for scalable, portable execution

🧪 Core Components
1. Data Preparation
Text normalization
Stopword removal
Category encoding
Class balancing
Exploratory Data Analysis (EDA)

☀️Machine Learning
Sentence embeddings using MiniLM-L6-v2
ANN classifier (8 categories, target ≥85% accuracy)
Evaluation: precision, recall, F1-score, confusion matrix

## RAG Knowledge Base
FAISS vector index
Semantic retrieval of SOPs and historical resolutions
Context-aware response generation

## Multi-Agent System (LangGraph + LangChain)
Agents include:

Analyzer Agent – severity assessment
Investigator Agent – RAG retrieval
Planner Agent – resolution strategy
Communicator Agent – customer-ready response drafting
Escalation Manager – risk detection

## Streamlit Dashboards
EDA Dashboard
Complaint Classifier
RAG Knowledge Assistant
Multi-Agent Workflow Viewer

## Deployment
Docker containerization
Multi-app orchestration via docker-compose
Local deployment on ports 8501–8504

📊 Expected Outcomes
Faster complaint resolution
Reduced escalation rates
Consistent, policy-aligned responses
Real-time visibility into complaint trends
Scalable AI-powered automation

✨Conclusion

AgriChain AI provides a modern, intelligent solution for agricultural complaint management. By combining machine learning, RAG, and multi‑agent AI, the system delivers faster, more accurate, and more consistent resolutions—transforming customer service into a proactive, data‑driven process

📝 Author
Monica Pennywell  
AgriChainAI — 2026
