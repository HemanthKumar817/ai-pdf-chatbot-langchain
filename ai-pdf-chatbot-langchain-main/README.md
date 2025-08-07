# AI PDF Chatbot using Langchain 🚀

This project lets you chat with a PDF using AI, built with [Langchain](https://www.langchain.com/), [OpenAI](https://platform.openai.com/), and [Streamlit](https://streamlit.io/). Just upload a PDF and start asking questions — the chatbot extracts content and responds intelligently.

## ✨ Features

- 🔍 Extracts and indexes PDF content
- 🤖 AI-powered chatbot using OpenAI's GPT models
- ⚡ Fast and responsive via Streamlit interface
- 🧠 Semantic search using embeddings and vector store
- 📄 Handles multiple pages of PDFs

---

## 🛠️ Tech Stack

- **Python 3.10+**
- [LangChain](https://docs.langchain.com/)
- [OpenAI API](https://platform.openai.com/)
- [FAISS](https://github.com/facebookresearch/faiss) (for vector search)
- [Streamlit](https://streamlit.io/) (for UI)
- [PyPDF2](https://pypi.org/project/PyPDF2/) (for PDF parsing)

---

## 🚀 Getting Started

### 1. Clone the Repo

```bash
git clone https://github.com/HemanthKumar817/ai-pdf-chatbot-langchain.git
cd ai-pdf-chatbot-langchain
2. Install Dependencies
We recommend using a virtual environment:

bash
Copy
Edit
pip install -r requirements.txt
Or manually install key packages:

bash
Copy
Edit
pip install langchain openai streamlit faiss-cpu PyPDF2 python-dotenv
3. Set Up Environment Variables
Create a .env file in the project root:

env
Copy
Edit
OPENAI_API_KEY=your_openai_api_key_here
🧪 Run the App
bash
Copy
Edit
streamlit run app.py
Then open the local URL Streamlit provides (usually http://localhost:8501).

📁 Folder Structure
bash
Copy
Edit
ai-pdf-chatbot-langchain/
├── app.py                 # Streamlit app entry point
├── .env                  # API key stored here (not included in Git)
├── requirements.txt       # Python dependencies
├── README.md              # This file
🧠 How It Works
PDF is parsed and chunked into smaller parts.

Each chunk is embedded using OpenAI Embeddings.

Embeddings are stored in a FAISS vector index.

User's question is matched semantically to chunks.

GPT model is prompted with the best-matching content.

🛡️ Disclaimer
This project is for educational purposes only. Don't upload sensitive data — AI APIs may log inputs.

🙌 Acknowledgements
Originally based on mayooear/ai-pdf-chatbot-langchain. Credits to the original author.

📜 License
MIT License

yaml
Copy
Edit

---

Let me know if you want:
- A version with screenshots
- To convert this into a GitHub Pages site
- Or to customize the app name, theme, or logo in Streamlit

I'll gladly help with those too.
