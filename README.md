<div align="center">

<!-- Hero Banner & Header Logo -->
<a href="https://github.com/mohammad-al-asad/Body-Axis">
  <img src="./showcase/logo.png" alt="Body Axis Logo" width="140" />
</a>

<br />
<br />

<a id="overview"></a>

# Body Axis: Mobility & Strength — Full-Stack Fitness Platform

**A production-proven mobile health ecosystem and cloud platform delivering personalized movement plans, guided video workouts, native offline playback, and subscription monetization across iOS and Android.**

<br />

<a id="tech-stack"></a>

<!-- Tech Stack Badges (for-the-badge style) -->

[![React Native](https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Expo SDK 54](https://img.shields.io/badge/Expo%20SDK-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript 5](https://img.shields.io/badge/TypeScript%205-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![RevenueCat](https://img.shields.io/badge/RevenueCat-F25A5A?style=for-the-badge&logo=revenuecat&logoColor=white)](https://www.revenuecat.com/)
[![AWS EC2 & S3](https://img.shields.io/badge/AWS-EC2%20%7C%20S3-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](#license)

<br />

<a id="cta-links"></a>

<!-- Live Demo & CTA Links -->
<p align="center">
  <a href="https://apps.apple.com/us/app/body-axis-mobility-strength/id6761671211"><b>App Store (iOS)</b></a> &nbsp;•&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.jointhebodyinstitute.bodyaxis"><b>Google Play (Android)</b></a> &nbsp;•&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#core-features"><b>Core Features</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/mohammad-al-asad/Body-Axis/issues"><b>Report Issue</b></a>
</p>

<br />

<!-- Hero Banner Graphic -->
<img src="./showcase/revenueCat.png" alt="Body Axis Platform Performance and Subscriptions" width="100%" />

</div>

---

## 📑 Table of Contents

- [ Title & Value Proposition](#overview)
- [ Tech Stack Badges](#tech-stack)
- [ Store Links & Production Status](#cta-links)
- [ Interface Preview & Production Metrics](#interface-preview)
- [ Core Features & Platform Modules](#core-features)
  - [ Member Mobile Experience (iOS & Android)](#member-experience)
  - [ Guided Movement Sessions & Native Video Engine](#guided-sessions)
  - [ RevenueCat In-App Purchases & Subscription Engine](#revenuecat-monetization)
  - [ Administrative Dashboard & Content CMS](#admin-dashboard)
  - [ Cloud Backend & Media Infrastructure](#backend-cloud)
- [ Engineering Highlights & Architecture](#architecture)
  - [ System Architecture Overview](#system-architecture)
  - [ Tier & Entitlement Access Matrix](#entitlement-matrix)
- [ Project Directory Structure](#project-structure)
- [ Local Development & Setup](#local-setup)
- [ Developer Info & Socials](#developer-info)
- [ License & Proprietary Notice](#license)

---

<a id="interface-preview"></a>

## 🖼️ Interface Preview & Production Metrics

Body Axis is live in production across the globe on **Apple App Store** and **Google Play Store**, serving **2,800+ active members** with a **4.8 ★ user rating** and scalable recurring subscription revenue.

|                               **Apple App Store (iOS)**                                |                                **Google Play Store (Android)**                                 |
| :------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------: |
| <img src="./showcase/appleStore.png" alt="Body Axis on Apple App Store" width="480" />  |  <img src="./showcase/playStore.png" alt="Body Axis on Google Play Store" width="480" />       |
|                 _Ranked 4.8★ with targeted mobility and strength plans_                 |                     _Cross-platform parity with offline video training_                        |

|                           **Production Revenue & Subscribers**                         |                              **Global Multi-Platform Parity**                                  |
| :------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------: |
| <img src="./showcase/revenueCat.png" alt="RevenueCat Live Production Data" width="480" /> | <img src="./showcase/logo.png" alt="Body Axis Mobility & Strength Logo" width="280" />         |
|              _Live RevenueCat sync: 2,830+ customers & active subscribers_             |                     _Unified experience powered by Expo and React Native_                      |

---

<a id="core-features"></a>

## ✨ Core Features & Platform Modules

Body Axis is designed to help members improve mobility, eliminate stiffness, and build functional strength through structured, progressive training.

<a id="member-experience"></a>

### **Member Mobile Experience (iOS & Android)**

- **Targeted Onboarding Assessment**: Intake questionnaire evaluates current mobility limitations, joint focus areas, and strength goals to prescribe an optimized starting plan.
- **Custom Routine Builder**: Members can compose, reorder, and save personalized routines directly from the exercise library.
- **Streak & Consistency Analytics**: Tracks current training streaks, session completion rates, weekly milestones, and lifetime volume.
- **Biometric & Frictionless Auth**: Email + OTP verification, secure password reset, **Sign in with Apple**, and **Google Sign-In**.

<a id="guided-sessions"></a>

### **Guided Movement Sessions & Native Video Engine**

- **High-Definition Video Demonstrations**: Crystal-clear technique demos hosted on AWS S3 with adaptive streaming.
- **Custom Native Offline Downloader**: Engineered a custom native C++ / Objective-C / Java module for Expo that downloads encrypted video files directly to local device storage for offline workouts.
- **Integrated Workout Player**: Per-set rep logging, automatic rest timer countdowns, and dynamic exercise progression cues.
- **In-App Update Mechanism**: Automatic detection of new over-the-air and store builds prompting members to update smoothly.

<a id="revenuecat-monetization"></a>

### **RevenueCat In-App Purchases & Subscription Engine**

- **Cross-Platform Entitlements**: Synchronized in-app purchase receipts across iOS (StoreKit) and Android (Google Play Billing) through **RevenueCat SDK**.
- **Tiered Paywalls**: Configurable monthly and annual subscription plans with free introductory trials and promotional periods.
- **Self-Service Subscription Management**: In-app restore purchases button and frictionless cancellation management.
- **Server-to-Server Webhook Sync**: Real-time webhook listeners in FastAPI updating member entitlement tiers in MongoDB without delay.

<a id="admin-dashboard"></a>

### **Administrative Dashboard & Content CMS**

- **Executive Analytics Overview**: Track new registrations, active subscribers, workout completion velocity, and churn metrics.
- **Exercise & Plan Management**: Full CRUD interface for exercises, muscle groups, equipment tags, and structured multi-week training plans.
- **Media Asset Uploader**: Direct multi-part upload pipeline streaming video files into AWS S3 with automatic thumbnail generation.
- **Push Notification Dispatcher**: Compose and broadcast targeted push notifications to segmented user groups via `expo-notifications`.

<a id="backend-cloud"></a>

### **Cloud Backend & Media Infrastructure**

- **High-Throughput FastAPI REST Engine**: Asynchronous Python 3.12 endpoints structured into versioned routes (`/api/v1` & `/api/v2`).
- **Cryptographic Security**: Passwords hashed using Argon2id; stateful and stateless requests secured with signed JWT tokens.
- **Transactional Email Dispatch**: Password resets and OTP verification codes handled through **Resend** with high deliverability.

---

<a id="architecture"></a>

## 🏗️ Engineering Highlights & Architecture

<a id="system-architecture"></a>

### System Architecture Overview

Body Axis utilizes a modern decoupled full-stack architecture separating client apps, an asynchronous Python API gateway, and cloud media services.

```
+-----------------------------------------------------------------------------------+
|                           Client Applications Layer                               |
|   React Native (Expo SDK 54) Mobile App  │  React (Vite + Ant Design) Admin Dashboard |
+-----------------------------------------------------------------------------------+
                         │                                    │
                         ▼ (REST API / JWT Bearer)            ▼ (REST API / Admin JWT)
+-----------------------------------------------------------------------------------+
|                      Nginx Reverse Proxy & SSL Termination                        |
|   Rate Limiting │ SSL/TLS Termination │ CORS Policy Enforcement │ Gzip Compression |
+-----------------------------------------------------------------------------------+
                                          │
                                          ▼
+-----------------------------------------------------------------------------------+
|                         FastAPI Backend Application Layer                         |
|   Python 3.12 │ Pydantic V2 Schemas │ Argon2 Auth │ RevenueCat Webhook Handlers    |
+-----------------------------------------------------------------------------------+
                         │                                    │
          ┌──────────────┴──────────────┐      ┌──────────────┴──────────────┐
          ▼                             ▼      ▼                             ▼
+-------------------+         +-------------------+         +-------------------+
|  MongoDB Database |         |   AWS S3 Storage  |         | External Services |
| Users, Workouts,  |         | Encrypted Workout |         | RevenueCat Sync   |
| Plans & Progress  |         | Videos & Images   |         | Resend Email API  |
+-------------------+         +-------------------+         +-------------------+
```

<a id="entitlement-matrix"></a>

### Tier & Entitlement Access Matrix

| Feature / Capability         | Guest / Free Tier | Active Premium Member | Admin Staff | Super Admin |
| :--------------------------- | :---------------: | :-------------------: | :---------: | :---------: |
| **Introductory Assessment**  |    Full Access    |      Full Access      | Full Access | Full Access |
| **Sample Daily Workout**     |     1 Session     |      Full Access      | Full Access | Full Access |
| **Full Exercise Library**    |     View Only     |      Full Access      | Full Access | Full Access |
| **Offline Video Downloads**  |        ❌         |      Full Access      | Full Access | Full Access |
| **Custom Workout Builder**   |        ❌         |      Full Access      | Full Access | Full Access |
| **Workout History & Streak** |    Last 7 Days    |    Unlimited History  | View (All)  | Full Access |
| **Exercise & Video CMS**     |        ❌         |           ❌          | Full Access | Full Access |
| **Financial & User Reports** |        ❌         |           ❌          |  View Only  | Full Access |

---

<a id="project-structure"></a>

## 📂 Project Directory Structure

```plaintext
Body-Axis/
├── app/                                # React Native (Expo SDK 54) Mobile Application
│   ├── src/
│   │   ├── app/                        # Expo Router file-based screens (auth, home, sessions, profile)
│   │   ├── components/                 # Atomic UI components, workout cards, video players, timers
│   │   ├── hooks/                      # Custom hooks (useAuth, useSession, useRevenueCat)
│   │   ├── redux/                      # Redux Toolkit store slices & persisted client state
│   │   ├── services/                   # Axios API client instances & interceptors
│   │   └── types/                      # TypeScript domain models and navigation types
│   ├── modules/
│   │   └── downloader/                 # Custom native Expo module for offline video downloads
│   ├── app.json                        # Expo application manifest, permissions & build configuration
│   ├── eas.json                        # EAS Build configuration for App Store & Play Store
│   └── package.json                    # Mobile app dependencies and scripts
├── api/                                # FastAPI High-Performance Backend Service
│   ├── routers/                        # Versioned API endpoints
│   │   ├── admin.py                    # Admin portal authentication and metrics
│   │   ├── app_config.py               # Dynamic client configuration and version check
│   │   ├── auth.py                     # Member registration, login, OTP & Apple/Google SSO
│   │   ├── content.py                  # Terms of service, privacy policy & FAQs
│   │   ├── exercises.py                # Exercise catalog, muscle groups & equipment tags
│   │   ├── notifications.py            # Push notification scheduling & dispatching
│   │   ├── plans.py                    # Multi-week training plan generator and assignment
│   │   ├── revenuecat.py               # In-app purchase verification and webhook listeners
│   │   ├── sessions.py                 # Workout session logging, reps, sets & rest timers
│   │   ├── subscription.py             # User subscription tier and billing queries
│   │   ├── users.py                    # User profile, streak calculation & biometric metrics
│   │   └── videos.py                   # S3 pre-signed upload URLs and video metadata
│   ├── services/                       # Business logic layer (AWS S3, Resend, RevenueCat sync)
│   ├── schemas/                        # Pydantic data validation schemas
│   ├── core/                           # Database client, security config & settings
│   ├── requirements.txt                # Python backend dependencies
│   └── main.py                         # FastAPI application entry point
├── dashboard/                          # React + Vite Administrative Dashboard
│   ├── src/                            # Admin views: Analytics, User Management, Exercise CMS
│   ├── package.json                    # Dashboard dependencies (Ant Design, Recharts)
│   └── vite.config.ts                  # Vite build bundler configuration
├── deploy/                             # Infrastructure, Nginx configurations & deployment scripts
│   ├── nginx.conf                      # Production reverse proxy and SSL configuration
│   └── api.env.example                 # Environment variables blueprint for production
├── showcase/                           # Store screenshots, RevenueCat metrics & platform assets
├── docker-compose.prod.yml             # Production Docker stack (API + Dashboard + Nginx)
├── .github/workflows/                  # GitHub Actions CI/CD pipelines
└── README.md                           # Comprehensive documentation
```

---

<a id="local-setup"></a>

## 💻 Local Development & Setup

### Prerequisites

- **Node.js**: v20 LTS or later
- **Python**: v3.12+
- **MongoDB**: Local instance or MongoDB Atlas connection string
- **Xcode** (macOS only, for iOS native run) & **Android Studio** with JDK 17

### 1. API Service Setup

```bash
cd api
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp ../deploy/api.env.example .env
uvicorn main:app --reload --port 8000
```

### 2. Admin Dashboard Setup

```bash
cd dashboard
npm install
npm run dev
```

### 3. Mobile App (Expo) Setup

```bash
cd app
npm install
npx expo run:android           # Run on Android emulator/device
npx expo run:ios               # Run on iOS simulator (macOS only)
```

---

<a id="developer-info"></a>

## 👨‍💻 Developer Info & Socials

Body Axis is architected and engineered by full-stack mobile specialists.

- **Mohammad Al Asad** — _Lead Mobile & Full-Stack Software Engineer_
  - 🌐 GitHub: [@mohammad-al-asad](https://github.com/mohammad-al-asad)
  - 📧 Email: [maasad11914@gmail.com](mailto:maasad11914@gmail.com)

- **The Body Institute, LLC** — _Product Owner & Fitness Specialist Organization_

---

<a id="license"></a>

## 📄 License & Proprietary Notice

Copyright © 2026 The Body Institute, LLC. All rights reserved.

This software, including its mobile applications, native modules, backend API, and training plans, is private and proprietary. Unauthorized distribution, reproduction, reverse engineering, or commercial use without prior written consent from The Body Institute, LLC is strictly prohibited.

<div align="center">
  <b>Built with ❤️ to empower functional mobility and strength worldwide</b>
</div>
