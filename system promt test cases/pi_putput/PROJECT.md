# E-Commerce REST API

## Tech Stack
- **Backend:** Node.js + Express
- **Database:** PostgreSQL with Prisma ORM
- **Language:** TypeScript (strict mode)
- **Authentication:** JWT tokens
- **Testing:** Jest

## Project Structure
```
src/
├── routes/      API endpoints
├── models/      Database models
├── services/    Business logic
├── middleware/  Express middleware
└── utils/       Helper functions
```

## API Response Format
```json
{
  "success": boolean,
  "data": any,
  "error?": string
}
```

## Authentication
- All routes require authentication except `/auth/*`
- JWT tokens used for session management

## Coding Conventions
- TypeScript strict mode enforced
- No `any` type allowed
- All async functions must handle errors

## Current Sprint (2026-05-07)
1. Implement order management system
2. Add Stripe payment integration
3. Refactor auth middleware
