AI PDF Chatbot & Agent (LangChain + LangGraph)
A customizable chatbot that ingests PDFs, stores embeddings in Supabase, and answers queries using OpenAI (or other LLMs) via LangChain and LangGraph.

Features
PDF Ingestion → Extracts text, stores embeddings in Supabase.

Retrieval → Answers questions using RAG with source references.

Streaming → Real-time responses.

Frontend → Next.js + Tailwind chat UI.

Backend → Node.js/TypeScript with LangGraph workflows.

Quick Start
Clone & Install

bash
Copy
Edit
git clone https://github.com/mayooear/ai-pdf-chatbot-langchain.git
cd ai-pdf-chatbot-langchain
yarn install
Setup Env

Backend: OPENAI_API_KEY, SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY

Frontend: NEXT_PUBLIC_LANGGRAPH_API_URL

Run

bash
Copy
Edit
# Backend
cd backend && yarn langgraph:dev
# Frontend
cd frontend && yarn dev
Visit http://localhost:3000, upload PDFs, and start chatting.

Deployment
Backend: Deploy via LangGraph Cloud or self-host.

Frontend: Host on Vercel/Netlify.

