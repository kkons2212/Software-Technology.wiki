# Project Overview & Architecture

## 1. Tech Stack

### Frontend & Client
* **Framework:** React.js (Mobile-first Web Application / PWA)
* **Interactive Mapping:** OpenStreetMap.js (Leaflet / MapLibre GL integration)

### Backend & API
* **Framework:** Python FastAPI (Structured using 3-Layer Architecture: Router -> Service -> Repository)
* **Database:** SQLite (MVP / Initial phase) / PostgreSQL (Production ready)

### AI Services & Media Pipeline
* **Text Translation:** `deep-translator` / Google Translate API integration
* **Text-to-Speech (TTS):** Python `edge-tts` library (Pre-rendered and cached MP3 static files)

### Infrastructure & Deployment
* **Containerization:** Docker & Docker Compose (To be confirmed with Instructor)
* **Storage & Caching:** Local Static File Server / Caching for pre-generated audio

---