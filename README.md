# 🚀 Multi-Objective AI Optimization Engine

![GitHub last commit](https://img.shields.io/github/last-commit/vishakha2121/Multi-Objective-AI-Optimization-Engine)
![GitHub repo size](https://img.shields.io/github/repo-size/vishakha2121/Multi-Objective-AI-Optimization-Engine)
![GitHub stars](https://img.shields.io/github/stars/vishakha2121/Multi-Objective-AI-Optimization-Engine?style=social)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

An intelligent, full-stack web application designed to solve complex optimization problems where multiple objectives conflict with each other. By leveraging **Evolutionary Algorithms (NSGA-II)** and **Google Gemini AI**, this engine finds the optimal trade-offs (Pareto Front) between performance, cost, fairness, latency, and reliability.

---

## 📖 Table of Contents
1. [Introduction](#introduction)
2. [The Problem](#the-problem)
3. [The Solution](#the-solution)
4. [Key Features](#key-features)
5. [Architecture & Data Flow](#architecture--data-flow)
6. [Tech Stack](#tech-stack)
7. [Folder Structure](#folder-structure)
8. [Database Schema](#database-schema)
9. [API Endpoints](#api-endpoints)
10. [Optimization Algorithms Explained](#optimization-algorithms-explained)
11. [Gemini AI Integration](#gemini-ai-integration)
12. [Local Setup & Installation](#local-setup--installation)
13. [Environment Variables](#environment-variables)
14. [Running the Application](#running-the-application)
15. [Testing](#testing)
16. [UI/UX Design System](#uiux-design-system)
17. [Future Scope](#future-scope)
18. [Author & Acknowledgements](#author--acknowledgements)

---

## 1. Introduction
In real-world engineering, business, and resource allocation scenarios, decisions rarely have a single objective. A system must be fast, cheap, fair, reliable, and low-latency. However, these goals are inherently conflicting. Optimizing for speed often increases cost; optimizing for fairness might degrade performance.

The **Multi-Objective AI Optimization Engine** is built to solve this exact problem. It is a practice-grade, enterprise-architecture project that allows users to define conflicting objectives, run advanced evolutionary algorithms, and visualize the best possible trade-off solutions (the Pareto Front) through a beautiful, interactive React dashboard.

Users can simply type their goals in plain English (e.g., *"I want a cheap system but with low latency"*), and the integrated Google Gemini AI will automatically translate this into mathematical weights for the optimization engine.

---

## 2. The Problem
Traditional single-objective optimizers force users to collapse multiple goals into a single number (e.g., a weighted sum). This approach has several flaws:
- **Loss of Information:** Once collapsed, you cannot see the trade-offs.
- **Subjectivity:** How do you decide the exact weight of "fairness" vs "cost"? 
- **Single Output:** It gives one "best" solution, which may not be acceptable to all stakeholders (e.g., business wants low cost, engineers want high performance).
- **Black Box:** Non-technical stakeholders cannot understand why a certain solution was chosen.

---

## 3. The Solution
This project introduces a Multi-Objective Optimization approach:
1. **Pareto Optimality:** Instead of one solution, we generate a set of "non-dominated" solutions. No solution in this set can be improved in one objective without worsening another.
2. **Evolutionary Algorithms:** We use **NSGA-II** (via the DEAP library in Python) to explore the solution space and find a diverse set of optimal trade-offs.
3. **Natural Language Interface:** We use **Google Gemini** to let users describe their constraints in English, converting them into algorithmic weights.
4. **Interactive Visualization:** Users can explore the Pareto Front via scatter plots, radar charts, and comparison tables.

---

## 4. Key Features
- **User Authentication:** Secure register/login using JWT and bcrypt hashing.
- **Dynamic Job Creation:** Create optimization jobs with custom population sizes and generations.
- **5 Built-in Objectives:**
  - ⚡ **Performance** (Maximize)
  - 💰 **Cost** (Minimize)
  - ⚖️ **Fairness** (Maximize)
  - ⏱️ **Latency** (Minimize)
  - 🛡️ **Reliability** (Maximize)
- **Algorithm Selection:** Choose between Weighted Sum (fast) and NSGA-II (diverse Pareto front).
- **AI Prompt Mode:** Type a natural language prompt; Gemini extracts weights and constraints.
- **Interactive Dashboard:** Track stats, history, and recent runs.
- **Pareto Front Explorer:** Interactive scatter chart to visualize trade-offs.
- **Solution Comparison:** Select up to 4 solutions and compare them side-by-side.
- **Dark/Light Mode:** Beautiful glassmorphism UI with smooth Framer Motion animations.
- **Data Export:** Export the generated solutions as CSV.
- **Audit Logs:** Every Gemini API call is logged in the database.

---

## 5. Architecture & Data Flow

The application follows a classic three-tier architecture:

```text
[ React Frontend ] 
       │ (HTTP / Axios)
       ▼
[ FastAPI Backend ]
       │ (SQLAlchemy)
       ▼
[ SQLite Database ]

multi-objective-optimizer/
│
├── README.md
├── .gitignore
├── .env.example
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── API_DOCS.md
│   └── SETUP_GUIDE.md
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   ├── alembic.ini
│   │
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   │
│   │   ├── models/           # SQLAlchemy DB Models
│   │   ├── schemas/          # Pydantic Schemas
│   │   ├── api/v1/           # API Routes (Endpoints)
│   │   ├── services/         # Business Logic
│   │   ├── engine/           # NSGA-II, Pareto, Objectives
│   │   ├── core/             # Security, Config, Exceptions
│   │   └── utils/            # Helpers
│   │
│   ├── db/
│   │   ├── schema.sql
│   │   └── seed.sql
│   │
│   └── tests/
│       ├── test_engine.py
│       └── test_api.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       ├── assets/
│       ├── api/              # Axios Clients
│       ├── components/       # Reusable UI (Buttons, Cards, Charts)
│       ├── context/          # Auth & Theme Context
│       ├── hooks/            # Custom Hooks (useAuth, useJobs)
│       ├── layouts/          # Page Shells (DashboardLayout)
│       ├── pages/            # View Components (Dashboard, Results)
│       ├── routes/           # React Router Setup
│       ├── styles/           # Global CSS & Animations
│       └── utils/            # Formatters, Constants
│
└── postman/
    └── MultiObjectiveAPI.postman_collection.json


    git clone https://github.com/vishakha2121/Multi-Objective-AI-Optimization-Engine.git
cd Multi-Objective-AI-Optimization-Engine

cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Mac/Linux:
source .venv/bin/activate

pip install -r requirements.txt


cd ../frontend
npm install