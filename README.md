# RAG Travel Chatbot

A Retrieval-Augmented Generation (RAG) chatbot for travel-related inquiries about Korean universities, visa information, and company services.

## Features

- RAG-based question answering
- Knowledge base about Korean universities, visa types, and company information
- Vector database using ChromaDB
- OpenAI integration for natural language processing

## Setup

1. Clone the repository:
```bash
git clone https://github.com/dellacee/RAGTravelChatbot.git
cd RAGTravelChatbot
```

2. Install dependencies:
```bash
pip install langchain langchain-community langchain-openai langchain-chroma scikit-learn plotly python-dotenv openai gradio
```

3. Create a `.env` file based on `.env.example` and add your OpenAI API key:
```
OPENAI_API_KEY=your-actual-api-key-here
```

4. Run the Jupyter notebook:
```bash
jupyter notebook 1.first-try.ipynb
```

## Project Structure

- `1.first-try.ipynb` - Main notebook with RAG implementation
- `knowledge-base/` - Contains markdown files with information about:
  - `company/` - Company information
  - `employees/` - Employee profiles
  - `schools/` - Korean university information
  - `visas/` - Visa type information
- `vector_db/` - ChromaDB vector database (generated)

## Usage

Open the Jupyter notebook and run the cells to:
1. Load and process documents from the knowledge base
2. Create embeddings and store in vector database
3. Query the chatbot with travel-related questions

## License

MIT
