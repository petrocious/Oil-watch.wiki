# 📈 Stock Watcher

> A **cloud-native, production-ready** stock price monitoring web application built with Python, Flask, MySQL, Redis, and Kubernetes.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-3.0-black?logo=flask)
![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-orchestrated-326CE5?logo=kubernetes)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 🚀 Overview

**Stock Watcher** is a real-time stock price watcher that pulls market data from **Yahoo Finance** (free source), caches hot data in **Redis**, persists queries and price snapshots in **MySQL**, and exposes the data through a modern **Flask web dashboard** and REST API.

The application is designed to be **container-first** and **Kubernetes-native**, with production-grade features like:

- 📊 Resource limits & requests to prevent memory/CPU leaks
- 🔐 Secrets-based configuration (no plaintext credentials)
- 💾 Persistent volume claims for data durability
- 🔄 Rolling updates for zero-downtime deployments
- 📈 Horizontal Pod Autoscaling (HPA) based on CPU & memory
- 🛡️ NetworkPolicies for least-privilege pod communication
- 🩺 Liveness / Readiness / Startup probes
- 📉 Prometheus metrics endpoint for observability

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔍 **Real-Time Quotes** | Fetch live stock prices via Yahoo Finance API |
| 📅 **Historical Charts** | Interactive Chart.js graphs for 30-day price history |
| ⚡ **Redis Caching** | 5-minute TTL cache to reduce external API calls |
| 🗄️ **MySQL Persistence** | Logs all queries, price snapshots, and system metrics |
| 🔎 **Stock Search** | Symbol/name lookup with instant feedback |
| 🩺 **Health Endpoints** | `/health`, `/ready`, `/startup` for Kubernetes probes |
| 📊 **Prometheus Metrics** | `/metrics` endpoint for scraping by Prometheus |
| 🐳 **Docker Ready** | Multi-stage, non-root, minimal image |
| ☸️ **Kubernetes Manifests** | Full set of production manifests (HPA, PDB, NetworkPolicy) |

---

## 🏗️ Architecture

```
                    ┌─────────────────┐
                    │   Web Browser   │
                    └────────┬────────┘
                             │ HTTPS
                    ┌────────▼────────┐
                    │  NGINX Ingress  │
                    └────────┬────────┘
                             │
              ┌──────────────▼──────────────┐
              │   Flask Web App (3 replicas)│
              │   Gunicorn + Python 3.11    │
              └────┬──────────────────┬─────┘
                   │                  │
          ┌────────▼───────┐  ┌───────▼────────┐
          │ Redis Cache    │  │ MySQL Database │
          │ (5 min TTL)    │  │ (persistent)   │
          └────────────────┘  └────────────────┘
                   │                  │
                   └──────► Yahoo Finance API
```

---

## 📂 Project Structure

```
stock-watcher/
├── app/
│   ├── __init__.py
│   ├── main.py              # Flask app entry point
│   ├── config.py            # Config from env vars
│   ├── database.py          # DB & Redis initialization
│   ├── models.py            # SQLAlchemy models
│   ├── stock_service.py     # Yahoo Finance + cache logic
│   ├── templates/           # Jinja2 HTML templates
│   └── static/              # CSS & JS assets
├── kubernetes/
│   ├── 00-namespace.yaml
│   ├── 01-secrets.yaml
│   ├── 02-configmap.yaml
│   ├── 03-pvc.yaml
│   ├── 04-mysql.yaml
│   ├── 05-redis.yaml
│   ├── 06-webapp.yaml
│   ├── 07-ingress.yaml
│   ├── 08-hpa.yaml
│   ├── 09-pdb.yaml
│   └── 10-network-policies.yaml
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── build-and-push.sh
├── deploy.sh
└── README.md
```

---

## 🚦 Quick Start

### 1️⃣ Local Development (Docker Compose)

```bash
git clone https://github.com/your-username/stock-watcher.git
cd stock-watcher

docker-compose up -d
```

Access the app at 👉 **http://localhost:8000**

### 2️⃣ Build the Docker Image

```bash
docker build -t your-registry.io/stock-watcher:latest .
docker push your-registry.io/stock-watcher:latest
```

### 3️⃣ Deploy to Kubernetes

```bash
# Update image & domain in manifests first
./deploy.sh
```

Check the deployment:

```bash
kubectl get all -n stock-watcher
kubectl logs -f deployment/stock-watcher -n stock-watcher
```

### 4️⃣ Local Access via Port-Forward

```bash
kubectl port-forward svc/stock-watcher-service 8080:80 -n stock-watcher
# Open http://localhost:8080
```

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/` | Dashboard with live quotes |
| `GET`  | `/stock/<symbol>` | Detail page with chart |
| `GET`  | `/api/stock/<symbol>` | JSON price data |
| `GET`  | `/api/stocks?symbols=AAPL,TSLA` | Batch quote retrieval |
| `GET`  | `/api/history/<symbol>?period=1mo` | Historical OHLC data |
| `GET`  | `/api/search?q=AAPL` | Symbol search |
| `GET`  | `/health` | Liveness probe |
| `GET`  | `/ready` | Readiness probe |
| `GET`  | `/metrics` | Prometheus metrics |

---

## 🔐 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `DB_HOST` | MySQL host | `mysql-service` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_NAME` | Database name | `stockwatcher` |
| `DB_USER` | DB username | `stockuser` |
| `DB_PASSWORD` | DB password | *(secret)* |
| `REDIS_HOST` | Redis host | `redis-service` |
| `REDIS_PORT` | Redis port | `6379` |
| `REDIS_PASSWORD` | Redis password | *(secret)* |
| `SECRET_KEY` | Flask secret key | *(secret)* |
| `FLASK_ENV` | Environment | `production` |

> ⚠️ **Never commit secrets.** Use Kubernetes Secrets or a secret manager (Vault, AWS Secrets Manager, etc.).

---

## ☸️ Kubernetes Features

| Manifest | Purpose |
|----------|---------|
| **StatefulSets** | Stable network identity + PVC for MySQL & Redis |
| **Deployment (RollingUpdate)** | Zero-downtime updates (`maxUnavailable: 0`) |
| **HPA (v2)** | Auto-scale 2→10 pods on CPU 70% / Memory 80% |
| **PodDisruptionBudget** | Guarantees 2 pods stay up during node drains |
| **NetworkPolicies** | Blocks lateral movement between pods |
| **InitContainers** | Waits for MySQL & Redis before app starts |
| **ServiceMonitor** | Prometheus Operator compatible scraping |

---

## 🧪 Testing

```bash
# Health check
curl http://localhost:8000/health

# Fetch stock data
curl http://localhost:8000/api/stock/AAPL

# Multiple stocks
curl "http://localhost:8000/api/stocks?symbols=AAPL,MSFT,GOOGL"
```

---

## 🛠️ Tech Stack

- **Backend:** Python 3.11, Flask 3.0, SQLAlchemy, Gunicorn
- **Database:** MySQL 8.0 (persistent storage)
- **Cache:** Redis 7 (with appendonly + LRU eviction)
- **Data Source:** Yahoo Finance (`yfinance`)
- **Containerization:** Docker (multi-stage, non-root user)
- **Orchestration:** Kubernetes (StatefulSets, Deployments, HPA, PDB)
- **Observability:** Prometheus metrics + DB-backed structured logging

---

## 📸 Screenshots

> *Add screenshots of your dashboard, stock detail page, and Grafana metrics here.*

---

## 🗺️ Roadmap

- [ ] Add JWT authentication for API endpoints
- [ ] Migrate to React frontend with WebSocket live updates
- [ ] Add Grafana dashboard JSON to `kubernetes/`
- [ ] Support multiple data providers (Alpha Vantage, Polygon.io)
- [ ] Add email alerts for price thresholds
- [ ] Implement GitOps with ArgoCD

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

```bash
# Fork, then:
git checkout -b feature/amazing-feature
git commit -m "Add amazing feature"
git push origin feature/amazing-feature
```
Then open a Pull Request.

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.

---

## 🙏 Acknowledgements

- [Yahoo Finance](https://finance.yahoo.com/) — Free market data
- [yfinance](https://github.com/ranaroussi/yfinance) — Python wrapper
- [Flask](https://flask.palletsprojects.com/) — Web framework
- [Kubernetes](https://kubernetes.io/) — Orchestration platform

---

<div align="center">

**⭐ If you find this project useful, please give it a star! ⭐**

Made with ❤️ and ☕ by [Your Name](https://github.com/your-username)

</div>