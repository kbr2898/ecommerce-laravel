# E-Commerce Storefront & Admin Panel (Laravel)

A multi-module e-commerce web application built with **Laravel**, featuring a public storefront, session-based shopping cart, order tracking, and an admin dashboard for managing shops, categories, products, and orders.

## Features

- **Storefront:** Product catalog, search, category filtering, product detail pages, session cart, and checkout with order code tracking.
- **Admin Dashboard:** Shop profile management, category CRUD, product & multi-image management, and order status/stock updates.

## Tech Stack

- **Backend:** PHP, Laravel 9, Laravel UI / Sanctum
- **Frontend:** Blade templates, Bootstrap / CSS, JavaScript
- **Database:** MySQL / PostgreSQL

## Getting Started

```bash
git clone https://github.com/kbr2898/ecommerce-laravel.git
cd ecommerce-laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## License

This project is licensed under the [MIT License](LICENSE).
