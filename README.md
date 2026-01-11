# 📄 PDF Document Query System using LangChain

## 📌 Overview

This project is a **PDF-based Question Answering system** built using **LangChain** and **Large Language Models (LLMs)**.
It allows users to upload a PDF document and ask questions in natural language. The system retrieves relevant content from the PDF and generates accurate, context-aware answers.

This project demonstrates the concept of **Retrieval-Augmented Generation (RAG)**.

---

## 🚀 Features

* Load and process PDF documents
* Split large documents into manageable text chunks
* Generate vector embeddings for semantic search
* Store and retrieve embeddings using **FAISS**
* Answer user queries based only on PDF content
* Efficient and scalable document search pipeline

---

## 🛠️ Tech Stack

* **Python**
* **LangChain**
* **FAISS (Vector Database)**
* **LLM / Embedding Model**
* **PyPDFLoader**

---

## 🧠 How It Works

1. PDF document is loaded and text is extracted
2. Text is split into overlapping chunks
3. Each chunk is converted into vector embeddings
4. Embeddings are stored in FAISS
5. User question is converted into an embedding
6. Relevant PDF chunks are retrieved
7. LLM generates an answer using retrieved context

---

## 📂 Project Structure

```
PdfQueryLangchain.ipynb
```

---



## 🎯 Use Cases

* Research paper analysis
* Academic notes querying
* Legal or policy document search
* AI-powered document assistants

---

## 📈 Learning Outcomes

* Understanding of **RAG architecture**
* Hands-on experience with **LangChain**
* Working with **vector databases**
* Practical use of **LLMs for document search**

---

## 🌱 Future Improvements

* Add source citations (page numbers)
* Support multiple PDFs
* Build a UI using Streamlit or Flask
* Use local embedding models

---

## 👩‍💻 Author

**Hamshitha Thota**
