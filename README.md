A simple Retrieval-Augmented Generation (RAG) chatbot built with Sentence Transformers, FAISS, and Google FLAN-T5. The chatbot retrieves relevant Amazon customer support information and generates concise answers to user questions.

Features
Semantic search using Sentence Transformers
Fast document retrieval with FAISS
Natural language answer generation using FLAN-T5
Interactive command-line chatbot
Confidence threshold to filter irrelevant responses
Tech Stack
Python
Sentence Transformers (all-MiniLM-L6-v2)
FAISS
Hugging Face Transformers
FLAN-T5 Small
Project Workflow
Store customer support documents.
Generate embeddings for all documents.
Index embeddings using FAISS.
Convert user queries into embeddings.
Retrieve the most relevant document.
Use FLAN-T5 to generate an answer based on the retrieved context.
Return the response to the user.
Dataset

The project uses a small knowledge base containing Amazon support information such as:

Order tracking
Returns and refunds
Customer service
Prime membership benefits
Order cancellation
Gift cards
Payment methods
Account login
Installation

Clone the repository:

git clone https://github.com/yourusername/amazon-rag-chatbot.git
cd amazon-rag-chatbot

Install dependencies:

pip install sentence-transformers
pip install faiss-cpu
pip install transformers
pip install torch
pip install numpy
Usage

Run the notebook or execute the Python script.

run_qa_bot()

Example:

Welcome to the RAG Q&A Bot! Ask a question or type 'exit' to quit.

User: How can I track my Amazon order?
HelpBot: Log into your Amazon account, open Your Orders, and select Track Package to view delivery updates.

Exit the chatbot:

User: exit
Goodbye!
Core Function
rag_answer(query, top_k=1, threshold=0.3)
Parameters
Parameter	Description
query	User question
top_k	Number of documents to retrieve
threshold	Minimum similarity score required
Returns
(retrieved_document, generated_answer)

If no relevant document is found:

Sorry, I couldn't find a relevant document to answer your question.
Project Structure
amazon-rag-chatbot/
│
├── help.ipynb
├── README.md
└── requirements.txt
Future Improvements
Larger knowledge base
Support for PDF and website ingestion
Multi-document retrieval
Vector database integration (Pinecone, Chroma, Weaviate)
Web interface using FastAPI or Streamlit
Conversation memory
Advanced reranking models
Learning Outcomes

This project demonstrates:

Embedding generation
Semantic search
Vector indexing
Retrieval-Augmented Generation (RAG)
Large Language Model integration
End-to-end AI application development
License

This project is licensed under the MIT License.
