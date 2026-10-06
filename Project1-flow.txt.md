Absolutely. If an interviewer asks "Explain your RAG-Based Research Assistant project", here's how you should explain it.

Project Overview
Problem Statement

I built a RAG (Retrieval-Augmented Generation) based Research Assistant that allows users to chat with research documents.

Instead of relying solely on LLM knowledge, the system retrieves relevant information from uploaded documents and uses 
that context to generate accurate answers.

The default document is the paper:

"Attention Is All You Need"

but the architecture supports PDFs, Markdown, TXT, and HTML documents.

High-Level Architecture
Research Documents
      │
      ▼
Document Loaders
      │
      ▼
Text Chunking
      │
      ▼
Embeddings
      │
      ▼
Chroma Vector DB
      │
      ▼
User Question
      │
      ▼
Query Rewriting
      │
      ▼
Vector Retrieval
      │
      ▼
Cross Encoder Reranking
      │
      ▼
Context Building
      │
      ▼
LLM
      │
      ▼
Streaming Response
      │
      ▼
Gradio UI

Step 1: Document Ingestion
Purpose

Load documents from different formats.

Code:

PyPDFLoader
TextLoader
UnstructuredMarkdownLoader
UnstructuredHTMLLoader


Supported formats:

PDF
TXT
Markdown
HTML

Interview Answer:

I created a document ingestion layer capable of processing multiple file formats. Each document is loaded and
 converted into LangChain Document objects with metadata attached for source tracking.

Step 2: Chunking

Large documents cannot be sent directly to the LLM.

So we split them.

RecursiveCharacterTextSplitter(
    chunk_size=800,
    chunk_overlap=120
)


Example:

Before:

Page 1 contains 5000 words


After:

Chunk 1 -> words 1-800
Chunk 2 -> words 680-1480
Chunk 3 -> words 1360-2160
...

Why overlap?

Suppose:

Self-attention starts at word 790


Without overlap it gets cut.

Overlap preserves context.

Interview Answer:

I implemented recursive text chunking with overlap to preserve semantic continuity between chunks and improve retrieval quality.

Step 3: Embedding Generation

Code:

HuggingFaceEmbeddings(
 model_name="sentence-transformers/all-MiniLM-L6-v2"
)

Why did you use all-MiniLM-L6-v2?

Answer:

We selected all-MiniLM-L6-v2 because it provides a good balance between embedding quality, inference speed,
 and memory consumption. For small-to-medium RAG applications it offers efficient semantic search while keeping infrastructure costs low.

Q: If accuracy becomes more important?

Answer:

I would upgrade to BAAI/bge-large-en-v1.5, all-mpnet-base-v2, or intfloat/e5-large-v2 because they capture semantic similarity more effectively
and generally improve document retrieval quality.

What is an embedding?

Converts text into vectors.

Example:

"What is self attention?"


↓

[0.23, -0.71, 0.44, ....]


Similar meanings produce similar vectors.

Interview Answer:

I used Sentence Transformers to convert document chunks into dense vector embeddings enabling semantic similarity search rather
 than keyword matching.

Step 4: Vector Storage

Code:

Chroma.from_documents()


All vectors stored in:

ChromaDB


Example:

Chunk 1 → Vector
Chunk 2 → Vector
Chunk 3 → Vector


Interview Answer:

Generated embeddings are stored inside Chroma Vector Database for efficient similarity-based retrieval.

Step 5: User Question

User asks:

What is self attention?


Question is received by the system.

Step 6: Conversation-Aware Query Rewriting

One of the strongest features of your project.

Code:

build_query()


Suppose conversation:

User:
What is self attention?


Assistant: Explains self-attention

User: How is it calculated?


This is ambiguous.

Your system rewrites it:

```text
How is self-attention calculated in the Transformer architecture?


before retrieval.

Interview Answer:

To improve multi-turn conversations, I implemented query rewriting that converts follow-up questions into standalone search queries before retrieval.

Step 7: Similarity Search

Code:

retriever = vectorstore.as_retriever(
    search_kwargs={"k":8}
)


The system finds:

Top 8 most relevant chunks


using vector similarity.

Example:

Question:
What is self attention?


Retrieved:

Chunk 5
Chunk 22
Chunk 18
Chunk 10
...

Step 8: Cross Encoder Reranking

This is an advanced feature.

Code:

CrossEncoder(
 "cross-encoder/ms-marco-MiniLM-L-6-v2"
)


Initial retrieval may not return results in perfect order.

Example:

Chunk A Score 0.78
Chunk B Score 0.76
Chunk C Score 0.75


Cross Encoder reevaluates each chunk against the query and improves ranking.

Output:

Chunk C becomes Rank 1
Chunk A Rank 2
Chunk B Rank 3


Interview Answer:

I improved retrieval accuracy using a Cross-Encoder reranker which evaluates query-document pairs and reorders retrieved chunks based
 on contextual relevance.

Step 9: Context Building

Code:

combine_context()


Creates:

SOURCE 1
File: Paper.pdf

Relevant content...

SOURCE 2
File: Paper.pdf

Relevant content...


This context is passed to the LLM.

Step 10: Prompt Engineering

Code:

SYSTEM_PROMPT


Rules:

Use only provided context
Do not hallucinate
If answer unavailable say
"I could not find this information"


This reduces hallucinations.

Interview Answer:

I designed a constrained RAG prompt forcing the model to answer exclusively from retrieved document context.

Step 11: Response Generation

Code:

llm.stream()


LLM generates answer.

Example:

Self-attention allows each token
to attend to every other token...

Step 12: Streaming Responses

Instead of waiting:

5 seconds...


The response appears gradually.

Self...
Self-attention...
Self-attention allows...


Interview Answer:

Streaming responses improve perceived latency and provide a better user experience.

Step 13: Source Attribution

Code:

format_context()


The user sees:

Source:
attention_is_all_you_need.pdf


Benefits:

Transparency
Explainability
Better trust
Step 14: Gradio UI

Code:

gr.ChatInterface()


Features:

Chat interface
Context panel
Streaming output
Simple deployment

Interview Answer:

I built a Gradio-based frontend enabling real-time interaction with the research assistant while displaying retrieved document sources
 alongside answers.

What Makes This Project Advanced?

Most beginners build:

PDF
 ↓
Embedding
 ↓
Vector Search
 ↓
Answer


Your project additionally includes:

✅ Multi-format document support

✅ Query rewriting

✅ Conversational RAG

✅ Cross-Encoder reranking

✅ Streaming responses

✅ Source attribution

✅ Persistent Chroma database

✅ Gradio UI

30-Second Interview Summary

I built an end-to-end RAG-based Research Assistant using LangChain, ChromaDB, Hugging Face embeddings, OpenRouter LLMs, and Gradio. 
The system ingests documents, creates embeddings, stores them in ChromaDB, retrieves relevant chunks using semantic search, 
improves retrieval quality through Cross-Encoder reranking, rewrites conversational queries for better context understanding, 
and generates grounded responses with source attribution and streaming output. 
This significantly reduces hallucinations and enables accurate document-based question answering.
