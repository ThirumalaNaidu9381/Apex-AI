# ApexAI - AI-Powered Content Generation Platform

**ApexAI** is an intelligent, multi-agent platform that automates content creation and communication tasks using advanced AI technology. Powered by Google's Gemini 2.0 Flash model and CrewAI's multi-agent orchestration framework, ApexAI enables users to generate professional emails, blog posts, and YouTube video scripts with ease.

---

## 🌟 Features

### Three Specialized AI Agents

#### 1. **Email Writer Agent**
- Transforms rough, informal emails into polished, professional communications
- Expands abbreviations and improves clarity
- Ensures proper formatting and tone
- Perfect for business correspondence and formal communications

#### 2. **Blog Summarizer Agent**
- Researches topics using web search capabilities
- Gathers 10-15 interesting and recent facts
- Generates engaging 2-3 paragraph blog summaries
- Ideal for content marketers and bloggers

#### 3. **Content Creator Agent**
- Generates full YouTube video scripts (5-10 minutes)
- Includes catchy intros, informative content, and memorable conclusions
- Converts scripts to audio narration with text-to-speech
- Perfect for video creators and content producers

---

## 🏗️ Architecture

ApexAI is built as a full-stack application with three main components:

### Backend Services
- **Python Flask API** - REST API serving AI agent orchestration
- **CrewAI Framework** - Multi-agent coordination and task execution
- **Gemini 2.0 Flash LLM** - Advanced language model powering all agents
- **Web Search Integration** - Real-time research capabilities for blog summarization

### Frontend Application
- **React.js** - Modern, responsive user interface
- **Agent Form Component** - Intuitive input forms for each agent
- **Feature Selector** - Easy agent selection and configuration

### Server Infrastructure
- **Node.js Express** - API gateway and proxy server
- **MongoDB** - Data persistence (when needed)
- **CORS Support** - Cross-origin request handling

---

## 📋 Prerequisites

- Python 3.9+
- Node.js 14+
- npm or yarn package manager
- MongoDB (for database features)
- API Keys:
  - Google Gemini API key
  - Tavily API key (for web search)

---

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd ApexAi
```

### 2. Backend Setup

```bash
# Navigate to agents directory
cd agents

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Frontend Setup

```bash
# Navigate to client directory
cd ../client

# Install dependencies
npm install

# Start development server
npm start
```

### 4. Server Setup

```bash
# Navigate to server directory
cd ../server

# Install dependencies
npm install

# Create .env file with required keys
echo "MONGO_URI=<your-mongodb-uri>" > .env
echo "GEMINI_API_KEY=<your-gemini-key>" >> .env
echo "TAVILY_API_KEY=<your-tavily-key>" >> .env

# Start server
npm start
```

---

## 🔧 Environment Variables

Create a `.env` file in the `agents` directory with the following:

```env
# Google Gemini API
GEMINI_API_KEY=your_gemini_api_key_here

# Tavily Search API (for blog summarizer)
TAVILY_API_KEY=your_tavily_api_key_here

# MongoDB Connection
MONGO_URI=mongodb://username:password@localhost:27017/apexai
```

---

## 💻 Usage

### Running the Application

1. **Start the Python Agent Service:**
   ```bash
   cd agents
   python app.py
   ```
   The API will run on `http://localhost:5000`

2. **Start the Node.js Server:**
   ```bash
   cd server
   npm start
   ```
   The server will run on `http://localhost:8000`

3. **Start the React Frontend:**
   ```bash
   cd client
   npm start
   ```
   The application will open at `http://localhost:3000`

### Using Each Agent

#### Email Writer
1. Paste your rough email in the input field
2. Click "Generate Professional Email"
3. View the polished, professional version

#### Blog Summarizer
1. Enter your desired blog topic
2. Click "Generate Blog Post"
3. Receive a well-researched summary with relevant facts

#### Content Creator
1. Enter your YouTube video topic
2. Click "Generate Script"
3. Receive a complete video script with audio narration

---

## 📁 Project Structure

```
ApexAi/
├── agents/                          # Python backend services
│   ├── app.py                       # Flask API server
│   ├── agent_router.py              # Agent orchestration
│   ├── email_writer_agent.py        # Email writing agent
│   ├── blog_summarizer_agent.py     # Blog summarization agent
│   ├── content_creator_agent.py     # YouTube script generation
│   └── requirements.txt             # Python dependencies
├── client/                          # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── AgentForm.js        # Main input form
│   │   │   └── FeatureSelector.js  # Agent selection UI
│   │   ├── App.js                  # Main application component
│   │   └── index.js                # React entry point
│   └── package.json
├── server/                          # Node.js backend
│   ├── index.js                    # Express server
│   └── package.json
└── README.md                        # This file
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React.js, JavaScript, CSS |
| **Backend (API)** | Python, Flask, CrewAI |
| **AI Model** | Google Gemini 2.0 Flash |
| **Server** | Node.js, Express.js |
| **Database** | MongoDB |
| **Web Search** | Tavily Search API |
| **Text-to-Speech** | pyttsx3 |

---

## 📚 API Endpoints

### Flask Backend (Port 5000)

**POST** `/generate`
- Generates content using specified agent
- **Request Body:**
  ```json
  {
    "type": "email|blog|content_creator",
    "input": "Your input text or topic"
  }
  ```
- **Response:**
  ```json
  {
    "result": "Generated content here"
  }
  ```

### Node.js Server (Port 8000)

**POST** `/api/rewriter`
- Forwards email rewriting requests to Python backend
- **Request Body:**
  ```json
  {
    "email": "Your email text"
  }
  ```
- **Response:**
  ```json
  {
    "result": "Professional email"
  }
  ```

---

## 🔐 Security Notes

- Store API keys securely in `.env` files (never commit to version control)
- Use environment variables for all sensitive data
- Implement authentication for production deployments
- Add rate limiting for API endpoints
- Sanitize user inputs before processing

---

## 🐛 Troubleshooting

### Python Dependencies Issues
```bash
# Clear pip cache and reinstall
pip install --no-cache-dir -r requirements.txt
```

### Port Already in Use
```bash
# Change port in app.py or environment variables
export FLASK_PORT=5001  # Or your desired port
```

### CORS Errors
- Ensure CORS is enabled on Flask backend
- Check that frontend is making requests to correct API endpoint

### API Key Issues
- Verify `.env` file exists and is properly formatted
- Check that API keys are valid and not expired
- Ensure APIs are enabled in their respective consoles

---

## 📈 Performance Considerations

- Gemini API calls may take 10-30 seconds depending on content complexity
- Blog summarizer requires internet connectivity for research
- Audio generation for videos adds 5-15 seconds to processing time
- Consider implementing caching for frequently generated content

---

## 🚢 Deployment

### Frontend Deployment
```bash
cd client
npm run build
# Deploy the 'build' folder to your hosting service (Netlify, Vercel, etc.)
```

### Backend Deployment
- Deploy Python Flask app to cloud services (Heroku, Railway, Google Cloud)
- Deploy Node.js server to cloud services (AWS, DigitalOcean, Azure)
- Ensure all environment variables are set in production

---

## 📝 Contributing

We welcome contributions! Please follow these steps:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 💬 Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact the development team
- Check existing documentation

---

## 🙏 Acknowledgments

- **CrewAI** - Multi-agent framework
- **Google Gemini** - Advanced language model
- **Tavily** - Web search API
- **React.js** - Frontend framework
- **Express.js** - Web server framework

---

**Last Updated:** April 2026  
**Version:** 1.0.0

