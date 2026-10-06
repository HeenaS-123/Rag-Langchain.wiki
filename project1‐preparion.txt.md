These are the most likely interview questions on your RAG Research Assistant project along with strong answers.

1. Explain your project.
Answer

I built a RAG-based Research Assistant that allows users to chat with research documents. The system supports PDF, TXT, Markdown, and HTML files.
 Documents are chunked, converted into embeddings using Hugging Face models, and stored in ChromaDB. When a user asks a question,
 relevant chunks are retrieved using semantic search, reranked using a Cross-Encoder model, and passed to the LLM for answer generation. 
 The application also supports conversational query rewriting, streaming responses, and source attribution through a Gradio interface.

2. What is RAG?
Answer

RAG stands for Retrieval-Augmented Generation. Instead of relying only on an LLM's training data, 
RAG retrieves relevant information from an external knowledge source and provides it to the LLM during inference.
 This helps reduce hallucinations and enables answering questions from private or domain-specific documents.

3. Why did you use RAG instead of fine-tuning?
Answer

Fine-tuning updates model weights and requires retraining whenever documents change.
 RAG separates knowledge from the model, making it easier to update documents without retraining.
 It is also cheaper, faster, and provides source traceability.

4. Explain the complete flow.
Answer
Documents
↓
Chunking
↓
Embeddings
↓
ChromaDB
↓
User Query
↓
Query Rewriting
↓
Similarity Search
↓
Cross-Encoder Reranking
↓
LLM
↓
Streaming Response

5. What is chunking?
Answer

Chunking is the process of splitting large documents into smaller pieces before creating embeddings.
 LLMs and embedding models work better on smaller text segments.

Example:

5000-word PDF
↓
800-word chunks

6. Why chunk_size = 800 and overlap = 120?
Answer

800 tokens provide sufficient context while keeping retrieval efficient. The 120-character overlap preserves information across chunk boundaries 
so important sentences are not split completely across chunks.

7. What are embeddings?
Answer

Embeddings are vector representations of text that capture semantic meaning. Similar text generates vectors that are close in vector space.

Example:

"Explain self attention"


and

"What is self attention"


will have similar vectors.

8. Why did you use all-MiniLM-L6-v2?
Answer

It provides good semantic search quality while being lightweight and fast. The model generates 384-dimensional embeddings and 
is widely used for RAG applications.

9. What is ChromaDB?
Answer

ChromaDB is a vector database that stores embeddings and enables similarity search. When a query embedding is generated, 
ChromaDB finds the most similar document vectors and returns relevant chunks.

10. What happens when a user asks a question?
Answer

First the question is rewritten into a standalone query if chat history exists.
 Then the query embedding is generated and sent to ChromaDB. Relevant chunks are retrieved, reranked by the Cross Encoder, 
 combined into context, and finally passed to the LLM for answer generation.

11. What is semantic search?
Answer

Semantic search retrieves content based on meaning rather than exact keywords.

Example:

Query:

What is self attention?


The document may contain:

Attention mechanism allows tokens...


Traditional search might miss it, while semantic search retrieves it.

12. Why do you need a reranker?
Answer

Vector retrieval is fast but sometimes returns partially relevant chunks. The reranker improves accuracy by evaluating the relationship
 between the user query and each retrieved document chunk before selecting the best results.

13. What is a Cross Encoder?
Answer

A Cross Encoder takes both query and document together as input and predicts a relevance score.

Example:

(query, chunk)


↓

0.95 relevance


Unlike embedding search, it performs deep comparison and provides better ranking quality.

14. Difference between Retriever and Reranker?
Answer
Retriever

Fast retrieval using vector similarity.

Top 8 chunks

Reranker

More accurate but slower.

Top 8
↓
Reorder
↓
Top 4


Retriever maximizes recall.

Reranker maximizes precision.

15. What is query rewriting?
Answer

Query rewriting converts follow-up questions into standalone questions.

Example:

User:
What is self-attention?

User:
How is it calculated?


Rewritten as:

How is self-attention calculated in Transformers?


This improves retrieval quality significantly.

16. Why is query rewriting important?
Answer

Follow-up questions are often incomplete and lack context. Query rewriting ensures that retrieval receives a clear and self-contained search query.

17. How do you handle chat history?
Answer

I maintain conversation history and use recent conversation turns to rewrite the current question before retrieval.
 This allows the system to understand references like "it", "that concept", or "this method".

18. How do you reduce hallucinations?
Answer

Several methods:

RAG retrieval
Source grounding
Context-only prompting
Temperature = 0
Query rewriting
Cross Encoder reranking

Prompt rule:

Use only provided context.
Do not invent information.

19. Why use streaming responses?
Answer

Streaming improves user experience by displaying tokens as they are generated instead of waiting for the entire answer.

20. What is source attribution?
Answer

Every answer includes the source chunks used for generation. This improves transparency and allows users to verify responses.

21. Why use Gradio?
Answer

Gradio provides a quick way to build conversational AI applications with minimal frontend development effort. 
It supports chat interfaces, file uploads, and streaming outputs out of the box.

22. What are the limitations of your project?
Answer

The current implementation depends heavily on retrieval quality. Incorrect chunking or poor embeddings can affect results. 
The system also relies on local vector storage and does not currently support distributed scaling.

23. How would you improve this project?
Answer
Add Hybrid Search (BM25 + Vector Search)
Use PostgreSQL pgvector
Add metadata filtering
Add document upload UI
Use LangGraph workflows
Add evaluation metrics
Multi-document knowledge bases
User authentication
24. Why use Chroma instead of FAISS?
Answer

Chroma provides persistence, metadata support, and easier integration with LangChain. FAISS is faster for large-scale similarity search
 but requires additional management.

25. How would this work in production?
Answer
FastAPI
↓
Embedding Service
↓
Vector DB (Pinecone/Weaviate)
↓
LLM API
↓
Redis Cache
↓
Frontend

Interview Closing Answer (2 Minutes)

I built an end-to-end RAG-based Research Assistant using LangChain, ChromaDB, Hugging Face embeddings, OpenRouter LLMs, and Gradio. 
The system ingests PDF, TXT, Markdown, and HTML documents, performs chunking and embedding generation, stores vectors in ChromaDB, 
retrieves relevant chunks using semantic search, and improves retrieval quality through Cross-Encoder reranking. For conversational interactions,
 I implemented query rewriting to transform follow-up questions into standalone retrieval queries.
 Retrieved context is passed to the LLM using a grounded prompt that minimizes hallucinations.
 Responses are streamed in real time and accompanied by source references for transparency.
 This architecture enables accurate and explainable document-based question answering.
 
 
 +++++++++++++++++++++++++++++++++++++++
 Advance QnA
 
 Absolutely. These are the advanced production-level RAG interview questions that are commonly asked for AI Engineer, 
 GenAI Engineer, Senior Consultant, and Python AI roles.

1. How would you scale this RAG system?
Answer

Current Architecture:

Document
↓
Embeddings
↓
ChromaDB
↓
LLM


For production:

Users
↓
Load Balancer
↓
FastAPI
↓
Redis Cache
↓
Embedding Service
↓
Vector DB (Pinecone/Weaviate)
↓
LLM

Improvements
Use distributed vector databases
Containerize using Docker
Deploy on Kubernetes
Add Redis caching
Horizontal scaling
Async FastAPI endpoints
Batch embedding generation

Interview Answer:

For production scale, I would separate ingestion, embedding generation, retrieval, and LLM services. 
I'd use FastAPI microservices, Redis caching, Kubernetes orchestration, and a managed vector database such as Pinecone to
 handle millions of vectors efficiently.

2. Why Chroma instead of Pinecone?
Answer
Chroma

Pros

Open Source
Free
Easy setup
Good for development

Cons

Limited scaling
Self-managed
Pinecone

Pros

Fully managed
Highly scalable
High availability
Production-ready

Cons

Paid service

Interview Answer:

I chose Chroma because it is lightweight, open source, easy to integrate with LangChain, and ideal for development.
 For production-scale deployments with millions of vectors and high concurrency, I would prefer Pinecone.

3. How would you deploy this project?
Answer

Architecture:

Gradio Frontend
↓
FastAPI Backend
↓
Vector Database
↓
OpenRouter/OpenAI


Deployment:

Docker
↓
AWS ECS / EKS
↓
CloudWatch Monitoring


Interview Answer:

I would containerize the application using Docker, expose APIs using FastAPI, deploy using ECS or Kubernetes,
 use AWS Secrets Manager for API keys, and host vector storage using Pinecone or Weaviate.

4. How would you monitor hallucinations?
Answer

Several approaches:

Ground Truth Evaluation

Compare generated answer with source chunks.

Source Attribution

Display source documents.

Confidence Threshold

Reject answers if retrieval score is low.

LLM-as-a-Judge

Ask another model:

Does the answer exist in the provided context?


Interview Answer:

I would combine retrieval confidence thresholds, source citation validation, automated evaluation pipelines, 
and LLM-based answer verification to identify and reduce hallucinations.

5. How would you evaluate RAG quality?
Answer

Metrics:

Context Precision
Relevant Chunks Retrieved
/
Retrieved Chunks

Context Recall
Relevant Chunks Retrieved
/
Total Relevant Chunks

Answer Relevancy

Does answer address the user's question?

Faithfulness

Is answer grounded in context?

Tools:

Ragas
TruLens
DeepEval

Interview Answer:

I would evaluate both retrieval and generation. Retrieval can be measured using Precision and Recall,
 while generation quality can be evaluated using Faithfulness, Answer Relevancy, and Context Utilization metrics using frameworks like Ragas.

6. Why use Reranking?
Answer

Vector search sometimes retrieves partially relevant chunks.

Example:

Chunk A Score 0.81
Chunk B Score 0.80
Chunk C Score 0.79


Cross Encoder may determine:

Chunk C is actually most relevant.


Interview Answer:

Reranking improves precision by deeply evaluating query-document pairs after initial retrieval.

7. Why not send all chunks to LLM?
Answer

Problems:

Cost increases
Latency increases
Context window limitations
Irrelevant data confuses LLM

Interview Answer:

Retrieval and reranking ensure that only the most relevant context is passed to the model, reducing cost and improving accuracy.

8. How would you handle millions of documents?
Answer

Use:

Pinecone
Weaviate
Milvus
pgvector


Additional:

Metadata filtering
Namespace partitioning
Hybrid search
Sharding

Interview Answer:

For millions of documents I would move from local Chroma storage to a distributed vector database and implement metadata filtering, 
hybrid search, and partitioning strategies.

9. What is Hybrid Search?
Answer

Combines:

Keyword Search (BM25)
+
Vector Search


Example:

Query:

GPT-4 Turbo pricing


Keyword search helps with exact tokens.

Vector search helps with semantics.

Interview Answer:

Hybrid search combines lexical and semantic retrieval, improving both precision and recall.

10. Chroma vs FAISS
Answer
FAISS
Faster retrieval
Pure vector engine
No metadata management
Chroma
Metadata support
Persistent storage
LangChain integration

Interview Answer:

FAISS focuses on efficient vector search while Chroma provides easier persistence and metadata management.

11. How would you store conversation history?
Answer

Development:

history=[]


Production:

Redis
MongoDB
PostgreSQL
DynamoDB


Interview Answer:

In production I would persist chat sessions using Redis or a database instead of keeping them in memory.

12. What if embedding model changes?
Answer

Must:

Delete old embeddings
Re-embed documents
Rebuild vector store


Interview Answer:

Embeddings generated by different models are not comparable, so the entire vector index should be rebuilt after changing embedding models.

13. How would you reduce latency?
Answer

Techniques:

Redis Cache
Query Cache
Streaming
Faster embeddings
Smaller reranker
Async processing

Interview Answer:

I would cache frequently retrieved results, use streaming output, optimize embedding generation, and parallelize retrieval operations.

14. What if documents are updated?
Answer

Process:

Modified Document
↓
Rechunk
↓
Re-embed
↓
Update Vector Store


Interview Answer:

I would implement an incremental indexing pipeline that reprocesses only modified documents.

15. What happens if retrieval fails?
Answer

Possible causes:

Poor chunking
Weak embeddings
Bad query

Solutions:

Hybrid Search
Better chunking
Query rewriting
Metadata filtering

Interview Answer:

Retrieval failures are often solved by improving chunk quality, combining search approaches, or rewriting ambiguous queries.

16. What is Metadata Filtering?
Answer

Example:

{
   "source":"attention.pdf",
   "author":"Vaswani",
   "year":"2017"
}


Query:

Search only PDFs.


Interview Answer:

Metadata filtering narrows retrieval space before similarity search and improves response relevance.

17. Why Query Rewriting?
Answer

Example:

What is self-attention?


then

How is it calculated?


Without rewriting:

How is it calculated?


Retrieval becomes weak.

After rewriting:

How is self-attention calculated?


Retrieval improves.

18. What is Context Window Limitation?
Answer

LLMs have token limits.

Example:

8K
32K
128K


Cannot send entire document.

Purpose of RAG:

Retrieve only relevant chunks.

19. How would you secure the system?
Answer

Production:

JWT Authentication
API Gateway
Rate Limiting
Secrets Manager
Encryption
RBAC

Interview Answer:

I would secure APIs using JWT authentication, encrypt sensitive data, use secret managers for keys, and enforce RBAC for document access.

20. What would be your production architecture?
Answer
Users
   │
   ▼
API Gateway
   │
   ▼
FastAPI Service
   │
   ▼
Redis Cache
   │
   ├─────────────► Pinecone
   │                    │
   │                    ▼
   │             Relevant Chunks
   │
   ▼
LLM Service
   │
   ▼
Response

Ultimate Interview Question
"What are the biggest challenges in building production RAG systems?"
Answer

The biggest challenges are retrieval quality, hallucination control, latency, vector database scaling, document freshness, 
conversation memory management, evaluation of generated answers, and maintaining low operational costs.
 Retrieval quality is particularly important because even the best LLM cannot generate a correct answer if irrelevant context is retrieved.
 This is why techniques such as query rewriting, hybrid search, metadata filtering, and reranking are critical in production RAG systems.



Interview Tip

If an interviewer asks:

"Did you build this project yourself?"

Don't just say Yes.

Say:

"Yes. I implemented document ingestion, chunking, embedding generation, vector storage in ChromaDB, retrieval logic,
 query rewriting, Cross-Encoder reranking, and response generation. I also built the Gradio interface for user interaction."

That immediately shows ownership.