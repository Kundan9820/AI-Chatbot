# 🤖 LangGraph Streamlit AI Chatbot

An AI-powered conversational chatbot built with **Python, LangGraph, LangChain, and Streamlit**. The application provides an interactive chat interface and maintains conversation history during the user session.

## 🚀 Features

* 💬 Interactive chatbot interface using Streamlit
* 🧠 LangGraph-based chatbot workflow
* 🔗 LangChain message handling
* 📝 Maintains chat history using Streamlit session state
* ⚡ Real-time AI responses
* 🖥️ Simple and user-friendly UI
* 🔄 Conversation state management using thread configuration
* 🐍 Built completely with Python

## 🛠️ Tech Stack

| Technology     | Purpose                          |
| -------------- | -------------------------------- |
| Python         | Core programming language        |
| Streamlit      | Web-based chatbot interface      |
| LangGraph      | AI workflow and state management |
| LangChain      | LLM application framework        |
| LangChain Core | Message and model interaction    |

## 📂 Project Structure

```text
LangGraph-Streamlit-AI-Chatbot/
│
├── streamlit_frontend.py     # Streamlit chatbot interface
├── langgraph_backend.py      # LangGraph chatbot backend
├── requirements.txt           # Project dependencies
├── README.md                  # Project documentation
└── .gitignore                 # Git ignored files
```

> The exact structure may vary depending on the additional backend/configuration files in your project.

## 🔄 How It Works

The application follows a simple chatbot workflow:

```text
User
  │
  ▼
Streamlit Chat Interface
  │
  ▼
HumanMessage
  │
  ▼
LangGraph Chatbot Backend
  │
  ▼
AI / LLM Response
  │
  ▼
Streamlit UI
  │
  ▼
Chat History
```

### 1. User Input

The user enters a message through Streamlit's chat input:

```python
user_input = st.chat_input("type something")
```

### 2. Message Processing

The user message is converted into a LangChain `HumanMessage`:

```python
HumanMessage(content=user_input)
```

### 3. LangGraph Backend

The message is sent to the chatbot workflow:

```python
response = chatbot.invoke(
    {"messages": [HumanMessage(content=user_input)]},
    config=CONFIG
)
```

### 4. AI Response

The latest response is extracted from the returned messages:

```python
ai_message = response["messages"][-1].content
```

### 5. Chat History

Conversation history is stored using Streamlit's session state:

```python
st.session_state["message_history"]
```

This allows previous messages to remain visible during the current session.

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/LangGraph-Streamlit-AI-Chatbot.git
```

### 2. Navigate to the Project

```bash
cd LangGraph-Streamlit-AI-Chatbot
```

### 3. Create a Virtual Environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## 🔐 Environment Variables

If your backend uses an API-based LLM, create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_api_key_here
```

Do **not** upload API keys or other secrets to GitHub.

Add `.env` to your `.gitignore`:

```text
.env
venv/
__pycache__/
*.pyc
```

## ▶️ Run the Application

Start the Streamlit application with:

```bash
streamlit run streamlit_frontend.py
```

After starting the application, Streamlit will provide a local URL, typically:

```text
http://localhost:8501
```

Open the URL in your browser to start chatting with the AI assistant.

## 🧠 Key Concepts Used

### LangGraph

LangGraph is used to build and manage the chatbot's workflow and state.

### LangChain

LangChain provides the message abstractions and components used for interacting with the language model.

### Streamlit

Streamlit provides the frontend interface without requiring a separate HTML/CSS/JavaScript frontend.

### Session State

Streamlit's session state is used to maintain the conversation history while the application is running.

## 📸 Screenshots

Add screenshots of your application here:

```markdown
![Chatbot Screenshot](screenshots/chatbot.png)
```

Recommended structure:

```text
screenshots/
└── chatbot.png
```

## 🔮 Future Improvements

* [ ] Add user authentication
* [ ] Add multiple conversation threads
* [ ] Add persistent database-based chat history
* [ ] Add streaming AI responses
* [ ] Add chatbot memory
* [ ] Add model selection
* [ ] Add file/document upload
* [ ] Add RAG-based question answering
* [ ] Deploy the application online
* [ ] Improve UI/UX

## 🌐 Deployment

The application can be deployed using platforms such as:

* Streamlit Community Cloud
* Render
* Hugging Face Spaces
* AWS
* Azure

## 📚 Learning Outcomes

Through this project, I practiced:

* Building AI-powered applications with Python
* Working with LangChain
* Creating workflows with LangGraph
* Building interactive applications using Streamlit
* Managing conversational state
* Integrating LLMs into real-world applications

## 👨‍💻 Author

**Kundan Kumar Saw**

B.Tech CSE Student | AI & Full Stack Development Enthusiast

* GitHub: `@kundan9820`
* LinkedIn: `Kundan Saw`

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub!

---

**Built with ❤️ using Python, LangGraph, LangChain & Streamlit**
"# AI-Chatbot" 
