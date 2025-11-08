# ScholarMind 
## A mind that reads and comprehends academic work.
# RAG-PDF-Extractor

A Retrieval-Augmented Generation (RAG) pipeline for extracting key fields and structured information from uploaded PDF documents using text parsing, embeddings, and semantic retrieval.

##  Features
- PDF text extraction and preprocessing  
- Automatic field detection:
  - Title, authors, abstract, keywords, sections, tables, references  
- Chunking and embedding generation  
- Vector-based retrieval for context-aware queries  
- RAG pipeline using retriever + generator (LLM)  
- JSON output with extracted fields and grounded answers  

##  Tech Stack
- **Language:** Python  
- **Libraries:** PyMuPDF, LangChain, FAISS / Chroma, OpenAI / Ollama  
- **Architecture:** Ingestion → Embedding → Retrieval → Generation  

##  Workflow
1. **Upload PDF** → extract text and metadata  
2. **Chunk & Embed** → store embeddings in vector DB  
3. **Retrieve Context** → semantic search for queries  
4. **Generate Answer** → LLM produces grounded response  

##  Example Use
- Extract structured fields like title, author, abstract  
- Ask: “What is the main contribution of this paper?”  
- Get grounded, citation-backed answers  

##  Output Format
```json
{
  "title": "...",
  "authors": ["..."],
  "abstract": "...",
  "sections": [{"heading": "Introduction", "text": "..."}],
  "references": [...]
}
