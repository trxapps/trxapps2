# TRX Online Store — Project Draft

**Repository:** `trxapps/trxapps2`  
**Status:** Draft  
**Platform:** Web Online Store  
**Backend:** Supabase  
**Database Prefix:** `trx_`

---

## 1. Project Overview

TRX Online Store is a single-store e-commerce platform designed to provide customers with a simple and seamless shopping experience.

The application uses Supabase as its backend and database, with two primary tables:

- `trx_products` — Product catalog.
- `trx_orders` — Customer orders and order management.

The architecture should prioritize simplicity, reliability, security, and maintainability.

## 2. Database Architecture

### 2.1 `trx_products`

Purpose: Store product catalog information.

Proposed fields:

| Field | Description |
|---|---|
| id | Product identifier |
| item_group_id | Product grouping identifier |
| product_type | Product category |
| title | Product name |
| description | Product description |
| brand | Product brand |
| color | Product color |
| size | Product variant |
| image_link | Main product image |
| additional_image_links | Additional images |
| price | Regular price |
| sale_price | Discounted price |
| currency | Currency (MYR) |
| availability | Stock availability |
| condition | Product condition |
| link | Product URL |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |
| custom_data | Additional metadata |

The schema should remain compatible with the existing TRX product catalog and Meta Commerce feed.

### 2.2 `trx_orders`

Purpose: Store customer orders and transaction information.

Proposed fields:

| Field | Description |
|---|---|
| id | Order identifier |
| order_number | Human-readable order number |
| customer_name | Customer name |
| customer_phone | Customer phone |
| customer_email | Customer email (optional) |
| shipping_address | Delivery address |
| subtotal | Products subtotal |
| shipping_fee | Shipping cost |
| discount_amount | Discount amount |
| total_amount | Final order amount |
| currency | Transaction currency |
| payment_method | Selected payment method |
| payment_status | Payment status |
| fulfillment_method | Shipping or store pickup |
| order_status | Order processing status |
| notes | Additional order notes |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

**Important:** Order items and product prices should be preserved as an immutable order snapshot. The final implementation must determine whether to store order items as JSONB in `trx_orders` or use a separate detail table in a later approved design.

## 3. Core Features

### Customer Storefront
- Home page
- Product catalog
- Product details
- Product search
- Shopping cart
- Checkout
- Order confirmation
- Order tracking
- Customer profile

### Product Management
- Retrieve products from `trx_products`.
- Group product variants using `item_group_id`.
- Filter products by `product_type`.
- Display product images and prices.
- Support sale prices.

### Order Management
- Create customer orders.
- Calculate totals on the backend.
- Support shipping and store pickup.
- Record payment method.
- Track order status.
- Maintain order history.

## 4. Payment and Fulfillment Flow

The checkout process should separate payment selection from fulfillment selection.

Proposed flow:

1. Customer reviews cart.
2. Customer enters checkout information.
3. Customer selects payment method.
4. Customer selects fulfillment method.
5. Backend validates product prices and order totals.
6. Order is created.
7. Customer receives order confirmation.

Payment and fulfillment options must be configurable without unnecessarily complicating the database.

## 5. Technical Architecture

Proposed frontend:
- React
- Vite
- TypeScript
- Tailwind CSS
- Lucide Icons

Backend:
- Supabase PostgreSQL
- Supabase Edge Functions
- Supabase Row Level Security

Architecture principles:
- Backend-authoritative order calculations.
- No trusted client-side pricing.
- Secure customer data access.
- Reusable UI components.
- Mobile-first responsive interface.
- Clear separation between frontend and backend.

## 6. Security Requirements

- Enable appropriate RLS policies.
- Never expose Supabase service-role credentials.
- Validate all order inputs on the backend.
- Prevent unauthorized access to customer orders.
- Validate product availability and prices before checkout.
- Protect order creation against duplicate submissions.

## 7. Implementation Roadmap

### Phase 1 — Repository & Requirements Audit
- Inspect repository configuration.
- Confirm project architecture.
- Review actual Supabase schema.
- Validate existing product data.
- Finalize order data structure.

### Phase 2 — Database Integration
- Connect `trx_products`.
- Connect `trx_orders`.
- Validate relationships and constraints.
- Review RLS policies.
- Implement backend order validation.

### Phase 3 — Frontend Foundation
- Set up React and Vite.
- Establish design system.
- Create reusable components.
- Implement application routing.

### Phase 4 — Storefront
- Home page.
- Product catalog.
- Product details.
- Search and filtering.
- Shopping cart.

### Phase 5 — Checkout & Orders
- Checkout workflow.
- Payment selection.
- Fulfillment selection.
- Order creation.
- Order history and tracking.

### Phase 6 — Testing & Production Readiness
- Functional testing.
- Database integration testing.
- Security validation.
- Mobile responsiveness.
- Build and CI validation.
- Production readiness report.

Deployment requires separate approval.

## 8. Development Rules

1. Do not modify production database without explicit approval.
2. Do not deploy without explicit approval.
3. Do not modify `main` without approval.
4. Audit existing resources before implementing new ones.
5. Preserve existing product data.
6. Avoid unnecessary tables and infrastructure.
7. Prefer simple, maintainable solutions.
8. Validate each implementation phase before proceeding.

## 9. Initial Scope

The initial database scope is limited to:

- `trx_products`
- `trx_orders`

Any additional tables, RPC functions, or Edge Functions must be justified by actual application requirements and reviewed before implementation.

---

**Document Status:** Draft — Pending Review  
**Next Step:** Repository baseline audit and Supabase schema alignment.
