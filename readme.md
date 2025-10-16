# 🧠 Cross-Platform RAG System Powered by Pinecone

**Multi-Channel AI Query System for WhatsApp, Slack, and Telegram**

A **Retrieval-Augmented Generation (RAG)** system that handles user queries from multiple messaging platforms and delivers **context-aware, accurate responses** using a **Pinecone vector database** and **OpenAI models**.

---

## 🚀 Key Features

### 🧵 Multi-Channel Query Handling

Receive and respond to messages across:

* **WhatsApp**
* **Slack**
* **Telegram**

All inputs are standardized via a **shared channel handler** for unified processing.

---

### 🔍 Retrieval-Augmented Generation (RAG)

* Queries the **Pinecone Vector Store** to retrieve relevant context.
* Uses **OpenAI Embeddings** for semantic search.
* Produces **highly relevant, context-aware responses** via GPT models.

---

### 📚 Knowledge Base Creation

Upload knowledge data seamlessly through PDF form submissions:

1. Extracts text content from uploaded PDFs
2. Splits text into chunks (via **Recursive Character Text Splitter**)
3. Embeds chunks with **OpenAI Embedding API**
4. Stores them in the **Pinecone Vector Database**

---

### 🔄 Dynamic Context Routing

Automatically detects the source channel (WhatsApp, Slack, Telegram) and formats the response accordingly before returning it to the user.

---

## ⚙️ System Architecture

```
📥 Incoming Query (WhatsApp / Slack / Telegram)
        ↓
🧭 Channel Normalizer
        ↓
🧠 AI Agent
   ↳ 🔎 Retrieve Relevant Context from Pinecone
   ↳ 🧾 Embed & Compare via OpenAI
        ↓
🗣 Generate Contextual Response
        ↓
📤 Send Back to Original Platform
```

---

## 🧩 Core Components

| Module                     | Description                                                  |
| -------------------------- | ------------------------------------------------------------ |
| **Channel Triggers**       | Event listeners for WhatsApp, Slack, and Telegram messages   |
| **Channel Normalizer**     | Standardizes message payloads for unified handling           |
| **AI Agent**               | Core logic for reasoning, retrieval, and response generation |
| **Pinecone Vector Store**  | Stores embedded text chunks for semantic retrieval           |
| **OpenAI Embeddings**      | Converts text into vector representations                    |
| **Knowledge Base Builder** | Handles PDF uploads, extraction, chunking, and embedding     |
| **Response Dispatcher**    | Routes AI responses back to the originating platform         |

---

## 🗂 Knowledge Base Workflow

1. **User Uploads PDF via Form**
2. **Text Extracted** using a PDF parser
3. **Split into Chunks** (Recursive Character Text Splitter)
4. **Embedded** using OpenAI’s Embedding API
5. **Stored** in Pinecone for retrieval

---

## 🧪 AI Agent Behavior

* Retrieves documents via **embedding similarity** from Pinecone
* Combines **retrieval + generation** for grounded answers
* Supports multiple OpenAI models (e.g., GPT-3.5, GPT-4)
* Dynamically switches tools for context-aware responses

---

## 📦 Technologies Used

| Category           | Tool                              |
| ------------------ | --------------------------------- |
| 🧠 Language Models | OpenAI GPT models                 |
| 📊 Vector Database | Pinecone                          |
| 🧮 Embeddings      | OpenAI Embedding API              |
| 💬 Messaging       | WhatsApp Business API             |
| 🤖 Bots            | Slack & Telegram Bot APIs         |
| 📄 Data Input      | PDF Text Extractor                |
| 🔁 Processing      | Recursive Character Text Splitter |

---

## 🛠 Use Cases

* Cross-platform **enterprise FAQ assistants**
* **Internal documentation query** systems
* **AI-powered customer support** bots
* Context-aware **Slack or WhatsApp RAG assistants**

---

## 📬 Getting Started

1. **Configure Channel APIs** (WhatsApp, Slack, Telegram)
2. **Create a Pinecone account** and initialize your vector index
3. **Add your OpenAI API keys**
4. **Deploy the PDF form handler** to upload and embed knowledge
5. **Start the AI Agent** — your multi-channel RAG system is live!
