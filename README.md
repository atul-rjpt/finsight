# 💹 FinSight — Intelligent Financial Analytics Platform

> **FinSight** is a modern full-stack financial analytics platform built with **FastAPI**, **React (Vite)**, and **Docker Compose**, designed to deliver portfolio intelligence, risk analysis, and interactive financial visualizations through a fast and intuitive user experience.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.120-green?logo=fastapi)
![React](https://img.shields.io/badge/React-18.2-blue?logo=react)
![Docker](https://img.shields.io/badge/Docker-Enabled-informational?logo=docker)
![License](https://img.shields.io/badge/License-MIT-yellow?logo=open-source-initiative)
![Status](https://img.shields.io/badge/Status-Active-success)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)

---

## 🌟 Overview

**FinSight** empowers investors and analysts with data-driven portfolio evaluation tools and real-time financial insights. The platform enables users to monitor portfolio performance and assess investment risk using advanced financial metrics, including:

* 📈 **Expected Returns**
* 📊 **Portfolio Volatility**
* 🧮 **Sharpe Ratio Analysis**
* 💵 **Live Market Pricing**

The backend, powered by **FastAPI**, performs high-speed analytical computations using live market data from `yfinance`, while the **React-based frontend** delivers a clean and interactive dashboard experience.

---

## 🚀 Core Features

* 📊 **Advanced Portfolio Analytics** — Evaluate returns, volatility, and risk-adjusted performance
* ⚡ **Scalable FastAPI Backend** — High-performance asynchronous APIs for seamless processing
* 💻 **Modern Frontend Experience** — Built using React, Tailwind CSS, and ShadCN UI
* 🧠 **Data-Centric Insights** — Financial analysis powered by NumPy and yfinance
* 🐳 **Containerized Architecture** — Simplified deployment with Docker Compose
* 🔮 **ML-Ready Infrastructure** — Designed for future predictive modeling and AI integration

---

## 📂 Project Structure

```bash
finsight/
├── finsight_backend/       # FastAPI backend services and APIs
│   ├── app/
│   ├── main.py
│   └── requirements.txt
├── finsight_frontend/      # React + Vite frontend application
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── ml/                     # Machine learning modules and utilities
├── docker-compose.yml      # Multi-container orchestration
├── Dockerfile              # Backend container configuration
├── Dockerfile.frontend     # Frontend container configuration
├── .gitignore
└── README.md
```

---

## 🧠 API Endpoints

| Endpoint          | Method | Description                                                |
| ----------------- | ------ | ---------------------------------------------------------- |
| `/api/v1/analyze` | `POST` | Analyze portfolio assets, weights, and performance metrics |
| `/docs`           | `GET`  | Interactive Swagger API documentation                      |
| `/openapi.json`   | `GET`  | OpenAPI schema for integrations and development            |

---

## 🧭 Roadmap & Future Enhancements

* [ ] 🔮 Real-Time Market Data Integration (Polygon.io / AlphaVantage)
* [ ] 📈 Predictive Forecasting Models (LSTM, ARIMA, Prophet)
* [ ] 🔐 JWT-Based Authentication & User Management
* [ ] 🌓 Dark Mode Support
* [ ] ⚙️ CI/CD Automation with GitHub Actions & DockerHub
* [ ] 💬 AI-Powered Financial Assistant (LLM Integration)

---

## 🧩 Contributing

Contributions, feature requests, and suggestions are always welcome. Feel free to fork the repository, raise issues, or submit pull requests to help improve FinSight.

---

## 🧑‍💻 Author

**👤 Atul Rajput**
---

## 💬 Acknowledgements

Special thanks to the open-source technologies and communities that power FinSight:

* [FastAPI](https://fastapi.tiangolo.com/)
* [React + Vite](https://vitejs.dev/)
* [Tailwind CSS](https://tailwindcss.com/)
* [ShadCN UI](https://ui.shadcn.com/)
* [yfinance](https://pypi.org/project/yfinance/)
* [Docker](https://www.docker.com/)

---
