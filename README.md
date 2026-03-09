# 🦾 Physio-Fit-AI (KINETIK)

*Read this in other languages: [🇩🇪 Deutsch](README.de.md)*

A modern web application for daily pain tracking combined with a personalized, AI-powered physical therapy coach. 

This project was built with a strong focus on **data privacy (local AI via Docker)** and **modern UI/UX design**. It is currently being refactored into an enterprise-ready, scalable microservices architecture for future cloud deployment.

![Project Status](https://img.shields.io/badge/Status-MVP_Active-success)
![Next.js](https://img.shields.io/badge/Next.js-14-black)
![Supabase](https://img.shields.io/badge/Database-Supabase-green)
![Ollama](https://img.shields.io/badge/AI-Ollama_Qwen2.5-blue)

---

## ✨ Features (MVP)

- **🩺 Pain Logger:** An interactive, responsive dashboard to visually log daily pain levels (body region & intensity 0-10).
- **🤖 AI Physio Coach:** An integrated chatbot that provides personalized exercises and advice based on your logged pain history.
- **🔒 Local AI (Privacy First):** The LLM (`qwen2.5:7b`) runs entirely locally and isolated within a Docker container (Ollama). No sensitive health data leaves your machine.
- **🗄️ Persistence:** Chat histories and pain logs are securely stored in a PostgreSQL database (Supabase).
- **🎨 Modern UI:** "KINETIK Pastel Design" – A clean, medical, and calming interface built with Tailwind CSS and Lucide Icons.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS (Custom Pastel Theme)
- **Components:** React (Hooks, Controlled Components)

### Backend & AI
- **Database:** Supabase (PostgreSQL) with Row Level Security (RLS)
- **API Bridge:** Next.js Route Handlers (`/api/chat`)
- **AI Engine:** Ollama (Docker Container)
- **Model:** `qwen2.5:7b`

---

## 🚀 Local Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/bjoerl/physio-fit-ai.git
   cd physio-fit-ai
   ```

2. **Install frontend dependencies**
   ```bash
   # Inside the project directory
   npm install
   ```

3. **Connect database (Supabase)**
   Create a `.env.local` file in the root directory and add your Supabase credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_url_here
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key_here
   ```

4. **Start the AI container (Docker)**
   ```bash
   # Starts the Ollama container in detached mode
   docker-compose up -d
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```
   The app is now accessible at `http://localhost:3000`!

---

## 🏗️ Architecture Roadmap (Current Focus)

The application is currently undergoing a structural refactoring from a Next.js monolith to a **Microservices architecture** to demonstrate cloud scalability (AWS / K8s):

- [x] Initial MVP & UI implementation
- [x] Supabase database integration
- [x] Local Docker AI connection
- [ ] **In Progress:** Monorepo structure (`apps/` & `services/`)
- [ ] **Next:** Extraction of backend logic into dedicated Node.js services (Pain Logger Service & AI Proxy Service)
- [ ] **Next:** Containerization of all services and preparation for AWS ECS / Kubernetes
