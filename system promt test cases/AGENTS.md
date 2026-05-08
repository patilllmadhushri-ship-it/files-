# E-Commerce REST API Project

## Tech Stack
- Backend: Node.js + Express
- Database: PostgreSQL with Prisma ORM
- Language: TypeScript (strict mode)
- Authentication: JWT tokens
- Testing: Jest

## Project Structure
```
src/
├── routes/      # API endpoints
├── models/      # Database models
├── services/    # Business logic
├── middleware/  # Express middleware
└── utils/       # Helper functions
```

## Coding Conventions
- Use TypeScript strict mode
- No 'any' type allowed
- All async functions must handle errors
- API responses: { success: boolean, data: any, error?: string }
- All routes require authentication except /auth/*

## Current Sprint
- Implementing order management system
- Adding Stripe payment integration
- Refactoring auth middleware
