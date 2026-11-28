# SigmaGPT

SigmaGPT is an AI-powered conversational application inspired by ChatGPT, developed using the MERN stack and integrated with the OpenAI API.

The application allows users to interact with an AI assistant, ask questions, receive intelligent responses, and experience an interactive conversational interface.

## Features

- **AI-Powered Conversations:** Interact with an AI assistant using the OpenAI API.
- **Intelligent Responses:** Get AI-generated answers to user queries.
- **Interactive Chat Interface:** Simple and user-friendly conversational interface.
- **Real-Time Interaction:** Send prompts and receive responses through the application.
- **Full-Stack Architecture:** Built using MongoDB, Express.js, React.js, and Node.js.
- **Responsive UI:** Designed to provide a smooth user experience.

## Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### API Integration
- OpenAI API

### Development Tools
- Visual Studio Code
- Git
- GitHub
- npm

## Project Structure

```text
SigmaGPT/
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── server.js
│   └── package.json
│
├── README.md
└── .gitignore
```


## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd SigmaGPT
```

### 3. Install Dependencies

Install frontend dependencies:

```bash
cd frontend
npm install
```

Install backend dependencies:

```bash
cd ../backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend directory.

Add the required configuration:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_api_key
```

Never upload your actual API keys or database credentials to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd backend
npm start
```

Start the frontend in another terminal:

```bash
cd frontend
npm start
```

*Use the actual scripts specified in your package.json files.*

## Screenshots

Add screenshots of your application in a `screenshots` folder.

### Home Page
![SigmaGPT Home Page](screenshots/home.png)

### Chat Interface
![SigmaGPT Chat Interface](screenshots/chat.png)

### AI Response
![SigmaGPT AI Response](screenshots/response.png)

## Project Objectives

- To develop an AI-powered conversational application.
- To integrate the OpenAI API into a full-stack web application.
- To understand REST API development and integration.
- To gain practical experience with the MERN stack.
- To create an interactive platform for AI-based communication.

## Future Enhancements

- User authentication and authorization.
- Chat history management.
- Multiple conversation support.
- Improved AI response handling.
- Dark and light themes.
- Voice-based interaction.
- File upload and document-based conversations.

## Author

**Ramavath Vamshi**
