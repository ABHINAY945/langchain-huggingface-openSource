# 🚀 LangChain + HuggingFace Playground

This repository contains hands-on experiments with **LangChain**, **Hugging Face models**, and **local LLM pipelines**.

---

## 📌 Features

<!-- Built LLM applications using LangChain and Hugging Face, including chat models, local inference pipelines, and embedding-based semantic search. -->

* 🤖 Chat models using Hugging Face API
* 🧠 Local LLM inference using Transformers
* 🔍 Text embeddings with Sentence Transformers
* ⚡ Integration with LangChain abstractions

---

## 🛠️ Tech Stack

* Python
* LangChain
* Hugging Face (Transformers + Hub)
* Sentence Transformers
* PyTorch

---

## 📂 Project Structure

```
Langchain/
│── chatModels/
│   ├── chatmodel_hf_api.py
│   ├── chatmodel_hf_local.py
│
│── Embedding_Models/
│   ├── embedding_hf_local.py
│
│── requirements.txt
│── .env
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repo

```
git clone https://github.com/your-username/langchain-huggingface-playground.git
cd langchain-huggingface-playground
```

### 2️⃣ Create virtual environment

```
python -m venv myenv
myenv\Scripts\activate   # Windows
```

### 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

---

## 🔑 Hugging Face Setup

Login to Hugging Face:

```
hf auth login
```

---

## ▶️ Run Examples

### Chat Model (API)

```
python chatModels/chatmodel_hf_api.py
```

### Chat Model (Local)

```
python chatModels/chatmodel_hf_local.py
```

### Embeddings

```
python Embedding_Models/embedding_hf_local.py
```

---

## 💡 Future Improvements

* Add vector database (FAISS / Chroma)
* Build RAG pipeline
* Add chatbot UI
* Integrate memory in conversations

---

## ⭐ Acknowledgements

* LangChain
* Hugging Face
* Transformers

---

## 📌 Author

Abhinay Srivastava
