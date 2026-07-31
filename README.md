# 🤖 Multilingual LLM Chatbot

A simple **Large Language Model (LLM) based chatbot and AI tutor** built with Python, Hugging Face Transformers, and Qwen language models.

The project demonstrates how to load pretrained Qwen models, generate responses from user questions, build a reusable chatbot function, and expose the model through a **FastAPI REST API**. It also includes multilingual response support for **English, Malayalam, Hindi, and Arabic**.

---

## 🚀 Features

* 🤖 AI chatbot using pretrained Qwen LLMs
* 🧠 Hugging Face Transformers integration
* 💬 Interactive question-answering
* 🌍 Multilingual support

  * English
  * Malayalam
  * Hindi
  * Arabic
* ⚡ FastAPI backend
* 🔌 REST API endpoint for chatbot interaction
* 🔄 Multiple Qwen model experiments
* 🧑‍🏫 AI tutor-style responses
* 🖥️ Can be integrated with a web or mobile frontend

---

## 🏗️ Project Workflow

```text
User Question
      │
      ▼
Language Selection
      │
      ▼
Prompt Creation
      │
      ▼
Qwen Tokenizer
      │
      ▼
Qwen LLM
      │
      ▼
Text Generation
      │
      ▼
Generated Response
      │
      ▼
User
```

For API usage:

```text
Frontend / Client
       │
       ▼
   FastAPI
       │
       ▼
   /chat API
       │
       ▼
 Qwen LLM
       │
       ▼
 Generated Answer
       │
       ▼
 JSON Response
```

---

## 🛠️ Technologies Used

| Technology                | Purpose                     |
| ------------------------- | --------------------------- |
| Python                    | Programming language        |
| PyTorch                   | Deep learning framework     |
| Hugging Face Transformers | Loading and running LLMs    |
| Hugging Face Hub          | Accessing pretrained models |
| Qwen                      | Large Language Model        |
| FastAPI                   | Backend/API development     |
| SentencePiece             | Tokenization support        |
| Accelerate                | Model/device optimization   |

---

## 🧠 Models Tested

The notebook experiments with several Qwen models:

```text
Qwen/Qwen3-4B
Qwen/Qwen3-1.7B
Qwen/Qwen2.5-1.5B-Instruct
```

The FastAPI implementation uses:

```text
Qwen/Qwen2.5-1.5B-Instruct
```

The smaller **1.5B Instruct** model is useful when running the chatbot on systems with limited resources compared with larger LLMs.

---

## 📁 Project Structure

```text
LLM-Chatbot/
│
├── llmchatbot_demo.ipynb
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/LLM-Chatbot.git
cd LLM-Chatbot
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install transformers accelerate torch sentencepiece huggingface_hub fastapi uvicorn
```

---

## 🔐 Hugging Face Authentication

If the selected model requires authentication or you want higher Hugging Face Hub limits, authenticate using the Hugging Face CLI:

```bash
huggingface-cli login
```

Then enter your Hugging Face access token.

**Important:** Never upload your Hugging Face token directly into a public notebook or GitHub repository. If a token has already been exposed, revoke it and create a new one.

---

## 💻 Running the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
llmchatbot_demo.ipynb
```

Run the cells sequentially.

The notebook demonstrates:

1. Installing dependencies
2. Authenticating with Hugging Face
3. Loading Qwen models
4. Tokenizing user input
5. Generating responses
6. Creating a chatbot function
7. Creating a FastAPI endpoint
8. Generating multilingual responses

---

## 💬 Basic Chatbot Example

The chatbot can be implemented using a simple function:

```python
def chatbot(question):

    inputs = tokenizer(
        question,
        return_tensors="pt"
    )

    outputs = model.generate(
        **inputs,
        max_new_tokens=200
    )

    return tokenizer.decode(
        outputs[0],
        skip_special_tokens=True
    )
```

Example:

```python
response = chatbot("What is machine learning?")
print(response)
```

---

## 🌍 Multilingual Chatbot

The project allows users to select a language:

```text
English
Malayalam
Hindi
Arabic
```

The chatbot creates a system prompt instructing the model to answer only in the selected language.

Example:

```text
Choose language: Malayalam

Ask: What is artificial intelligence?
```

The model is instructed to generate the answer in Malayalam.

---

## ⚡ FastAPI Backend

The project also demonstrates how to expose the LLM as an API.

Example endpoint:

```text
POST /chat
```

The model and tokenizer are loaded when FastAPI starts, rather than loading the model for every request.

Example implementation:

```python
from fastapi import FastAPI
from transformers import AutoTokenizer, AutoModelForCausalLM

app = FastAPI()

model_name = "Qwen/Qwen2.5-1.5B-Instruct"

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(
    model_name
)


@app.post("/chat")
def chat(question: str):

    inputs = tokenizer(
        question,
        return_tensors="pt"
    )

    outputs = model.generate(
        **inputs,
        max_new_tokens=200
    )

    answer = tokenizer.decode(
        outputs[0],
        skip_special_tokens=True
    )

    return {
        "answer": answer
    }
```

---

## ▶️ Run the FastAPI Server

Save the API code as:

```text
app.py
```

Run:

```bash
uvicorn app:app --reload
```

The API will be available locally at:

```text
http://127.0.0.1:8000
```

FastAPI also provides interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

---

## 📡 API Example

### Endpoint

```text
POST /chat
```

### Example request

```text
question = "What is deep learning?"
```

### Example response

```json
{
    "answer": "Deep learning is a subset of machine learning..."
}
```

---

## 🧩 Key Concepts Demonstrated

### Tokenization

The tokenizer converts text into tokens that the language model can process.

```python
inputs = tokenizer(
    question,
    return_tensors="pt"
)
```

### Text Generation

The model generates a response using:

```python
outputs = model.generate(
    **inputs,
    max_new_tokens=200
)
```

### Chat Template

For instruction-following models, the project uses a chat template:

```python
text = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True
)
```

This allows system and user messages to be structured properly.

---

## 🎯 Project Goals

The main goals of this project are to:

* Understand how pretrained LLMs work
* Learn how to use Hugging Face Transformers
* Experiment with Qwen language models
* Build a basic AI chatbot
* Implement multilingual AI responses
* Understand prompt engineering
* Create an API around an LLM
* Learn how an LLM can be integrated into applications

---

## 🔮 Future Improvements

Possible improvements include:

* 🖥️ Build a Streamlit chatbot interface
* 🌐 Connect the FastAPI backend to a frontend
* 💾 Add conversation history
* 👤 Add user authentication
* 🗄️ Store conversations in MongoDB
* 🎙️ Add speech-to-text
* 🔊 Add text-to-speech
* 📄 Add PDF/document question answering
* 🔍 Implement RAG (Retrieval-Augmented Generation)
* 🧠 Add conversation memory
* ⚡ Optimize inference using GPU
* 🚀 Deploy the API to a cloud platform
* 📊 Add chatbot analytics
* 🔐 Use environment variables for API credentials

---

## ⚠️ Important Notes

LLMs require significant computational resources depending on the model size.

For example:

```text
Qwen3-4B       → Higher resource requirement
Qwen3-1.7B     → Moderate resource requirement
Qwen2.5-1.5B   → Lower resource requirement
```

Actual performance depends on your CPU, GPU, RAM, and available storage.

---

## 🔒 Security

Never commit sensitive credentials to GitHub.

Do **not** store tokens like this:

```python
login("YOUR_HUGGINGFACE_TOKEN")
```

Instead, use environment variables or the Hugging Face CLI.

Example:

```bash
huggingface-cli login
```

Also add sensitive files to `.gitignore`:

```text
.env
*.token
__pycache__/
venv/
.ipynb_checkpoints/
```

---

## 📚 Learning Outcomes

After completing this project, you will have practical experience with:

* Large Language Models
* Generative AI
* Hugging Face
* Transformers
* Qwen models
* Tokenization
* Prompt engineering
* Text generation
* Multilingual AI
* FastAPI
* REST APIs
* Python virtual environments
* LLM application development

---

## 👨‍💻 Author

**Mohammed Rishal**

Data Science | Machine Learning | Deep Learning | NLP | Generative AI

---

## ⭐ Future Vision

This project can be expanded from a basic chatbot into a complete **AI Assistant platform** capable of answering questions, assisting students, analyzing documents, providing career guidance, conducting mock interviews, and supporting multiple languages.

If you find this project useful, consider giving the repository a ⭐.
