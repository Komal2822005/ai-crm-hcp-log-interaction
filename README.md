# AI CRM HCP Module

This project is an AI-first CRM module designed for managing interactions with Healthcare Professionals (HCPs).

## Tech Stack

Frontend: React  
Backend: FastAPI (Python)  
AI Agent: LangGraph  
LLM: Groq (LLaMA 3.3)  
Database: MySQL  

## Features

- Log HCP interactions
- AI assistant for summarizing and suggesting follow-ups
- LangGraph agent with multiple tools
- REST API using FastAPI
- MySQL database storage

## AI Tools Implemented

1. Log Interaction
2. Edit Interaction
3. Search Interaction
4. Summarize Interaction
5. Suggest Follow-up

## Running the Backend

```bash
python -m uvicorn backend.main:app --reload