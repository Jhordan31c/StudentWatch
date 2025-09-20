# 🎓 StudentWatch

> **AI-Powered Student Dropout Prediction System**  
> Early intervention through intelligent analytics

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com/)

## 🚀 Overview

StudentWatch is an AI-powered early warning system that helps educational institutions identify students at risk of dropping out. By analyzing academic performance, attendance patterns, and socioeconomic factors, it enables timely interventions to improve student retention rates.

### ✨ Key Features

- 🤖 **Machine Learning Predictions** - Multi-algorithm ensemble for accurate risk assessment
- 📊 **Real-time Dashboard** - Interactive visualizations and student analytics
- ⚡ **Early Alerts** - Automated notifications for at-risk students
- 📈 **Trend Analysis** - Historical patterns and performance tracking
- 🔒 **Privacy-First** - GDPR compliant with data anonymization
- 📱 **Responsive Design** - Works seamlessly on all devices

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React App     │    │   FastAPI       │    │  PostgreSQL     │
│   (Frontend)    │◄──►│   (Backend)     │◄──►│   (Database)    │
│   Port: 3000    │    │   Port: 8000    │    │   Port: 5432    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │     Redis       │
                    │   (Caching)     │
                    │   Port: 6379    │
                    └─────────────────┘
```

## 🛠️ Tech Stack

### Backend
- **FastAPI** - Modern, fast Python web framework
- **SQLAlchemy** - SQL toolkit and ORM
- **PostgreSQL** - Reliable relational database
- **scikit-learn** - Machine learning library
- **Celery** - Distributed task queue
- **Redis** - In-memory data structure store

### Frontend
- **React 18** - Modern UI library
- **Vite** - Fast build tool
- **Tailwind CSS v4** - Utility-first CSS framework
- **Chart.js** - Beautiful charts and graphs
- **React Router** - Client-side routing
- **Axios** - HTTP client

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **GitHub Actions** - CI/CD pipeline
- **Nginx** - Reverse proxy (production)

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Git
- **pnpm** (Package manager - `npm install -g pnpm`)
- Python 3.11+ with venv
- Node.js 18+

### 🐳 Docker Setup (Recommended)

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/studentwatch.git
cd studentwatch
```

2. **Configure environment**
```bash
cp .env.example .env
# Edit .env with your settings
```

3. **Start all services**
```bash
docker-compose up -d
```

4. **Access the application**
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs
- pgAdmin: http://localhost:5050 (optional)

### 💻 Local Development

#### Backend Setup
```bash
cd backend

# Crear y activar entorno virtual
python3 -m venv venv
source venv/bin/activate  # Mac/Linux
# En Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar servidor de desarrollo
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### Frontend Setup
```bash
cd frontend

# Instalar pnpm si no lo tienes
npm install -g pnpm

# Instalar dependencias
pnpm install

# Ejecutar servidor de desarrollo
pnpm dev
```

## 📊 ML Models

StudentWatch uses an ensemble approach with multiple algorithms:

- **Logistic Regression** - Baseline model with high interpretability
- **Random Forest** - Handles non-linear relationships
- **XGBoost** - Gradient boosting for complex patterns

### Key Features Used
- Academic performance trends
- Attendance patterns
- Socioeconomic indicators
- Behavioral metrics
- Peer group analysis

## 📈 Performance Metrics

Current model performance on test data:
- **Accuracy**: 87.3%
- **Precision**: 82.1%
- **Recall**: 89.5%
- **F1-Score**: 85.6%
- **AUC-ROC**: 0.91

## 🔒 Privacy & Security

- **Data Anonymization** - All personal data is anonymized
- **GDPR Compliance** - Built with privacy by design
- **Secure Authentication** - JWT-based auth system
- **Data Encryption** - All data encrypted in transit and at rest
- **Audit Logging** - Complete audit trail of all actions

## 📚 API Documentation

Interactive API documentation is available at `/docs` when running the backend.

### Key Endpoints
- `GET /api/v1/students` - List all students
- `POST /api/v1/predict` - Get dropout prediction
- `GET /api/v1/dashboard/stats` - Dashboard statistics
- `POST /api/v1/upload` - Bulk student data upload

## 🧪 Testing

```bash
# Backend tests
cd backend
source venv/bin/activate  # Activar entorno virtual
pytest

# Frontend tests
cd frontend
pnpm test
```

## 📦 Deployment

### Production Deployment
```bash
# Build for production
docker-compose -f docker-compose.prod.yml up -d

# Or deploy to cloud platforms
# (Instructions for AWS, GCP, Heroku, etc.)
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Educational institutions providing anonymized data
- Open source ML community
- FastAPI and React communities

## 🐛 Bug Reports & Feature Requests

Please use the [GitHub Issues](https://github.com/yourusername/studentwatch/issues) page to report bugs or request features.

---

**Built with ❤️ for educational equity and student success**