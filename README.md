# LLM Chatbot Application

A conversational AI chatbot built with Flask and Facebook's BlenderBot model. This application provides a web-based interface for interacting with an AI language model that maintains conversation context.

## 🚀 Features

- **AI-Powered Conversations**: Uses Facebook's BlenderBot-400M-distill model for natural language processing
- **Conversation Memory**: Maintains conversation history for contextual responses
- **Web Interface**: Clean, responsive web UI for easy interaction
- **RESTful API**: POST endpoint for programmatic access
- **Docker Support**: Containerized deployment ready
- **CORS Enabled**: Cross-origin resource sharing for frontend integration

## 🛠️ Technology Stack

- **Backend**: Flask (Python web framework)
- **AI Model**: Facebook BlenderBot-400M-distill (via Hugging Face Transformers)
- **Frontend**: HTML, CSS, JavaScript
- **Containerization**: Docker
- **Dependencies**: PyTorch, Transformers, Flask-CORS

## 📋 Prerequisites

- Python 3.10 or higher
- pip (Python package installer)
- Docker (optional, for containerized deployment)

## 🚀 Installation

### Option 1: Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd LLM_application_chatbot
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the application**
   - Open your browser and navigate to `http://localhost:5000`
   - The chatbot interface will be available at the home page

### Option 2: Docker Deployment

1. **Build the Docker image**
   ```bash
   docker build -t llm-chatbot .
   ```

2. **Run the container**
   ```bash
   docker run -p 5000:5000 llm-chatbot
   ```

3. **Access the application**
   - Open your browser and navigate to `http://localhost:5000`

## 📖 Usage

### Web Interface
1. Open the application in your browser
2. Type your message in the text area
3. Press Enter or click the send button (➤)
4. The AI will respond with contextual conversation

### API Usage
Send POST requests to `/chatbot` endpoint:

```bash
curl -X POST http://localhost:5000/chatbot \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello, how are you?"}'
```

**Response format:**
```json
"Hello! I'm doing well, thank you for asking. How are you today?"
```

## 🏗️ Project Structure

```
LLM_application_chatbot/
├── app.py                 # Main Flask application
├── chatbot.py            # Alternative chatbot implementation
├── requirements.txt      # Python dependencies
├── Dockerfile           # Docker configuration
├── .gitignore          # Git ignore rules
├── templates/
│   └── index.html      # Web interface template
└── static/
    ├── css/
    │   └── style.css   # Styling for the web interface
    ├── script.js       # Frontend JavaScript logic
    └── favicon.ico     # Website icon
```

## 🔧 Configuration

### Model Configuration
- **Model**: `facebook/blenderbot-400M-distill`
- **Max Response Length**: 60 tokens (configurable in `app.py`)
- **Conversation History**: Maintained in memory during session

### Server Configuration
- **Port**: 5000 (default Flask port)
- **CORS**: Enabled for cross-origin requests
- **Debug Mode**: Available for development

## ⚠️ Important Notes

- **Memory Usage**: The conversation history grows with each interaction and may cause performance issues over time
- **Model Loading**: The BlenderBot model is loaded into memory on startup (~400MB)
- **Response Length**: Limited to 60 tokens to prevent crashes with long conversation histories
- **Session Persistence**: Conversation history is not persisted between server restarts

## 📄 License

This project is created by JC. Copyright © 2023.

## 👨‍💻 Author

**JC Chen** - Created with ❤️

---

*This chatbot uses Facebook's BlenderBot model for natural language processing and conversation generation.*
