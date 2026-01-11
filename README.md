# 🏨 Xianheng Hotel Management System

A comprehensive hotel management solution designed to streamline operations, enhance guest experiences, and optimize business performance.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Design Architecture](#design-architecture)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Project Roadmap](#project-roadmap)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Project Overview

**Xianheng Hotel Management System** is an integrated platform designed to manage all aspects of hotel operations, from guest reservations and room management to staff coordination and financial tracking. The system aims to provide a seamless experience for both hotel staff and guests while improving operational efficiency and revenue management.

### Project Goals

- **Guest Experience**: Provide an intuitive booking interface and seamless check-in/check-out processes
- **Operational Efficiency**: Automate routine tasks and reduce manual workload for staff
- **Revenue Optimization**: Implement dynamic pricing, occupancy tracking, and detailed analytics
- **Data Security**: Ensure guest information and financial data are protected with industry-standard security measures
- **Scalability**: Build a system that can grow with the business and handle increased transactions

## ✨ Features

### Core Functionality

- **Reservation Management**
  - Online booking system with real-time availability
  - Multi-language support for international guests
  - Flexible cancellation and modification policies
  - Email confirmation and reminder notifications

- **Room Management**
  - Comprehensive room inventory system
  - Room status tracking (Available, Occupied, Maintenance, Reserved)
  - Housekeeping assignment and scheduling
  - Room rate management with seasonal pricing

- **Guest Services**
  - Check-in/Check-out management
  - Guest profiles and history tracking
  - Special requests and preferences management
  - Loyalty program integration

- **Staff Management**
  - Employee scheduling and shift management
  - Role-based access control (Admin, Manager, Staff)
  - Performance tracking and reporting
  - Task assignment and completion tracking

- **Billing & Payments**
  - Invoice generation and management
  - Multiple payment method support (Card, Cash, Bank Transfer)
  - Tax calculation and reporting
  - Financial reconciliation tools

- **Analytics & Reporting**
  - Occupancy rate analysis
  - Revenue reports and forecasting
  - Guest satisfaction metrics
  - Operational performance dashboards

## 🏗️ Design Architecture

### System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Web App    │  │  Mobile App  │  │ Admin Portal │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                             │
                    API Gateway / Load Balancer
                             │
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │          REST API / Microservices                    │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ • Auth Service      • Reservation Service           │   │
│  │ • Guest Service     • Room Service                   │   │
│  │ • Payment Service   • Billing Service               │   │
│  │ • Reporting Service • Notification Service          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                             │
┌─────────────────────────────────────────────────────────────┐
│                    Data Access Layer                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  ORM / Data Mapper Pattern                          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                             │
┌─────────────────────────────────────────────────────────────┐
│                    Database Layer                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  PostgreSQL / MySQL - Primary Database              │   │
│  │  Redis - Caching Layer                              │   │
│  │  Elasticsearch - Search & Analytics                 │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Database Schema (Key Tables)

- **users**: User accounts and authentication
- **guests**: Guest profiles and information
- **rooms**: Room inventory and details
- **reservations**: Booking information and history
- **room_status**: Real-time room status tracking
- **staff**: Employee information and scheduling
- **payments**: Transaction and payment records
- **invoices**: Billing and financial documents
- **audit_logs**: System activity and security logs

### Design Patterns Used

- **MVC Pattern**: Separation of concerns across Model, View, and Controller layers
- **Service Layer Pattern**: Business logic encapsulation
- **Repository Pattern**: Data access abstraction
- **Factory Pattern**: Object creation for complex entities
- **Singleton Pattern**: Database connection pooling
- **Observer Pattern**: Event-driven notifications

## 🛠️ Tech Stack

### Frontend

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Framework | React / Vue.js | 18.x / 3.x | UI framework |
| State Management | Redux / Vuex | Latest | Global state management |
| Styling | Tailwind CSS | 3.x | Utility-first CSS |
| HTTP Client | Axios | 1.x | API requests |
| Form Handling | Formik / Vuelidate | Latest | Form validation |
| Charts | Chart.js / D3.js | Latest | Data visualization |

### Backend

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Framework | Node.js / Django / Spring Boot | LTS | Server framework |
| Runtime | Node.js | 18.x LTS | JavaScript runtime |
| API | Express.js / FastAPI | 4.x / 0.x | REST API framework |
| ORM | Sequelize / SQLAlchemy / Hibernate | Latest | Database ORM |
| Authentication | JWT / OAuth2 | - | Security |
| Validation | Joi / Pydantic | Latest | Data validation |
| Testing | Jest / Pytest | Latest | Unit testing |

### Database & Caching

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Primary DB | PostgreSQL / MySQL | 14+ / 8+ | Relational database |
| Caching | Redis | 7.x | In-memory caching |
| Search | Elasticsearch | 8.x | Full-text search |
| Message Queue | RabbitMQ / Kafka | Latest | Asynchronous processing |

### DevOps & Infrastructure

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Containerization | Docker | Application packaging |
| Orchestration | Kubernetes | Container orchestration |
| CI/CD | GitHub Actions / Jenkins | Continuous integration |
| Monitoring | Prometheus / Grafana | Performance monitoring |
| Logging | ELK Stack / Datadog | Log aggregation |
| Cloud Platform | AWS / Azure / GCP | Hosting infrastructure |

### Additional Tools

- **Documentation**: Swagger/OpenAPI for API documentation
- **Version Control**: Git with GitHub
- **Code Quality**: ESLint, Prettier, SonarQube
- **Security**: OWASP, SSL/TLS encryption
- **Email Service**: SendGrid / AWS SES
- **Payment Processing**: Stripe / PayPal integration

## 📦 Installation

### Prerequisites

- Node.js 18.x LTS or higher
- PostgreSQL 14+ or MySQL 8+
- Redis 7.x
- Docker & Docker Compose (recommended)
- Git

### Setup Instructions

#### Option 1: Using Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/ZENGJUN2004/Xianheng-Hotel.git
cd Xianheng-Hotel

# Build Docker images
docker-compose build

# Start the application stack
docker-compose up -d

# Run migrations
docker-compose exec api npm run migrate

# Seed initial data (optional)
docker-compose exec api npm run seed
```

#### Option 2: Manual Setup

**Backend Setup:**
```bash
# Clone repository
git clone https://github.com/ZENGJUN2004/Xianheng-Hotel.git
cd Xianheng-Hotel/backend

# Install dependencies
npm install

# Create environment configuration
cp .env.example .env

# Configure database connection in .env
# Set up database
npm run migrate

# Start the server
npm start
```

**Frontend Setup:**
```bash
# Navigate to frontend directory
cd ../frontend

# Install dependencies
npm install

# Configure API endpoint in .env
cp .env.example .env

# Start development server
npm run dev
```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Application
NODE_ENV=development
PORT=3000
API_BASE_URL=http://localhost:3000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=xianheng_hotel
DB_USER=postgres
DB_PASSWORD=your_secure_password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=24h

# Email Service
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password

# Payment Processing
STRIPE_PUBLIC_KEY=pk_test_xxxx
STRIPE_SECRET_KEY=sk_test_xxxx

# AWS/Cloud Configuration
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=xxxxx
AWS_SECRET_ACCESS_KEY=xxxxx
```

### Database Configuration

Database configuration can be found in `config/database.js`:

```javascript
module.exports = {
  development: {
    dialect: 'postgres',
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    database: process.env.DB_NAME,
    username: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
  },
  production: {
    dialect: 'postgres',
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    database: process.env.DB_NAME,
    username: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    logging: false,
  },
};
```

## 🚀 Usage

### Running the Application

```bash
# Development mode
npm run dev

# Production build
npm run build
npm start

# Run tests
npm test

# Run with specific environment
NODE_ENV=production npm start
```

### Common Tasks

**User Management:**
```bash
# Create admin user
npm run cli -- users:create-admin --email admin@xianheng.com
```

**Database Operations:**
```bash
# Run migrations
npm run migrate

# Rollback migrations
npm run migrate:undo

# Seed sample data
npm run seed
```

## 📚 API Documentation

The complete API documentation is available via Swagger UI at:
```
http://localhost:3000/api-docs
```

### Key API Endpoints

**Reservations:**
- `POST /api/reservations` - Create new reservation
- `GET /api/reservations/:id` - Get reservation details
- `PUT /api/reservations/:id` - Update reservation
- `DELETE /api/reservations/:id` - Cancel reservation

**Guests:**
- `POST /api/guests` - Register new guest
- `GET /api/guests/:id` - Get guest profile
- `PUT /api/guests/:id` - Update guest information

**Rooms:**
- `GET /api/rooms` - List available rooms
- `GET /api/rooms/:id` - Get room details
- `GET /api/rooms/availability/:date` - Check room availability

**Payments:**
- `POST /api/payments` - Process payment
- `GET /api/payments/:id` - Get payment details

For detailed endpoint documentation, see `/docs/API.md`

## 🗺️ Project Roadmap

### Phase 1: Core Infrastructure (Q1 2026)
- ✅ Project setup and architecture design
- ✅ Database schema and ORM setup
- ⏳ Authentication and authorization system
- ⏳ Basic CRUD operations for main entities
- ⏳ Frontend framework setup

### Phase 2: Core Features (Q2 2026)
- ⏳ Reservation management system
- ⏳ Room management and status tracking
- ⏳ Guest profile management
- ⏳ Basic reporting and dashboards
- ⏳ Email notifications

### Phase 3: Advanced Features (Q3 2026)
- ⏳ Dynamic pricing engine
- ⏳ Advanced analytics and business intelligence
- ⏳ Mobile app development
- ⏳ Payment gateway integration
- ⏳ Staff management and scheduling

### Phase 4: Optimization & Scale (Q4 2026)
- ⏳ Performance optimization
- ⏳ Kubernetes deployment
- ⏳ Load testing and stress testing
- ⏳ Security audit and penetration testing
- ⏳ Multi-property support

### Phase 5: Enterprise Features (2027)
- ⏳ AI-powered revenue management
- ⏳ Advanced CRM integration
- ⏳ Channel management (OTA integration)
- ⏳ Multi-language and multi-currency support
- ⏳ Compliance and audit features

## 📊 Current Status

| Component | Status | Completion |
|-----------|--------|-----------|
| Project Setup | ✅ Complete | 100% |
| Architecture Design | ✅ Complete | 100% |
| Database Schema | ⏳ In Progress | 60% |
| Backend API | ⏳ In Progress | 40% |
| Frontend UI | 📋 Planned | 0% |
| Testing | 📋 Planned | 0% |
| Deployment | 📋 Planned | 0% |

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow the existing code style and conventions
- Write unit tests for new features
- Update documentation when needed
- Ensure all tests pass before submitting PR
- Provide clear commit messages

### Code of Conduct

Please ensure your contributions follow best practices and are respectful to other developers.

## 🔒 Security

- All passwords should be hashed using bcrypt
- JWT tokens should be used for session management
- HTTPS/TLS should be enforced in production
- Regular security audits and penetration testing
- OWASP Top 10 compliance
- Data encryption at rest and in transit

For security vulnerabilities, please email security@xianheng-hotel.com instead of using public issue tracking.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support & Contact

- **Issue Tracker**: [GitHub Issues](https://github.com/ZENGJUN2004/Xianheng-Hotel/issues)
- **Documentation**: [Wiki](https://github.com/ZENGJUN2004/Xianheng-Hotel/wiki)
- **Email**: support@xianheng-hotel.com
- **Project Lead**: ZENGJUN2004

## 🙏 Acknowledgments

- Thanks to all contributors who have helped with code, bug reports, and suggestions
- Special thanks to the open-source community for the libraries and tools used
- Icon and design inspiration from various hotel management systems

---

**Last Updated**: January 11, 2026

**Status**: Active Development 🚀

For the latest updates, visit the [GitHub Repository](https://github.com/ZENGJUN2004/Xianheng-Hotel)
