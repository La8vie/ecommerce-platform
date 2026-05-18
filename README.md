# E-Commerce Platform

A modern, full-stack e-commerce platform built with Next.js 14 and NestJS, featuring a 4-layer architecture, secure authentication, and comprehensive admin panel.

## Architecture

### Technology Stack

- **Frontend**: Next.js 14 (App Router), React Query, TailwindCSS, Zustand
- **Backend**: NestJS, TypeORM, PostgreSQL, Redis, Bull
- **Authentication**: JWT RS256, Passport.js, OAuth2 (Google, Facebook), 2FA TOTP
- **Payment**: Stripe, CinetPay, Orange Money, Wave
- **Infrastructure**: Docker Compose

### 4-Layer Architecture

1. **Client Layer**: Next.js 14 frontend with React Native mobile app support
2. **Security & API Layer**: Nginx/Kong API Gateway, JWT RS256, OAuth2
3. **Microservices Layer**: NestJS modular backend services
4. **Data Layer**: PostgreSQL 16, Redis caching, S3 storage, Bull queues

## Database Schema

The platform uses PostgreSQL with 11 normalized tables:

- **users** - User accounts with roles, 2FA, OAuth
- **addresses** - User shipping/billing addresses
- **brands** - Product brands
- **categories** - Hierarchical product categories
- **products** - Product catalog with SEO
- **product_variants** - SKU variants with pricing and stock
- **promotions** - Discount codes and campaigns
- **orders** - Order management with status tracking
- **order_items** - Order line items with snapshots
- **payments** - Payment transactions with multiple providers
- **reviews** - Product reviews with verification
- **inventory_logs** - Stock change tracking

## Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL 16+
- Redis 7+
- Docker and Docker Compose (optional)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd ecommerce-platform
```

2. **Backend Setup**
```bash
cd backend
npm install
cp .env.example .env
# Configure your environment variables
npm run migration:run
npm run start:dev
```

3. **Frontend Setup**
```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev
```

### Docker Setup (Recommended)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Environment Variables

#### Backend (.env)
```env
# Application
NODE_ENV=development
PORT=3001
API_PREFIX=api/v1

# Database
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=ecommerce

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=1h
JWT_REFRESH_EXPIRES_IN=7d
JWT_ISSUER=ecommerce
JWT_AUDIENCE=ecommerce-users

# OAuth2
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_CALLBACK_URL=http://localhost:3001/api/v1/auth/google/callback

FACEBOOK_APP_ID=your-facebook-app-id
FACEBOOK_APP_SECRET=your-facebook-app-secret
FACEBOOK_CALLBACK_URL=http://localhost:3001/api/v1/auth/facebook/callback

# Payment Providers
STRIPE_SECRET_KEY=your-stripe-secret-key
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret

CINETPAY_API_KEY=your-cinetpay-api-key
CINETPAY_SECRET_KEY=your-cinetpay-secret-key
CINETPAY_SITE_ID=your-cinetpay-site-id

ORANGE_MONEY_API_KEY=your-orange-money-api-key
ORANGE_MONEY_SECRET_KEY=your-orange-money-secret-key

WAVE_API_KEY=your-wave-api-key
WAVE_SECRET_KEY=your-wave-secret-key

# Email (Brevo/Sendinblue)
BREVO_API_KEY=your-brevo-api-key
BREVO_SENDER_EMAIL=noreply@yourdomain.com

# CORS
CORS_ORIGINS=http://localhost:3000,http://localhost:3001

# File Upload
MAX_FILE_SIZE=5242880
ALLOWED_FILE_TYPES=jpg,jpeg,png,webp

# S3 (optional)
S3_REGION=us-east-1
S3_BUCKET=your-bucket-name
S3_ACCESS_KEY_ID=your-access-key
S3_SECRET_ACCESS_KEY=your-secret-key
```

#### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1
```

## API Documentation

Once the backend is running, access Swagger documentation at:
```
http://localhost:3001/api/v1/docs
```

## Admin Panel

The admin panel includes 8 management modules:

1. **Dashboard** - Analytics and statistics
2. **Products** - Product catalog management
3. **Orders** - Order processing and tracking
4. **Users** - User management
5. **Promotions** - Discount campaigns
6. **Payments** - Payment transaction management
7. **Inventory** - Stock management and alerts
8. **Settings** - System configuration

## Security Features

- **JWT RS256** - Asymmetric token signing
- **OAuth2** - Social login (Google, Facebook)
- **2FA TOTP** - Two-factor authentication for admins
- **Rate Limiting** - API throttling
- **CORS** - Cross-origin resource sharing
- **Input Validation** - Class-validator DTOs
- **Password Hashing** - bcrypt with cost 12
- **Role-Based Access** - Granular permissions

## Development

### Backend Commands
```bash
# Development
npm run start:dev

# Build
npm run build

# Production
npm run start:prod

# Database migrations
npm run migration:generate -- -n MigrationName
npm run migration:run
npm run migration:revert

# Testing
npm run test
npm run test:e2e
```

### Frontend Commands
```bash
# Development
npm run dev

# Build
npm run build

# Production
npm run start

# Linting
npm run lint
```

## Project Structure

```
ecommerce-platform/
├── backend/
│   ├── src/
│   │   ├── modules/
│   │   │   ├── auth/          # Authentication module
│   │   │   ├── users/         # User management
│   │   │   ├── products/      # Product catalog
│   │   │   ├── orders/        # Order processing
│   │   │   ├── payments/      # Payment integration
│   │   │   ├── promotions/    # Discount campaigns
│   │   │   ├── reviews/       # Product reviews
│   │   │   ├── brands/        # Brand management
│   │   │   ├── categories/    # Category hierarchy
│   │   │   ├── inventory/     # Stock management
│   │   │   ├── notifications/ # Email/SMS notifications
│   │   │   └── admin/         # Admin dashboard
│   │   ├── common/            # Shared utilities
│   │   │   ├── decorators/
│   │   │   ├── guards/
│   │   │   └── filters/
│   │   ├── config/            # Configuration files
│   │   ├── entities/          # TypeORM entities
│   │   └── main.ts
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── app/               # Next.js App Router
│   │   ├── components/        # React components
│   │   ├── hooks/             # Custom hooks
│   │   ├── lib/               # Utilities
│   │   └── styles/            # Global styles
│   ├── .env.local.example
│   ├── package.json
│   └── tsconfig.json
├── docker-compose.yml
└── README.md
```

## License

MIT

## Support

For issues and questions, please open an issue on the repository.
