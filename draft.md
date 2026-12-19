# TRX Online Store — Draft Specification

## 1. Project Overview

TRX Online Store adalah aplikasi toko online mobile-first dengan desain minimal, modern, dan terinspirasi Apple Store.

**Technology Stack**
- Frontend: React, Vite, TypeScript
- Styling: Tailwind CSS
- Icons: Lucide
- Backend: Supabase
- Product Catalog: Supabase Edge Function
- Orders: Supabase PostgreSQL
- Client Storage: Browser LocalStorage

## 2. Data Architecture

### 2.1 Product Catalog — Edge Function

Tidak menggunakan tabel database `trx_products`.

Sumber data produk menggunakan endpoint:

`https://axednjikcambzbkxyqpp.supabase.co/functions/v1/trx-products`

Frontend mengambil data JSON dari Edge Function. Respons berupa array produk dengan struktur tingkat produk dan `variants`.

#### Product response fields

| Field | Type | Description |
|---|---|---|
| item_group_id | string | Product grouping identifier |
| title | string | Product name |
| description | string | Product description; may contain HTML |
| availability | string | Product availability |
| condition | string | Product condition |
| sale_price_effective_date | string/null | Sale validity period |
| link | string/null | Product link |
| brand | string | Brand |
| product_type | string | Product category |
| google_product_category | string | Google category |
| fb_product_category | string/null | Facebook category |
| custom_label_0–4 | string/null | Custom labels |
| variants | array | Product variants |

#### Variant fields

| Field | Type | Description |
|---|---|---|
| id | string | Variant identifier |
| color | string | Product color |
| image_link | string | Main product image |
| additional_image_link | string[] | Additional images |
| size | string | Product size |
| price | number | Regular price |
| sale_price | number/null | Sale price |
| quantity_to_sell_on_facebook | number/null | Feed quantity field |

Integration rules:
- Group products by `item_group_id`.
- Render variants from the `variants` array.
- Use `variants.id` as the selected variant identifier.
- Use `image_link` and `additional_image_link` for product images.
- Apply `sale_price` only when a valid sale period applies.
- Handle loading, empty, malformed-response, and API-error states.
- Do not query or create a duplicate product catalog table in the frontend architecture.

### 2.2 Orders — Supabase Database

The order system uses the Supabase table `trx_orders`.

Proposed fields (subject to read-only verification of the actual schema):

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| order_number | text | Unique order number |
| customer_name | text | Customer name |
| customer_phone | text | Customer phone |
| customer_email | text/null | Customer email |
| shipping_address | jsonb | Delivery address |
| subtotal | numeric | Product subtotal |
| shipping_fee | numeric | Shipping cost |
| discount | numeric | Discount amount |
| total | numeric | Final order total |
| payment_method | text | Selected payment method |
| fulfillment_method | text | Delivery or collection method |
| payment_status | text | Payment status |
| order_status | text | Order status |
| notes | text/null | Customer notes |
| created_at | timestamptz | Creation timestamp |
| updated_at | timestamptz | Last update timestamp |

The final schema must be checked against the actual Supabase database before any migration or implementation. Do not assume these proposed columns already exist.

### 2.3 LocalStorage Architecture

The frontend uses exactly these three browser LocalStorage keys:

| LocalStorage Key | Purpose | Stored data |
|---|---|---|
| `trx_users` | Locally persisted customer profile/session state | Non-sensitive user profile and session reference |
| `trx_cart` | Shopping cart | Product group, selected variant, quantity, display snapshots |
| `trx_wishlist` | Customer wishlist | Saved product and variant identifiers |

#### `trx_users`

Purpose:
- Persist non-sensitive customer profile information needed by the UI.
- Retain a customer/session reference where applicable.
- Restore the customer-facing state after a page reload.

Security requirements:
- Never store plaintext passwords, access tokens, refresh tokens, or privileged Supabase credentials in this key.
- Do not treat the presence of this key as proof of authenticated identity.
- Validate stored data before use.
- Authentication and authorization must be verified by the backend.

#### `trx_cart`

Purpose:
- Persist the shopping cart across page reloads.
- Store selected product variants and quantities.
- Support quantity updates and item removal.

Suggested cart item fields:

| Field | Description |
|---|---|
| item_group_id | Product group identifier |
| variant_id | Selected variant ID |
| title | Product title snapshot for display |
| color | Selected color |
| size | Selected size |
| image_link | Product image |
| quantity | Selected quantity |
| price_snapshot | Display-only price snapshot |

Cart price snapshots are not authoritative. The backend must revalidate product/variant identity, availability, and current prices during checkout, then calculate the final total.

#### `trx_wishlist`

Purpose:
- Save products selected by the customer.
- Restore the wishlist after page reloads.
- Support adding and removing saved products.

Suggested wishlist item fields:

| Field | Description |
|---|---|
| item_group_id | Product group identifier |
| variant_id | Variant identifier; nullable if wishlist is product-level |
| added_at | Date added |

The frontend should resolve wishlist entries against the latest catalog returned by the Edge Function. Handle products or variants that are no longer available.

#### Storage rules

- Use the exact keys `trx_users`, `trx_cart`, and `trx_wishlist`.
- Do not create alternative duplicate keys for these features.
- Handle missing, invalid, or corrupted JSON safely.
- Persist changes whenever corresponding application state changes.
- LocalStorage is browser-specific and does not automatically synchronize across devices.
- Treat all LocalStorage content as untrusted client input.
- Consider a storage schema version and safe migration strategy inside each key's stored value, without changing the key names.

### 2.4 Data Resource Summary

| Resource | Storage/source | Decision |
|---|---|---|
| Product catalog | Supabase Edge Function | Use `trx-products`; no `trx_products` table |
| Orders | Supabase PostgreSQL | Use `trx_orders` |
| Customer UI/session state | LocalStorage | `trx_users` |
| Shopping cart | LocalStorage | `trx_cart` |
| Wishlist | LocalStorage | `trx_wishlist` |

## 3. Frontend Features

### Home
- Featured products
- Product categories
- Product catalog loaded from Edge Function

### Shop
- Product listing
- Category filtering
- Product search
- Product availability display

### Product Detail
- Product title and description
- Product image gallery
- Color and variant selection
- Regular and sale price
- Add to cart
- Add to wishlist

### Cart
- LocalStorage persistence using `trx_cart`
- Selected product variants
- Quantity management
- Subtotal display

### Checkout
- Customer information
- Shipping address
- Payment method
- Fulfillment method
- Backend price validation
- Order confirmation

### Orders
- Order history
- Order details
- Order status

### Wishlist
- LocalStorage persistence using `trx_wishlist`
- Add and remove saved products
- Resolve saved items against current catalog

### Profile
- Customer information
- Locally persisted UI state using `trx_users`

## 4. Cart and Order Integrity

- Cart stores selected `item_group_id`, variant ID, quantity, and display snapshots.
- Frontend price values are display-only and must not be trusted for checkout.
- Backend must validate selected product and variant against the authoritative catalog.
- Backend calculates the final order total.
- Persist an order-item/product snapshot with the order so historical orders remain readable when the live catalog changes. The exact order-item storage design must be audited and approved; do not assume a table exists.
- Prevent duplicate order submission through backend idempotency.
- Reject unavailable or invalid variants.

## 5. Payment and Fulfillment

Payment method and fulfillment method are separate selections.

Example:
- Payment method: Cash Payment
- Fulfillment method: Cash on Delivery or Pay in Store

Available fulfillment options must depend on the selected payment method and confirmed business rules.

## 6. Security and Reliability

- Validate all order inputs on the backend.
- Calculate prices and totals on the backend.
- Validate product and variant identifiers against the authoritative catalog.
- Prevent duplicate order submission.
- Apply appropriate Row Level Security to order records.
- Treat LocalStorage as untrusted client-side data.
- Never expose privileged credentials in browser code.
- Do not silently show stale or fabricated catalog data when the Edge Function fails.

## 7. Implementation Roadmap

### Phase 1 — Read-only Baseline Audit
- Inspect repository structure.
- Inspect the `trx-products` Edge Function contract and actual response.
- Verify the actual `trx_orders` schema and related order-item storage.
- Review existing frontend integration.
- Identify implementation gaps.

### Phase 2 — Product API Integration
- Create a reusable product API service.
- Integrate product listing and detail pages.
- Implement variant selection.
- Implement loading, empty, and error handling.

### Phase 3 — LocalStorage
- Implement `trx_users`.
- Implement `trx_cart`.
- Implement `trx_wishlist`.
- Add JSON validation, persistence, and safe schema-version handling.

### Phase 4 — Orders and Checkout
- Review and finalize the order data model based on actual Supabase schema.
- Implement backend-authoritative pricing.
- Implement payment and fulfillment selection.
- Persist order snapshots and idempotency protection.

### Phase 5 — UI Implementation
- Build the mobile storefront.
- Implement Home, Shop, Product Detail, Cart, Checkout, Orders, Wishlist, and Profile.

### Phase 6 — Validation
- Run frontend tests.
- Validate Edge Function integration.
- Validate LocalStorage persistence and recovery.
- Validate order creation and pricing.
- Run security and production-readiness checks.

## 8. Change Control

- No production database changes without separate approval.
- No Edge Function deployment or configuration changes without separate approval.
- No changes to `main` beyond this explicitly requested documentation commit without separate approval.
- Implementation should use a separate working branch.
- Complete the audit and report findings before implementation.

## 9. Current Status

**Status:** Draft — architecture updated.

**Product catalog:** Supabase Edge Function `trx-products`.

**Database:** `trx_orders`; actual schema pending verification.

**LocalStorage:** `trx_users`, `trx_cart`, `trx_wishlist`.

**Next step:** Read-only audit of the repository, Edge Function response, and actual `trx_orders` schema before implementation.
