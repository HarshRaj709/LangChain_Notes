# Quick Revision Notes — Open Source LLMs, Hugging Face, LangChain & Embeddings

# Open Source vs Closed Source Models

| Feature     | Open Source          | Closed Source         |
| ----------- | -------------------- | --------------------- |
| Access      | Model weights public | API based             |
| Cost        | Mostly free          | Paid                  |
| Control     | Full control         | Limited               |
| Fine-tuning | Yes                  | Limited               |
| Privacy     | Better               | Data sent to provider |
| Deployment  | Self-hosted possible | Provider managed      |
| Hardware    | High requirement     | Low requirement       |

## Open Source Examples

* Llama
* Mistral
* Falcon
* Qwen
* TinyLlama

## Closed Source Examples

* GPT models
* Claude
* Gemini

---

# Why Open Source Models?

## Advantages

* Lower long-term cost
* Full customization
* Better privacy
* Self-hosting support
* Fine-tuning possible

## Disadvantages

* Requires strong GPU/RAM
* Complex setup
* Sometimes less polished than GPT models

---

# RLHF (Reinforcement Learning from Human Feedback)

Improves responses using human-ranked feedback.

Flow:

1. Humans rank outputs
2. Model learns preferred responses
3. Responses improve over time

---

# Hugging Face

Largest hub for open source AI models.

urlHugging Face[https://huggingface.co](https://huggingface.co)

Provides:

* LLMs
* Embedding models
* Vision models
* Speech models
* Multimodal models

---

# LangChain

Framework for building LLM applications.

urlLangChain[https://www.langchain.com](https://www.langchain.com)

---

# Important Packages

```bash
pip install langchain-openai
pip install langchain-huggingface
pip install transformers
pip install sentence-transformers
```

---

# Environment Variables

```env
OPENAI_API_KEY=your_key
HUGGINGFACEHUB_API_TOKEN=your_token
```

```python
from dotenv import load_dotenv
load_dotenv()
```

---

# Using Hugging Face API

```python
from langchain_huggingface import ChatHuggingFace
from langchain_huggingface import HuggingFaceEndpoint
from dotenv import load_dotenv

load_dotenv()

llm = HuggingFaceEndpoint(
    repo_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation"
)

model = ChatHuggingFace(llm=llm)

result = model.invoke("What is the capital of India?")
print(result.content)
```

## Important Parameters

| Parameter | Meaning    |
| --------- | ---------- |
| repo_id   | Model name |
| task      | Task type  |

---

# Running Local Open Source Models

```python
from langchain_huggingface import ChatHuggingFace
from langchain_huggingface import HuggingFacePipeline

llm = HuggingFacePipeline.from_model_id(
    model_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation",
    pipeline_kwargs={
        "temperature": 0.5,
        "max_new_tokens": 100
    }
)

model = ChatHuggingFace(llm=llm)

result = model.invoke("What is the capital of India?")
print(result.content)
```

## Common Generation Parameters

| Parameter      | Meaning           |
| -------------- | ----------------- |
| temperature    | Creativity        |
| max_new_tokens | Max output length |
| top_p          | Nucleus sampling  |
| top_k          | Token filtering   |

## Temperature Guide

| Use Case         | Temperature |
| ---------------- | ----------- |
| Coding           | 0.1–0.3     |
| Chat             | 0.5–0.7     |
| Creative Writing | 0.8–1.2     |

---

# Hugging Face Cache Path

```python
import os
os.environ["HF_HOME"] = "D:/huggingface_cache"
```

---

# Why Local Models Are Slow

* CPU inference
* Large model loading
* Limited RAM
* No GPU

| Hardware | Speed |
| -------- | ----- |
| CPU      | Slow  |
| GPU      | Fast  |

---

# Embeddings

Embeddings convert text into vectors.

Uses:

* Semantic search
* Similarity search
* RAG systems
* Recommendations

Example:

```text
"Delhi is the capital of India"
→ [0.23, -0.11, 0.88, ...]
```

## Higher Dimensions

* Better semantic understanding
* More storage/computation cost

---

# OpenAI Embeddings

```python
from langchain_openai import OpenAIEmbeddings
from dotenv import load_dotenv

load_dotenv()

embedding = OpenAIEmbeddings(
    model="text-embedding-3-large",
    dimensions=32
)

result = embedding.embed_query(
    "Delhi is the capital of India"
)

print(result)
```

## Multiple Documents

```python
result = embedding.embed_documents([
    "Delhi is the capital of India",
    "Paris is the capital of France"
])
```

| Function        | Usage          |
| --------------- | -------------- |
| embed_query     | Single text    |
| embed_documents | Multiple texts |

---

# Hugging Face Embeddings

Popular model:

```text
sentence-transformers/all-MiniLM-L6-v2
```

Features:

* 384 dimension vectors
* Lightweight
* Good for semantic search

```python
from langchain_huggingface import HuggingFaceEmbeddings

embedding = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

result = embedding.embed_query(
    "Delhi is the capital of India"
)

print(result)
```

---

# Semantic Search

Search based on meaning, not exact keywords.

Example:

Query:

```text
Tell me about Virat Kohli
```

Can match:

```text
Virat Kohli is an Indian cricketer...
```

---

# Cosine Similarity

Measures similarity between vectors.

* Higher score → More similar
* Lower score → Less similar

## Formula

genui{"math_block_widget_always_prefetch_v2":{"content":"\cos(\theta)=\frac{A\cdot B}{|A||B|}"}}

---

# Semantic Search Flow

1. Generate document embeddings
2. Generate query embedding
3. Compute cosine similarity
4. Return best match

---

# Semantic Search Example

```python
from langchain_openai import OpenAIEmbeddings
from sklearn.metrics.pairwise import cosine_similarity
from dotenv import load_dotenv
import numpy as np

load_dotenv()

embedding = OpenAIEmbeddings(
    model="text-embedding-3-large",
    dimensions=300
)

documents = [
    "Virat Kohli is an Indian cricketer.",
    "Jasprit Bumrah is an Indian fast bowler.",
    "MS Dhoni is known for captaincy."
]

query = "Tell me about Bumrah"

# Generate embeddings

doc_embeddings = embedding.embed_documents(documents)
query_embedding = embedding.embed_query(query)

# Similarity search

scores = cosine_similarity(
    [query_embedding],
    doc_embeddings
)[0]

index, score = sorted(list(enumerate(scores)),key=lambda x: x[1])[-1]

print(query)
print(documents[index])
print("similarity score", score)
```

---

# Vector Databases

Used to store embeddings efficiently.

## Popular Vector DBs

| Vector DB | Type        |
| --------- | ----------- |
| FAISS     | Local       |
| ChromaDB  | Local       |
| Pinecone  | Cloud       |
| Qdrant    | Cloud/Local |
| Weaviate  | Cloud       |

They store:

* Vectors
* Metadata
* Document mappings

---

# RAG (Retrieval Augmented Generation)

Combines retrieval + LLM generation.

## RAG Flow

```text
User Query
    ↓
Generate Query Embedding
    ↓
Vector Search
    ↓
Retrieve Relevant Docs
    ↓
Send Context to LLM
    ↓
Final Answer
```

---

# Important Interview Questions

## What is an embedding?

Vector representation of text capturing semantic meaning.

## Difference Between LLM & Embedding Model

| LLM            | Embedding Model            |
| -------------- | -------------------------- |
| Generates text | Generates vectors          |
| Used for chat  | Used for similarity/search |

## Why use cosine similarity?

Measures semantic closeness between vectors.

## What is a vector database?

Database optimized for storing/searching embeddings.

---

# Quick Revision Cheat Sheet

## Chat Models

```python
from langchain_openai import ChatOpenAI
```

## Hugging Face API

```python
from langchain_huggingface import HuggingFaceEndpoint
```

## Local HF Model

```python
from langchain_huggingface import HuggingFacePipeline
```

## OpenAI Embeddings

```python
from langchain_openai import OpenAIEmbeddings
```

## HF Embeddings

```python
from langchain_huggingface import HuggingFaceEmbeddings
```

## Similarity Search

```python
from sklearn.metrics.pairwise import cosine_similarity
```

---

# Final Summary

You learned:

* Open source vs closed source models
* Hugging Face ecosystem
* LangChain basics
* Local & API-based LLM usage
* Embeddings
* Semantic search
* Cosine similarity
* Vector databases
* Basic RAG pipeline
