# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Package Management Preference
**IMPORTANT**: This project uses `uv` as the package manager. Always use `uv` commands instead of `pip`.

## Development Commands

### Running the Application
```bash
# Quick start (recommended)
./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Package Management
```bash
# Install dependencies
uv sync

# Add new dependency
uv add package_name

# Remove dependency
uv remove package_name

# Run commands in virtual environment
uv run <command>
```

### Environment Setup
- Create `.env` file in root with `ANTHROPIC_API_KEY=your_key_here`
- Application runs on `http://localhost:8000`
- API docs available at `http://localhost:8000/docs`

## Architecture Overview

This is a **Retrieval-Augmented Generation (RAG) chatbot** for course materials with a modular, tool-based architecture.

### Core System Flow
1. **Document Ingestion**: Course documents (TXT/PDF/DOCX) are parsed and chunked
2. **Vector Storage**: Content is embedded and stored in ChromaDB collections
3. **Query Processing**: User questions trigger semantic search + AI response generation
4. **Tool-Based Search**: Claude AI uses search tools to find relevant course content

### Key Components

**RAGSystem** (`rag_system.py`) - Main orchestrator that coordinates all components

**VectorStore** (`vector_store.py`) - ChromaDB wrapper with two collections:
- `course_catalog`: Course metadata (titles, instructors, links)
- `course_content`: Chunked course material for semantic search

**AIGenerator** (`ai_generator.py`) - Claude API client with tool calling support
- Uses `claude-sonnet-4-20250514` model
- Implements tool execution workflow for search capabilities

**DocumentProcessor** (`document_processor.py`) - Parses course files with expected format:
```
Line 1: Course Title: [title]
Line 2: Course Link: [url] 
Line 3: Course Instructor: [instructor]
Lesson N: [title]
Lesson Link: [url]
[content...]
```

**Search Tools** (`search_tools.py`) - Tool framework with `CourseSearchTool`
- Enables AI to search course content by course name, lesson number, or content
- Tracks sources for UI display

**Session Manager** (`session_manager.py`) - Maintains conversation context
- Stores conversation history per session
- Configurable history limits (default: 2 exchanges)

### Data Models (`models.py`)
- `Course`: Contains title, instructor, link, and lessons list
- `Lesson`: Individual lesson with number, title, and link
- `CourseChunk`: Text chunk with course/lesson metadata for vector storage

### Configuration (`config.py`)
- Chunk size: 800 characters with 100 character overlap
- Embedding model: `all-MiniLM-L6-v2` 
- Max search results: 5
- ChromaDB path: `./chroma_db`

### Frontend Structure
- `frontend/index.html`: Chat interface with course stats sidebar
- `frontend/script.js`: Handles API calls and chat UI
- `frontend/style.css`: Styling for chat interface

### Document Processing Flow
Course documents are automatically loaded from `docs/` folder on startup. The system:
1. Parses course metadata from file headers
2. Extracts lessons using "Lesson N:" markers  
3. Chunks lesson content into ~800 character segments
4. Generates embeddings and stores in ChromaDB
5. Skips already-processed courses to avoid duplicates

### API Endpoints
- `POST /api/query`: Process user questions with RAG
- `GET /api/courses`: Get course statistics and titles