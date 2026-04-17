# SecureEdge Platform

A full-stack secure device management platform designed for modern
connected systems. This project demonstrates end-to-end system design
including authentication, license enforcement, telemetry tracking, and
cloud-native deployment.

------------------------------------------------------------------------

## 🌐 Live Demo

-   Frontend: https://secure-edge-platform.vercel.app/
-   Backend API Docs: https://secureedge-backend.onrender.com/docs

------------------------------------------------------------------------

## 🚀 Key Features

### 🔐 Secure Authentication

-   JWT-based authentication
-   Role-based access control (SUPER / ADMIN / USER)

### 🔑 License Enforcement System

-   Ed25519 cryptographic signing
-   Policy-based feature control
-   Device binding modes:
    -   NONE
    -   HARD
    -   DYNAMIC

### 📊 Telemetry & Usage Tracking

-   Feature usage analytics
-   Device-level monitoring
-   Aggregated statistics

### 🖥 Device Management

-   Device registration & heartbeat
-   License seat management
-   Active device tracking

------------------------------------------------------------------------

## 🧠 Architecture

Browser (User)<br>
↓<br>
Frontend (Vue 3 + Vite) — deployed on Vercel<br>
↓<br>
Backend API (FastAPI) — deployed on Render<br>
↓<br>
Database (SQLite for MVP, PostgreSQL-ready)<br>

------------------------------------------------------------------------

## 🛠 Tech Stack

### Frontend

-   Vue 3
-   Vite
-   TypeScript

### Backend

-   FastAPI
-   SQLAlchemy
-   Alembic
-   JWT Auth
-   Ed25519 Crypto

### Infrastructure

-   Vercel
-   Render
-   Environment-based config

------------------------------------------------------------------------

## 🔒 Security Design

-   Private keys stored in environment variables
-   No secrets committed to repo
-   Signed license tokens
-   Backend-enforced authorization

------------------------------------------------------------------------

## 📦 Project Structure

backend/<br>
├── app/<br>
├── models/<br>
├── routers/<br>
├── migrations/<br>

frontend/<br>
├── src/<br>
├── components/<br>
├── views/<br>

------------------------------------------------------------------------

## ⚡ Highlights

-   Full-stack deployed system
-   Real cryptography (not mock)
-   Cloud-native architecture
-   Production-style design

------------------------------------------------------------------------

## 📌 Notes

This is a showcase project. Some implementation details are simplified
or abstracted.

------------------------------------------------------------------------

## 👨‍💻 Author

Yancen Li
