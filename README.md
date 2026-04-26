# Laravel + React Starter Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Laravel 13](https://img.shields.io/badge/Laravel-13.0-FF2D20?style=flat&logo=laravel)](https://laravel.com)
[![React 19](https://img.shields.io/badge/React-19.2-61DAFB?style=flat&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-Latest-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat&logo=tailwindcss)](https://tailwindcss.com)

## 📋 Daftar Isi

- [Tentang Project](#tentang-project)
- [Fitur Utama](#fitur-utama)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Setup & Konfigurasi](#setup--konfigurasi)
- [Struktur Project](#struktur-project)
- [Penggunaan](#penggunaan)
- [Database](#database)
- [Testing](#testing)
- [API Routes](#api-routes)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Tentang Project

Project ini adalah aplikasi **Laravel 13 + React** yang dibangun dengan Inertia.js sebagai penghubung antara backend dan frontend. Starter kit ini dilengkapi dengan sistem autentikasi pengguna, manajemen profil, keamanan dua faktor, dan antarmuka modern menggunakan Tailwind CSS.

Project ini dirancang sebagai fondasi untuk membangun aplikasi web modern dengan separasi yang jelas antara backend API (Laravel) dan frontend UI (React), sambil mempertahankan kemudahan integrasi melalui Inertia.js.

## ✨ Fitur Utama

### Authentication & Security
- ✅ **Sistem Login & Register** - Autentikasi pengguna yang aman dengan Laravel Fortify
- ✅ **Email Verification** - Verifikasi email untuk pendaftaran pengguna
- ✅ **Two-Factor Authentication** - Keamanan berlapis dengan 2FA
- ✅ **Password Reset** - Fitur reset password dengan email verification
- ✅ **Remember Me** - Opsi "ingat saya" untuk pengalaman pengguna yang lebih baik

### User Management
- ✅ **Profile Management** - Edit nama dan email profil pengguna
- ✅ **Password Change** - Kemampuan untuk mengubah password dengan verifikasi password lama
- ✅ **Security Settings** - Pengaturan keamanan termasuk 2FA management
- ✅ **Account Settings** - Kelola preferensi akun pengguna

### User Interface
- ✅ **Dark Mode Support** - Mode gelap yang dapat disesuaikan
- ✅ **Responsive Design** - Desain responsif untuk desktop, tablet, dan mobile
- ✅ **Modern UI Components** - Komponen UI berkualitas tinggi dari Radix UI
- ✅ **Toast Notifications** - Notifikasi toast untuk feedback pengguna

### Developer Experience
- ✅ **TypeScript Support** - Full TypeScript support untuk type safety
- ✅ **Hot Module Reloading** - Hot reload development dengan Vite
- ✅ **Code Formatting** - Prettier untuk code formatting otomatis
- ✅ **Linting** - ESLint untuk code quality checking
- ✅ **Testing Ready** - Setup untuk Pest PHP testing

## 🛠️ Tech Stack

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **PHP** | 8.3+ | Server-side language |
| **Laravel** | 13.0 | Web framework |
| **Laravel Fortify** | 1.34+ | Authentication scaffolding |
| **Inertia.js** | 3.0+ | Frontend framework bridge |
| **Laravel Wayfinder** | 0.1.14+ | Route management |
| **Pest** | 4.6+ | Testing framework |

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **React** | 19.2+ | UI library |
| **TypeScript** | Latest | Type safety |
| **Tailwind CSS** | 4.1+ | Utility-first CSS framework |
| **Inertia.js** | 3.0+ | Server-driven UI library |
| **Radix UI** | Latest | Unstyled, accessible UI components |
| **Vite** | Latest | Build tool & dev server |
| **Sonner** | Latest | Toast notification library |

### Development Tools
| Tool | Purpose |
|---|---|
| **Prettier** | Code formatting |
| **ESLint** | Code linting |
| **Tailwind CSS IntelliSense** | CSS utility suggestions |
| **Laravel Pint** | PHP code style fixer |
| **Faker PHP** | Generate fake data untuk testing |

## 📋 Requirements

Sebelum memulai, pastikan sistem Anda memiliki:

### Minimum Requirements
- **PHP** 8.3 atau lebih tinggi
- **Node.js** 18+ dan **npm** atau **pnpm**
- **Composer** (untuk package management PHP)
- **SQLite** (default) atau **MySQL/PostgreSQL** untuk development

### Recommended Setup
- **Git** - Version control
- **Docker** (opsional) - Untuk containerized development
- **VS Code** - Editor dengan ekstensi Laravel & React yang baik
- **Postman** atau **Insomnia** - Untuk API testing

### Optional Tools
- **Laravel Valet** - Local development server
- **Laravel Sail** - Docker-based development
- **DBeaver** - Database management tool

## 🚀 Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/crud-pak-ridwan.git
cd crud-pak-ridwan
```

### 2. Setup Environment

```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 3. Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
# atau menggunakan pnpm
pnpm install
```

### 4. Database Setup

```bash
# Run database migrations
php artisan migrate

# (Opsional) Seed database dengan data dummy
php artisan db:seed
```

### 5. Build Assets

```bash
# Development build
npm run dev

# Production build
npm run build
```

## ⚙️ Setup & Konfigurasi

### Environment Variables

Edit file `.env` dan sesuaikan konfigurasi berikut:

```env
# Application
APP_NAME="Aplikasi Saya"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database
DB_CONNECTION=sqlite
# Atau untuk MySQL:
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=crud_pak_ridwan
# DB_USERNAME=root
# DB_PASSWORD=

# Cache & Session
CACHE_STORE=database
SESSION_DRIVER=database

# Mail (untuk development gunakan log)
MAIL_MAILER=log

# Queue
QUEUE_CONNECTION=database
```

### Database Configuration

**SQLite (Default - Recommended untuk Development):**
```env
DB_CONNECTION=sqlite
```

**MySQL:**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=crud_pak_ridwan
DB_USERNAME=root
DB_PASSWORD=yourpassword
```

### Running Development Servers

**Option 1: Menggunakan Concurrently (Recommended)**

```bash
composer run dev
```

Ini akan menjalankan:
- Laravel development server (port 8000)
- Queue listener
- Vite dev server

**Option 2: Manual - Jalankan di Terminal Terpisah**

```bash
# Terminal 1: Laravel Server
php artisan serve

# Terminal 2: Vite Dev Server
npm run dev

# Terminal 3: Queue Listener
php artisan queue:listen --tries=1
```

**Option 3: Menggunakan Docker (Jika Sail Terinstall)**

```bash
./vendor/bin/sail up
```

### Access Application

Setelah server berjalan:

- **Frontend**: http://localhost:8000
- **API**: http://localhost:8000/api (jika ada)

## 📁 Struktur Project

```
project-root/
├── app/                                 # Kode aplikasi PHP
│   ├── Actions/Fortify/                # Aksi Fortify
│   ├── Concerns/                       # Traits & Mixins
│   │   ├── PasswordValidationRules.php # Validasi password
│   │   └── ProfileValidationRules.php  # Validasi profil
│   ├── Http/
│   │   ├── Controllers/                # Controller aplikasi
│   │   │   ├── Settings/
│   │   │   │   ├── ProfileController.php  # Profile management
│   │   │   │   └── SecurityController.php # Security settings
│   │   │   └── Controller.php             # Base controller
│   │   ├── Middleware/                 # HTTP Middleware
│   │   └── Requests/                   # Form requests
│   ├── Models/
│   │   └── User.php                    # User model dengan Fortify
│   └── Providers/                      # Service providers
│       ├── AppServiceProvider.php
│       └── FortifyServiceProvider.php
│
├── bootstrap/                          # Bootstrap aplikasi
│   ├── app.php                         # Bootstrap app container
│   └── providers.php                   # Service providers
│
├── config/                             # Konfigurasi aplikasi
│   ├── app.php                         # Konfigurasi app
│   ├── auth.php                        # Konfigurasi authentication
│   ├── cache.php                       # Konfigurasi cache
│   ├── database.php                    # Konfigurasi database
│   ├── fortify.php                     # Konfigurasi Fortify
│   ├── inertia.php                     # Konfigurasi Inertia
│   └── ... (file config lainnya)
│
├── database/                           # Database files
│   ├── factories/
│   │   └── UserFactory.php             # User factory untuk testing
│   ├── migrations/                     # Database migrations
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 0001_01_01_000001_create_cache_table.php
│   │   ├── 0001_01_01_000002_create_jobs_table.php
│   │   └── 2025_08_14_170933_add_two_factor_columns_to_users_table.php
│   └── seeders/
│       └── DatabaseSeeder.php          # Database seeder
│
├── public/                             # Public directory
│   ├── index.php                       # Entry point aplikasi
│   ├── robots.txt
│   └── build/                          # Compiled assets
│
├── resources/                          # Resource files
│   ├── css/
│   │   └── app.css                     # Global CSS styles
│   ├── js/                             # JavaScript/TypeScript files
│   │   ├── app.tsx                     # Main entry point
│   │   ├── actions/                    # Redux-like actions
│   │   ├── components/                 # React components
│   │   │   └── ui/                     # UI components (Radix + Tailwind)
│   │   ├── hooks/                      # Custom React hooks
│   │   │   └── use-appearance.ts       # Dark mode hook
│   │   ├── layouts/                    # Layout components
│   │   │   ├── app-layout.tsx          # Main app layout
│   │   │   ├── auth-layout.tsx         # Auth pages layout
│   │   │   └── settings/               # Settings layout
│   │   ├── lib/                        # Utility functions & helpers
│   │   ├── pages/                      # Page components
│   │   │   ├── auth/                   # Auth pages
│   │   │   ├── dashboard.tsx           # Dashboard page
│   │   │   ├── settings/               # Settings pages
│   │   │   └── welcome.tsx             # Welcome/landing page
│   │   ├── routes/                     # Route definitions
│   │   ├── types/                      # TypeScript types & interfaces
│   │   └── wayfinder/                  # Wayfinder route handling
│   └── views/
│       └── app.blade.php               # Main Blade template
│
├── routes/                             # Route definitions
│   ├── web.php                         # Web routes
│   ├── settings.php                    # Settings routes
│   └── console.php                     # Console commands
│
├── storage/                            # Storage directory
│   ├── app/
│   │   ├── private/                    # Private files
│   │   └── public/                     # Public files
│   ├── framework/
│   │   ├── cache/                      # Cache files
│   │   ├── sessions/                   # Session files
│   │   ├── testing/                    # Testing files
│   │   └── views/                      # Compiled views
│   └── logs/                           # Application logs
│
├── tests/                              # Test files
│   ├── Pest.php                        # Pest configuration
│   ├── TestCase.php                    # Base test case
│   ├── Feature/                        # Feature tests
│   │   ├── Auth/
│   │   ├── DashboardTest.php
│   │   ├── ExampleTest.php
│   │   └── Settings/
│   └── Unit/                           # Unit tests
│       └── ExampleTest.php
│
├── vendor/                             # Composer dependencies
│
├── .env.example                        # Environment variables template
├── .gitignore                          # Git ignore rules
├── artisan                             # Artisan CLI
├── composer.json                       # Composer configuration
├── composer.lock                       # Composer lock file
├── eslint.config.js                    # ESLint configuration
├── package.json                        # Node.js package configuration
├── package-lock.json / pnpm-lock.yaml  # Dependency lock files
├── pint.json                           # Laravel Pint configuration
├── phpunit.xml                         # PHPUnit configuration
├── tsconfig.json                       # TypeScript configuration
├── vite.config.ts                      # Vite configuration
├── tailwind.config.ts                  # Tailwind CSS configuration
└── README.md                           # This file
```

## 💾 Database

### User Table Schema

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    email_verified_at TIMESTAMP NULL,
    password VARCHAR(255) NOT NULL,
    two_factor_secret TEXT NULL,
    two_factor_recovery_codes TEXT NULL,
    remember_token VARCHAR(100) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Migrations

Berikut adalah daftar migrations yang tersedia:

1. **`0001_01_01_000000_create_users_table.php`** - Membuat tabel users, password_reset_tokens, dan sessions
2. **`0001_01_01_000001_create_cache_table.php`** - Membuat tabel untuk caching
3. **`0001_01_01_000002_create_jobs_table.php`** - Membuat tabel untuk job queue
4. **`2025_08_14_170933_add_two_factor_columns_to_users_table.php`** - Menambah kolom 2FA ke users table

### Menjalankan Migrations

```bash
# Jalankan semua migrations
php artisan migrate

# Rollback migration terakhir
php artisan migrate:rollback

# Rollback semua migrations
php artisan migrate:reset

# Refresh (reset + migrate)
php artisan migrate:refresh

# Refresh + seed
php artisan migrate:refresh --seed
```

### Seeding Database

```bash
# Jalankan seeder
php artisan db:seed

# Jalankan seeder spesifik
php artisan db:seed --class=DatabaseSeeder
```

## 🧪 Testing

Project ini menggunakan **Pest PHP** sebagai testing framework.

### Menjalankan Tests

```bash
# Jalankan semua tests
php artisan test

# Jalankan tests dari file spesifik
php artisan test tests/Feature/DashboardTest.php

# Jalankan tests dengan filtering
php artisan test --filter=DashboardTest

# Jalankan tests dengan verbose output
php artisan test --verbose

# Generate code coverage
php artisan test --coverage
```

### Test Files

- **`tests/Feature/`** - Feature tests untuk testing routes dan business logic
  - `Auth/` - Authentication tests
  - `Settings/` - Settings functionality tests
  - `DashboardTest.php` - Dashboard tests
- **`tests/Unit/`** - Unit tests untuk individual methods

### Membuat Test Baru

```bash
# Buat feature test
php artisan make:test FeatureNameTest

# Buat unit test
php artisan make:test UnitNameTest --unit
```

### Contoh Test

```php
<?php

use App\Models\User;
use Tests\TestCase;

class DashboardTest extends TestCase
{
    public function test_dashboard_requires_authentication(): void
    {
        $response = $this->get('/dashboard');
        
        $response->assertRedirect('/login');
    }

    public function test_dashboard_is_accessible_to_authenticated_users(): void
    {
        $user = User::factory()->create();
        
        $response = $this->actingAs($user)->get('/dashboard');
        
        $response->assertOk();
    }
}
```

## 🛣️ API Routes

### Web Routes

```php
// Public routes
GET  /                    # Welcome/Home page
GET  /register            # Register page (jika enabled)
POST /register            # Process registration
GET  /login               # Login page
POST /login               # Process login
POST /logout              # Logout

// Authenticated routes
GET  /dashboard           # Dashboard page

// Settings routes (authenticated)
GET  /settings            # Redirect to settings/profile
GET  /settings/profile    # Profile settings page
PUT  /settings/profile    # Update profile
GET  /settings/security   # Security settings page
```

### Fortify Routes (Auto-Generated)

Laravel Fortify menyediakan routes berikut secara otomatis:

- `POST /register` - Register pengguna baru
- `POST /login` - Login
- `POST /logout` - Logout
- `POST /forgot-password` - Request password reset
- `POST /reset-password` - Reset password
- `POST /email/verification-notification` - Kirim email verifikasi
- `POST /email/verify` - Verify email
- `POST /two-factor-challenge` - Submit 2FA challenge

## 🎯 Penggunaan

### Login ke Aplikasi

1. Navigasi ke `http://localhost:8000/login`
2. Masukkan email dan password
3. (Opsional) Centang "Remember Me" jika ingin tetap login
4. Klik "Sign In"

### Membuat Akun Baru

1. Navigasi ke `http://localhost:8000/register`
2. Isi form dengan:
   - Nama lengkap
   - Email
   - Password
   - Konfirmasi password
3. Klik "Register"
4. Verifikasi email Anda
5. Redirect ke dashboard

### Mengakses Settings

Setelah login, klik menu "Settings" untuk:

**Profile Tab:**
- Update nama
- Update email
- Lihat informasi akun

**Security Tab:**
- Ubah password
- Manage Two-Factor Authentication
- Lihat session aktif

### Menggunakan Dark Mode

Dark mode dapat diaktifkan melalui settings aplikasi dan akan disimpan di browser.

## 🔧 Development Commands

### Frontend Commands

```bash
# Development server dengan hot reload
npm run dev

# Build untuk production
npm run build

# Build dengan SSR
npm run build:ssr

# Format code dengan Prettier
npm run format

# Check formatting tanpa perubahan
npm run format:check

# Lint dengan ESLint dan fix issues
npm run lint

# Check linting tanpa fix
npm run lint:check

# Type checking dengan TypeScript
npm run types:check
```

### Backend Commands

```bash
# Jalankan development server
php artisan serve

# Tinker (interactive shell)
php artisan tinker

# Check routes
php artisan route:list

# Generate API documentation
php artisan scribe:generate

# Format code dengan Pint
composer run lint

# Check code style
composer run lint:check

# Run setup script
composer run setup

# Run full development environment
composer run dev
```

## 🐛 Troubleshooting

### Port 8000 Sudah Digunakan

```bash
# Gunakan port berbeda
php artisan serve --port=8001

# Atau cari proses yang menggunakan port 8000
lsof -i :8000  # macOS/Linux
netstat -ano | findstr :8000  # Windows
```

### Database Connection Error

```bash
# Pastikan database file ada
touch database/database.sqlite

# Atau reset database
php artisan migrate:refresh
```

### Node Modules Issues

```bash
# Hapus node_modules dan lock file
rm -rf node_modules package-lock.json

# Install ulang
npm install
```

### Vite Assets Not Loading

```bash
# Rebuild assets
npm run build

# Restart dev server
npm run dev
```

### Storage Permission Issues (Linux/macOS)

```bash
# Set proper permissions
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

### Two-Factor Authentication Issues

```bash
# Reset 2FA untuk user tertentu
php artisan tinker
>>> $user = App\Models\User::find(1);
>>> $user->two_factor_secret = null;
>>> $user->two_factor_recovery_codes = null;
>>> $user->save();
>>> exit
```

## 🚀 Deployment

### Preparing for Production

1. **Set environment to production:**
   ```bash
   APP_ENV=production
   APP_DEBUG=false
   ```

2. **Generate optimized autoloader:**
   ```bash
   composer install --optimize-autoloader --no-dev
   ```

3. **Cache configuration:**
   ```bash
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```

4. **Build frontend assets:**
   ```bash
   npm run build
   ```

5. **Run migrations:**
   ```bash
   php artisan migrate --force
   ```

### Popular Hosting Providers

- **Laravel Forge** - Recommended untuk Laravel
- **Heroku** - Easy deployment dengan Git push
- **DigitalOcean** - VPS with app platform
- **AWS/Azure/Google Cloud** - Enterprise solutions

## 📚 Additional Resources

### Official Documentation
- [Laravel 13 Documentation](https://laravel.com/docs)
- [React Documentation](https://react.dev)
- [Inertia.js Documentation](https://inertiajs.com)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)

### Related Packages
- [Laravel Fortify](https://laravel.com/docs/fortify)
- [Radix UI](https://www.radix-ui.com)
- [Sonner Toast](https://sonner.emilkowal.ski)

### Learning Resources
- [Laracasts - Free Laravel Tutorials](https://laracasts.com)
- [React Official Tutorial](https://react.dev/learn)
- [Tailwind CSS Learning](https://tailwindcss.com/docs/installation)

## 🤝 Contributing

Kontribusi sangat diterima! Untuk berkontribusi:

1. **Fork repository**
2. **Buat branch untuk fitur Anda** (`git checkout -b feature/AmazingFeature`)
3. **Commit perubahan** (`git commit -m 'Add some AmazingFeature'`)
4. **Push ke branch** (`git push origin feature/AmazingFeature`)
5. **Buat Pull Request**

### Kontribusi Guidelines

- Follow [PSR-12](https://www.php-fig.org/psr/psr-12/) untuk PHP code
- Follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) untuk JavaScript
- Tambahkan tests untuk fitur baru
- Update dokumentasi jika diperlukan
- Gunakan conventional commits

## 📝 License

Project ini dilisensikan di bawah **MIT License**. Lihat file [LICENSE](LICENSE) untuk detail lengkap.

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE OR OTHERWISE,
OUT OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH
THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## 👨‍💻 Author

**Pembelajaran Laravel + React Starter Kit**

Dibuat sebagai panduan pembelajaran full-stack web development dengan Laravel dan React.

---

## 📞 Support

Untuk pertanyaan atau issues, silakan buat [GitHub Issue](https://github.com/yourusername/crud-pak-ridwan/issues).

---

<div align="center">

**[⬆ Kembali ke Atas](#laravel--react-starter-kit)**

Dibuat dengan ❤️ untuk komunitas developer Indonesia

</div>
