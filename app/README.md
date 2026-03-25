# Encryptille School Management System

A comprehensive, multi-tenant School Management System designed for educational institutions in Cameroon (Primary, Secondary, General/Technical, University, Bilingual).

## Features

### Core Modules
- **Multi-Tenancy (SaaS Model)**: Multiple schools on single infrastructure with data isolation
- **Student Management**: Enrollment, profiles, documents, medical info
- **Teacher & Staff Management**: Profiles, workload tracking, leave management
- **Class & Academic Management**: Classes, subjects, assessments, marks
- **Finance Management**: Fee collection, invoicing, expenses, salary processing
- **Attendance System**: QR check-in, automated alerts, reports
- **Parent Portal**: Multi-child support, real-time monitoring
- **Library Management**: Catalog, borrowing, fines
- **Inventory Management**: Asset tracking, low stock alerts
- **Timetable System**: Auto-generator, drag-and-drop editor
- **Communication**: SMS/Email, real-time messaging, announcements
- **Reporting & Analytics**: Custom reports, exports, dashboards

### Security Features
- JWT authentication with refresh tokens
- Two-factor authentication (2FA)
- Login location tracking
- Suspicious login alerts
- Role-based access control (RBAC)
- Rate limiting
- Data encryption at rest

### Technical Features
- Real-time updates via WebSocket
- PWA offline support
- CSV/Excel import/export
- Docker containerization
- CI/CD pipeline
- Automated backups

## Tech Stack

### Frontend
- React.js 18+ with TypeScript
- Tailwind CSS
- Vite build tool
- Socket.io-client
- Zustand state management

### Backend
- Node.js + Express.js
- MySQL 8+ with Prisma ORM
- Socket.io for real-time features
- Bull for job queues
- Winston for logging

### DevOps
- Docker & Docker Compose
- GitHub Actions CI/CD
- Nginx reverse proxy
- Let's Encrypt SSL

## Quick Start

### Prerequisites
- Node.js 18+
- MySQL 8+
- Redis (optional, for caching)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/encryptille/school-system.git
cd school-system
```

2. Install dependencies:
```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd backend && npm install
```

3. Set up environment variables:
```bash
cp backend/.env.example backend/.env
# Edit .env with your configuration
```

4. Set up the database:
```bash
cd backend
npx prisma migrate dev
npx prisma db seed
```

5. Start the development servers:
```bash
# Terminal 1: Start backend
cd backend && npm run dev

# Terminal 2: Start frontend
npm run dev
```

### Docker Deployment

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Default Login Credentials

After seeding the database, you can log in with:

- **Super Admin**: superadmin@encryptille.com / SuperAdmin@123
- **School Admin**: admin@school.com / SchoolAdmin@123
- **Teacher**: teacher@school.com / Teacher@123
- **Accountant**: accountant@school.com / Accountant@123

## API Documentation

API documentation is available at `/api-docs` when running the backend server.

## User Roles & Permissions

| Permission | Super Admin | School Admin | Teacher | Accountant | Student | Parent |
|------------|-------------|--------------|---------|------------|---------|--------|
| Manage all schools | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage own school | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage academics | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manage finance | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| Mark attendance | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| View own results | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support, email support@encryptille.com or join our Slack channel.

---

Built with ❤️ by Encryptille Team