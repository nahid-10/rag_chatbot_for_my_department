# A Chatbot For My Department (CSE Department, Comilla University)

![Dashboard Screenshot](project.PNG)


# Design and Implementation of an AI-Powered Chatbot for Academic Support Using Large Language Models

## 1. Project Overview

This project presents an AI-powered academic chatbot designed to provide intelligent academic support to students and faculty members of the Department of Computer Science and Engineering (CSE), Comilla University, Bangladesh.

The chatbot uses Large Language Models (LLMs), semantic search, vector embeddings, and Retrieval-Augmented Generation (RAG) to understand natural language queries and generate context-aware responses using departmental academic documents.

The primary goal is to make academic information more accessible, reduce repetitive administrative inquiries, and improve communication between students, faculty members, and the department.

## 2. Objectives

- Provide instant responses to academic and administrative queries.
- Enable natural language interaction with departmental PDF documents.
- Improve access to academic information and resources.
- Retrieve relevant information using semantic search.
- Generate context-aware responses using Large Language Models.
- Reduce the workload associated with repetitive academic inquiries.

## 3. Key Features

- **Document-Based Question Answering:** Interact with departmental academic documents through natural language queries.
- **Retrieval-Augmented Generation (RAG):** Retrieve relevant document content before generating responses.
- **Semantic Search:** Identify relevant information using vector embeddings.
- **Multi-Document Support:** Organize and retrieve information from multiple departmental documents.
- **Context-Aware Responses:** Generate answers based on retrieved academic information.
- **Multi-Turn Conversations:** Support follow-up questions while maintaining conversational context.
- **PDF Processing:** Extract and preprocess text from PDF documents.

## 4. Technologies and Frameworks

The research paper describes the following technologies and tools:

| Technology | Purpose |
|---|---|
| Python | Main development language |
| LangChain | LLM integration and pipeline management |
| FAISS | Vector storage and similarity search |
| PyPDF2 | PDF text extraction |
| OpenAI Embeddings / Google Gemini Embeddings | Text vector representation |
| GPT / Google Gemini | Language model-based response generation |
| Retrieval-Augmented Generation (RAG) | Document-based question answering |

## 5. System Architecture

The proposed system follows a Retrieval-Augmented Generation (RAG) architecture.

The workflow consists of the following stages:

1. **Document Preprocessing:** Extract text from departmental PDF documents.
2. **Text Chunking:** Divide extracted text into smaller chunks while preserving contextual information.
3. **Embedding Generation:** Convert text chunks into numerical vector representations.
4. **Vector Storage:** Store embeddings in the FAISS vector database.
5. **Query Processing:** Convert user queries into vector embeddings.
6. **Semantic Retrieval:** Retrieve the most relevant document chunks using similarity search.
7. **Response Generation:** Provide retrieved contextual information to an LLM to generate a relevant response.

LangChain manages the interaction between the embedding model, retrieval system, and language model.

## 6. Data Collection

The dataset consists of official academic documents collected from the Department of Computer Science and Engineering, Comilla University.

The research paper identifies the following document categories:

- Course outlines and syllabi
- Academic calendars
- Examination schedules
- Departmental notices
- Grading policies
- Academic regulations

Most of the documents were available in PDF format and collected from departmental websites, academic archives, and internal repositories.

These documents serve as the chatbot's knowledge base.

## 7. Dataset Preprocessing

The research methodology describes the following preprocessing steps:

- Extracting text from PDF documents using PyPDF2.
- Removing unnecessary formatting, headers, footers, and repeated page numbers.
- Splitting cleaned text into smaller chunks using a recursive character-based text splitter.
- Maintaining overlapping text segments to preserve contextual meaning.
- Generating embeddings using pretrained embedding models.
- Storing the generated embeddings in FAISS.

## 8. Evaluation Methodology

The chatbot was evaluated using realistic academic queries commonly asked by students and faculty members.

A total of 50 academic queries were tested, covering:

- Syllabus information
- Course requirements
- Examination schedules
- Departmental policies

The evaluation considered several performance metrics:

- Accuracy
- Response Time
- Context Handling
- User Satisfaction
- Semantic Relevance
- Robustness

### True Success Rate (TSR)

The True Success Rate was used as the primary evaluation metric.

**Formula:**

TSR = (Number of Fully Correct Responses / Total Number of Queries) × 100

Reported evaluation results:

| Metric | Result |
|---|---:|
| Total Queries | 50 |
| Fully Correct Responses | 43 |
| True Success Rate | 86% |
| Average Response Time | 1.7 seconds |
| User Satisfaction Score | 9.3/10 |
| Context Handling | High |

## 9. Comparison with General GPT Models

The research compared the proposed chatbot with a general GPT model using a department-specific question:

**Query:** Who is the Vice President (VP) of the Comilla University CSE Society?

- **Proposed Chatbot:** Ahsanul Anam Sobuj
- **General GPT Model:** Could not find specific information about the current Vice President.

This comparison demonstrates the value of retrieving information directly from institution-specific documents and knowledge sources.

## 10. Limitations

The research identifies the following limitations:

- Currently supports only English queries.
- Performance depends on the quality and consistency of input documents.
- Poorly structured documents may affect text extraction and response generation.
- Complex formatting in PDF documents may reduce processing effectiveness.

## 11. Future Work

Potential improvements identified in the research include:

- **Multilingual Support:** Add support for Bangla and other languages.
- **Voice Interaction:** Integrate speech-to-text and text-to-speech capabilities.
- **Improved OCR:** Improve extraction from scanned and image-based PDFs.
- **Mobile Application:** Develop a mobile-friendly chatbot application.
- **Cross-Department Expansion:** Extend the chatbot to support other university departments.

## 12. Research Publication

**Title:** Design and Implementation of an AI-Powered Chatbot for Academic Support Using Large Language Models

**Authors:**
- Md. Zahidur Rahman
- Md. Nahid Hossain
- Md. Humayun Kabir

**Affiliation:** Department of Computer Science and Engineering, Comilla University, Bangladesh.

## 13. Acknowledgment

The authors would like to thank the Department of Computer Science and Engineering at Comilla University for providing the necessary documents and support for this research.

## 14. Repository

**GitHub:** https://github.com/nahid-10/rag_chatbot_for_my_department

---

*This README summarizes the research methodology, system architecture, implementation approach, and evaluation results described in the research paper.*
