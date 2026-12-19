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

Frontend tidak mengakses tabel trx_products secara langsung. Katalog frontend menggunakan Edge Function berikut sebagai satu-satunya jalur akses API:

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
- Frontend hanya memanggil Edge Function; jangan melakukan query langsung ke trx_products dari browser.
- trx_products tetap merupakan sumber data di sisi database yang dibaca oleh Edge Function. Jangan menghapus atau mengganti tabel ini tanpa rencana migrasi dan persetujuan terpisah.

### 2.2 Orders — Supabase Database

Gunakan tabel aktual trx_orders dan trx_order_items. Jangan membuat ulang tabel atau mengasumsikan kolom rancangan lama sudah tersedia.

**Kolom penting trx_orders yang terverifikasi pada audit sebelumnya:**

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| order_number | text | Nomor pesanan |
| customer_id / referensi pelanggan | sesuai skema aktual | Identitas pelanggan; verifikasi nama kolom sebelum implementasi |
| shipping_cost | numeric | Biaya pengiriman |
| discount_amount | numeric | Nilai diskon |
| total_amount | numeric | Total pesanan |
| shipping_method | text | Kode metode pengiriman |
| payment_method | text | Kode metode pembayaran |
| shipping_address | text | Alamat pengiriman sesuai skema aktual |
| idempotency_key | sesuai skema aktual | Pencegahan pesanan duplikat |
| request_hash | sesuai skema aktual | Validasi konsistensi permintaan |
| WhatsApp integration fields | sesuai skema aktual | Status/informasi integrasi WhatsApp |
| created_at / updated_at | timestamptz | Waktu pencatatan |

Catatan:
- Daftar di atas adalah ringkasan kolom penting, bukan pengganti introspeksi skema lengkap sebelum coding.
- Gunakan nama kolom aktual seperti shipping_cost, discount_amount, dan total_amount; jangan memakai alias rancangan lama shipping_fee, discount, atau total.
- shipping_address saat ini bertipe text, bukan jsonb.
- API Edge Function trx-orders yang diaudit menerima payment method cash, online_banking, ewallet, atau qr, serta shipping method standard atau express. Perubahan opsi memerlukan penyesuaian dan persetujuan API tersendiri.

**Tabel trx_order_items yang sudah tersedia:**

Tabel ini menyimpan detail item dan snapshot produk pesanan, termasuk product_id, product_name, product_color, product_size, product_image, quantity, unit_price, dan line_total. Pertahankan snapshot agar detail pesanan historis tidak bergantung pada katalog yang dapat berubah. product_id memiliki relasi ke trx_products; jangan menghapus tabel produk selama foreign key ini masih digunakan.

### 2.3 Payment Methods — trx_payment (Rencana Tabel Baru)

Tabel trx_payment belum ditemukan pada pemeriksaan skema Supabase. Tabel ini direncanakan sebagai katalog konfigurasi metode pembayaran yang dapat diaktifkan atau dinonaktifkan tanpa menanam daftar metode langsung di UI.

**Usulan struktur awal (belum dibuat di database):**

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| code | text, unique | Kode stabil metode pembayaran, misalnya cash, online_banking, ewallet, qr |
| name | text | Nama yang ditampilkan kepada pelanggan |
| description | text/null | Keterangan metode |
| is_active | boolean | Apakah metode tersedia |
| sort_order | integer | Urutan tampilan |
| metadata | jsonb | Konfigurasi non-rahasia yang diperlukan UI |
| created_at / updated_at | timestamptz | Waktu pencatatan |

Aturan:
- code harus konsisten dengan nilai payment_method yang diterima backend.
- Jangan menyimpan nomor kartu, kredensial, secret, atau data pembayaran sensitif dalam metadata.
- Jangan menganggap baris metode pembayaran sebagai bukti pembayaran telah diterima.
- Status dan verifikasi pembayaran tetap menjadi tanggung jawab backend.
- Alur seperti Cash Payment dengan pilihan lanjutan Cash on Delivery atau Pay in Store perlu dimodelkan sebagai aturan bisnis yang disepakati; jangan mengubah kontrak trx-orders hanya dari perubahan UI.

### 2.4 Shipping Methods — trx_shipping (Rencana Tabel Baru)

Tabel trx_shipping belum ditemukan pada pemeriksaan skema Supabase. Tabel ini direncanakan sebagai katalog opsi pengiriman dan biaya.

**Usulan struktur awal (belum dibuat di database):**

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| code | text, unique | Kode stabil, misalnya standard atau express |
| name | text | Nama metode yang ditampilkan |
| description | text/null | Keterangan layanan |
| shipping_cost | numeric | Biaya pengiriman |
| estimated_min_days | integer/null | Estimasi minimum |
| estimated_max_days | integer/null | Estimasi maksimum |
| is_active | boolean | Apakah metode tersedia |
| sort_order | integer | Urutan tampilan |
| metadata | jsonb | Informasi tambahan non-rahasia |
| created_at / updated_at | timestamptz | Waktu pencatatan |

Aturan:
- code harus konsisten dengan nilai shipping_method yang diterima backend.
- Biaya dari frontend hanya untuk tampilan; backend menghitung ulang biaya final berdasarkan aturan pengiriman yang tepercaya.
- Simpan biaya pengiriman final pada trx_orders.shipping_cost sebagai snapshot saat pesanan dibuat.
- Jangan mengasumsikan semua metode tersedia untuk setiap alamat atau jenis pesanan; aturan ketersediaan harus ditentukan backend.
- Tarif, cakupan wilayah, dan estimasi waktu harus dikonfirmasi sebelum implementasi.

### 2.5 LocalStorage Architecture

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

### 2.6 Data Resource Summary

| Resource | Storage/source | Decision |
|---|---|---|
| Product catalog API | Supabase Edge Function | Frontend uses `trx-products` only |
| Product source of truth | Supabase PostgreSQL | Retain `trx_products` behind the Edge Function |
| Orders | Supabase PostgreSQL | Existing `trx_orders` |
| Order lines | Supabase PostgreSQL | Existing `trx_order_items` |
| Payment method catalog | Supabase PostgreSQL | Proposed `trx_payment`; not created |
| Shipping method catalog | Supabase PostgreSQL | Proposed `trx_shipping`; not created |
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

## 5. Payment and Shipping Flow

Payment and shipping are separate choices backed by their respective method catalogs:

- Payment options are read from the proposed trx_payment catalog.
- Shipping options are read from the proposed trx_shipping catalog.
- The selected method codes are submitted to the backend as payment_method and shipping_method.
- The backend validates that both methods are active and compatible, then recalculates shipping cost and order totals.
- The order stores the selected method codes and final shipping_cost as a historical snapshot.

The previously discussed customer flow may include Cash Payment followed by Cash on Delivery or Pay in Store. Treat this as a business-rule requirement to reconcile with the currently audited trx-orders contract, which accepts cash, online_banking, ewallet, qr and shipping standard, express. Do not claim those sub-options are already supported until the backend contract is updated and tested with separate approval.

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
- Verify the actual `trx_orders` and `trx_order_items` schemas.
- Confirm requirements and proposed schema for `trx_payment` and `trx_shipping`.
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
- Align checkout with actual `trx_orders` and `trx_order_items` schemas.
- Finalize and separately approve the `trx_payment` and `trx_shipping` table designs before any DDL.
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

**Product catalog API:** Supabase Edge Function `trx-products`; database source remains `trx_products`.

**Orders:** Existing `trx_orders` and `trx_order_items`; use actual column names and relationships.

**Payment/shipping:** `trx_payment` and `trx_shipping` are proposed tables only; neither was found in the audited schema and neither has been created.

**LocalStorage:** `trx_users`, `trx_cart`, `trx_wishlist`.

**Next step:** Review this aligned specification, confirm the business rules for payment/shipping, then separately approve any database migration or implementation.
