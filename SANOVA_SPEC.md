# Sanova — Full-Stack Clothing E-Commerce: Complete Project Specification

## Project Overview

**Sanova** is a Pakistani ladies' clothing e-commerce platform selling hand-stitched, small-batch suits (lawn, chiffon, organza). Daily drops, limited quantities, premium artisan aesthetic.

- **Frontend:** Angular (already bootstrapped)
- **Backend:** ASP.NET Core Web API (already bootstrapped)
- **Database:** SQL Server Express
- **Connection String:**
  ```
  Data Source=localhost\SQLEXPRESS;Initial Catalog=SanovaDB;Integrated Security=True;
  Encrypt=True;TrustServerCertificate=True;MultipleActiveResultSets=True
  ```
  > Change `Initial Catalog` from `master` to `SanovaDB` — never use master as app DB.

---

## 1. Design System (Match Exactly from Screenshots)

### Colors
```css
--cream:        #F5F0E8;   /* page background */
--cream-dark:   #EDE7DC;   /* card/section alt background */
--ink:          #1A1714;   /* primary text, nav, headings */
--ink-muted:    #6B6560;   /* secondary text, labels */
--terracotta:   #B85C38;   /* accent — italic hero word, sale badges, links */
--warm-taupe:   #9E8E7E;   /* borders, dividers, muted CTAs */
--btn-dark:     #1A1714;   /* primary button fill */
--btn-text:     #F5F0E8;   /* primary button label */
--sold-out:     #8A8480;   /* sold-out button */
--white:        #FFFFFF;
```

### Typography
```css
/* Display / Headings: Cormorant Garamond (serif, editorial) */
/* Body / UI: Jost or DM Sans (geometric, light-weight sans) */
/* Accent italic (Pakistan word): Cormorant Garamond Italic */

font-family-display: 'Cormorant Garamond', Georgia, serif;
font-family-body:    'Jost', 'DM Sans', system-ui, sans-serif;

/* Scale */
--text-xs:   0.75rem;   /* tags, badges */
--text-sm:   0.85rem;   /* nav, labels, captions */
--text-base: 1rem;      /* body */
--text-lg:   1.125rem;  /* product titles */
--text-xl:   1.5rem;    /* section headings */
--text-2xl:  2.25rem;   /* page headings */
--text-hero: clamp(2.5rem, 6vw, 4.5rem);  /* hero headline */

letter-spacing-wide: 0.12em;  /* nav items — uppercase tracking */
```

### Spacing & Layout
- Max content width: `1280px`, centered, `padding: 0 24px`
- Nav height: `56px`
- Section vertical padding: `80px` desktop, `48px` mobile
- Product grid: `3 columns` desktop → `2 columns` tablet → `1 column` mobile
- Border radius: `0` (zero — flat, editorial aesthetic)
- Transitions: `all 0.2s ease`

### Import fonts in Angular `index.html`
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,400;1,500&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
```

---

## 2. Database Schema (SQL Server)

Run this full script to create `SanovaDB`:

```sql
-- ================================================
-- SANOVA DATABASE SCHEMA
-- ================================================

CREATE DATABASE SanovaDB;
GO
USE SanovaDB;
GO

-- ── SETTINGS (dynamic site-wide config) ──────────
CREATE TABLE SiteSettings (
    Id              INT PRIMARY KEY IDENTITY,
    SettingKey      NVARCHAR(100) NOT NULL UNIQUE,  -- e.g. 'footer_tagline'
    SettingValue    NVARCHAR(MAX),
    UpdatedAt       DATETIME2 DEFAULT GETDATE()
);

-- Seed defaults
INSERT INTO SiteSettings (SettingKey, SettingValue) VALUES
('footer_tagline',      'Hand-stitched ladies'' wear from Pakistan. New articles released daily — crafted with care, made for every occasion.'),
('footer_shop_links',   '[{"label":"New Arrivals","url":"/new-arrivals"},{"label":"Stitched Suits","url":"/collection"},{"label":"Formals","url":"/collection?type=formal"}]'),
('footer_help_links',   '[{"label":"About Sanova","url":"/about"},{"label":"Contact","url":"/contact"},{"label":"Shipping across Pakistan","url":"/shipping"}]'),
('free_shipping_threshold', '5000'),
('hero_badge',          'NEW DROP · TODAY'),
('hero_headline_plain', 'Stitched in'),
('hero_headline_accent','Pakistan,'),
('hero_headline_suffix','worn with grace.'),
('hero_subtext',        'Sanova releases a small batch of hand-stitched ladies'' articles each day. Lawn, chiffon, organza — finished by artisans, ready to wear.'),
('cash_on_delivery_enabled', 'true'),
('announcement_bar',    'FREE SHIPPING OVER RS 5,000   ·   CASH ON DELIVERY'),
('contact_email',       'hello@sanova.pk'),
('contact_phone',       '+92-300-0000000'),
('instagram_url',       ''),
('facebook_url',        '');

-- ── ADMINS ────────────────────────────────────────
CREATE TABLE Admins (
    Id              INT PRIMARY KEY IDENTITY,
    FullName        NVARCHAR(100) NOT NULL,
    Email           NVARCHAR(150) NOT NULL UNIQUE,
    PasswordHash    NVARCHAR(256) NOT NULL,   -- BCrypt hash
    Role            NVARCHAR(50) NOT NULL DEFAULT 'Admin',  -- 'SuperAdmin' | 'Admin'
    IsActive        BIT NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2 DEFAULT GETDATE(),
    LastLoginAt     DATETIME2
);

-- ── CATEGORIES ───────────────────────────────────
CREATE TABLE Categories (
    Id          INT PRIMARY KEY IDENTITY,
    Name        NVARCHAR(100) NOT NULL,       -- e.g. 'Lawn', 'Chiffon', 'Formal'
    Slug        NVARCHAR(100) NOT NULL UNIQUE,
    SortOrder   INT DEFAULT 0,
    IsActive    BIT DEFAULT 1
);

INSERT INTO Categories (Name, Slug, SortOrder) VALUES
('Lawn',      'lawn',     1),
('Chiffon',   'chiffon',  2),
('Organza',   'organza',  3),
('Formal',    'formal',   4),
('Casual',    'casual',   5);

-- ── DELIVERY CHARGES (zone-based) ────────────────
CREATE TABLE DeliveryZones (
    Id              INT PRIMARY KEY IDENTITY,
    ZoneName        NVARCHAR(100) NOT NULL,  -- 'Within City', 'Across Pakistan', 'AJK/FATA'
    Charge          DECIMAL(10,2) NOT NULL,
    EstimatedDays   NVARCHAR(50),            -- '2-3 working days'
    IsActive        BIT DEFAULT 1
);

INSERT INTO DeliveryZones (ZoneName, Charge, EstimatedDays) VALUES
('Within City (Same Day)',  150.00, '1 working day'),
('Across Pakistan',         250.00, '3-5 working days'),
('AJK / Remote Areas',      350.00, '5-7 working days');

-- ── PRODUCTS ─────────────────────────────────────
CREATE TABLE Products (
    Id              INT PRIMARY KEY IDENTITY,
    Name            NVARCHAR(200) NOT NULL,
    Slug            NVARCHAR(200) NOT NULL UNIQUE,
    Description     NVARCHAR(MAX),
    CategoryId      INT REFERENCES Categories(Id),
    BasePrice       DECIMAL(10,2) NOT NULL,
    IsOnSale        BIT NOT NULL DEFAULT 0,
    SaleDiscountPct INT,                     -- e.g. 20 = 20% off
    SalePrice       AS (CASE WHEN IsOnSale = 1
                        THEN BasePrice - (BasePrice * SaleDiscountPct / 100.0)
                        ELSE BasePrice END) PERSISTED,
    IsFeatured      BIT DEFAULT 0,           -- show in hero / new arrivals
    IsActive        BIT DEFAULT 1,
    IsArchived      BIT DEFAULT 0,
    SortOrder       INT DEFAULT 0,
    Occasion        NVARCHAR(100),           -- 'Wedding', 'Casual', 'Eid', 'Mehndi'
    FabricDetail    NVARCHAR(200),           -- 'Pure Chiffon with Silk Lining'
    CareInstructions NVARCHAR(500),
    CreatedAt       DATETIME2 DEFAULT GETDATE(),
    UpdatedAt       DATETIME2 DEFAULT GETDATE()
);

-- ── PRODUCT COLORS ───────────────────────────────
-- Each color variant of a product is its own inventory unit
CREATE TABLE ProductColors (
    Id          INT PRIMARY KEY IDENTITY,
    ProductId   INT NOT NULL REFERENCES Products(Id) ON DELETE CASCADE,
    ColorName   NVARCHAR(50) NOT NULL,       -- 'Deep Maroon', 'Ivory White'
    ColorHex    NVARCHAR(7),                 -- '#6B1B2E' — for swatch display
    SortOrder   INT DEFAULT 0,
    UNIQUE (ProductId, ColorName)
);

-- ── PRODUCT SIZES ────────────────────────────────
CREATE TABLE ProductSizes (
    Id      INT PRIMARY KEY IDENTITY,
    Label   NVARCHAR(10) NOT NULL UNIQUE   -- 'XS','S','M','L','XL','XXL','Free Size'
);

INSERT INTO ProductSizes (Label) VALUES ('XS'),('S'),('M'),('L'),('XL'),('XXL'),('Free Size');

-- ── PRODUCT VARIANTS (Color × Size = SKU) ────────
CREATE TABLE ProductVariants (
    Id              INT PRIMARY KEY IDENTITY,
    ProductId       INT NOT NULL REFERENCES Products(Id) ON DELETE CASCADE,
    ColorId         INT NOT NULL REFERENCES ProductColors(Id),
    SizeId          INT NOT NULL REFERENCES ProductSizes(Id),
    StockQty        INT NOT NULL DEFAULT 0,
    SKU             NVARCHAR(100) UNIQUE,    -- auto-gen: PROD-{ProductId}-{Color}-{Size}
    UNIQUE (ProductId, ColorId, SizeId)
);

-- ── PRODUCT IMAGES ───────────────────────────────
CREATE TABLE ProductImages (
    Id          INT PRIMARY KEY IDENTITY,
    ProductId   INT NOT NULL REFERENCES Products(Id) ON DELETE CASCADE,
    ColorId     INT REFERENCES ProductColors(Id),  -- NULL = general product image
    ImagePath   NVARCHAR(500) NOT NULL,     -- relative path: /uploads/products/...
    AltText     NVARCHAR(200),
    IsPrimary   BIT DEFAULT 0,             -- primary image per color
    SortOrder   INT DEFAULT 0
);

-- ── CUSTOMERS ────────────────────────────────────
-- Customers do NOT log in; identified by phone/email at checkout
CREATE TABLE Customers (
    Id          INT PRIMARY KEY IDENTITY,
    FullName    NVARCHAR(150) NOT NULL,
    Phone       NVARCHAR(20) NOT NULL,
    Email       NVARCHAR(150),
    City        NVARCHAR(100),
    Address     NVARCHAR(500),
    CreatedAt   DATETIME2 DEFAULT GETDATE()
);
CREATE UNIQUE INDEX UX_Customer_Phone ON Customers(Phone);

-- ── ORDERS ───────────────────────────────────────
CREATE TABLE Orders (
    Id                  INT PRIMARY KEY IDENTITY,
    OrderNumber         NVARCHAR(20) NOT NULL UNIQUE,  -- SAN-2026-00001
    CustomerId          INT REFERENCES Customers(Id),
    CustomerName        NVARCHAR(150) NOT NULL,    -- denormalized snapshot
    CustomerPhone       NVARCHAR(20) NOT NULL,
    CustomerEmail       NVARCHAR(150),
    ShippingAddress     NVARCHAR(500) NOT NULL,
    ShippingCity        NVARCHAR(100) NOT NULL,
    DeliveryZoneId      INT REFERENCES DeliveryZones(Id),
    DeliveryCharge      DECIMAL(10,2) NOT NULL DEFAULT 0,
    SubTotal            DECIMAL(10,2) NOT NULL,
    DiscountAmount      DECIMAL(10,2) DEFAULT 0,
    TotalAmount         DECIMAL(10,2) NOT NULL,    -- SubTotal - Discount + Delivery
    PaymentMethod       NVARCHAR(50) DEFAULT 'COD', -- 'COD' | 'Online'
    PaymentStatus       NVARCHAR(50) DEFAULT 'Pending', -- 'Pending'|'Paid'|'Refunded'
    OrderStatus         NVARCHAR(50) DEFAULT 'Pending',
    -- 'Pending'|'Confirmed'|'Processing'|'Shipped'|'Delivered'|'Cancelled'|'Returned'
    TrackingNumber      NVARCHAR(100),
    CourierName         NVARCHAR(100),
    AdminNote           NVARCHAR(500),
    CustomerNote        NVARCHAR(500),
    OrderedAt           DATETIME2 DEFAULT GETDATE(),
    UpdatedAt           DATETIME2 DEFAULT GETDATE(),
    ConfirmedAt         DATETIME2,
    ShippedAt           DATETIME2,
    DeliveredAt         DATETIME2
);

CREATE TABLE OrderItems (
    Id              INT PRIMARY KEY IDENTITY,
    OrderId         INT NOT NULL REFERENCES Orders(Id) ON DELETE CASCADE,
    ProductId       INT REFERENCES Products(Id),
    ProductVariantId INT REFERENCES ProductVariants(Id),
    ProductName     NVARCHAR(200) NOT NULL,  -- snapshot at order time
    ColorName       NVARCHAR(50),
    SizeName        NVARCHAR(10),
    Quantity        INT NOT NULL DEFAULT 1,
    UnitPrice       DECIMAL(10,2) NOT NULL,
    TotalPrice      AS (Quantity * UnitPrice) PERSISTED,
    ImagePath       NVARCHAR(500)           -- snapshot for order history display
);

-- ── ORDER STATUS LOG ─────────────────────────────
CREATE TABLE OrderStatusLogs (
    Id          INT PRIMARY KEY IDENTITY,
    OrderId     INT NOT NULL REFERENCES Orders(Id),
    OldStatus   NVARCHAR(50),
    NewStatus   NVARCHAR(50) NOT NULL,
    ChangedBy   NVARCHAR(100),             -- admin email or 'System'
    Note        NVARCHAR(300),
    ChangedAt   DATETIME2 DEFAULT GETDATE()
);

-- ── PROMO CODES ──────────────────────────────────
CREATE TABLE PromoCodes (
    Id              INT PRIMARY KEY IDENTITY,
    Code            NVARCHAR(50) NOT NULL UNIQUE,
    DiscountType    NVARCHAR(20) NOT NULL,  -- 'Percentage' | 'Fixed'
    DiscountValue   DECIMAL(10,2) NOT NULL,
    MinOrderValue   DECIMAL(10,2) DEFAULT 0,
    MaxUses         INT,                    -- NULL = unlimited
    UsedCount       INT DEFAULT 0,
    ValidFrom       DATETIME2,
    ValidUntil      DATETIME2,
    IsActive        BIT DEFAULT 1,
    CreatedAt       DATETIME2 DEFAULT GETDATE()
);

-- ── INDEXES ──────────────────────────────────────
CREATE INDEX IX_Products_CategoryId    ON Products(CategoryId);
CREATE INDEX IX_Products_IsActive      ON Products(IsActive, IsArchived);
CREATE INDEX IX_ProductVariants_Product ON ProductVariants(ProductId);
CREATE INDEX IX_ProductImages_Product  ON ProductImages(ProductId, ColorId);
CREATE INDEX IX_Orders_Status          ON Orders(OrderStatus);
CREATE INDEX IX_Orders_CustomerId      ON Orders(CustomerId);
CREATE INDEX IX_Orders_OrderedAt       ON Orders(OrderedAt DESC);
```

---

## 3. .NET Backend — Project Structure

```
SanovaAPI/
├── Controllers/
│   ├── Auth/
│   │   └── AdminAuthController.cs
│   ├── Admin/
│   │   ├── ProductsAdminController.cs
│   │   ├── OrdersAdminController.cs
│   │   ├── DeliveryAdminController.cs
│   │   ├── SettingsAdminController.cs
│   │   └── DashboardController.cs
│   └── Public/
│       ├── ProductsController.cs
│       ├── OrdersController.cs
│       └── PromoController.cs
├── Models/
│   ├── Entities/          (EF Core entity classes — match schema above)
│   ├── DTOs/
│   │   ├── Admin/
│   │   └── Public/
│   └── ApiResponse.cs
├── Services/
│   ├── AuthService.cs
│   ├── ProductService.cs
│   ├── OrderService.cs
│   ├── FileUploadService.cs
│   └── SettingsService.cs
├── Data/
│   └── SanovaDbContext.cs
├── Helpers/
│   ├── SlugHelper.cs
│   └── OrderNumberHelper.cs
├── Middleware/
│   └── JwtMiddleware.cs
├── Uploads/               (served as static files)
│   └── products/
└── Program.cs
```

### Program.cs — Key Configuration
```csharp
// Required NuGet packages (install these):
// Microsoft.EntityFrameworkCore.SqlServer
// Microsoft.AspNetCore.Authentication.JwtBearer
// BCrypt.Net-Next
// Microsoft.AspNetCore.StaticFiles

builder.Services.AddDbContext<SanovaDbContext>(opt =>
    opt.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opt => {
        opt.TokenValidationParameters = new TokenValidationParameters {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
        };
    });

// Static file serving for uploads
app.UseStaticFiles(new StaticFileOptions {
    FileProvider = new PhysicalFileProvider(
        Path.Combine(builder.Environment.ContentRootPath, "Uploads")),
    RequestPath = "/uploads"
});

// CORS — allow Angular dev server
builder.Services.AddCors(o => o.AddPolicy("SanovaPolicy", b =>
    b.WithOrigins("http://localhost:4200", "https://yourdomain.com")
     .AllowAnyMethod().AllowAnyHeader()));
```

### appsettings.json additions
```json
{
  "ConnectionStrings": {
    "Default": "Data Source=localhost\\SQLEXPRESS;Initial Catalog=SanovaDB;Integrated Security=True;Encrypt=True;TrustServerCertificate=True;MultipleActiveResultSets=True"
  },
  "Jwt": {
    "Key": "YOUR_SUPER_SECRET_KEY_MIN_32_CHARS_HERE",
    "Issuer": "SanovaAPI",
    "Audience": "SanovaApp",
    "ExpiryHours": 8
  },
  "FileUpload": {
    "MaxFileSizeMB": 5,
    "AllowedExtensions": [".jpg", ".jpeg", ".png", ".webp"]
  }
}
```

---

## 4. API Endpoints Reference

### Public (no auth)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | List active products (filter: `?category=&onSale=&search=`) |
| GET | `/api/products/{slug}` | Product detail with variants & images |
| GET | `/api/products/featured` | Featured/new arrivals for homepage |
| GET | `/api/settings/public` | Public site settings (hero text, footer, etc.) |
| GET | `/api/delivery-zones` | All active delivery zones & charges |
| POST | `/api/promo/validate` | Validate promo code `{ code, orderTotal }` |
| POST | `/api/orders` | Place order (checkout) |
| GET | `/api/orders/{orderNumber}/track` | Customer order tracking by order number + phone |

### Admin (JWT required — `[Authorize]`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/admin/auth/login` | Admin login → JWT |
| POST | `/api/admin/auth/refresh` | Refresh token |
| GET | `/api/admin/dashboard` | Sales summary, order counts, top products |
| GET | `/api/admin/products` | All products (paginated, with archived) |
| POST | `/api/admin/products` | Create product |
| PUT | `/api/admin/products/{id}` | Update product |
| DELETE | `/api/admin/products/{id}` | Archive product (soft delete) |
| POST | `/api/admin/products/{id}/images` | Upload images (multipart/form-data) |
| DELETE | `/api/admin/products/images/{imageId}` | Delete image |
| PUT | `/api/admin/products/{id}/variants` | Update stock quantities |
| GET | `/api/admin/orders` | All orders (paginated, filterable) |
| GET | `/api/admin/orders/{id}` | Order detail |
| PUT | `/api/admin/orders/{id}/status` | Update order status |
| PUT | `/api/admin/orders/{id}/tracking` | Add tracking number |
| GET | `/api/admin/delivery-zones` | Manage delivery zones |
| POST | `/api/admin/delivery-zones` | Create zone |
| PUT | `/api/admin/delivery-zones/{id}` | Update zone |
| GET | `/api/admin/settings` | All settings |
| PUT | `/api/admin/settings` | Bulk update settings |
| GET | `/api/admin/promo-codes` | All promo codes |
| POST | `/api/admin/promo-codes` | Create promo code |
| PUT | `/api/admin/promo-codes/{id}` | Update / deactivate |

---

## 5. Angular Frontend — Project Structure

```
sanova-client/
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── services/
│   │   │   │   ├── product.service.ts
│   │   │   │   ├── order.service.ts
│   │   │   │   ├── cart.service.ts        ← LocalStorage-backed cart
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── settings.service.ts
│   │   │   │   └── delivery.service.ts
│   │   │   ├── guards/
│   │   │   │   └── admin-auth.guard.ts
│   │   │   ├── interceptors/
│   │   │   │   └── jwt.interceptor.ts
│   │   │   └── models/
│   │   │       ├── product.model.ts
│   │   │       ├── order.model.ts
│   │   │       ├── cart.model.ts
│   │   │       └── settings.model.ts
│   │   ├── shared/
│   │   │   ├── components/
│   │   │   │   ├── navbar/
│   │   │   │   ├── footer/
│   │   │   │   ├── product-card/
│   │   │   │   ├── cart-drawer/
│   │   │   │   ├── badge/
│   │   │   │   └── loader/
│   │   │   └── pipes/
│   │   │       └── pkr-currency.pipe.ts   ← formats as "Rs 4,500"
│   │   ├── public/                        ← customer-facing pages
│   │   │   ├── home/
│   │   │   ├── collection/
│   │   │   ├── product-detail/
│   │   │   ├── checkout/
│   │   │   ├── order-confirmation/
│   │   │   ├── order-tracking/
│   │   │   └── our-story/
│   │   └── admin/                         ← admin panel (lazy-loaded)
│   │       ├── login/
│   │       ├── dashboard/
│   │       ├── products/
│   │       │   ├── product-list/
│   │       │   └── product-form/
│   │       ├── orders/
│   │       │   ├── order-list/
│   │       │   └── order-detail/
│   │       ├── delivery/
│   │       ├── promos/
│   │       └── settings/
│   ├── assets/
│   │   └── images/
│   ├── styles/
│   │   ├── _variables.scss
│   │   ├── _typography.scss
│   │   ├── _layout.scss
│   │   └── styles.scss
│   └── environments/
│       ├── environment.ts         ← { apiUrl: 'http://localhost:5000' }
│       └── environment.prod.ts
```

### Cart Service — Key Behaviour
```typescript
// cart.service.ts
// Cart stored in localStorage under key 'sanova_cart'
// Cart item: { variantId, productId, productName, colorName, sizeName,
//              imageUrl, price, quantity, maxStock }
// Methods:
// addToCart(item): checks maxStock, increments if exists
// removeFromCart(variantId)
// updateQuantity(variantId, qty)
// clearCart()
// getCartCount(): Observable<number>
// getCartTotal(): number
```

### app-routing.module.ts
```typescript
const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'collection', component: CollectionComponent },
  { path: 'collection/:slug', component: ProductDetailComponent },
  { path: 'new-arrivals', component: CollectionComponent, data: { featured: true } },
  { path: 'checkout', component: CheckoutComponent },
  { path: 'order-confirmation/:orderNumber', component: OrderConfirmationComponent },
  { path: 'track-order', component: OrderTrackingComponent },
  { path: 'about', component: OurStoryComponent },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
    canActivate: [AdminAuthGuard]   // guard except /admin/login
  },
  { path: '**', redirectTo: '' }
];
```

---

## 6. Page-by-Page Specification

### 6.1 Homepage (`/`)

**Sections (in order):**

1. **Announcement Bar** — full-width strip, `background: var(--ink)`, white text, small caps.  
   Text from `SiteSettings['announcement_bar']`. Dismissible (session).

2. **Navbar** — sticky, `background: var(--cream)`, border-bottom `1px solid var(--warm-taupe)`.  
   Links: NEW ARRIVALS | COLLECTION | OUR STORY (left) · SANOVA logo (center) · cart icon with badge (right).  
   Mobile: hamburger menu slides in from left as drawer.

3. **Hero Section** — split layout (50/50 desktop, stacked mobile).  
   - Left: badge label (from settings), headline (serif display), body text, two CTAs.
   - Right: hero image (full-bleed on its half, no border-radius).
   - CTA 1: "SHOP THE DROP" → `/collection` (dark filled button).
   - CTA 2: "OUR STORY" → `/about` (text link, terracotta).
   - All copy comes from `SiteSettings` — dynamic, no hardcoding.

4. **Today's Collection** — `THE COLLECTION` eyebrow, heading "Today's stitched pieces", right-aligned subtext "A fresh edit, refreshed daily. Once they're gone, they're gone."
   - Product grid: 3 cols desktop, 2 tablet, 1 mobile.
   - Shows `IsFeatured = true` products, or latest 6 if none featured.
   - Each card: image (hover zoom effect via CSS), product name, price (show sale price + badge if on sale), "Sold Out" state if all variants at 0 stock.

5. **Our Story Strip** — editorial image (full-width, 40vh tall), no text overlay.

6. **Footer** — 3-column layout: brand block (logo + tagline from settings), SHOP links, HELP links.  
   All links and copy pulled from `SiteSettings`. Copyright line auto-updates year via Angular pipe.

---

### 6.2 Collection Page (`/collection`)

- Filter bar: **All** | **Lawn** | **Chiffon** | **Formal** | **Casual** | **On Sale**
- Search input (client-side filter on loaded products)
- Sort: Newest | Price Low→High | Price High→Low
- Product grid (same card as homepage)
- Pagination or infinite scroll (recommend: load 12, "Load More" button)
- Empty state: illustration + "Nothing here yet. Check back tomorrow."

---

### 6.3 Product Detail Page (`/collection/:slug`)

**Layout:** Left 55% image gallery | Right 45% product info (desktop). Stacked mobile.

**Image Gallery:**
- Thumbnail strip on left of main image (desktop) or bottom dots (mobile)
- Images change based on selected color
- Tap to zoom (lightbox on mobile)

**Product Info Panel:**
- Breadcrumb: `‹ COLLECTION`
- Brand: `SANOVA` (small caps, muted)
- Product name (large serif)
- Price: show original + sale price + badge if on sale
- Description paragraph
- **COLOR SELECTOR:** horizontal color swatches (colored circles with label below). Selecting a color updates gallery images.
- **SIZE SELECTOR:** buttons S / M / L etc. Greyed out + line-through if that color+size has 0 stock.
- Stock indicator: if `StockQty <= 3 && > 0` → show "Only {n} left!" in terracotta
- **ADD TO BAG** button: disabled if sold out (shows "SOLD OUT"), else dark filled.
- Quantity selector: +/− (max = StockQty for that variant)
- Trust signals below button (from settings): FREE SHIPPING ON ORDERS OVER RS 5,000 · CASH ON DELIVERY · HAND-STITCHED · SMALL BATCH
- Fabric detail, care instructions (expandable accordion)

**Cart Drawer (slide-in from right):**
- Triggered by "ADD TO BAG"
- Shows cart items with image, name, color, size, qty controls, remove button
- Subtotal
- Promo code input (validates against API)
- "PROCEED TO CHECKOUT" button
- "CONTINUE SHOPPING" text link

---

### 6.4 Checkout Page (`/checkout`)

**Step 1 — Order Summary (always visible on right / top on mobile):**
- List of cart items: thumbnail, name, color, size, qty, price
- Subtotal
- Promo code applied (if any) → discount line
- Delivery charge (updates when city selected)
- **Grand Total**

**Step 2 — Customer Details form:**
```
Full Name *
Phone Number * (Pakistani format: 03XX-XXXXXXX)
Email (optional)
City * (text input or dropdown of major cities)
Complete Address *
Delivery Zone * (dropdown → auto-populates delivery charge)
Order Note (optional)
```

**Step 3 — Payment:**
- Only COD for now (radio pre-selected, greyed-out "Online Payment — Coming Soon")

**Place Order button:**
- Validates all fields
- Checks stock once more (API call) — shows alert if item went out of stock
- On success → redirect to `/order-confirmation/{orderNumber}`

**Edge cases:**
- Cart empty → redirect to `/collection`
- Out-of-stock items in cart → highlight and prompt removal before checkout

---

### 6.5 Order Confirmation (`/order-confirmation/:orderNumber`)

- Large checkmark icon, "Thank you, {CustomerName}!"
- Order number displayed prominently
- Estimated delivery range
- Full order summary (items, quantities, prices, delivery charge, total)
- Delivery address confirmation
- "Our team will call to confirm your order."
- CTA: "CONTINUE SHOPPING" → `/collection`
- CTA: "TRACK YOUR ORDER" → `/track-order`

---

### 6.6 Order Tracking (`/track-order`)

Form: Order Number + Phone Number → fetch order status.

Display:
- Status stepper: Pending → Confirmed → Processing → Shipped → Delivered
- Courier name + tracking number (if available, with external link)
- Order items summary

---

## 7. Admin Panel Specification

### 7.1 Admin Login (`/admin/login`)

- Clean centered card, SANOVA logo, Email + Password fields
- "Remember me" checkbox (extends token expiry)
- Error: "Invalid credentials" (do not specify which field)
- On success → `/admin/dashboard`
- Route is publicly accessible; all other `/admin/*` routes require valid JWT

---

### 7.2 Dashboard (`/admin/dashboard`)

**Stats Cards (top row):**
- Today's Revenue | Today's Orders | This Month Revenue | Total Products

**Charts:**
- Line chart: Last 30 days orders & revenue
- Bar chart: Top 5 selling products (by quantity)

**Tables:**
- Recent Orders (last 10) with quick status badge
- Low Stock Alert: variants with `StockQty <= 3`

---

### 7.3 Product Form (`/admin/products/new` and `/admin/products/{id}/edit`)

This is the master form. Build as a multi-section single-page form (not a wizard):

**Section 1 — Basic Info**
```
Product Name *
Category * (dropdown)
Description (rich text or multi-line textarea)
Occasion (Casual / Wedding / Eid / Mehndi / Formal / Party)
Fabric Detail
Care Instructions
```

**Section 2 — Pricing & Sale**
```
Base Price (Rs) *
[Toggle] Put on Sale
  → if ON:
    Discount % (1–99) *
    Computed sale price shown live: "Sale price: Rs X,XXX"
```

**Section 3 — Colors & Images**
Dynamic: admin adds one or more colors.

For each color:
```
Color Name * (text: "Deep Maroon")
Color Hex (color picker: #6B1B2E)  
Upload Images * (multi-file; first image = primary)
  → drag-and-drop zone showing thumbnails
  → reorder by drag
  → mark one as primary (star icon)
  → delete individual images (X button)
[+ Add Another Color]
```

**Section 4 — Sizes & Stock**
For each color defined above, a grid appears:

| Size | Stock Qty |
|------|-----------|
| XS   | [input]   |
| S    | [input]   |
| M    | [input]   |
| L    | [input]   |
| XL   | [input]   |
| XXL  | [input]   |

Only show sizes that exist in `ProductSizes` table. Admin leaves unused sizes at 0.

**Section 5 — Visibility**
```
[Toggle] Active (visible to customers)
[Toggle] Featured (show on homepage)
Sort Order (number — lower = first)
```

**Submit buttons:**
- "SAVE DRAFT" → saves with `IsActive = false`
- "PUBLISH" → saves with `IsActive = true`

**Editing existing product:**
- All existing images shown with delete option per image
- New images can be added to any color
- Stock updates trigger inventory log (optional: `StockAuditLog` table)

---

### 7.4 Product List (`/admin/products`)

- Sortable table: Name, Category, Price, Sale, Colors, Stock (total), Active, Actions
- Filters: Category, Status (Active/Archived/Sale)
- Search by name
- Quick toggle: Active/Inactive toggle directly in row
- Quick sale toggle in row
- Actions: Edit | Archive | Duplicate
- Bulk actions: Archive selected | Put selected on Sale | Remove sale

---

### 7.5 Order Management (`/admin/orders`)

**List view:**
- Columns: Order #, Date, Customer, Items, Total, Status (colored badge), Payment, Actions
- Filters: Status | Date Range | Payment Method
- Search: by order number or customer phone
- Status badges colors:
  - Pending → amber
  - Confirmed → blue  
  - Processing → indigo
  - Shipped → purple
  - Delivered → green
  - Cancelled → red
  - Returned → orange

**Order Detail (`/admin/orders/{id}`):**
- Full customer details + shipping address
- Order items with images
- Status update dropdown + "Update Status" button → logs to `OrderStatusLogs`
- Tracking number + courier name inputs (appear when status = Shipped)
- Admin note field
- Status history timeline (from `OrderStatusLogs`)
- Print view option

---

### 7.6 Delivery Zones (`/admin/delivery`)

Simple table CRUD:
- Zone Name | Charge (Rs) | Estimated Days | Active
- Edit in-line or modal
- Reorder zones (drag or sort number)
- These zones populate the dropdown in checkout

---

### 7.7 Promo Codes (`/admin/promos`)

Create/list/deactivate promo codes:
- Code (auto-uppercase)
- Type: Percentage | Fixed Amount
- Value
- Min Order Value
- Max Uses (blank = unlimited)
- Valid From / Until
- Used Count (read-only)
- Active toggle

---

### 7.8 Site Settings (`/admin/settings`)

Key-value form grouped into sections:

**Homepage Content:**
- Announcement bar text
- Hero badge text
- Hero headline (plain word, accent word, suffix)
- Hero subtext

**Footer:**
- Footer tagline
- Shop links (JSON array editor — label + url pairs)
- Help links (JSON array editor)
- Social media URLs (Instagram, Facebook)

**Delivery & Policies:**
- Free shipping threshold (Rs)
- COD enabled toggle
- Contact email & phone

**Form:** big "SAVE ALL SETTINGS" button — PATCH to `/api/admin/settings`.  
No redeployment needed — API always reads from DB, Angular fetches on init.

---

## 8. Mobile Responsiveness Rules

Apply to **every** page:

```scss
/* Breakpoints */
$mobile:  480px;
$tablet:  768px;
$desktop: 1024px;

/* Navbar */
@media (max-width: 768px) {
  .nav-links { display: none; }
  .hamburger { display: block; }
  .nav-drawer { /* full-height slide-in */ }
}

/* Hero */
@media (max-width: 768px) {
  .hero { flex-direction: column; }
  .hero-image { width: 100%; height: 60vw; order: -1; }
  .hero-text { padding: 32px 20px; }
}

/* Product grid */
@media (max-width: 768px) { .product-grid { grid-template-columns: repeat(2, 1fr); gap: 12px; } }
@media (max-width: 480px) { .product-grid { grid-template-columns: 1fr; } }

/* Product detail */
@media (max-width: 768px) {
  .product-detail-layout { flex-direction: column; }
  .product-gallery { width: 100%; }
  .product-info { width: 100%; padding: 24px 20px; }
}

/* Admin sidebar collapses to bottom tab bar on mobile */
@media (max-width: 768px) {
  .admin-sidebar { display: none; }
  .admin-bottom-nav { display: flex; position: fixed; bottom: 0; width: 100%; }
}

/* Checkout: order summary moves to top on mobile */
@media (max-width: 768px) {
  .checkout-layout { flex-direction: column; }
  .order-summary { order: -1; }
}
```

**Touch targets:** All buttons and interactive elements minimum `44px × 44px` height.  
**Images:** Use `object-fit: cover` everywhere. Lazy-load all product images.  
**Forms:** Inputs `font-size: 16px` minimum (prevents iOS zoom on focus).

---

## 9. Edge Cases & Validation

### Inventory
- [ ] Adding to cart checks stock via variant → prevents over-ordering
- [ ] Checkout re-validates stock (race condition: another customer bought last item)
- [ ] If out-of-stock at checkout: show specific items, prompt to remove
- [ ] Admin stock updates immediately reflect on customer side

### Orders
- [ ] Order number generated server-side: `SAN-{YYYY}-{5-digit-padded-sequence}`
- [ ] Customer phone normalised (strip spaces/dashes) before saving
- [ ] Duplicate order protection: same phone + same cart within 2 minutes → warn admin
- [ ] Status can only move forward (no skipping Shipped → Pending)

### Images
- [ ] Max 5 MB per image, validated on client AND server
- [ ] Accepted types: .jpg, .jpeg, .png, .webp
- [ ] Auto-resize on upload (server-side): max 1200×1600px, thumbnail 400×533px
- [ ] Store relative path in DB, serve via `/uploads/products/`
- [ ] If image deleted and it was primary, auto-promote next image

### Checkout
- [ ] Empty cart → redirect
- [ ] Required fields validated before submit
- [ ] Phone format validation (Pakistan: starts with 03, 11 digits)
- [ ] Delivery charge = 0 if order total ≥ `free_shipping_threshold` setting
- [ ] Promo code: expired, max uses exceeded, below min order → clear error messages

### Admin
- [ ] JWT expiry: show "Session expired, please log in again" and redirect
- [ ] Product with active orders cannot be hard-deleted (only archived)
- [ ] Sale price always computed server-side — never trust client's computed price
- [ ] All money stored as DECIMAL(10,2) — no floating point

### SEO & Performance
- [ ] `<title>` and `<meta description>` set per page via Angular `Title` and `Meta` services
- [ ] Product slugs are URL-friendly (auto-generated from name, unique)
- [ ] `loading="lazy"` on all product images
- [ ] API responses include `Cache-Control: public, max-age=60` for public product list

---

## 10. Security Checklist

- [ ] Passwords hashed with BCrypt (cost factor 12)
- [ ] JWT secret ≥ 256-bit, stored in environment variable (not appsettings.json in production)
- [ ] All admin endpoints protected with `[Authorize]` attribute
- [ ] File upload validates MIME type server-side (not just extension)
- [ ] SQL injection: use EF Core parameterised queries — no raw string concatenation
- [ ] CORS restricted to known origins
- [ ] Rate limiting on login endpoint (max 5 attempts per minute per IP)
- [ ] Sensitive data not logged (passwords, card numbers)
- [ ] HTTPS enforced in production

---

## 11. File Upload — Implementation Notes

```csharp
// FileUploadService.cs
// Save path: /Uploads/products/{productId}/{colorId}/{guid}.{ext}
// Return relative URL: /uploads/products/{productId}/{colorId}/{guid}.{ext}
// Validate: extension whitelist, MIME type check, max size check
// Generate thumbnail: use SixLabors.ImageSharp (NuGet) — resize to 400px width
// Primary image filename convention: primary_{guid}.jpg
```

Angular upload component uses `FormData`, posts multipart to API.  
Show upload progress bar per file using `HttpClient` `reportProgress: true`.

---

## 12. Angular Shared Components — Key Notes

### `product-card` Component
```typescript
@Input() product: ProductSummary;
// Shows: image (primary image, first available color), name, price
// Sale badge: "20% OFF" in terracotta corner ribbon
// "SOLD OUT" overlay if all variants at 0 stock
// Hover: subtle image zoom (CSS transform scale 1.04)
// Click → navigate to /collection/:slug
```

### `cart-drawer` Component
- Global, lives in `AppComponent`, toggled via `CartService.drawerOpen$`
- Overlay backdrop (click to close)
- Slide in from right, `transition: transform 0.3s ease`

### `pkr-currency` Pipe
```typescript
// Usage: {{ product.price | pkrCurrency }}
// Output: "Rs 4,500" (space, comma-formatted)
transform(value: number): string {
  return 'Rs ' + value.toLocaleString('en-PK');
}
```

### Admin Layout
- Left sidebar (240px): logo, nav links (Dashboard, Products, Orders, Delivery, Promos, Settings, Logout)
- Top bar: "Hello, {adminName}" + logout
- Main content area scrollable
- Admin module lazy-loaded — not included in main bundle

---

## 13. Recommended npm Packages (Angular)

```bash
# Already have Angular — add these:
npm install @angular/cdk              # drag-and-drop for image reorder
npm install chart.js ng2-charts       # dashboard charts
npm install ngx-toastr                # toast notifications
npm install @ng-select/ng-select      # searchable dropdowns
npm install ngx-image-cropper         # optional: crop before upload
```

## Recommended NuGet Packages (.NET)

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package BCrypt.Net-Next
dotnet add package SixLabors.ImageSharp          # image resizing
dotnet add package SixLabors.ImageSharp.Web      # middleware
dotnet add package Swashbuckle.AspNetCore         # Swagger UI
```

---

## 14. Development Order (Suggested)

1. **DB** → Run schema script, verify tables
2. **API** → DbContext, entities, migrations, seed SuperAdmin
3. **API** → Auth endpoints + JWT
4. **API** → Public products + settings endpoints
5. **Angular** → Design system (variables, typography, base styles)
6. **Angular** → Shared components (navbar, footer, product-card, cart-drawer)
7. **Angular** → Homepage
8. **Angular** → Collection page + Product detail
9. **Angular** → Cart + Checkout + Confirmation
10. **API** → Order placement endpoint
11. **Angular** → Admin login + guard
12. **Angular** → Admin product form (most complex — do this fully)
13. **Angular** → Admin product list
14. **API** → Admin product CRUD + file upload
15. **Angular** → Admin order management
16. **Angular** → Admin settings page
17. **API** → Delivery zones CRUD
18. **Angular** → Delivery zones + Promos admin
19. **Cross-cutting** → Mobile responsiveness audit on all pages
20. **Cross-cutting** → Edge case testing (out-of-stock, promo, session expiry)

---

*Generated for Sanova project — Angular + .NET Core + SQL Server Express.*  
*Match the cream/ink/terracotta design system from screenshots exactly.*  
*All copy is dynamic via SiteSettings — no strings hardcoded in templates.*
