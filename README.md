# Retrieval-Augmented Generation (RAG) System From Scratch

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline from scratch using Python.  
RAG is a technique that improves the responses of Large Language Models (LLMs) by retrieving relevant information from external documents before generating an answer.

Instead of relying only on the knowledge stored inside the model, the system first searches a document collection, retrieves the most relevant pieces of information, and then provides them to the language model as context. This approach significantly improves factual accuracy and reduces hallucinations.

This project demonstrates how to build a complete RAG pipeline including **document processing, embedding generation, vector search, reranking, and answer generation using a local LLM**.

---

## Project Overview

The system processes a set of documents and converts them into vector embeddings. These embeddings are stored inside a vector database.  
When a user asks a question, the system retrieves the most relevant document chunks and provides them as context to a language model running locally using **Ollama**. The model then generates an answer based on the retrieved information.

This project includes the following key steps:

1. **Document Chunking**  
   Long documents are split into smaller chunks so that they can be processed efficiently by embedding models.

2. **Embedding Generation**  
   Each chunk is converted into a numerical vector using **Sentence Transformers**.

3. **Vector Database Storage**  
   The embeddings are stored in **FAISS**, which enables fast similarity search.

4. **Semantic Retrieval**  
   When a query is asked, the system finds the most relevant chunks by comparing vector similarity.

5. **Reranking**  
   A **CrossEncoder model** is used to rerank the retrieved results to improve retrieval accuracy.

6. **Context Injection**  
   The top-ranked chunks are combined and passed to the language model as context.

7. **Answer Generation**  
   The **Ollama LLM (Llama3)** generates an answer using the retrieved context.

---

## System Architecture

Documents  
↓  
Document Chunking  
↓  
Sentence Transformer Embeddings  
↓  
FAISS Vector Database  
↓  
Semantic Retrieval  
↓  
CrossEncoder Reranking  
↓  
Context Injection  
↓  
Ollama LLM  
↓  
Generated Answer with Sources

---

## Technologies Used

- **Python**
- **Sentence Transformers** – for generating semantic embeddings
- **FAISS** – for efficient vector similarity search
- **CrossEncoder (Sentence Transformers)** – for reranking retrieved documents
- **Ollama** – for running a local Large Language Model
- **Llama3** – language model used for answer generation

---

## Installation

First install the Python dependencies:
pip install -r requirements.txt


Install Ollama:
curl https://ollama.com/install.sh | sh

Download the language model:
ollama pull llama3

Start the Ollama server:
ollama serve

---

## Running the Project

Open the notebook:
rag_from_scratch.ipynb

Run all cells sequentially.  
The notebook demonstrates the full RAG pipeline including document ingestion, embedding creation, retrieval, reranking, and answer generation.

---

## Example Use Cases

Retrieval-Augmented Generation systems are widely used in:

- AI research assistants
- Enterprise knowledge search systems
- Document question-answering systems
- Customer support chatbots
- Cybersecurity intelligence platforms

---

## Future Improvements

Possible extensions to this project include:

- Hybrid search (BM25 + vector retrieval)
- Multi-query retrieval
- Metadata filtering
- Evaluation benchmarks for retrieval accuracy
- Deploying the system as an API service

---

## Author

This project was built as part of a hands-on implementation of modern AI retrieval systems to understand how production RAG pipelines work.

