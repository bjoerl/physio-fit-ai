# 🦾 Physio-Fit-AI (KINETIK)

*Lies dies in anderen Sprachen: [🇬🇧 English](README.md)*

Eine moderne Web-App für tägliches Schmerz-Tracking kombiniert mit einem personalisierten, KI-gestützten Physiotherapie-Coach. 

Dieses Projekt wurde mit einem Fokus auf **Datenschutz (lokale KI via Docker)** und **modernem UI/UX Design** entwickelt und befindet sich aktuell in der Weiterentwicklung zu einer Enterprise-skalierbaren Cloud-Architektur (Microservices).

![Project Status](https://img.shields.io/badge/Status-MVP_Active-success)
![Next.js](https://img.shields.io/badge/Next.js-14-black)
![Supabase](https://img.shields.io/badge/Database-Supabase-green)
![Ollama](https://img.shields.io/badge/AI-Ollama_Qwen2.5-blue)

---

## ✨ Features (MVP)

- **🩺 Schmerz-Logger (Pain-Tracking):** Ein interaktives, responsives Dashboard, um tägliche Schmerzen (Körperregion & Intensität 0-10) visuell zu erfassen.
- **🤖 KI-Physio-Coach:** Ein integrierter Chatbot, der basierend auf den geloggten Schmerzen personalisierte Übungen und Tipps vorschlägt.
- **🔒 Lokale KI (Privacy First):** Das LLM (`qwen2.5:7b`) läuft vollständig lokal und isoliert in einem Docker-Container (Ollama). Keine Gesundheitsdaten verlassen den eigenen Rechner.
- **🗄️ Persistenz:** Chat-Historien und Schmerz-Logs werden in einer PostgreSQL-Datenbank (Supabase) gespeichert.
- **🎨 Modernes UI:** "KINETIK Pastel Design" – Ein sauberes, medizinisches und beruhigendes Interface, entwickelt mit Tailwind CSS und Lucide Icons.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 14 (App Router)
- **Sprache:** TypeScript
- **Styling:** Tailwind CSS (Custom Pastel Theme)
- **Komponenten:** React (Hooks, Controlled Components)

### Backend & KI
- **Datenbank:** Supabase (PostgreSQL) mit Row Level Security (RLS)
- **API-Brücke:** Next.js Route Handlers (`/api/chat`)
- **KI-Engine:** Ollama (Docker Container)
- **Modell:** `qwen2.5:7b`

---

## 🚀 Lokale Installation & Start

1. **Repository klonen**
   ```bash
   git clone https://github.com/bjoerl/physio-fit-ai.git
   cd physio-fit-ai
   ```

2. **Frontend Abhängigkeiten installieren**
   ```bash
   # Im Projektverzeichnis
   npm install
   ```

3. **Datenbank anbinden (Supabase)**
   - Erstelle eine `.env.local` Datei im Hauptverzeichnis.
   - Füge deine Supabase-Keys ein:
     ```env
     NEXT_PUBLIC_SUPABASE_URL=deine_url_hier
     NEXT_PUBLIC_SUPABASE_ANON_KEY=dein_key_hier
     ```

4. **KI-Container starten (Docker)**
   ```bash
   # Startet den Ollama-Container im Hintergrund
   docker-compose up -d
   ```

5. **Entwicklungsserver starten**
   ```bash
   npm run dev
   ```
   Die App ist nun unter `http://localhost:3000` erreichbar!

---

## 🏗️ Architektur-Roadmap (Aktueller Fokus)

Aktuell wird die Anwendung von einem Next.js-Monolithen zu einer **Microservice-Architektur** refaktoriert, um Cloud-Skalierbarkeit (AWS) zu demonstrieren:

- [x] Initialer MVP & UI-Entwicklung
- [x] Supabase Datenbank-Integration
- [x] Lokale Docker-KI-Anbindung
- [ ] **In Progress:** Monorepo-Struktur (`apps/` & `services/`)
- [ ] **Next:** Extraktion der Backend-Logik in dedizierte Node.js Services (Pain-Logger-Service & AI-Proxy-Service)
- [ ] **Next:** Containerisierung aller Services und Vorbereitung für AWS ECS / Kubernetes.
