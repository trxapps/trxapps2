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

### 2.3 Payment Methods — `trx_payment` (Tabel Sudah Dibuat)

Tabel `public.trx_payment` sudah tersedia pada Supabase. Tabel ini menjadi katalog konfigurasi metode pembayaran yang dapat diaktifkan atau dinonaktifkan tanpa menanam daftar metode langsung di UI. Saat audit dokumentasi ini, tabel belum memiliki seed data; belum ada metode pembayaran yang otomatis tersedia untuk pelanggan.

**Struktur aktual yang diverifikasi:**

| Field | Type | Null | Default / aturan |
|---|---|---|---|
| id | uuid | No | `gen_random_uuid()`, primary key |
| code | text | No | Unique, tidak boleh kosong |
| name | text | No | Tidak boleh kosong |
| description | text | Yes | — |
| payment_type | text | No | Salah satu `cash`, `online_banking`, `ewallet`, `qr` |
| is_active | boolean | No | `false` |
| sort_order | integer | No | `0` |
| metadata | jsonb | No | `{}`; harus berupa object JSON |
| created_at | timestamptz | No | `now()` |
| updated_at | timestamptz | No | `now()` |

Constraint dan akses:
- `code` unik dan tidak kosong; `name` tidak boleh kosong.
- `payment_type` dibatasi ke `cash`, `online_banking`, `ewallet`, atau `qr`.
- `metadata` harus berupa JSON object.
- Index tersedia pada `(is_active, sort_order)`.
- RLS aktif. Policy `SELECT` untuk `anon` dan `authenticated` hanya mengembalikan baris dengan `is_active = true`.
- Tidak ada public write policy; perubahan data harus dilakukan melalui jalur backend/admin yang berwenang.
- `is_active` default `false`, sehingga metode tidak dipublikasikan sebelum sengaja diaktifkan.

Aturan penggunaan:
- `code` harus konsisten dengan nilai `payment_method` yang diterima backend; `payment_type` mengelompokkan jenis metode dan bukan bukti transaksi berhasil.
- Jangan menyimpan nomor kartu, kredensial, secret, atau data pembayaran sensitif dalam `metadata`.
- Status dan verifikasi pembayaran tetap menjadi tanggung jawab backend.
- Alur seperti Cash Payment dengan pilihan lanjutan Cash on Delivery atau Pay in Store perlu dimodelkan sebagai aturan bisnis dan kontrak API yang disepakati. Jangan menganggap sub-opsi tersebut sudah didukung oleh `trx-orders` hanya karena katalog tersedia.

### 2.4 Shipping Methods — `trx_shipping` (Tabel Sudah Dibuat)

Tabel `public.trx_shipping` sudah tersedia pada Supabase sebagai katalog opsi pengiriman dan biaya. Saat audit dokumentasi ini, tabel belum memiliki seed data; belum ada tarif atau layanan pengiriman yang otomatis tersedia untuk pelanggan.

**Struktur aktual yang diverifikasi:**

| Field | Type | Null | Default / aturan |
|---|---|---|---|
| id | uuid | No | `gen_random_uuid()`, primary key |
| code | text | No | Unique, tidak boleh kosong |
| name | text | No | Tidak boleh kosong |
| description | text | Yes | — |
| shipping_cost | numeric(12,2) | No | Minimal `0` |
| currency | text | No | `MYR`; harus 3 huruf kapital |
| estimated_min_days | integer | Yes | Jika diisi, minimal `0` |
| estimated_max_days | integer | Yes | Jika diisi, minimal `0` dan tidak boleh lebih kecil dari minimum |
| is_active | boolean | No | `false` |
| sort_order | integer | No | `0` |
| metadata | jsonb | No | `{}`; harus berupa object JSON |
| created_at | timestamptz | No | `now()` |
| updated_at | timestamptz | No | `now()` |

Constraint dan akses:
- `code` unik dan tidak kosong; `name` tidak boleh kosong.
- `shipping_cost` tidak boleh negatif.
- `currency` harus berupa tiga huruf kapital; default `MYR`.
- Estimasi hari tidak boleh negatif; nilai maksimum, jika diisi bersama minimum, tidak boleh lebih kecil dari minimum.
- `metadata` harus berupa JSON object.
- Index tersedia pada `(is_active, sort_order)`.
- RLS aktif. Policy `SELECT` untuk `anon` dan `authenticated` hanya mengembalikan baris dengan `is_active = true`.
- Tidak ada public write policy; perubahan data harus dilakukan melalui jalur backend/admin yang berwenang.
- `is_active` default `false`, sehingga tarif tidak dipublikasikan sebelum sengaja diaktifkan.

Aturan penggunaan:
- `code` harus konsisten dengan nilai `shipping_method` yang diterima backend.
- Biaya yang ditampilkan frontend bukan sumber kebenaran; backend harus menghitung ulang biaya final berdasarkan aturan pengiriman tepercaya.
- Simpan biaya pengiriman final pada `trx_orders.shipping_cost` sebagai snapshot saat pesanan dibuat.
- Ketersediaan metode dapat bergantung pada alamat dan jenis pesanan; aturan tersebut harus ditentukan dan divalidasi backend.
- Tarif, cakupan wilayah, dan estimasi waktu harus dikonfirmasi sebelum data metode diaktifkan.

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
| Payment method catalog | Supabase PostgreSQL | Existing `trx_payment`; currently no seed rows |
| Shipping method catalog | Supabase PostgreSQL | Existing `trx_shipping`; currently no seed rows |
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
- Persist order-item/product snapshots in the existing `trx_order_items` table so historical orders remain readable when the live catalog changes. Preserve its existing relationship to `trx_products`; do not drop or recreate either table without a separately approved migration.
- Prevent duplicate order submission through backend idempotency.
- Reject unavailable or invalid variants.

## 5. Payment and Shipping Flow

Payment and shipping are separate choices backed by their respective method catalogs:

- Payment options are intended to be read from the existing `trx_payment` catalog; only active rows are publicly readable, and the table currently has no seed rows.
- Shipping options are intended to be read from the existing `trx_shipping` catalog; only active rows are publicly readable, and the table currently has no seed rows.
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
- Keep payment/shipping catalog rows inactive until their business rules and values are confirmed.
- Review the existing `trx_products_public_crud` policy: it currently grants `ALL` to `anon` and `authenticated` with unconditional `true` checks. This is a security risk because public clients may be able to write product records. This is an open finding only; no policy change has been made as part of this documentation update.
- Treat LocalStorage as untrusted client-side data.
- Never expose privileged credentials in browser code.
- Do not silently show stale or fabricated catalog data when the Edge Function fails.

## 7. Implementation Roadmap

### Phase 1 — Read-only Baseline Audit
- Inspect repository structure.
- Inspect the `trx-products` Edge Function contract and actual response.
- Verify the actual `trx_orders` and `trx_order_items` schemas.
- Verify the actual `trx_products`, `trx_payment`, and `trx_shipping` schemas, constraints, indexes, and RLS policies.
- Review existing frontend integration.
- Identify implementation gaps and security risks.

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
- Use the existing `trx_payment` and `trx_shipping` tables; do not recreate them. Confirm and approve payment/shipping business rules, seed values, and backend integration before implementation or data changes.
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

**Payment/shipping:** `trx_payment` (10 columns) and `trx_shipping` (13 columns) have been created and verified in Supabase. Both have RLS enabled and permit public reads only for active rows; neither has public write policies. Both tables currently have no seed rows, and `is_active` defaults to `false`. Their exact columns, constraints, defaults, indexes, and access rules are documented in Sections 2.3 and 2.4.

**Product security finding:** `trx_products` has RLS enabled, but its existing `trx_products_public_crud` policy grants `ALL` to `anon` and `authenticated` with unconditional `true` checks. This remains unchanged and requires a separate security decision.

**LocalStorage:** `trx_users`, `trx_cart`, `trx_wishlist`.

**Next step:** Confirm payment/shipping business rules and seed values, reconcile the two-level cash payment flow with the current `trx-orders` API contract, and decide separately whether to remediate the `trx_products` public write policy. Database policy changes, data seeding, Edge Function changes, and deployment each require their own approval.
