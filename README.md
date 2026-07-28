# My Press Backend

My Press Backend is a TypeScript-based REST API for a premium content platform. It supports user authentication, profile management, posts, comments, and Stripe-powered subscription flows for premium access.

## Features

- User registration and login
- JWT-based authentication with access and refresh tokens
- Role-based authorization for users, authors, and admins
- Post management with featured, premium, and stats support
- Comment creation, updates, moderation, and retrieval
- Premium content access control
- Stripe checkout session creation and webhook handling
- Prisma ORM with PostgreSQL

## Tech Stack

- Node.js + Express
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT + bcryptjs
- Stripe
- Cookie-based auth support

## Project Structure

- src/app.ts - Express app setup and route registration
- src/modules - Feature modules for auth, users, posts, comments, premium, and subscriptions
- prisma/schema - Prisma schema files and enums
- src/lib - Prisma and Stripe clients
- src/middlewares - Auth, error handling, and premium access guards

## Prerequisites

Before you begin, make sure you have:

- Node.js 18+ installed
- npm or pnpm installed
- PostgreSQL running locally or remotely
- A Stripe account for subscription testing

## Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
```

3. Create a .env file in the project root with the following variables:

```env
PORT=5000
DATABASE_URL=postgresql://<user>:<password>@<host>:<port>/<database>?schema=public
APP_URL=http://localhost:5000
BCRYPT_SALT_ROUNDS=10
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
STRIPE_PRODUCT_PRICE_ID=your_stripe_price_id
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_webhook_secret
```

## Database Setup

Generate Prisma client and apply migrations:

```bash
npx prisma generate
npx prisma migrate dev
```

If you prefer to push the schema directly without migrations:

```bash
npx prisma db push
```

## Running the Server

Start the development server:

```bash
npm run dev
```

The server will run on the port defined in your .env file (default: 5000).

## Building for Production

```bash
npm run build
npm start
```

## Stripe Webhook Setup

To test Stripe webhooks locally, run:

```bash
npm run stripe:webhook
```

This forwards webhook events to the local endpoint:

```text
http://localhost:5000/api/subscription/webhook
```

## API Endpoints

### Authentication

- POST /api/auth/login
- POST /api/auth/refresh-token

### Users

- POST /api/users/register
- GET /api/users/me
- PUT /api/users/my-profile

### Posts

- POST /api/posts
- GET /api/posts
- GET /api/posts/my-posts
- GET /api/posts/stats
- GET /api/posts/:postId
- PATCH /api/posts/:postId
- DELETE /api/posts/:postId

### Comments

- POST /api/comments
- GET /api/comments/:postId
- GET /api/comments/author/:authorId
- PATCH /api/comments/:commentId
- DELETE /api/comments/:commentId
- PUT /api/comments/:commentId/moderate

### Subscription

- POST /api/subscription/checkout
- POST /api/subscription/webhook
- GET /api/subscription/status

### Premium Content

- GET /api/premium

## Authentication Notes

Most protected routes expect either:

- a JWT in the Authorization header as a Bearer token, or
- an accessToken cookie

## License

This project is licensed under ISC.
