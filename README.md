# DocuMind – AI-Powered Document Assistant

DocuMind is an AI-powered document assistant that helps users interact with their documents intelligently. Users can upload documents, ask questions, receive AI-generated answers, and extract important information without manually searching through lengthy documents.

## 🚀 Features

- **Document Upload:** Upload PDF and TXT documents.
- **AI-Powered Chat:** Ask questions about uploaded documents and receive relevant answers.
- **Document Summarization:** Generate summaries of uploaded documents.
- **Document Insights:** Extract important key points, action items, and deadlines.
- **Interactive Chat Interface:** User-friendly conversational interface.
- **Voice Interaction:** Speech-to-text and text-to-speech support (if enabled).
- **Chat History:** Maintain previous conversations using LocalStorage (if enabled).
- **Responsive UI:** Clean interface for a better user experience.

## 🛠️ Technologies Used

### Frontend
- React.js
- Vite
- JavaScript
- CSS
- HTML

### Backend
- Node.js
- Express.js
- Multer
- PDF/TXT text extraction
- REST APIs

### AI Integration
- Gemini API / OpenAI API (as configured)

## 📁 Project Structure

```text
AI-powered-document-assistant/
│
├── Frontend/
│   └── vite-project/
│       ├── public/
│       ├── src/
│       ├── package.json
│       └── vite.config.js
│
├── Backend/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/1005aditya/DocuMind.git
```

### 2. Navigate to the project folder

```bash
cd DocuMind
```

### 3. Setup the Backend

```bash
cd Backend
npm install
```

Create a `.env` file in the Backend folder and add the required environment variables.

```env
PORT=5000
GEMINI_API_KEY=your_api_key_here
```

Use the actual variable names expected by your backend code.

Start the backend:

```bash
npm start
```

### 4. Setup the Frontend

Open another terminal:

```bash
cd Frontend/vite-project
npm install
npm run dev
```

Open the local URL displayed in your terminal to access DocuMind.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/upload` | Upload a document |
| POST | `/api/ask` | Ask questions about a document |
| POST | `/api/insights` | Generate document insights (if implemented) |

## 🔐 Environment Variables

Keep your API keys and sensitive configuration inside `.env` files.

**Never upload your API keys or `.env` files to GitHub.**

## 🎯 Project Objective

The main objective of DocuMind is to make document understanding faster and easier through Artificial Intelligence. It reduces manual effort by allowing users to interact directly with their documents and retrieve meaningful information through natural language questions.

## 👨‍💻 Full Stack MERN Developer

**Aditya Priya**

GitHub: https://github.com/1005aditya

Project Repository: https://github.com/1005aditya/DocuMind

