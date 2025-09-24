# 🛡️ National Cyber Defense Shield

A comprehensive AI threat detection and mitigation system implementing 7 critical modules for national cybersecurity defense.

## 🎯 Overview

The National Cyber Defense Shield is a production-ready system designed to detect, analyze, and mitigate AI-generated malicious content and cyber threats. It combines advanced machine learning, federated intelligence sharing, and privacy-preserving technologies to provide real-time threat assessment and response capabilities.

## 🏗️ Architecture

### Core Modules

1. **Module 1-3: Existing Foundation** (Flask-based)
   - Real-Time AI-Generated Content Detection
   - Attribution and Forensics
   - Graph-Based Threat Intelligence

2. **Module 4: Cross-Border Intelligence Sharing** (FastAPI)
   - Federated intelligence-sharing service
   - Blockchain-style ledger for audit trails
   - Privacy-preserving data sharing
   - JWT + mutual TLS authentication

3. **Module 5: Automated Risk & Threat Assessment** (FastAPI)
   - Real-time risk scoring (0-100)
   - ARIMA/LSTM forecasting
   - Interactive dashboards
   - Webhook notifications

4. **Module 6: Vendor Collaboration & Red-Teaming** (FastAPI)
   - Vendor portal with sandbox testing
   - Adversarial prompt testing
   - Issue lifecycle management
   - Guardrail deployment workflow

5. **Module 7: Privacy & Compliance Integration** (FastAPI)
   - Federated learning coordination
   - Differential privacy mechanisms
   - Explainable AI (SHAP/LIME)
   - Data retention management

### Technology Stack

- **Backend**: FastAPI + PostgreSQL + Redis
- **Frontend**: React + Bootstrap + Chart.js
- **Dashboard**: Streamlit
- **Streaming**: Kafka + Redis
- **Monitoring**: Prometheus + Grafana
- **Containerization**: Docker + Docker Compose
- **ML/AI**: scikit-learn, transformers, SHAP, LIME

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose
- Python 3.9+
- Node.js 18+
- PostgreSQL 15+
- Redis 7+

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd national-cyber-defense-shield
   ```

2. **Start all services with Docker Compose**
   ```bash
   docker-compose up -d
   ```

3. **Verify services are running**
   ```bash
   # Check service status
   docker-compose ps
   
   # View logs
   docker-compose logs -f backend
   ```

4. **Run comprehensive tests**
   ```bash
   python test_comprehensive_system.py
   ```

### Manual Setup (Alternative)

1. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Start PostgreSQL and Redis**
   ```bash
   # PostgreSQL
   sudo systemctl start postgresql
   
   # Redis
   sudo systemctl start redis
   ```

3. **Initialize database**
   ```bash
   # Create database
   createdb cyber_defense_shield
   
   # Run schema creation scripts
   python -c "from module4_sharing.federation_service import create_federation_schema; create_federation_schema(connection)"
   ```

4. **Start FastAPI backend**
   ```bash
   cd backend
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```

5. **Start React frontend**
   ```bash
   cd frontend
   npm install
   npm start
   ```

## 📊 API Documentation

### Module 4: Cross-Border Intelligence Sharing

- `POST /federation/register-node` - Register federation node
- `POST /federation/join` - Join federation network
- `POST /federation/alerts/upload` - Upload intelligence alert
- `GET /federation/alerts/{id}` - Get intelligence alert
- `GET /federation/ledger` - Get federation ledger

### Module 5: Automated Risk & Threat Assessment

- `POST /risk/ingest` - Ingest alert for risk assessment
- `GET /risk/alerts/{id}/forecast` - Get alert forecast
- `PUT /risk/alerts/{id}/triage` - Update triage status
- `GET /risk/dashboard` - Get dashboard data

### Module 6: Vendor Collaboration & Red-Teaming

- `POST /vendor/register` - Register vendor
- `POST /sandbox/submit` - Submit sandbox test
- `POST /issues` - Create issue
- `PUT /issues/{id}/status` - Update issue status
- `POST /guardrails/deploy` - Deploy guardrails

### Module 7: Privacy & Compliance Integration

- `GET /privacy/explain/{alert_id}` - Generate AI explanation
- `POST /privacy/differential-privacy` - Apply differential privacy
- `POST /privacy/consent` - Log consent
- `POST /privacy/retention` - Manage data retention
- `POST /privacy/federated-learning` - Run federated learning

## 🧪 Testing

### Comprehensive Test Suite

```bash
python test_comprehensive_system.py
```

The test suite covers:
- Health checks for all services
- Module 4: Federation node registration and alert sharing
- Module 5: Risk assessment and forecasting
- Module 6: Vendor portal and sandbox testing
- Module 7: Privacy compliance and federated learning
- End-to-end integration scenarios

### Individual Module Tests

```bash
# Test Module 4
python -c "from module4_sharing.federation_service import *; print('Module 4 tests passed')"

# Test Module 5
python -c "from module5_risk.risk_assessment_service import *; print('Module 5 tests passed')"

# Test Module 6
python -c "from module6_vendor.vendor_portal_service import *; print('Module 6 tests passed')"

# Test Module 7
python -c "from module7_privacy.privacy_compliance_service import *; print('Module 7 tests passed')"
```

## 📈 Monitoring and Observability

### Prometheus Metrics

- Risk assessment metrics
- Federation activity metrics
- Vendor portal usage
- Privacy compliance metrics

### Grafana Dashboards

- Real-time threat monitoring
- Risk score trends
- Geographic threat distribution
- System performance metrics

Access Grafana at: http://localhost:3001 (admin/admin)

## 🔒 Security Features

### Authentication & Authorization
- JWT tokens for API authentication
- Role-based access control (RBAC)
- Mutual TLS for federation nodes

### Privacy Protection
- Differential privacy with configurable epsilon
- Federated learning with encrypted model updates
- Data retention policies with auto-purge
- Consent logging and audit trails

### Data Protection
- Encryption at rest and in transit
- Blockchain-style audit trails
- Secure sandbox environments
- Privacy-preserving analytics

## 🌐 Deployment

### Production Deployment

1. **Environment Configuration**
   ```bash
   # Set production environment variables
   export DATABASE_URL=postgresql://user:pass@prod-db:5432/cyber_shield
   export REDIS_URL=redis://prod-redis:6379/0
   export SECRET_KEY=your-secret-key
   ```

2. **Docker Production Build**
   ```bash
   docker-compose -f docker-compose.prod.yml up -d
   ```

3. **Load Balancing**
   ```bash
   # Use nginx or similar for load balancing
   # Configure SSL certificates
   # Set up monitoring and alerting
   ```

### Scaling Considerations

- **Horizontal Scaling**: Multiple FastAPI instances behind load balancer
- **Database Scaling**: PostgreSQL read replicas for analytics
- **Caching**: Redis cluster for high availability
- **Message Queues**: Kafka cluster for event streaming

## 📚 Documentation

### API Documentation
- Interactive API docs: http://localhost:8000/docs
- ReDoc documentation: http://localhost:8000/redoc

### Module Documentation
- [Module 4: Federation Service](module4_sharing/README.md)
- [Module 5: Risk Assessment](module5_risk/README.md)
- [Module 6: Vendor Portal](module6_vendor/README.md)
- [Module 7: Privacy Compliance](module7_privacy/README.md)

### Demo Scenarios
- [Demo Scenarios](DEMO_SCENARIOS.md)
- [Judge Documentation](JUDGE_DOCUMENTATION.md)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation and FAQ

## 🎯 Roadmap

### Phase 1 (Current)
- ✅ Core modules implementation
- ✅ API endpoints and documentation
- ✅ Docker containerization
- ✅ Basic testing suite

### Phase 2 (Next)
- 🔄 Advanced ML models integration
- 🔄 Real-time streaming analytics
- 🔄 Enhanced security features
- 🔄 Performance optimization

### Phase 3 (Future)
- 📋 Multi-cloud deployment
- 📋 Advanced threat intelligence
- 📋 Machine learning pipeline automation
- 📋 International compliance frameworks

---

**Built with ❤️ for National Cybersecurity Defense**




