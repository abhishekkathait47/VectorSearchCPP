# VectorSearchCPP

A C++ based semantic vector search engine with an interactive web interface.

The project demonstrates how vector search works using multiple nearest-neighbor algorithms and integrates Retrieval-Augmented Generation (RAG) with local AI models through Ollama.

## Features

- HNSW (Hierarchical Navigable Small World) search
- KD-Tree search
- Brute Force nearest neighbor search
- Cosine, Euclidean and Manhattan distance metrics
- Interactive Web UI
- REST API
- Local document embedding using Ollama
- RAG (Retrieval-Augmented Generation)
- Semantic document search
- Performance comparison between search algorithms

## Technologies Used

- C++17
- HTML
- CSS
- JavaScript
- cpp-httplib
- Ollama
- nomic-embed-text
- llama3.2

## Project Structure

```
VectorSearchCPP/
│
├── main.cpp
├── httplib.h
├── index.html
└── README.md
```

## Prerequisites

- MSYS2
- GCC (UCRT64)
- Git
- Ollama

Required Ollama models:

```
ollama pull nomic-embed-text
ollama pull llama3.2
```

## Build

Compile using:

```bash
C:\msys64\ucrt64\bin\g++.exe -std=c++17 -O2 main.cpp -o db.exe -lws2_32
```

## Run

```powershell
.\db.exe
```

Open your browser:

```
http://localhost:8080
```

## Future Improvements

- PDF document upload
- Authentication
- Persistent storage
- Better visualization
- Performance analytics
- Hybrid keyword + vector search
- Docker support

## License

This repository is for educational and learning purposes.
