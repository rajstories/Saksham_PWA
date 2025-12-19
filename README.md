# 📱 SAKSHAM PWA - Field Trainer App

<div align="center">

**🏆 SIH Grand Finale 2025 - Runner Up**

*Real-Time Monitoring System for Disaster Management Trainings*

**Problem Statement by:** National Disaster Management Authority (NDMA)

[![SIH 2025](https://img.shields.io/badge/SIH%202025-Runner%20Up-gold? style=for-the-badge)](https://sih. gov.in)
[![PWA](https://img.shields.io/badge/PWA-Offline%20First-5A0FC8?style=for-the-badge&logo=pwa)](https://web.dev/progressive-web-apps/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)](https://react.dev)

</div>

---

## 🎯 Problem Statement

The **Capacity Building and Training (CBT) Division of NDMA** coordinates disaster management training across India with SDMAs, ATIs, and NGOs.  However: 

- ❌ No centralized digital platform for real-time tracking
- ❌ Fragmented data and inconsistent reporting
- ❌ Delays in impact assessment
- ❌ No visibility into geographic/thematic coverage

## 💡 Our Solution - SAKSHAM Ecosystem

| Component | Users | Purpose |
|-----------|-------|---------|
| **SAKSHAM Dashboard** | NDMA/SDMAs | Analytics, GIS mapping, monitoring |
| **SAKSHAM PWA** (this repo) | Field Trainers | Real-time data entry, offline-first |
| **Telegram Bot** | Trainers | Quick updates, offline sync |
| **ML Prediction** | Analysts | Disaster prediction & insights |

---

## ✨ Key Features

### 📲 Progressive Web App
- **Offline-First Architecture** - Works without internet, syncs when online
- **Installable** - Add to home screen like a native app
- **Push Notifications** - Real-time alerts and reminders

### 📝 Training Management
- Submit training reports with photos, attendance, location
- Multi-language support for pan-India deployment
- QR-based attendance tracking

### 🗺️ GIS Integration
- Auto-capture training location
- Visualize training spread on maps
- District/State level coverage tracking

### 🔄 Sync & Offline
- Local-first database with IndexedDB
- Background sync when connectivity restores
- Conflict resolution for multi-device usage

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite |
| PWA | Workbox, Service Workers |
| State | Zustand / TanStack Query |
| Offline Storage | IndexedDB, LocalForage |
| UI | Tailwind CSS, shadcn/ui |
| Maps | Mapbox GL / Leaflet |

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/rajstories/Saksham_PWA.git
cd Saksham_PWA

# Install dependencies
npm install

# Start development server
npm run dev
```

Visit:  `http://localhost:5173`

---

## 📸 Screenshots

<!-- Add your screenshots here -->
| Home Screen | Training Form | Offline Mode |
|-------------|---------------|--------------|
| ![Home](docs/home.png) | ![Form](docs/form.png) | ![Offline](docs/offline.png) |

---

## 🔗 Related Repositories

- [SAKSHAM Dashboard](https://github.com/rajstories/PROJECT-SAKSHAM) - Admin dashboard for NDMA/SDMAs
- [SAKSHAM Telegram Bot](#) - Coming soon
- [SAKSHAM ML Prediction](#) - Coming soon

---

## 👥 Team

Built with ❤️ for **Smart India Hackathon 2025 Grand Finale**

---

## 📄 License

MIT License - See [LICENSE](LICENSE) for details
