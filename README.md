# DocLens — Evidence-First RAG Assistant for AI × 3D Research Papers

> A Retrieval-Augmented Generation (RAG) research assistant for exploring AI × 3D papers and generating evidence-grounded answers from PDF documents.

---

## 📌 Overview

**DocLens** is an evidence-first RAG system designed to make research papers easier to explore, understand, and query.

Instead of relying only on the language model's internal knowledge, DocLens retrieves relevant passages from research papers and uses them as evidence for generating answers.

The project focuses on **AI × 3D research**, including topics such as:

- 3D generation
- 3D reconstruction
- 3D vision
- Character and human modeling
- Neural rendering
- Generative AI for 3D
- 3D animation and motion

---

## ✨ Features

- 📄 **PDF Research Library** — Explore a collection of AI × 3D research papers.
- 🔎 **Semantic Retrieval** — Find relevant passages using vector-based retrieval.
- 🤖 **RAG Question Answering** — Ask questions about the uploaded research papers.
- 🧠 **Qwen-Powered Question Generation** — Generate related questions to continue exploring a paper.
- 📚 **Evidence-First Answers** — Answers are grounded in retrieved paper passages.
- 🔗 **Source References** — Connect generated answers back to their supporting sources.
- 🎯 **Research-Oriented UX** — Designed specifically for exploring technical papers rather than generic document chat.
- 🧩 **Interactive Paper Exploration** — Quickly move between papers, questions, retrieved evidence, and answers.

---

## 🏗️ RAG Pipeline

```text
Research Papers (PDF)
        ↓
   PDF Extraction
        ↓
    Text Chunking
        ↓
    Embeddings
        ↓
 Vector / Semantic Retrieval
        ↓
   Relevant Passages
        ↓
      Qwen LLM
        ↓
 Evidence-Grounded Answer
        ↓
 Answer + Sources
```

---

## 🖥️ Interface

DocLens provides an interactive research interface where users can:

1. Browse the AI × 3D paper collection.
2. Select a research paper.
3. Ask a question.
4. Retrieve relevant passages.
5. Generate an evidence-grounded answer.
6. Explore automatically generated related questions.
7. Follow the retrieved sources to inspect the supporting evidence.

---

## 📊 Example Research Questions

Examples of questions that can be explored with DocLens:

- How does a method improve 3D reconstruction quality?
- What problem does the proposed architecture solve?
- How does the method compare with previous approaches?
- What datasets are used for evaluation?
- What are the main limitations of the proposed method?
- How does the method handle 3D human or character representations?

---

## 🧰 Technologies

- **Python**
- **Jupyter / Google Colab**
- **RAG**
- **Qwen**
- **Embeddings**
- **Semantic Search**
- **PDF Processing**
- **Vector Retrieval**
- **Gradio / Interactive UI**

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/DocLens-RAG.git
cd DocLens-RAG
```

### 2. Open the notebook

Open:

```text
DocLens_RAG_Study_Assistant.ipynb
```

The notebook can be run using **kaggle /google colab (if GPU T4 available)** or a local Jupyter environment.

### 3. Configure the required models/API keys

Follow the configuration cells inside the notebook before running the RAG pipeline.

> Never commit API keys, tokens, passwords, or other secrets to the repository.

---

## 📓 Kaggle Notebook

The complete runnable version is also available on Kaggle.

<!-- Replace YOUR_KAGGLE_LINK with your actual Kaggle notebook URL -->

[![Open in Kaggle](https://www.kaggle.com/static/images/open-in-kaggle.svg)]([YOUR_KAGGLE_LINK](https://www.kaggle.com/code/ibtissembenlakhal/doclens-ai3d-paper-rag))

If the Kaggle badge does not render correctly, you can use this alternative:

[![Kaggle](https://img.shields.io/badge/Run%20on-Kaggle-20BEFF?logo=kaggle&logoColor=white)]([YOUR_KAGGLE_LINK](https://www.kaggle.com/code/ibtissembenlakhal/doclens-ai3d-paper-rag))

---

## 📁 Project Structure

```text
DocLens-RAG/
│
├── DocLens_RAG_Study_Assistant.ipynb
├── README.md
└── requirements.txt
```

---

## 🎯 Project Goal

The goal of DocLens is to provide a more reliable way of interacting with technical research papers by combining **retrieval, generation, and evidence** into a single research workflow.

Rather than treating a language model as the sole source of information, DocLens uses the research papers themselves as the primary knowledge source.

---

## 🔬 Focus

**Domain:** Artificial Intelligence × 3D

**Application:** Research Paper Analysis

**Approach:** Retrieval-Augmented Generation (RAG)

**Core idea:**  
> Retrieve the evidence first, then generate the answer.

---

## 📜 License

Add your chosen license here if applicable.

---

## 👤 Author

**Benlekhal ibtissem**

AI × 3D • RAG • Computer Vision • Generative AI
