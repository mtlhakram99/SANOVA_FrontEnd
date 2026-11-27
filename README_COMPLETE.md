# Sanova Collection - Complete E-Commerce Platform

A full-stack e-commerce platform built with **Angular 21** (frontend) and **.NET 8** (backend) for selling hand-stitched ladies' articles from Pakistan.

## Project Structure

```
├── SanovaCollection_Frontend/     # Angular 21 standalone app
│   ├── src/
│   │   ├── app/
│   │   │   ├── sanova/           # Main app feature modules
│   │   │   │   ├── models/       # Data models/interfaces
│   │   │   │   ├── services/     # Business logic services
│   │   │   │   ├── screens/      # Route components (all pages)
│   │   │   │   │   ├── admin/    # Admin screens
│   │   │   │   │   └── *.component.{ts,html,scss}
│   │   │   ├── shared/           # Shared UI components
│   │   │   │   ├── components/   # Navbar, Footer, CartDrawer
│   │   │   │   └── pipes/        # Custom pipes
│   │   │   ├── app.routes.ts     # Route configuration
│   │   │   ├── app.config.ts     # App providers
│   │   │   └── app.ts            # Root component
│   │   └── environments/         # API config
│   ├── angular.json
│   └── package.json
│
└── SanovaCollection_Backend/      # .NET 8 Web API
    ├── SanovaCollection_Backend/
    │   ├── Models/Entities/       # Database entities
    │   ├── DTOs/                  # API request/response DTOs
    │   ├── Services/              # Business logic
    │   ├── Controllers/           # API endpoints
    │   │   ├── Public/            # Customer endpoints
    │   │   └── Admin/             # Admin endpoints
    │   ├── Data/                  # DbContext
    │   ├── Program.cs             # Configuration
    │   ├── appsettings.json       # Settings
    │   └── BACKEND_SETUP.md       # Backend guide
    └── SanovaCollection_Backend.sln
```

## Quick Start

### Prerequisites
- Node.js 18+ (for frontend)
- .NET 8 SDK (for backend)
- SQL Server (LocalDB or full version)
- npm or yarn

### Frontend Setup

```bash
# Navigate to frontend directory
cd SanovaCollection_Frontend

# Install dependencies
npm install

# Start development server
npm start

# The app will be available at http://localhost:4200
```

### Backend Setup

```bash
# Navigate to backend directory
cd SanovaCollection_Backend/SanovaCollection_Backend

# Create database migrations
dotnet ef migrations add Initial

# Apply migrations to database
dotnet ef database update

# Run the backend
dotnet run

# API will be available at https://localhost:5001
# Swagger UI: https://localhost:5001/swagger
```

## Features

### Customer Features
- ✅ Browse product collection
- ✅ View product details
- ✅ Add to cart (cart drawer)
- ✅ Proceed to checkout
- ✅ Apply promo codes
- ✅ Create orders with delivery details
- ✅ Track orders by order number
- ✅ View order confirmation

### Admin Features
- ✅ Admin login with JWT authentication
- ✅ Dashboard with key metrics
- ✅ Product management (Create, Read, Update, Delete)
- ✅ Order management (View, Update status)
- ✅ Delivery zone configuration
- ✅ Promo code management
- ✅ Site settings (homepage copy, contact info, etc.)

## API Documentation

All API endpoints are documented in [API_TESTS.http](./SanovaCollection_Backend/SanovaCollection_Backend/API_TESTS.http) with example requests.

### Base URLs
- **Development:** 
  - Frontend: `http://localhost:4200`
  - Backend: `https://localhost:5001/api`

### Public Endpoints (No Auth Required)
- `GET /products` - Get all products
- `GET /products/{slug}` - Get product details
- `POST /orders` - Create order
- `GET /orders/{orderNumber}` - Get order details
- `GET /orders/track/{orderNumber}` - Track order

### Admin Endpoints (JWT Required)
- `POST /admin/auth/login` - Admin login
- `GET /admin/products` - List products
- `POST /admin/products` - Create product
- `PUT /admin/products/{id}` - Update product
- `DELETE /admin/products/{id}` - Delete product
- `GET /admin/orders` - List orders
- `PUT /admin/orders/{id}/status` - Update order status
- `GET /admin/delivery-zones` - List delivery zones
- `POST /admin/delivery-zones` - Create delivery zone
- `GET /admin/promos` - List promo codes
- `POST /admin/promos` - Create promo code
- `GET /admin/settings` - Get site settings
- `PUT /admin/settings` - Update site settings
- `GET /admin/dashboard/stats` - Dashboard statistics

## Technology Stack

### Frontend
- **Framework:** Angular 21 (Standalone Components)
- **Language:** TypeScript
- **Styling:** SCSS
- **HTTP:** HttpClient
- **State Management:** Angular Signals
- **Routing:** Angular Router (standalone)

### Backend
- **Framework:** ASP.NET Core 8
- **Language:** C#
- **Database:** SQL Server with Entity Framework Core
- **Authentication:** JWT (JSON Web Tokens)
- **Security:** BCrypt for password hashing
- **API Documentation:** Swagger/OpenAPI

### Database Entities
- `Product` - Product catalog
- `Order` - Customer orders
- `OrderItem` - Order line items
- `AdminUser` - Admin accounts
- `DeliveryZone` - Delivery area configuration
- `PromoCode` - Promotional codes
- `SiteSettings` - Site configuration

## Configuration

### Frontend Environment (`src/environments/environment.ts`)
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:5000/api',
};
```

### Backend Configuration (`appsettings.json`)
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(local);Database=SanovaCollection;Trusted_Connection=true;Encrypt=false;"
  },
  "JwtSettings": {
    "Key": "your-super-secret-key-...",
    "Issuer": "SanovaCollection",
    "Audience": "SanovaCollection"
  }
}
```

## Development Workflow

### Making Changes
1. **Frontend:** Changes in `src/app` automatically trigger hot reload
2. **Backend:** Changes require stopping and restarting `dotnet run`

### Testing API Endpoints
- Use the `.http` files in VS Code with REST Client extension
- Or use Swagger UI at `https://localhost:5001/swagger`
- Or use Postman/Insomnia

### Building for Production

**Frontend:**
```bash
npm run build
```

**Backend:**
```bash
dotnet publish -c Release -o ./publish
```

## Database Migrations

### Create a New Migration
```bash
dotnet ef migrations add MigrationName
```

### Apply Migrations
```bash
dotnet ef database update
```

### Remove Last Migration
```bash
dotnet ef migrations remove
```

## Security Notes

⚠️ **Important for Production:**
1. Change JWT secret key in appsettings.json
2. Update database connection string
3. Enable HTTPS in production
4. Implement rate limiting
5. Add input validation and sanitization
6. Configure CORS properly (currently allows all origins)
7. Add admin user seed data or secure registration
8. Enable SSL certificate verification

## Troubleshooting

### Frontend Issues
- Port 4200 already in use: `ng serve --port 4201`
- Module not found: `npm install`
- Compile errors: `npm run lint` and fix issues

### Backend Issues
- Database connection failed: Check SQL Server is running and connection string
- JWT token invalid: Verify secret key matches between login and protected endpoints
- CORS error: Check frontend URL is allowed in CORS policy

### API Connection Issues
- Frontend can't reach backend: Check both are running and URLs match environment config
- SSL certificate warning (localhost): This is expected for development

## Contributing Guidelines

1. Follow Angular style guide for frontend
2. Follow C# conventions for backend
3. Create feature branches for new features
4. Write meaningful commit messages
5. Test thoroughly before submitting

## License

Private Project - Sanova Collection

## Support

For issues or questions, please check:
- [Backend Setup Guide](./SanovaCollection_Backend/SanovaCollection_Backend/BACKEND_SETUP.md)
- [API Test Examples](./SanovaCollection_Backend/SanovaCollection_Backend/API_TESTS.http)
- Backend Swagger UI: `https://localhost:5001/swagger`
