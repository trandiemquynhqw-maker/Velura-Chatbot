# Velura Fashion AI Stylist Chatbot

AI-powered fashion shopping assistant for Velura, a Vietnamese fashion retail concept. The chatbot helps customers search products, ask for prices, receive size recommendations, and understand shop policies through a Retrieval-Augmented Generation (RAG) workflow.

This project combines a custom web chat interface, product catalog data, Supabase Vector Database, Gemini embeddings, Groq Llama 3.3, and an n8n multi-agent workflow.

## My Role

AI Automation / Data & Frontend Developer

- Built the web chat interface using HTML, CSS, and JavaScript.
- Prepared product and policy data in Excel for chatbot knowledge retrieval.
- Developed a Python embedding pipeline to load catalog and policy documents into Supabase Vector DB.
- Designed a multi-agent n8n workflow for product search, price lookup, policy Q&A, and size recommendation.
- Implemented chat history, product recommendation cards, quick questions, and offline fallback logic.

## Key Features

- RAG-based product consultation using catalog and policy data.
- Multi-agent workflow in n8n for routing customer questions to the right tool.
- Vector search with Supabase pgvector and Gemini embeddings.
- Fast AI response generation with Groq Llama 3.3.
- Product cards rendered directly inside chatbot replies.
- Size recommendation flow based on customer height, weight, and product type.
- Local chat history and recommended products stored in browser localStorage.
- Offline fallback when the n8n webhook is unavailable, so the UI can still respond to SKU-based questions.

## Tech Stack

| Area | Tools |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Automation | n8n |
| LLM | Groq Llama 3.3 |
| Embeddings | Google Gemini Embeddings |
| Vector Database | Supabase, pgvector |
| Data Processing | Python, openpyxl, pandas |
| Knowledge Base | Excel product catalog and shop policy data |

## System Architecture

```text
Customer message
      |
      v
Web chat UI
      |
      v
n8n webhook
      |
      v
Multi-agent router
      |
      +--> Product search agent --> Supabase Vector DB
      +--> Price lookup agent ----> Supabase Vector DB
      +--> Policy Q&A agent ------> Supabase Vector DB
      +--> Size logic agent ------> Size recommendation workflow
      |
      v
Groq Llama 3.3 response
      |
      v
Chat UI with text + product cards
```

## Data Pipeline

The knowledge base starts from `data_chatbot.xlsx`, which contains product catalog and shop policy information.

`embed_data_supabase.py` reads the Excel file, converts each product and policy row into a retrieval document, generates 768-dimensional Gemini embeddings, and uploads the records into a Supabase `documents` table.

Each uploaded record contains:

- `content`: searchable natural-language product or policy text.
- `metadata`: structured fields such as SKU, product name, category, price, promotion price, available sizes, material, stock, image URL, policy topic, and answer.
- `embedding`: vector representation used for semantic search.

## Repository Structure

```text
.
|-- web_chat/
|   |-- index.html
|   |-- style.css
|   `-- app.js
|-- data_chatbot.xlsx
|-- embed_data_supabase.py
|-- workflow_chatbot_supabase_multi_agent_groq.json
|-- Size Recommendation Logic.json
|-- HuongDan_Chatbot_RAG.md
|-- requirements.txt
`-- README.md
```

## How To Run

### 1. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 2. Create the Supabase vector table

Run this SQL in Supabase SQL Editor:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id bigint primary key generated always as identity,
  content text,
  metadata jsonb,
  embedding vector(768)
);

CREATE OR REPLACE FUNCTION match_documents (
  query_embedding vector(768),
  match_count int default null,
  filter jsonb default '{}'
) RETURNS TABLE (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
  SELECT
    documents.id,
    documents.content,
    documents.metadata,
    1 - (documents.embedding <=> query_embedding) AS similarity
  FROM documents
  WHERE documents.metadata @> filter
  ORDER BY documents.embedding <=> query_embedding
  LIMIT match_count;
END;
$$;
```

### 3. Configure environment variables

Set the following variables before running the embedding script:

```bash
GEMINI_API_KEY=your_gemini_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_key
```

### 4. Upload knowledge base records

```bash
python embed_data_supabase.py
```

### 5. Import the n8n workflow

Import `workflow_chatbot_supabase_multi_agent_groq.json` into n8n, then configure:

- Gemini credentials for embeddings.
- Groq credentials for the chat model.
- Supabase credentials for vector search tools.
- Optional Google Sheets logging for ticket or conversation tracking.

### 6. Run the web chat

Update the webhook URL in `web_chat/app.js` if needed, then open:

```text
web_chat/index.html
```

## Demo Questions

Try these Vietnamese customer messages:

- `Shop co mau so mi nao dep khong?`
- `Ma TS001 gia bao nhieu vay em?`
- `Minh cao 1m72 nang 65kg thi mac size gi?`
- `Chinh sach doi tra hang nhu the nao?`

## What This Project Demonstrates

- Practical GenAI application design with RAG and vector search.
- Ability to turn business data into chatbot-ready knowledge.
- Workflow automation using n8n and API-based AI services.
- Frontend implementation for an interactive customer support experience.
- Data handling across Excel, Python, embeddings, metadata, and Supabase.

## Relevance To Data & AI Internship

This project shows hands-on experience with data preparation, embedding pipelines, vector databases, AI workflow orchestration, and user-facing AI product development. It is relevant to data-focused AI internship work because it connects raw business data to an operational AI assistant with measurable product and customer-service use cases.
