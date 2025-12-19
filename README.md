# NestJS Advanced - 10 Practical Exercises (MES)

## 📚 Description

A comprehensive collection of **10 practical exercises (MES)** covering advanced NestJS concepts. This repository is designed for developers who want to master enterprise-grade backend development with NestJS, TypeORM, and MongoDB.

Each exercise is a complete, production-ready implementation with best practices, testing, and documentation.

## 🎯 What You'll Learn

- **NestJS Core**: Modules, Controllers, Services, Pipes, Guards, Interceptors, Filters
- **Authentication & Security**: JWT, Bcrypt, RBAC, Permissions, OAuth strategies
- **Database**: TypeORM with MongoDB, Relations, Query Optimization, Migrations
- **Advanced Features**: Event-Driven Architecture, Message Queues (Bull), WebSockets
- **Testing**: Unit tests, E2E tests, Jest, Supertest, Test Fixtures
- **DevOps & Monitoring**: Logging (Winston), Exception Handling, Performance Monitoring

## 📦 Exercises Overview

| # | Title | Topics | Level |
|---|-------|--------|-------|
| 1 | Configuration & Modules | Setup, TypeORM, Swagger | Beginner |
| 2 | Validation & Pipes | DTO, class-validator, Custom Pipes | Beginner |
| 3 | JWT Authentication | Login, Signup, Refresh Tokens, Guards | Intermediate |
| 4 | RBAC & Permissions | Roles, Permissions, Authorization | Intermediate |
| 5 | Interceptors | Response Formatting, Logging, Performance | Intermediate |
| 6 | Exception Handling | Global Filters, Custom Exceptions | Intermediate |
| 7 | TypeORM Relations | One-to-Many, Many-to-Many, QueryBuilder | Advanced |
| 8 | Middlewares & Decorators | Custom Decorators, Audit Logs, Rate Limiting | Advanced |
| 9 | Testing | Unit Tests, E2E Tests, Jest, Mocking | Advanced |
| 10 | Queues & Events | Bull, Event Emitter, Async Jobs | Advanced |

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/nestjs-advanced-mes.git
cd nestjs-advanced-mes

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env

# Start MongoDB (local or Docker)
docker run -d -p 27017:27017 --name mongodb mongo:latest

# Run the development server
npm run start:dev

# Access Swagger documentation
# http://localhost:3000/api
```

## 📋 Project Structure

```
nestjs-advanced-mes/
├── mes-1-configuration/
├── mes-2-validation/
├── mes-3-authentication/
├── mes-4-rbac/
├── mes-5-interceptors/
├── mes-6-exception-handling/
├── mes-7-typeorm-relations/
├── mes-8-middlewares-decorators/
├── mes-9-testing/
├── mes-10-queues-events/
├── project-final/          # Bonus: Complete project
├── shared/                 # Shared utilities
├── docs/                   # Documentation
└── README.md
```

## 🛠️ Tech Stack

**Core**
- Node.js 20+ LTS
- NestJS 10+
- TypeScript 5+

**Database**
- MongoDB
- TypeORM

**Authentication**
- JWT
- Passport.js
- Bcrypt

**Message Queue & Events**
- Bull
- Redis
- EventEmitter2

**Testing**
- Jest
- Supertest
- Testing Library

**Logging & Monitoring**
- Winston
- Bull Board
- Swagger/OpenAPI

**Additional Tools**
- Validation: class-validator, Zod
- Rate Limiting: @nestjs/throttler
- Configuration: @nestjs/config

## 💡 Key Features

✅ **Production-Ready Code** - Best practices, error handling, logging  
✅ **Complete Documentation** - Swagger, README per exercise, code comments  
✅ **Comprehensive Testing** - Unit tests, E2E tests, >80% coverage  
✅ **Real-World Scenarios** - Authentication, Authorization, CRUD operations  
✅ **Advanced Patterns** - CQRS, Event-Driven, Async/Queue processing  
✅ **DevOps Ready** - Docker support, Environment configuration, Health checks  

## 📖 Documentation

Each exercise includes:
- **Objectives** - Clear learning goals
- **Implementation Guide** - Step-by-step instructions
- **Code Examples** - Ready-to-use snippets
- **Best Practices** - Industry standards
- **Tests** - Unit and E2E test suites
- **Checklist** - Verification points

## 🎓 Bonus: Final Integrated Project

A complete collaborative project management API (Trello-like) combining all concepts:

**Features:**
- User authentication & RBAC
- Workspaces & Projects management
- Cards, Lists, Comments
- Real-time synchronization
- Email notifications via queues
- Audit logging
- Advanced search & filtering
- WebSocket support

**Endpoints:** 20+ REST API endpoints fully documented

## 🧪 Testing

```bash
# Run all tests
npm run test

# Run tests with coverage
npm run test:cov

# Run E2E tests
npm run test:e2e

# Watch mode
npm run test:watch
```

## 📝 Environment Variables

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=mongodb://localhost:27017/nestjs-db
JWT_SECRET=your-secret-key
JWT_EXPIRATION=3600
LOG_LEVEL=debug
REDIS_URL=redis://localhost:6379
EMAIL_FROM=noreply@example.com
```

## 🐳 Docker Support

```bash
# Build Docker image
docker build -t nestjs-advanced:latest .

# Run container with MongoDB
docker-compose up -d
```

## 📊 Learning Path

**Recommended progression:**
1. Start with **MES 1-2** for fundamentals
2. Move to **MES 3-4** for authentication
3. Explore **MES 5-6** for middleware patterns
4. Master **MES 7-8** for advanced features
5. Complete **MES 9-10** for production skills
6. Build the **Final Project** for integration

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 👨‍💻 Author

Created for developers who want to master enterprise NestJS development.

## 📞 Support

- **Issues**: Open an issue on GitHub
- **Discussions**: Join our GitHub Discussions
- **Documentation**: Check `/docs` folder

## 🌟 Show Your Support

If this repository helped you, please give it a ⭐ Star!

---

## Quick Links

- 📚 [NestJS Documentation](https://docs.nestjs.com)
- 📖 [TypeORM Documentation](https://typeorm.io)
- 🧪 [Jest Testing](https://jestjs.io)
- 🔐 [Passport.js](https://www.passportjs.org)
- ⏱️ [Bull Queue](https://docs.bullmq.io)

---

**Last Updated:** 2024  
**Status:** ✅ Production Ready  
**Maintenance:** Active