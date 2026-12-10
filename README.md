# Laravel E-commerce Platform

A full-featured, multilingual e-commerce web application built with **Laravel 9**. It covers the complete shopping journey, from product discovery to secure online payment and delivery tracking, with a separate administration dashboard and a token-secured REST API.

> Portfolio project by **Omar Abo Musallam**, Laravel backend developer.

---

## Highlights

- **End-to-end shopping flow**: product catalogue, product pages by slug, cart, checkout and order tracking.
- **Online payments with Stripe**: Payment Intents, a return/confirmation step, and a dedicated **Stripe webhook endpoint** for server-side payment confirmation.
- **Strong authentication** with Laravel Fortify: registration, email verification, password confirmation and **two-factor authentication (2FA)**.
- **Social login** with Google and Facebook (Laravel Socialite).
- **Multilingual storefront** using localized URL prefixes (mcamara/laravel-localization).
- **Multi-currency display** with a currency converter.
- **Separate admin area** protected by its own `admin` guard.
- **REST API** secured with **Laravel Sanctum** personal access tokens.

---

## Features

### Storefront
- Home page, product listing and product details (`/products/{slug}`)
- Shopping cart (full resource controller)
- Authenticated checkout that creates orders
- Order details page and order payment page
- User registration and profile management
- Currency switcher
- About, FAQ and Contact pages (contact form sends email)
- On-the-fly image resizing route (`images/{disk}/{width}x{height}/{image}`) using Intervention Image

### Payments
- Stripe **Payment Intent** creation per order
- Payment return/confirmation flow
- Stripe **webhook** handler (`POST /stripe/webhook`) for reliable payment status updates

### Admin dashboard (`/admin/dashboard`, `auth:admin`)
- Dashboard home with an **orders chart**
- CRUD management for **categories, stores, products, orders, roles, admins, users and settings**
- **Soft deletes** for categories with trash, restore and permanent delete
- **Import / export products** via Excel (maatwebsite/excel)
- **Printable orders**
- In-app **notifications** with mark-as-read
- Admin profile management
- SMS sending via Vonage (admin only)

### REST API (`/api`)
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/access-tokens` | Issue a Sanctum access token (guests) |
| `DELETE` | `/api/auth/access-tokens/{token?}` | Revoke the current or a given token |
| `GET` | `/api/user` | Authenticated user profile |
| `GET/POST/PUT/DELETE` | `/api/products` | Products resource |
| `GET` / `PUT` | `/api/deliveries/{delivery}` | Read and update delivery status |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8, Laravel 9 |
| Auth & security | Laravel Fortify (2FA, email verification), Laravel Sanctum, Laravel Socialite |
| Payments | Stripe PHP SDK (Payment Intents, webhooks) |
| Admin UI | Livewire, Yajra DataTables, Laravel Charts |
| Files & documents | Intervention Image, Laravel DomPDF, Maatwebsite Excel |
| Real-time & messaging | Pusher, Vonage SMS notifications |
| Localization | mcamara/laravel-localization, Symfony Intl |
| Database | MySQL |
| Testing & quality | PHPUnit, Laravel Pint |

---

## Getting Started

```bash
git clone https://github.com/omarmusallam/laravel-ecommerce-platform.git
cd laravel-ecommerce-platform
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

Then configure your own credentials in `.env` for the database, Stripe, social login providers, Pusher and Vonage before using those features.

---

## Project Structure (overview)

```
app/Http/Controllers/Front      Storefront: home, products, cart, checkout, orders, payments, profile
app/Http/Controllers/Api        REST API: access tokens, products, deliveries
routes/web.php                  Storefront, payments and webhook routes
routes/dashboard.php            Admin routes (auth:admin)
routes/api.php                  Sanctum-protected API
```

---

## Author

**Omar Abo Musallam**, Laravel Backend Developer, Gaza, Palestine
GitHub: [@omarmusallam](https://github.com/omarmusallam) · LinkedIn: [omar-musallam](https://www.linkedin.com/in/omar-musallam/)
