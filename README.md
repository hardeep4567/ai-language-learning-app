# AI Language Learning App

An in-progress full-stack project exploring the foundation for a language-learning application. The repository currently contains a Next.js frontend and an Express/MongoDB backend setup. The learning and AI-powered conversation features are still under development and are not presented as completed functionality.

## Current Project Structure

```text
ai-language-learning-app/
├── client/   # Next.js frontend
└── server/   # Express backend and MongoDB configuration
```

## Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend

- Node.js
- Express
- MongoDB with Mongoose
- dotenv for environment configuration
- CORS and cookie-parser middleware

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- MongoDB connection string for backend database connectivity

### 1. Clone the repository

```bash
git clone https://github.com/hardeep4567/ai-language-learning-app.git
cd ai-language-learning-app
```

### 2. Start the frontend

```bash
cd client
npm install
npm run dev
```

The Next.js development server will print its local URL in the terminal.

### 3. Start the backend

Open another terminal:

```bash
cd server
npm install
```

Create a `.env` file in the `server` directory and add the environment variables expected by the database configuration, including your MongoDB connection string. Never commit real credentials.

Start the backend:

```bash
npm start
```

The Express server uses port `3000` by default, or the value configured through `PORT`.

## Current Implementation

- Next.js application scaffold for the frontend
- Express server with JSON parsing, CORS, and cookie-parser middleware
- MongoDB connection setup through Mongoose
- Initial server route and project structure for further development

## Development Roadmap

- Build language-learning lessons and practice flows.
- Add secure user authentication and account management.
- Integrate an AI-powered conversation or tutoring feature.
- Add learner progress tracking and personalised practice.

## Project Status

<em>Work in progress.</em> Features listed in the roadmap are planned enhancements, not claims about currently completed functionality.

---

Built by [Hardeep Singh](https://github.com/hardeep4567).
