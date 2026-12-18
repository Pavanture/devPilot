# devPilot

An AI-powered code assistant built with Java Spring Boot. Sign in with GitHub, connect a repository, and chat with your codebase. Answers are generated using Retrieval-Augmented Generation (RAG), streamed in real time, and shown with source citations.

> Built while following the "Complete Java Springboot project with RAG and GenAI" tutorial by [Chai aur Code](https://www.youtube.com/watch?v=R8VBA_KtUo0). [Add here what you changed or added on your own, see the section at the bottom.]

## Features

- **GitHub OAuth login:** sign in securely with your GitHub account
- **Repository sync:** connect a GitHub repository and sync its code
- **Code indexing pipeline:** repository files are split into chunks, converted to embeddings and stored for vector search
- **RAG chat:** ask questions about your code and get answers based on the most relevant code chunks
- **Real-time streaming:** responses stream token by token using Server-Sent Events (SSE)
- **Chat sessions:** multiple conversations, each with its own history
- **Citations:** every answer shows which files it was based on
- **Dockerised database:** PostgreSQL runs with one command via Docker Compose

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Java, Spring Boot, Spring Security (GitHub OAuth2), Spring Data JPA |
| Auth | GitHub OAuth |
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Database | PostgreSQL |
| AI | Spring AI with OpenAI (`text-embedding-3-small` for embeddings + a chat model) |
| DevOps | Docker, Docker Compose |

## How It Works

```
Login with GitHub (OAuth)
        |
        v
Connect and sync repository
        |
        v
Indexing: chunk files -> create embeddings -> store in vector DB
        |
        v
User asks a question
        |
        v
Retrieve the most relevant chunks (vector search)
        |
        v
Build prompt with context -> LLM -> stream answer (SSE) with citations
```

## Project Structure

```
devPilot/
├── backend/             # Spring Boot REST API
├── client/              # Frontend
├── docker/postgres/     # PostgreSQL setup
└── docker-compose.yml
```

## Getting Started

### Prerequisites

- Java 21 and Maven (the Maven wrapper is included)
- Node.js 18+
- Docker and Docker Compose
- A GitHub OAuth App (client ID and secret)
- An OpenAI API key

### 1. Clone the repository

```bash
git clone https://github.com/Pavanture/devPilot.git
cd devPilot
```

### 2. Start the database

```bash
docker compose up -d
```

### 3. Configure the backend

Create `backend/src/main/resources/application.properties` (it is git-ignored, so your secrets stay local) and set:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5433/devpilot
spring.datasource.username=postgres
spring.datasource.password=postgres

spring.ai.openai.api-key=YOUR_OPENAI_API_KEY
spring.ai.openai.chat.model=YOUR_CHAT_MODEL
spring.ai.openai.embedding.model=text-embedding-3-small

spring.security.oauth2.client.registration.github.client-id=YOUR_GITHUB_CLIENT_ID
spring.security.oauth2.client.registration.github.client-secret=YOUR_GITHUB_CLIENT_SECRET
spring.security.oauth2.client.registration.github.scope=read:user,repo
spring.security.oauth2.client.provider.github.user-name-attribute=id

app.frontend-url=http://localhost:3000
app.cors.allowed-origins=http://localhost:3000
app.token-encryptor-password=CHANGE_ME
app.token-encryptor-salt=CHANGE_ME_HEX
```

Create a GitHub OAuth App (GitHub > Settings > Developer settings) to get the client ID and secret. Never commit real secrets.

### 4. Run the backend

```bash
cd backend
./mvnw spring-boot:run
```

### 5. Run the frontend

```bash
cd client
npm install
npm run dev
```

The app should now be running at `http://localhost:3000`.

## Screenshots

<!-- Add 2-3 screenshots: login page, repository list, chat with streaming answer and citations.
     Put images in a screenshots/ folder and link them like this: -->
<!-- ![Chat](screenshots/chat.png) -->

## What I Learned

- How RAG works: chunking, embeddings, vector search and prompt building
- Implementing the GitHub OAuth flow in Spring Boot
- Streaming responses with Server-Sent Events (SSE)
- Running a multi-service setup with Docker Compose

## My Additions

[Write here what you built or changed beyond the tutorial, even small things. Examples: added tests, fixed a bug, improved error handling, added a feature, wrote this documentation. If there is nothing yet, add something small and then fill this in.]

## Author

**Pavan Ture** | [LinkedIn](http://www.linkedin.com/in/pavanture) | pavanture45@gmail.com
