# LangChain From Scratch

A hands-on LangChain learning repository built while exploring LLM apps, RAG pipelines, agents, LangServe APIs, and local/open-source model workflows. I used this project to practice how the main LangChain pieces fit together in real applications: prompts, chains, retrievers, vector stores, document loaders, Streamlit apps, FastAPI endpoints, and model providers like OpenAI, Groq, Ollama, and Hugging Face.

## What I Built

- Streamlit chat apps using OpenAI and local Ollama models.
- FastAPI + LangServe endpoints for essay and poem generation.
- Retrieval-Augmented Generation examples with PDF and web document loaders.
- FAISS and ObjectBox vector store experiments.
- Groq-powered RAG apps using Mixtral and Llama 3.
- Agent, retriever, Hugging Face, and OpenAI notebook experiments.
- Small practice datasets and PDFs for document ingestion workflows.

## Project Structure

```text
.
├── agents/          # LangChain agent experiments
├── api/             # FastAPI + LangServe app and Streamlit client
├── chain/           # Retriever and chain notebook examples
├── chatbot/         # Streamlit chatbot apps with OpenAI and Ollama
├── groq/            # Groq RAG and Llama 3 examples
├── huggingface/     # Hugging Face notebook and document examples
├── objectbox/       # ObjectBox vector database RAG example
├── openai/          # OpenAI/GPT-4o RAG notebook
├── rag/             # Simple RAG notebook and sample text/PDF files
├── requirements.txt
└── README.md
```

## Tech Stack

- Python
- LangChain
- LangServe
- Streamlit
- FastAPI
- OpenAI
- Groq
- Ollama
- Hugging Face
- FAISS
- ChromaDB
- ObjectBox
- PyPDF / PyPDF2

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/vamshichethan/Langchain-From-Scratch.git
   cd Langchain-From-Scratch
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the project root and add the keys you need:

   ```env
   OPENAI_API_KEY=your_openai_api_key
   GROQ_API_KEY=your_groq_api_key
   LANGCHAIN_API_KEY=your_langsmith_api_key
   LANGCHAIN_TRACING_V2=true
   ```

5. If you want to use local models, install and run Ollama:

   ```bash
   ollama run llama2
   ```

## Running The Examples

### OpenAI Streamlit Chatbot

```bash
streamlit run chatbot/app.py
```

### Ollama Streamlit Chatbot

```bash
streamlit run chatbot/localama.py
```

### LangServe API

Start the API:

```bash
python api/app.py
```

Then start the Streamlit client in another terminal:

```bash
streamlit run api/client.py
```

Available API routes include:

- `/openai`
- `/essay`
- `/poem`

### Groq RAG App

```bash
streamlit run groq/app.py
```

### Groq Llama 3 PDF RAG App

```bash
cd groq
streamlit run llama3.py
```

## Notebooks

The repository also includes Jupyter notebooks for learning and experimenting:

- `agents/agents.ipynb`
- `chain/retriever.ipynb`
- `huggingface/huggingface.ipynb`
- `openai/GPT4o_Lanchain_RAG.ipynb`
- `rag/simplerag.ipynb`
- `groq/groq.ipynb`

Open them with:

```bash
jupyter notebook
```

## Notes

- This is a learning-focused project, so each folder is organized around one LangChain concept or provider integration.
- API keys are loaded from environment variables. Do not commit your `.env` file.
- Some examples depend on local files such as PDFs, and some require external services like OpenAI, Groq, or Ollama.

## License

This project is licensed under the GNU General Public License v3.0.
