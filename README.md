<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo_text.svg" width="320" alt="NestJS TDD Logo" /></a>
</p>

<p align="center">A NestJS API built with Test-Driven Development (TDD)</p>

<p align="center">
  <a href="https://www.npmjs.com/~nestjscore"><img src="https://img.shields.io/npm/v/@nestjs/core.svg" alt="NPM Version" /></a>
  <a href="https://www.npmjs.com/~nestjscore"><img src="https://img.shields.io/npm/l/@nestjs/core.svg" alt="Package License" /></a>
  <a href="https://github.com/marcosvcorsi/nestjs-tdd/stargazers"><img src="https://img.shields.io/github/stars/marcosvcorsi/nestjs-tdd" alt="GitHub stars" /></a>
</p>

## 📋 About

This is a **NestJS starter project** that demonstrates best practices for building scalable server-side applications using **Test-Driven Development (TDD)** methodology. It integrates TypeORM for database management, PostgreSQL for data storage, and Jest for comprehensive testing.

## ✨ Features

- **TDD Approach**: Full test coverage with unit and e2e tests
- **TypeORM Integration**: Database abstraction with PostgreSQL
- **Swagger Documentation**: Auto-generated API documentation
- **Clean Architecture**: Modular and maintainable code structure
- **Husky & Lint-staged**: Pre-commit hooks for code quality
- **Environment Configuration**: Configured via `@nestjs/config`
- **Commitlint**: Conventional commits enforcement

## 🛠️ Tech Stack

- **Framework**: NestJS (v7)
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Testing**: Jest, Supertest
- **Documentation**: Swagger
- **Code Quality**: ESLint, Prettier, Husky
- **CI/CD**: Travis CI

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/marcosvcorsi/nestjs-tdd.git
cd nestjs-tdd

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration
```

## 🚀 Running the Application

```bash
# Development mode with hot reload
npm run start:dev

# Debug mode
npm run start:debug

# Production mode
npm run build
npm run start:prod
```

## 🧪 Testing

```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:cov

# Run end-to-end tests
npm run test:e2e

# Run tests for staged files (git hook)
npm run test:staged

# CI test suite (coverage + e2e)
npm run test:ci
```

## 📚 API Documentation

Once the application is running, access the Swagger documentation at:

```
http://localhost:3000/api
```

## 🗄️ Database Setup

```bash
# Using TypeORM CLI
npm run typeorm migration:generate -n MigrationName
npm run typeorm migration:run
npm run typeorm migration:revert
```

## 📝 Code Quality

```bash
# Run linter
npm run lint

# Fix linting issues
npm run format
```

## 🔧 Environment Variables

Create a `.env` file based on `.env.example`:

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=your_username
DB_PASSWORD=your_password
DB_DATABASE=nestjs_tdd

# Application
PORT=3000
NODE_ENV=development
```

## 🏗️ Project Structure

```
src/
├── main.ts              # Application entry point
├── app.module.ts        # Root module
├── common/              # Shared utilities and decorators
├── modules/             # Feature modules
│   ├── users/           # Example module
│   │   ├── dto/         # Data Transfer Objects
│   │   ├── entities/    # TypeORM entities
│   │   └── services/    # Business logic
│   └── ...
test/                    # Test files
└── ...
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is proprietary and unlicensed.

## 🙏 Acknowledgments

- Built with [NestJS](https://nestjs.com/)
- Inspired by [Kamil Myśliwiec](https://kamilmysliwiec.com/)'s work

## 👤 Author

**Marcos Vinicius Corsi**

- GitHub: [@marcosvcorsi](https://github.com/marcosvcorsi)

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=marcosvcorsi/nestjs-tdd&type=Date)](https://star-history.com/#marcosvcorsi/nestjs-tdd&Date)
