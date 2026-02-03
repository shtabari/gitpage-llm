# CLAUDE.md - AI Assistant Guide for gitpage-llm

## Project Overview

**gitpage-llm** is a Retrieval-Augmented Generation (RAG) chatbot application designed for customer support automation. It combines OpenAI's GPT-3.5 Turbo with a Chroma vector database to provide context-aware responses based on historical customer service interactions.

### Key Capabilities
- Intelligent customer support responses using RAG
- Real-time streaming responses via Streamlit UI
- Conversation history awareness for contextual follow-ups
- Cloud-native deployment on Google Cloud Platform

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Streamlit Web Interface                       │
│                         (app.py)                                 │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LLM Engine                                  │
│                    (llm_engine.py)                               │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐   │
│  │ GCS File Loader│→ │ Text Splitter  │→ │ Chroma VectorDB  │   │
│  │ (rag_data.txt) │  │ (100 char)     │  │ (OpenAI Embed)   │   │
│  └────────────────┘  └────────────────┘  └────────┬─────────┘   │
│                                                    │             │
│  ┌────────────────────────────────────────────────▼──────────┐  │
│  │              LangChain RAG Pipeline                        │  │
│  │  • Contextualize Question → Retrieve Docs → QA Response   │  │
│  └────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     OpenAI GPT-3.5 Turbo                         │
│                    (temperature: 0.5)                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
gitpage-llm/
├── CLAUDE.md                  # This file - AI assistant guide
├── README.md                  # Project readme (minimal)
├── RAG_DATAPREP.ipynb         # Jupyter notebook for data preparation
└── llm/                       # Main application directory
    ├── Dockerfile             # Docker container configuration
    └── app/                   # Python application code
        ├── __init__.py        # Package initialization
        ├── app.py             # Streamlit web interface entry point
        ├── llm_engine.py      # Core RAG implementation and LLM logic
        └── requirements.txt   # Python dependencies
```

---

## Key Files

### `llm/app/app.py` - Web Interface
- **Purpose**: Streamlit-based chat interface
- **Entry Point**: Main application runner
- **Features**:
  - Session state for chat history (`st.session_state.messages`)
  - Real-time response streaming (`st.write_stream()`)
  - Chat message display and input handling

### `llm/app/llm_engine.py` - RAG Engine
- **Purpose**: Core RAG pipeline implementation
- **Key Function**: `llm_response(question, chat_hist)` - Main entry point
- **Components**:
  - `GCSFileLoader`: Loads training data from Google Cloud Storage
  - `RecursiveCharacterTextSplitter`: Chunks documents (100 chars)
  - `Chroma`: Vector store with OpenAI embeddings
  - `ChatOpenAI`: LLM interface (gpt-3.5-turbo, temp=0.5)
- **Prompts**:
  - `contextualize_q_system_prompt`: Reformulates questions with chat context
  - `qa_system_prompt`: Customer support role with price matching focus

### `llm/Dockerfile` - Container Config
- **Base**: Python 3.9-slim
- **Port**: 8080
- **Working Directory**: `/app`

### `RAG_DATAPREP.ipynb` - Data Preparation
- **Purpose**: Prepares Twitter Customer Service dataset for RAG
- **Pipeline**: Clean → Lemmatize → Language Filter → Format Q&A pairs
- **Output**: ~134K cleaned customer service conversations

---

## Technology Stack

| Category | Technology |
|----------|------------|
| **Language** | Python 3.9 |
| **LLM Framework** | LangChain 0.1.5 |
| **LLM Provider** | OpenAI GPT-3.5 Turbo |
| **Vector Database** | ChromaDB |
| **Web Framework** | Streamlit |
| **Cloud Storage** | Google Cloud Storage |
| **Containerization** | Docker |
| **Deployment** | Google Cloud Run / Artifact Registry |

---

## Development Workflow

### Local Development

1. **Set up environment variables**:
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
   ```

2. **Install dependencies**:
   ```bash
   cd llm/app
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   cd llm/app
   streamlit run app.py --server.port 8080
   ```

### Docker Development

1. **Build the image**:
   ```bash
   cd llm
   docker build -t gitpage-llm-rag-st .
   ```

2. **Run the container**:
   ```bash
   docker run -p 8080:8080 \
     -e OPENAI_API_KEY="your-key" \
     -e GOOGLE_APPLICATION_CREDENTIALS="/app/credentials.json" \
     -v /path/to/credentials.json:/app/credentials.json \
     gitpage-llm-rag-st
   ```

### Deployment to GCP

1. **Tag for Artifact Registry**:
   ```bash
   docker tag gitpage-llm-rag-st us-central1-docker.pkg.dev/github-page-413420/gitpage/gitpage-llm-rag-st:latest
   ```

2. **Push to registry**:
   ```bash
   docker push us-central1-docker.pkg.dev/github-page-413420/gitpage/gitpage-llm-rag-st:latest
   ```

---

## Configuration

### Google Cloud Settings
- **Project ID**: `github-page-413420` (referenced as `github-page` in code)
- **Storage Bucket**: `port-llm`
- **RAG Data File**: `rag_data.txt`
- **Artifact Registry**: `us-central1-docker.pkg.dev/github-page-413420/gitpage/`

### LLM Settings
- **Model**: `gpt-3.5-turbo` / `gpt-3.5-turbo-1106`
- **Temperature**: `0.5` (balanced creativity/determinism)
- **Retriever k**: `4` (documents retrieved per query)
- **Chunk Size**: `100` characters
- **Chunk Overlap**: `0`

---

## Code Conventions

### Python Style
- Standard Python naming conventions (snake_case for functions/variables)
- LangChain patterns for RAG pipeline construction
- Streamlit session state for UI state management

### File Organization
- Application code resides in `llm/app/`
- All Python imports at the top of files
- Configuration values inline (no separate config file)

### Key Patterns

**Chat History Format** (from Dash-style format):
```python
message['props']['children'][0]['props']['children']  # User message
message['props']['children'][1]['props']['children']  # Bot message
```

**RAG Chain Pattern**:
```python
rag_chain = (
    RunnablePassthrough.assign(context=contextualized_question | retriever | format_docs)
    | qa_prompt
    | llm
)
```

---

## Important Notes for AI Assistants

### When Modifying Code

1. **Environment Variables**: The application requires:
   - `OPENAI_API_KEY` - OpenAI API access
   - Google Cloud credentials for GCS access

2. **GCS Dependency**: The `llm_response()` function loads data from GCS on every call. This is a performance consideration for caching improvements.

3. **Chat History Format**: The chat history parsing in `llm_engine.py:21-30` handles a specific Dash component format. If changing the UI, this parsing logic must be updated.

4. **Streaming**: The Streamlit UI uses `st.write_stream()` but `llm_response()` currently returns a string (`.content`), not a generator. There may be a mismatch to address.

### Common Tasks

- **Update LLM Model**: Modify `ChatOpenAI(model_name=...)` in `llm_engine.py:16,68`
- **Change RAG Data**: Update GCSFileLoader params in `llm_engine.py:53`
- **Modify System Prompt**: Edit `qa_system_prompt` in `llm_engine.py:83-90`
- **Adjust Retrieval**: Change `chunk_size` (line 58) or `k` value (line 62)

### Testing

- No test suite currently exists
- Manual testing via the Streamlit UI
- Data preparation can be validated via `RAG_DATAPREP.ipynb`

### Security Considerations

- API keys must never be committed to the repository
- GCS credentials require proper IAM configuration
- The application trusts user input directly - sanitization may be needed for production

---

## Data Pipeline

The RAG data is prepared using `RAG_DATAPREP.ipynb`:

1. **Source**: Twitter Customer Service dataset (~2.8M tweets)
2. **Processing**:
   - Text cleaning (URLs, mentions, special chars)
   - Lemmatization via NLTK
   - English-only filtering via spaCy
   - Emoji to text conversion
3. **Output Format**: `Customer: [question] Customer Service: [response]`
4. **Final Size**: ~134K conversation pairs
5. **Storage**: Uploaded to `gs://port-llm/rag_data.txt`

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| GCS access denied | Check `GOOGLE_APPLICATION_CREDENTIALS` and IAM permissions |
| OpenAI API errors | Verify `OPENAI_API_KEY` is set and has credits |
| Import errors | Ensure all dependencies from `requirements.txt` are installed |
| Port conflicts | Change `--server.port` flag or Docker port mapping |
| Slow responses | Consider caching the vector store instead of rebuilding per request |

---

## Future Improvements

Potential areas for enhancement:
- Vector store caching/persistence (avoid rebuilding on each request)
- Streaming response generator (proper `st.write_stream` support)
- Configuration externalization (environment variables or config file)
- Test suite implementation
- Error handling and logging
- Rate limiting and request queuing
