# Local RAG System with LLaMA Models

A powerful Retrieval-Augmented Generation (RAG) system that enables you to ask questions about your documents using locally running LLaMA models. This project combines document processing, vector search, and large language models to create an intelligent Q&A system that runs entirely on your machine.

## 🚀 Features

- **Local AI Processing**: Run LLaMA 2/3 models locally without cloud dependencies
- **Document Support**: Process PDF and text files for knowledge extraction
- **Vector Search**: Use FAISS for efficient similarity search across document chunks
- **Interactive Q&A**: Chat interface for asking questions about your documents
- **Source Attribution**: Get citations showing which documents were used for answers
- **Multiple Model Support**: Choose between LLaMA 2 (7B) or LLaMA 3 (8B) models
- **Efficient Embeddings**: Use sentence-transformers for high-quality document embeddings

## 🛠️ Tech Stack

- **Language Models**: LLaMA 2/3 via llama-cpp-python
- **Framework**: LangChain for RAG pipeline
- **Vector Search**: FAISS for similarity search
- **Embeddings**: HuggingFace sentence-transformers
- **Document Processing**: PyPDF2, pypdf for PDF handling
- **Python**: Core implementation language

## 📋 Prerequisites

- Python 3.8 or higher
- At least 8GB RAM (16GB recommended for LLaMA 3)
- 10GB+ free disk space for model files

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/rag-local-llama.git
cd rag-local-llama
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Download LLaMA Models
```bash
python download_models.py
```

### 4. Add Your Documents
Create a `data` folder and add your PDF or text files:
```bash
mkdir data
# Copy your PDF/text files to the data/ directory
```

### 5. Run the RAG System
```bash
python rag_local.py
```

### 6. Start Asking Questions
Once the system loads, you can ask questions about your documents:
```
> What is the main topic discussed in the documents?
> Can you summarize the key findings?
> What are the recommendations mentioned?
```

## 📁 Project Structure

```
rag-local-llama/
├── rag_local.py          # Main RAG application
├── download_models.py    # Model download script
├── requirements.txt      # Python dependencies
├── README.md            # This file
├── data/                # Your documents go here
├── models/              # Downloaded LLaMA models
└── embeddings/          # Generated vector embeddings
```

## ⚙️ Configuration

### Model Selection
Choose between LLaMA 2 or LLaMA 3:
```bash
# Use LLaMA 3 (default)
python rag_local.py --model llama3

# Use LLaMA 2
python rag_local.py --model llama2
```

### Rebuild Embeddings
If you add new documents, rebuild the vector store:
```bash
python rag_local.py --rebuild-embeddings
```

### Custom Settings
Modify these parameters in `rag_local.py`:
- `chunk_size`: Document chunk size (default: 500)
- `chunk_overlap`: Overlap between chunks (default: 100)
- `n_ctx`: Context window size (default: 2048)
- `temperature`: Model creativity (default: 0.1)

## 🔧 Advanced Usage

### Command Line Options
```bash
python rag_local.py --help
```

Available options:
- `--model`: Choose LLaMA version (llama2/llama3)
- `--rebuild-embeddings`: Rebuild vector store from scratch

### Performance Tuning
For better performance on your hardware:
- Adjust `n_threads` based on your CPU cores
- Modify `n_gpu_layers` if you have a compatible GPU
- Increase `n_ctx` for longer context windows

## 📊 How It Works

1. **Document Ingestion**: Loads PDF and text files from the `data/` directory
2. **Text Chunking**: Splits documents into manageable chunks with overlap
3. **Embedding Generation**: Creates vector embeddings using sentence-transformers
4. **Vector Storage**: Stores embeddings in FAISS for fast similarity search
5. **Query Processing**: When you ask a question:
   - Finds most relevant document chunks
   - Combines question with context
   - Generates answer using LLaMA model
   - Returns answer with source citations

## 🎯 Use Cases

- **Research**: Ask questions about research papers and documents
- **Documentation**: Query technical documentation and manuals
- **Legal**: Search through legal documents and contracts
- **Education**: Create interactive study materials from textbooks
- **Business**: Analyze reports and business documents

## 🔍 Troubleshooting

### Common Issues

**Model not found error:**
- Ensure you've run `python download_models.py`
- Check that model files are in the `models/` directory

**Out of memory error:**
- Try using LLaMA 2 instead of LLaMA 3
- Reduce `n_ctx` parameter
- Close other applications to free up RAM

**No documents found:**
- Ensure files are in the `data/` directory
- Check file formats (supports .pdf and .txt)

**Slow performance:**
- Increase `n_threads` to match your CPU cores
- Consider using a GPU if available

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [LangChain](https://github.com/langchain-ai/langchain) for the RAG framework
- [HuggingFace](https://huggingface.co/) for model hosting and embeddings
- [Meta](https://ai.meta.com/) for the LLaMA models
- [FAISS](https://github.com/facebookresearch/faiss) for vector search

## 📞 Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

**⭐ If you found this project helpful, please give it a star!**
