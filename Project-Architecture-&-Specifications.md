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
## 2. Core Features

1. **QR Code POI Access:** Visitors scan QR codes placed at exhibits or galleries to access localized content and audio guides without downloading an application.
2. **Interactive Map & Route Guidance:** Recommended exhibit sequences and walking directions powered by OpenStreetMap.js to guide visitors through rooms.
3. **Automated Translation & Audio Pipeline:** Background pipeline translating exhibit text into 15+ languages and generating natural voice audio using `edge-tts`.
4. **Centralized Exhibit Database:** Structured storage for localized text descriptions, QR code mappings, audio file URLs, and thumbnail images.
5. **Admin Management Dashboard:** Web interface allowing museum personnel to manage exhibits, review AI-translated text, and upload media files.
6. **System Health & Usage Monitoring:** Basic logging and monitoring interface to observe server loads, traffic, and visitor usage analytics.

---