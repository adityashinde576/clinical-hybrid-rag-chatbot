
---

# **Clinical Hybrid RAG Chatbot**

> A **hybrid retrieval-augmented generation (RAG) chatbot** designed for clinical data.
> It combines structured patient data queries with unstructured clinical note retrieval to provide **reliable, grounded answers** with confidence scoring.

---

## **Table of Contents**

* [Overview](#overview)
* [Features](#features)
* [Architecture](#architecture)
* [Installation](#installation)
* [Usage](#usage)
* [Key Components](#key-components)
* [Dataset](#dataset)
* [Configuration](#configuration)
* [Future Improvements](#future-improvements)
* [License](#license)

---

## **Overview**

This project implements a **clinical chatbot** that can answer queries from both structured and unstructured data:

1. **Structured data:** Patient demographics, lab results, diagnoses, treatments.
2. **Unstructured data:** Clinical notes, discharge summaries, and other text-based records.

The system ensures **trustworthy answers**, minimizes hallucinations, and provides **confidence scores** for each response.

---

## **Features**

* Hybrid query support: Structured CSV lookups + RAG for unstructured text
* Context-preserving **chunking of clinical notes**
* Embedding-based retrieval using **SentenceTransformers + FAISS**
* **Cross-encoder reranking** to improve relevance
* **LLM-powered answer generation** (`google/flan-t5-base`)
* Confidence scoring and source tracking
* Command-line interface (CLI) for live interaction

---

## **Architecture**

![Workflow Explanation](https://github.com/user-attachments/assets/31fb43dd-8ec8-4aad-95ce-c0250468ee26)

**Query Flow:**

* **Structured queries:** e.g., `Patient 101 Hemoglobin` → CSV lookup
* **Unstructured queries:** e.g., `Best treatment for pneumonia in elderly?` → RAG pipeline

---

## **Installation**

```bash
# Clone the repository
git clone https://github.com/yourusername/clinical-hybrid-rag-chatbot.git
cd clinical-hybrid-rag-chatbot

# Setup virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

**Dependencies:**

* `pandas`, `numpy` → Data handling
* `nltk` → Text preprocessing
* `sentence-transformers` → Embeddings
* `faiss` → Vector similarity search
* `transformers` → LLM pipeline
* `torch` → Deep learning backend

---

## **Usage**

```bash
python clinical_chatbot.py
```

**Example Queries:**

```
Doctor/User: Patient 101 Hemoglobin
Doctor/User: Discharge summary of patient 202
Doctor/User: Recommended treatment for hypertension in elderly
```

**Exit chatbot:** `exit` or `quit`

---

## **Key Components**

### **1. DataLoader**

* Loads CSV data, handles missing values, normalizes text.
* Provides structured data for patient-specific queries.

### **2. Chunker**

* Splits long clinical notes into overlapping chunks.
* Normalizes text (`lowercase`, remove punctuation).
* Preserves context for accurate retrieval.

### **3. Embedder + FAISS**

* Converts text chunks into vector embeddings.
* Builds a FAISS index for fast similarity search.
* Maintains metadata for linking embeddings to original notes.

### **4. Retriever + Reranker**

* Retrieves top-k relevant chunks using FAISS.
* Applies a cross-encoder to rerank results.
* Scores and normalizes confidence for LLM input.

### **5. Generator (LLM)**

* Uses `google/flan-t5-base` to generate **bullet-pointed, professional answers**.
* Input: top-k retrieved chunks + user query
* Output: clear clinical recommendations

### **6. Router**

* Determines if a query is structured or unstructured.
* Routes queries accordingly.
* Computes confidence score and lists sources.

### **7. CLI Interface**

* Simple interactive loop for real-time queries.
* Displays answers, confidence, and sources.

---

## **Dataset**

* **File:** `synthetic_mimic_500.csv`
* **Columns:**
  `patient_id`, `age`, `gender`, `admission_type`, `insurance`, `symptoms`, `diagnosis`, `treatment`, `lab_name`, `lab_result`, `lab_unit`, `discharge_summary`
* Used for both structured queries and embeddings for unstructured retrieval

---

## **Configuration**

```python
class Config:
    DATA_PATH = "synthetic_mimic_500.csv"
    FAISS_INDEX_PATH = "faiss_index.index"
    METADATA_PATH = "metadata.json"
    EMBED_MODEL_NAME = "all-MiniLM-L6-v2"
    RERANKER_MODEL_NAME = "cross-encoder/ms-marco-MiniLM-L-6-v2"
    LLM_MODEL_NAME = "google/flan-t5-base"
    TOP_K = 5
    CHUNK_SIZE = 150
    CHUNK_OVERLAP = 50
    MAX_GENERATION_TOKENS = 256
```

* Embeddings → `all-MiniLM-L6-v2`
* Reranker → `ms-marco-MiniLM-L-6-v2`
* LLM → `google/flan-t5-base`
* Chunk size & overlap optimized for **context preservation**

---

## **Future Improvements**

* Web-based UI for real-time queries
* Multi-modal input (PDFs, lab images)
* Incremental FAISS index updates for **new patient data**
* Explainable AI for generated answers
* Integration with live EHR systems

---
