#Live demo
https://ai-assisted-collaborative-code-platform.onrender.com/

# AI-Assisted Collaborative Code Platform

A full-stack, real-time collaborative software development platform with integrated AI-assisted debugging.

---

## Overview

The AI-Assisted Collaborative Code Platform is a web-based system designed to streamline software development by combining collaboration, debugging, and intelligent assistance into a single environment.

Inspired by platforms like GitHub, this project enables developers to:
- manage projects and code repositories  
- collaborate in real time  
- track issues and discussions  
- receive AI-powered debugging assistance  

The goal is to reduce context switching between tools and improve productivity during development and debugging workflows.

---

## Key Features

### Project and Repository Management
- Create and manage projects (repositories)
- Upload and organize code files
- Track issues and discussions
- Structured development workflow

### Real-Time Collaboration
- Shared debugging sessions
- Live code editing across multiple users
- Real-time synchronization via WebSockets
- Multi-user collaboration in a single environment

Within a session, users can:
- Edit code together in real time  
- Chat with teammates  
- Share logs and execution outputs  
- Annotate specific lines of code  

### AI-Assisted Debugging
Integrated AI assistant that works within the collaborative environment.

Capabilities include:
- Explaining error messages and code behavior  
- Suggesting potential fixes and improvements  
- Identifying possible sources of bugs  
- Generating test cases and edge scenarios  
- Summarizing debugging sessions and next steps  

---

## System Architecture

### Frontend
- React + TypeScript  
- Tailwind CSS  
- Monaco Editor  

### Backend
- Node.js + Express  
- Socket.IO for real-time communication  

### Database
- PostgreSQL  
- Prisma ORM  

### Real-Time Layer
- WebSocket-based communication using Socket.IO  
- Synchronizes:
  - code edits  
  - chat messages  
  - annotations  

### AI Integration
- OpenAI API (or similar LLM API)  
- Backend-managed AI requests for:
  - debugging assistance  
  - explanations  
  - summaries  

---

## AI Tools Used

### During Development
- ChatGPT / GPT-based models for debugging, prototyping, and code generation  
- GitHub Copilot for code completion and development acceleration  

### In Application
- OpenAI API (or similar) for:
  - error explanations  
  - fix suggestions  
  - session summaries  

---

## Project Goals

- Build a full-stack collaborative development platform  
- Demonstrate real-time system design using WebSockets  
- Integrate AI into a practical software engineering workflow  
- Apply principles of modular design, APIs, and database systems  
- Reduce fragmentation of development tools  

---

## Scope

Estimated code size: 800–2000 lines  

Focus areas:
- Full-stack development  
- Real-time collaboration  
- Debugging workflows  
- AI-assisted reasoning  

---

## Team

- Joel Bustamante (jsb21j)  
- Edric Chen (ec25r)  

---

## Repository

https://github.com/joelbust/AI-Assisted-Collaborative-Code-Platform.git  

Instructor (GitHub ID: shaiduc) has been added as a collaborator.

---

## Status

Phase 1 – Proposal Completed  
Development in progress  

---

## Future Enhancements

- Code execution sandbox (run code in browser/server)  
- Version history and session replay  
- Role-based permissions (host/viewer)  
- Performance optimizations for large sessions  
- Enhanced AI context-awareness  

---

## License

This project is for academic purposes.
