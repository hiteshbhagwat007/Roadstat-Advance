# RoadStat Web Application — Comprehensive Project Documentation

**Version:** 2.0.0
**Last Updated:** 2026-02-16
**Framework:** Laravel 11 (PHP 8.2+)
**Maintained by:** SMADLYTICS Development Team

---

## Table of Contents

1.  [Executive Summary](#1-executive-summary)
    - 1.1 [Product Vision](#11-product-vision)
    - 1.2 [Target Audience](#12-target-audience)
    - 1.3 [Core Value Proposition](#13-core-value-proposition)
2.  [System Architecture](#2-system-architecture)
    - 2.1 [Architectural Pattern (MVC)](#21-architectural-pattern-mvc)
    - 2.2 [High-Level Request Lifecycle](#22-high-level-request-lifecycle)
    - 2.3 [Security Architecture](#23-security-architecture)
    - 2.4 [Service Layer Architecture](#24-service-layer-architecture)
    - 2.5 [Dual-Guard Authentication System](#25-dual-guard-authentication-system)
3.  [Technology Stack & Dependencies](#3-technology-stack--dependencies)
    - 3.1 [Backend (PHP / Laravel)](#31-backend-php--laravel)
    - 3.2 [Frontend (No-Build Pipeline)](#32-frontend-no-build-pipeline)
    - 3.3 [Database Layer](#33-database-layer)
    - 3.4 [Third-Party Services & APIs](#34-third-party-services--apis)
4.  [Installation & Environment Setup](#4-installation--environment-setup)
    - 4.1 [Prerequisites](#41-prerequisites)
    - 4.2 [Step-by-Step Installation](#42-step-by-step-installation)
    - 4.3 [Environment Variables Reference](#43-environment-variables-reference)
    - 4.4 [Scheduled Tasks (CRON)](#44-scheduled-tasks-cron)
5.  [Directory Structure & Codebase Organization](#5-directory-structure--codebase-organization)
    - 5.1 [Root Directory Map](#51-root-directory-map)
    - 5.2 [Controllers Breakdown](#52-controllers-breakdown)
    - 5.3 [Models Breakdown](#53-models-breakdown)
    - 5.4 [Services Layer](#54-services-layer)
    - 5.5 [Helpers](#55-helpers)
    - 5.6 [Middleware Stack](#56-middleware-stack)
    - 5.7 [Console Commands](#57-console-commands)
    - 5.8 [Views & Blade Templates](#58-views--blade-templates)
6.  [Database Schema & Data Models](#6-database-schema--data-models)
    - 6.1 [Entity Relationship Overview](#61-entity-relationship-overview)
    - 6.2 [Users Table](#62-users-table)
    - 6.3 [Admins Table](#63-admins-table)
    - 6.4 [Devices Table (user_devices)](#64-devices-table-user_devices)
    - 6.5 [Device Responses Table](#65-device-responses-table)
    - 6.6 [Assets Table](#66-assets-table)
    - 6.7 [Plans Table](#67-plans-table)
    - 6.8 [Subscription Purchase Details](#68-subscription-purchase-details)
    - 6.9 [Payment Details](#69-payment-details)
    - 6.10 [Device Returns Table](#610-device-returns-table)
    - 6.11 [Roles & Permissions (Spatie)](#611-roles--permissions-spatie)
    - 6.12 [User Role Audit Table](#612-user-role-audit-table)
    - 6.13 [Migration History](#613-migration-history)
7.  [Authentication & Registration Module](#7-authentication--registration-module)
    - 7.1 [User Registration Flow](#71-user-registration-flow)
    - 7.2 [OTP Verification via Twilio](#72-otp-verification-via-twilio)
    - 7.3 [Admin Login System](#73-admin-login-system)
    - 7.4 [Password Management](#74-password-management)
    - 7.5 [Email Verification](#75-email-verification)
8.  [Role-Based Access Control (RBAC)](#8-role-based-access-control-rbac)
    - 8.1 [Spatie Permission Package](#81-spatie-permission-package)
    - 8.2 [Role Hierarchy System](#82-role-hierarchy-system)
    - 8.3 [Permission Matrix UI](#83-permission-matrix-ui)
    - 8.4 [CheckPermission Middleware](#84-checkpermission-middleware)
    - 8.5 [CheckAdminRole Middleware](#85-checkadminrole-middleware)
    - 8.6 [Super Admin Bypass](#86-super-admin-bypass)
    - 8.7 [Role Audit Trail](#87-role-audit-trail)
9.  [Device Management & IoT Tracking](#9-device-management--iot-tracking)
    - 9.1 [Device Registration by Admin](#91-device-registration-by-admin)
    - 9.2 [Device-to-User Assignment](#92-device-to-user-assignment)
    - 9.3 [Device Response Data Ingestion](#93-device-response-data-ingestion)
    - 9.4 [InsertDataFromCurl Command](#94-insertdatafromcurl-command)
    - 9.5 [Location Tracking & Geocoding](#95-location-tracking--geocoding)
    - 9.6 [DeviceLocationService](#96-devicelocationservice)
    - 9.7 [Timezone Handling](#97-timezone-handling)
    - 9.8 [Device Return Workflow](#98-device-return-workflow)
10. [Asset Management Module](#10-asset-management-module)
    - 10.1 [Asset Creation](#101-asset-creation)
    - 10.2 [Asset-Device Linking](#102-asset-device-linking)
    - 10.3 [Asset CRUD Operations](#103-asset-crud-operations)
11. [Subscription & Billing System](#11-subscription--billing-system)
    - 11.1 [Plan Architecture](#111-plan-architecture)
    - 11.2 [Multi-Currency Support](#112-multi-currency-support)
    - 11.3 [Stripe Checkout Flow](#113-stripe-checkout-flow)
    - 11.4 [Webhook Processing](#114-webhook-processing)
    - 11.5 [Subscription Lifecycle](#115-subscription-lifecycle)
    - 11.6 [Invoice Generation](#116-invoice-generation)
    - 11.7 [PayPal Integration (Legacy)](#117-paypal-integration-legacy)
12. [User Dashboard & Features](#12-user-dashboard--features)
    - 12.1 [Home Dashboard (HomeController)](#121-home-dashboard-homecontroller)
    - 12.2 [Consolidated Map View](#122-consolidated-map-view)
    - 12.3 [Profile Management](#123-profile-management)
    - 12.4 [User Payments Page](#124-user-payments-page)
    - 12.5 [Account Deletion](#125-account-deletion)
    - 12.6 [FAQ & Help Center](#126-faq--help-center)
    - 12.7 [Contact Form](#127-contact-form)
13. [Admin Panel — Comprehensive Guide](#13-admin-panel--comprehensive-guide)
    - 13.1 [Admin Dashboard (AdminController)](#131-admin-dashboard-admincontroller)
    - 13.2 [DashboardStatisticsService](#132-dashboardstatisticsservice)
    - 13.3 [User Management (UserListController)](#133-user-management-userlistcontroller)
    - 13.4 [Admin User Management](#134-admin-user-management)
    - 13.5 [Device Registration (Admin)](#135-device-registration-admin)
    - 13.6 [Device Returns (Admin)](#136-device-returns-admin)
    - 13.7 [Payment Dashboard](#137-payment-dashboard)
    - 13.8 [Plan Management](#138-plan-management)
    - 13.9 [Roles & Permissions Management](#139-roles--permissions-management)
    - 13.10 [Admin Profile](#1310-admin-profile)
14. [AI Chatbot Integration](#14-ai-chatbot-integration)
    - 14.1 [Architecture Overview](#141-architecture-overview)
    - 14.2 [Azure OpenAI Integration](#142-azure-openai-integration)
    - 14.3 [Pinecone Vector Search](#143-pinecone-vector-search)
    - 14.4 [Fallback to AI Agent](#144-fallback-to-ai-agent)
15. [Frontend Architecture — Deep Dive](#15-frontend-architecture--deep-dive)
    - 15.1 [No-Build Philosophy Explained](#151-no-build-philosophy-explained)
    - 15.2 [Layout System](#152-layout-system)
    - 15.3 [Theme Customization Engine](#153-theme-customization-engine)
    - 15.4 [Asset Loading Strategy](#154-asset-loading-strategy)
    - 15.5 [Analytics & Tracking Scripts](#155-analytics--tracking-scripts)
16. [Routing & URL Reference](#16-routing--url-reference)
    - 16.1 [Public Routes](#161-public-routes)
    - 16.2 [Authenticated User Routes](#162-authenticated-user-routes)
    - 16.3 [Admin Routes](#163-admin-routes)
    - 16.4 [Permission-Protected Admin Routes](#164-permission-protected-admin-routes)
17. [Security Considerations](#17-security-considerations)
    - 17.1 [CSRF Protection](#171-csrf-protection)
    - 17.2 [Input Validation Patterns](#172-input-validation-patterns)
    - 17.3 [SQL Injection Prevention](#173-sql-injection-prevention)
    - 17.4 [Data Anonymization on Deletion](#174-data-anonymization-on-deletion)
    - 17.5 [Admin Email Protection](#175-admin-email-protection)
18. [Troubleshooting & Common Issues](#18-troubleshooting--common-issues)
19. [Glossary](#19-glossary)

---

## 1. Executive Summary

### 1.1 Product Vision

**RoadStat** is an enterprise-grade Intelligent Asset Tracking as a Service (iATaaS) web
application developed by **SMADLYTICS**. The platform enables real-time monitoring,
tracking, and management of movable assets — such as vehicles and fleet equipment —
through IoT-connected devices that transmit telemetry data including GPS coordinates,
temperature, humidity, and battery status.

The web application serves as the central command hub where users view live device
positions on interactive maps, examine historical tracking data, manage subscriptions,
and interact with an AI-powered chatbot for support questions.

### 1.2 Target Audience

The platform serves two distinct user bases:

**End Users (Subscribers)**
- Fleet managers and logistics operators
- Small business owners tracking company vehicles
- Individual asset owners requiring location monitoring
- Users in Canada, the United States, and globally

**Administrators**
- SMADLYTICS operations team
- Customer support personnel
- Super Admins managing the entire platform
- Sub-Admins with role-restricted access

### 1.3 Core Value Proposition

| Feature | Description |
|---|---|
| Real-Time Tracking | Live GPS coordinates with geocoded addresses |
| Environmental Monitoring | Temperature and humidity readings from sensors |
| AI-Powered Chatbot | Context-aware support via Azure OpenAI + Pinecone |
| Multi-Currency Billing | Stripe-powered subscriptions in USD, CAD, INR, AED |
| Role-Based Admin Panel | Granular permissions via Spatie with audit trails |
| No-Build Frontend | Zero Node.js dependency; deploy on any PHP host |

---

## 2. System Architecture

### 2.1 Architectural Pattern (MVC)

The application follows the **Model-View-Controller** pattern enforced by Laravel:

```
┌─────────────────────────────────────────────────────┐
│                    Browser / Client                  │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP Request
                       ▼
┌─────────────────────────────────────────────────────┐
│               routes/web.php                        │
│  (Maps URLs to Controller methods with middleware)  │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              Middleware Stack                        │
│  auth, admin.role, permission:X, verified           │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              Controllers                            │
│  HomeController, AdminController, StripeController  │
│  LocationController, ChatbotController, etc.        │
└───────┬─────────────────────────────┬───────────────┘
        │                             │
        ▼                             ▼
┌───────────────┐           ┌─────────────────────┐
│    Services   │           │      Models         │
│ DeviceLocation│           │ User, Device,       │
│ DashboardStats│           │ DeviceResponse,     │
│ PaymentService│           │ Plan, Asset, etc.   │
└───────────────┘           └──────────┬──────────┘
                                       │ Eloquent ORM
                                       ▼
                            ┌─────────────────────┐
                            │    MySQL Database    │
                            └─────────────────────┘
```

### 2.2 High-Level Request Lifecycle

A typical request flows as follows:

1. **User accesses a URL** (e.g., `GET /device_location`).
2. **Route Resolution**: `routes/web.php` matches the URI to `LocationController@showLocation`.
3. **Middleware Execution**:
   - `auth` verifies the user is logged in via the `web` guard.
   - `verified` ensures email verification is complete.
   - For admin routes, `auth:admin` and `admin.role` are applied.
   - Permission-based routes additionally run `CheckPermission` middleware.
4. **Controller Logic**:
   - Fetches device data from `device_response` table via `DeviceResponse` model.
   - Calls `DeviceLocationService` for geocoding via OpenCage API.
   - Applies timezone conversions using `CommonHelper` functions.
   - Prepares response data.
5. **View Rendering**: Data is passed to a Blade template (e.g., `Location.blade.php`).
6. **HTML Response**: Server renders complete HTML with all CSS/JS assets embedded via
   `URL::asset()` helper and returns to the browser.

### 2.3 Security Architecture

The application implements a multi-layered security model:

#### Authentication Guards
| Guard | Provider | Model | Purpose |
|-------|----------|-------|---------|
| `web` | `users` table | `App\Models\User` | Standard user authentication |
| `admin` | `admins` table | `App\Models\Admin` | Administrator authentication |
| `sanctum` | Token-based | `User` | API/Mobile app authentication |

#### Protection Mechanisms
- **CSRF Tokens**: All `POST`, `PUT`, and `DELETE` forms include `@csrf` directive.
- **Password Hashing**: Bcrypt via Laravel's `Hash` facade (automatic in `User` model casts).
- **API Rate Limiting**: Laravel's built-in throttle middleware.
- **XSS Prevention**: Blade's `{{ }}` syntax auto-escapes output.
- **SQL Injection**: Prevented by Eloquent's parameterized queries.

### 2.4 Service Layer Architecture

The application extracts complex business logic into dedicated service classes:

| Service | Responsibility |
|---------|---------------|
| `DeviceLocationService` | Geocoding, coordinate validation, location caching, batch processing |
| `DashboardStatisticsService` | Aggregating KPIs (users, payments, devices, returns) with caching |
| `PaymentService` | PayPal order creation, callback handling, webhook processing |
| `OpenAIService` | Azure OpenAI API communication for the chatbot feature |

This separation keeps controllers thin and promotes testability and reusability.

### 2.5 Dual-Guard Authentication System

RoadStat uses **two completely separate authentication systems**:

**User Authentication (`web` guard)**:
- Standard Laravel authentication with `Auth::routes()`.
- Users register via a custom OTP flow (Twilio SMS verification).
- Users log in at `/login` and are redirected to `/home`.
- Session stored in `sessions` table or file driver.

**Admin Authentication (`admin` guard)**:
- Separate login page at `/admin/login`.
- Uses `AdminLoginController` with custom `showLoginForm()` / `login()` methods.
- Authenticated against the `admins` table.
- Protected by `guest.admin` middleware to prevent double login.
- Sessions managed independently from user sessions.

This dual-guard approach ensures that user and admin sessions are completely
isolated — an admin login does not affect user sessions and vice versa.

---

## 3. Technology Stack & Dependencies

### 3.1 Backend (PHP / Laravel)

**Core Framework:**
- **PHP**: ^8.2
- **Laravel**: ^11.0
- **Composer**: Dependency management

**Key Composer Packages:**

| Package | Version | Purpose |
|---------|---------|---------|
| `laravel/framework` | ^11.0 | Core framework |
| `laravel/cashier` | ^15.6 | Stripe subscription management |
| `laravel/sanctum` | ^4.0 | API token authentication |
| `spatie/laravel-permission` | ^6.24 | Role & permission management |
| `srmklive/paypal` | ^3.0 | PayPal payment gateway |
| `twilio/sdk` | ^8.1 | SMS/OTP via Twilio |
| `maatwebsite/excel` | ^3.1 | Data export to CSV/Excel |
| `probots-io/pinecone-php` | * | Vector database for AI search |
| `laravel/tinker` | ^2.9 | REPL for debugging |
| `barryvdh/laravel-dompdf` | * | PDF generation (invoices) |

### 3.2 Frontend (No-Build Pipeline)

> **CRITICAL DESIGN DECISION**: This project does **NOT** use Node.js, NPM, Webpack,
> or Vite for bundling frontend assets. Despite `package.json` existing in the
> repository (from Laravel's default scaffold), **no `npm install` or `npm run build`
> commands are needed**. All frontend assets are pre-compiled/minified and stored
> directly in the `public/assets/` directory.

**Rationale:**
- Simplifies deployment on shared hosting (cPanel, XAMPP).
- Eliminates build step failures during deployment.
- Reduces DevOps complexity; any PHP server can host the app.
- Libraries are loaded from local copies (not CDN) for reliability.

**Frontend Stack:**

| Technology | Version | Location | Purpose |
|-----------|---------|----------|---------|
| Bootstrap | 5.x | `public/assets/css/` | Responsive CSS framework |
| jQuery | 3.5.1 | `public/assets/js/` | DOM manipulation & AJAX |
| Choices.js | Latest | `public/assets/libs/choices.js/` | Enhanced select dropdowns |
| SimpleBar | Latest | `public/assets/libs/simplebar/` | Custom scrollbars |
| Flatpickr | Latest | `public/assets/libs/flatpickr/` | Date & time pickers |
| Swiper | Latest | `public/assets/libs/swiper/` | Carousels & sliders |
| ApexCharts | Latest | `public/assets/libs/apexcharts/` | Interactive charts |
| DataTables | Latest | `public/assets/libs/datatables/` | Sortable/searchable tables |
| SweetAlert2 | Latest | `public/assets/libs/sweetalert2/` | Beautiful alert dialogs |

**Asset Loading Pattern in Blade:**
```html
<!-- CSS -->
<link href="{{URL::asset('assets/css/styles.min.css')}}" rel="stylesheet">
<link href="{{URL::asset('assets/libs/flatpickr/flatpickr.min.css')}}" rel="stylesheet">

<!-- JavaScript -->
<script src="{{URL::asset('assets/js/main.js')}}"></script>
<script src="{{URL::asset('assets/libs/apexcharts/apexcharts.min.js')}}"></script>
```

### 3.3 Database Layer

- **RDBMS**: MySQL 8.0+
- **ORM**: Laravel Eloquent
- **Query Builder**: Used for complex aggregations (e.g., device response grouping)
- **Raw Queries**: Used sparingly in `InsertDataFromCurl` for batch `insertOrIgnore`

### 3.4 Third-Party Services & APIs

| Service | Purpose | Configuration Key |
|---------|---------|-------------------|
| **Stripe** | Payment processing & subscriptions | `STRIPE_KEY`, `STRIPE_SECRET` |
| **OpenCage Geocoding** | Reverse geocoding (lat/lng → address) | `OPENCAGE_API_KEY` |
| **Twilio** | SMS OTP for registration | `TWILIO_SID`, `TWILIO_TOKEN` |
| **Azure OpenAI** | AI chat completions & embeddings | `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_KEY` |
| **Pinecone** | Vector database for semantic search | `PINECONE_API_KEY`, `PINECONE_INDEX` |
| **KKM IoT** | Device telemetry data source | Hardcoded endpoint in `InsertDataFromCurl` |
| **PayPal** | Legacy payment gateway | `PAYPAL_CLIENT_ID`, `PAYPAL_SECRET` |

---

## 4. Installation & Environment Setup

### 4.1 Prerequisites

| Requirement | Minimum Version | Notes |
|------------|----------------|-------|
| PHP | 8.2+ | With extensions: `mbstring`, `xml`, `curl`, `mysql`, `dom` |
| Composer | 2.x | Global installation recommended |
| MySQL | 8.0+ | Or MariaDB 10.4+ |
| XAMPP | Latest | For local development on Windows |
| Git | 2.x | For version control |

**No Node.js, NPM, or Yarn required.**

### 4.2 Step-by-Step Installation

#### Step 1: Clone the Repository
```bash
cd c:\xampp\htdocs
git clone [REPO_URL] roadstat_webapp
cd roadstat_webapp
```

#### Step 2: Install PHP Dependencies
```bash
composer install --optimize-autoloader
```
For production:
```bash
composer install --optimize-autoloader --no-dev
```

#### Step 3: Environment Configuration
```bash
copy .env.example .env
php artisan key:generate
```

#### Step 4: Configure `.env` File
Open `.env` and set the following critical values:
```ini
# Application
APP_NAME=RoadStat
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost/roadstat_webapp/public

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=roadstat_db
DB_USERNAME=root
DB_PASSWORD=

# Stripe
STRIPE_KEY=pk_test_xxxxxxxxxxxxx
STRIPE_SECRET=sk_test_xxxxxxxxxxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxx

# OpenCage Geocoding
OPENCAGE_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Twilio (OTP)
TWILIO_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_FROM=+1XXXXXXXXXX

# Azure OpenAI (Chatbot)
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
AZURE_OPENAI_DEPLOYMENT=gpt-4

# Pinecone (Vector Search)
PINECONE_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
PINECONE_INDEX=roadstat-faq

# Admin
ADMIN_EMAIL=admin@roadstat.com
```

#### Step 5: Database Setup
```bash
# Create the database in MySQL first, then:
php artisan migrate --seed
```

#### Step 6: Storage Linking
```bash
php artisan storage:link
```
This creates a symbolic link from `public/storage` to `storage/app/public`,
enabling public access to uploaded files (profile photos, invoices).

#### Step 7: Create Required Directories
```bash
mkdir storage\fonts
```
Required by DomPDF for font caching during invoice generation.

#### Step 8: Running the Application
**Option A — XAMPP:**
Access via browser: `http://localhost/roadstat_webapp/public`

**Option B — Artisan Serve:**
```bash
php artisan serve
# Access: http://127.0.0.1:8000
```

### 4.3 Environment Variables Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `APP_NAME` | Yes | Laravel | Application display name |
| `APP_URL` | Yes | — | Base URL (affects asset paths) |
| `APP_ENV` | Yes | local | `local`, `staging`, `production` |
| `DB_DATABASE` | Yes | — | MySQL database name |
| `STRIPE_KEY` | Yes | — | Stripe publishable key |
| `STRIPE_SECRET` | Yes | — | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Yes | — | For webhook signature verification |
| `OPENCAGE_API_KEY` | Yes | — | Geocoding API access |
| `TWILIO_SID` | For OTP | — | Twilio Account SID |
| `TWILIO_AUTH_TOKEN` | For OTP | — | Twilio Auth Token |
| `AZURE_OPENAI_ENDPOINT` | For Chat | — | Azure OpenAI resource endpoint |
| `AZURE_OPENAI_KEY` | For Chat | — | Azure OpenAI API key |
| `PINECONE_API_KEY` | For Chat | — | Pinecone vector DB key |
| `ADMIN_EMAIL` | Yes | — | Default admin notification email |

### 4.4 Scheduled Tasks (CRON)

The application scheduler is defined in `app/Console/Kernel.php`:

```php
protected function schedule(Schedule $schedule)
{
    // Heartbeat check — runs every minute
    $schedule->call(function () {
        \Log::info('✅ UAT scheduler heartbeat');
    })->everyMinute();

    // Fetch device telemetry data from KKM IoT API
    $schedule->command('insert:curl-data')->everyFifteenMinutes();

    // Export device response data for archival
    $schedule->command('export:device-response')->monthlyOn(1, '02:00');
}
```

**Registered Commands:**
| Command | Schedule | Description |
|---------|----------|-------------|
| `insert:curl-data` | Every 15 minutes | Fetches telemetry from KKM IoT API for all registered IMEIs |
| `export:device-response` | 1st of month, 2:00 AM | Exports device response data to file for archival |

**Server CRON Entry (Production):**
```bash
* * * * * cd /path-to-project && php artisan schedule:run >> /dev/null 2>&1
```

---

## 5. Directory Structure & Codebase Organization

### 5.1 Root Directory Map

```
roadstat_webapp/
├── app/
│   ├── Console/
│   │   ├── Commands/
│   │   │   ├── InsertDataFromCurl.php      # IoT data ingestion command
│   │   │   └── ExportDeviceResponse.php    # Monthly data export
│   │   └── Kernel.php                      # Task scheduling
│   ├── Helpers/
│   │   ├── CommonHelper.php                # Timezone utilities
│   │   └── RoleHierarchyHelper.php         # Role inheritance logic
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/                      # Admin-specific controllers
│   │   │   │   ├── AdminController.php
│   │   │   │   ├── AdminLoginController.php
│   │   │   │   ├── AdminProfileController.php
│   │   │   │   ├── AssetController.php
│   │   │   │   ├── DeviceController.php
│   │   │   │   ├── DeviceRegistrationController.php
│   │   │   │   ├── DeviceReturnController.php
│   │   │   │   ├── PaymentDashboardController.php
│   │   │   │   ├── PermissionController.php
│   │   │   │   ├── PlanController.php
│   │   │   │   ├── RoleController.php
│   │   │   │   ├── RolePermissionController.php
│   │   │   │   ├── RolesAndPermissionsController.php
│   │   │   │   ├── UserListController.php
│   │   │   │   ├── UserRoleAuditController.php
│   │   │   │   └── UserRoleController.php
│   │   │   ├── Auth/
│   │   │   │   ├── RegisterController.php  # Custom OTP registration
│   │   │   │   └── LoginController.php
│   │   │   ├── AccountDeletionController.php
│   │   │   ├── ChatbotController.php
│   │   │   ├── ContactController.php
│   │   │   ├── FaqController.php
│   │   │   ├── HomeController.php
│   │   │   ├── LocationController.php
│   │   │   ├── ManageAssetController.php
│   │   │   ├── ProfileController.php
│   │   │   ├── ResponseController.php
│   │   │   ├── ReturnDeviceController.php
│   │   │   ├── StripeController.php
│   │   │   ├── UserDeviceController.php
│   │   │   └── UserPaymentController.php
│   │   └── Middleware/
│   │       ├── CheckAdminRole.php
│   │       └── CheckPermission.php
│   ├── Models/
│   │   ├── Admin.php
│   │   ├── Asset.php
│   │   ├── Device.php
│   │   ├── DeviceResponse.php
│   │   ├── DeviceReturn.php
│   │   ├── PaymentDetail.php
│   │   ├── Plan.php
│   │   ├── SubscriptionPurchaseDetail.php
│   │   ├── User.php
│   │   └── UserRoleAudit.php
│   └── Services/
│       ├── DashboardStatisticsService.php
│       ├── DeviceLocationService.php
│       ├── OpenAIService.php
│       └── PaymentService.php
├── config/
│   ├── app.php
│   ├── auth.php                            # Guard definitions
│   ├── openai.php                          # Azure OpenAI config
│   ├── permission.php                      # Spatie config
│   └── stripe.php                          # Stripe config
├── database/
│   └── migrations/                         # 50+ migration files
├── public/
│   ├── assets/                             # ALL frontend assets
│   │   ├── css/
│   │   ├── js/
│   │   ├── images/
│   │   └── libs/                           # Third-party libraries
│   └── index.php                           # Application entry point
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php               # User layout
│       │   ├── layout.blade.php            # Admin layout
│       │   └── admin.blade.php
│       ├── admin/                          # Admin views
│       ├── auth/                           # Auth views
│       └── ...                             # Feature views
├── routes/
│   ├── web.php                             # Web routes (276 lines)
│   └── api.php                             # API routes
├── storage/
│   ├── app/public/                         # User uploads
│   ├── fonts/                              # DomPDF font cache
│   └── logs/                               # Application logs
├── .env                                    # Environment config
├── composer.json                           # PHP dependencies
└── package.json                            # (Unused — no-build approach)
```

### 5.2 Controllers Breakdown

#### User-Facing Controllers

| Controller | File | Key Methods | Description |
|-----------|------|-------------|-------------|
| `HomeController` | `HomeController.php` | `index()`, `consolidatedMap()` | User dashboard; checks subscription, fetches device stats, converts timezones. Redirects admins to the device index. |
| `LocationController` | `LocationController.php` | `showLocation()`, `searchData()` | Core tracking page; fetches device responses, calls OpenCage API for geocoding, supports date-range filtering. |
| `ProfileController` | `ProfileController.php` | `index()`, `update()`, `changePassword()` | Profile photo upload, email update (with verification check), password change with current-password validation. |
| `ManageAssetController` | `ManageAssetController.php` | `index()`, `store()`, `edit()`, `update()`, `destroy()` | Full CRUD for user assets. Validates device ownership and prevents duplicate device-asset assignments. |
| `StripeController` | `StripeController.php` | `index()`, `checkout()`, `success()`, `handleWebhook()`, `stopSubscription()`, `planscall()` | Manages the entire Stripe payment lifecycle including plan selection, checkout session creation, success callback, webhook event handling, and subscription cancellation. |
| `ReturnDeviceController` | `ReturnDeviceController.php` | `index()`, `show()`, `store()`, `cancel()` | Users submit device return requests with reason and tracking info. Can view request status and cancel pending requests. |
| `AccountDeletionController` | `AccountDeletionController.php` | `index()`, `validateDeletion()`, `destroy()` | Multi-step account deletion: validates no active assets remain, requires password confirmation, then deletes all user data (device responses, returns, devices, payments, subscriptions) and anonymizes the user record. Notifies admin via email. |
| `ChatbotController` | `ChatbotController.php` | `handleMessage()` | AI-powered chatbot using Azure OpenAI for embeddings/completions and Pinecone for semantic search. Falls back to Azure AI Agent for unmatched queries. |
| `FaqController` | `FaqController.php` | `index()` | Serves a hardcoded collection of 40+ FAQ entries covering subscription, setup, connectivity, pricing, security topics. Returns as array of objects to the view. |
| `ResponseController` | `ResponseController.php` | `fetchAndStoreResponse()`, `showResponse()` | Legacy controller with hardcoded sample telemetry data for development/testing. Parses JSON sensor data and inserts into `device_response` table. |
| `RegisterController` | `Auth/RegisterController.php` | `showRegistrationForm()`, `register()`, `sendOtpToMobile()`, `verifyOtp()`, `checkEmail()`, `MobileNocheck()` | Custom registration with OTP flow. Validates email uniqueness (checks both users AND admins tables), sends OTP via Twilio, verifies OTP before creating user account. |
| `ContactController` | `ContactController.php` | `index()`, `sendEmail()` | Contact form page and email submission. |
| `UserDeviceController` | `UserDeviceController.php` | `index()` | Displays the user's assigned devices with status information. |
| `UserPaymentController` | `UserPaymentController.php` | `index()`, `downloadInvoice()` | User's payment history view and PDF invoice download. |

#### Admin Controllers

| Controller | File | Key Methods | Description |
|-----------|------|-------------|-------------|
| `AdminController` | `Admin/AdminController.php` | `showDashboard()`, `showDeviceLocation()` | Admin dashboard with aggregated statistics from `DashboardStatisticsService` and all-user device responses from `DeviceLocationService`. Includes OpenCage geocoding for admin-level location display. |
| `AdminLoginController` | `Admin/AdminLoginController.php` | `showLoginForm()`, `login()`, `logout()` | Separate authentication for admin users with the `admin` guard. |
| `DeviceRegistrationController` | `Admin/DeviceRegistrationController.php` | `index()`, `store()`, `edit()`, `update()`, `destroy()`, `checkAvailability()`, `getUserSubscription()` | Full device lifecycle management. Validates 16-digit numeric IMEI format, enforces subscription-based device limits (checks `allowedQuantity` vs. assigned devices count), and provides AJAX endpoints for availability checking. |
| `DeviceReturnController` | `Admin/DeviceReturnController.php` | `index()`, `show()`, `updateStatus()`, `acknowledgeReceipt()` | Admin side of device returns. Can approve/reject return requests and acknowledge physical receipt (sets device status to `inactive`). Protected by `issues.view` and `issues.manage` permissions. |
| `UserListController` | `Admin/UserListController.php` | `index()`, `show()`, `destroy()`, `promoteToAdmin()`, `demoteToUser()`, `adminList()`, `assignAdminByEmail()`, `destroyAdmin()`, `searchSuggestions()`, `getUserRoles()`, `getAdminRoles()`, `getRoleId()`, `userDevices()` | Comprehensive user management with search/filter (by name, email, user type, date range, subscription type), AJAX search suggestions, user-to-admin promotion (creates record in `admins` table), admin-to-user demotion, role assignment via modal, and admin deletion (Super Admin only). |
| `PaymentDashboardController` | `Admin/PaymentDashboardController.php` | `index()`, `downloadInvoice()` | Admin payment analytics: total payments, payments by currency, payments by region, payments by status, recent transactions list. Supports filtering by date range and currency. |
| `PlanController` | `Admin/PlanController.php` | CRUD | Subscription plan management (create, edit, delete plans with pricing tiers). |
| `RoleController` | `Admin/RoleController.php` | CRUD | Role management with name, description, and guard assignment. Protected by granular permissions (`roles.create`, `roles.edit`, `roles.delete`). |
| `PermissionController` | `Admin/PermissionController.php` | CRUD | Permission management (e.g., `device.create`, `user.manage`). |
| `RolePermissionController` | `Admin/RolePermissionController.php` | `matrix()`, `updateMatrix()`, `show()`, `update()` | Permission matrix UI — a grid allowing Super Admins to bulk-assign permissions to roles. |
| `RolesAndPermissionsController` | `Admin/RolesAndPermissionsController.php` | `index()` | Landing page showing all roles and permissions in a unified view. |
| `UserRoleController` | `Admin/UserRoleController.php` | `showAssignForm()`, `assign()` | Assign roles to users/admins via a dedicated form. Supports both `user` and `admin` types. |
| `AdminProfileController` | `Admin/AdminProfileController.php` | `index()`, `update()` | Admin profile management (name, email, photo). |
| `AssetController` | `Admin/AssetController.php` | CRUD | Admin-level asset management. |

### 5.3 Models Breakdown

#### `User` Model (`app/Models/User.php`)

```php
class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable, HasRoles, Billable;

    protected $fillable = [
        'name', 'email', 'password', 'mobile_number',
        'country_code', 'profile_photo', 'role',
        'timezone', 'stripe_id', 'is_active'
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'password' => 'hashed',
    ];
}
```

**Key Traits:**
- `HasApiTokens` (Sanctum) — API token management.
- `Billable` (Cashier) — Stripe customer integration.
- `HasRoles` (Spatie) — Role/permission assignment.
- `Notifiable` — Email/SMS notifications.

#### `Admin` Model (`app/Models/Admin.php`)

```php
class Admin extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable, HasRoles;

    protected $fillable = ['name', 'email', 'password', 'profile_photo'];

    public function guardName(): string
    {
        return 'admin';
    }
}
```

**Key Detail:** The `guardName()` method returns `'admin'`, which tells Spatie
to use the `admin` guard when checking roles/permissions for this model.

#### `Device` Model (`app/Models/Device.php`)

- **Table**: `user_devices`
- **Primary Key**: `id`
- **Relationships**:
  - `belongsTo(User::class)` — device owner
  - `hasMany(DeviceReturn::class)` — return requests
- **Scopes**:
  - `scopeActive($query)` — filters `status = 'active'`
  - `scopeInactive($query)` — filters `status = 'inactive'`

#### `DeviceResponse` Model (`app/Models/DeviceResponse.php`)

- **Table**: `device_response`
- **Fillable Fields**: `device_id`, `asset_id`, `lattitude`, `longitude`, `status`,
  `api_response`, `up`, `batt`, `temp`, `hum`, `seq`, `received_at`,
  `imei`, `lat`, `log`, `datetime`
- **Casts**: `received_at` → `datetime`
- **Relationships**: `belongsTo(Device::class, 'device_id', 'device_id')`
- **Scopes**: `scopeActive()`, `scopeInactive()`

> **Note**: This is the highest-volume table in the system. Each device sends
> telemetry data every ~10 minutes, resulting in ~144 records per device per day.

#### `Plan` Model (`app/Models/Plan.php`)

- **Table**: `plans`
- **Primary Key**: `plan_id`
- **Multi-Currency Fields**: `price`, `price_usd`, `price_cad`, `price_inr`, `price_aed`
- **Multi-Currency Stripe IDs**: `stripe_price_id`, `stripe_price_id_usd`, etc.
- **Key Methods**:
  - `getPriceForCurrency($currency)` — returns the correct price column
  - `getStripePriceIdForCurrency($currency)` — returns the correct Stripe Price ID
- **Relationships**: `hasMany(SubscriptionPurchaseDetail::class)`

#### `SubscriptionPurchaseDetail` Model

- **Table**: `subscription_purchase_details`
- **Key Fields**: `user_id`, `plan_id`, `stripe_subscription_id`, `stripe_status`,
  `starts_at`, `ends_at`
- **Scopes**:
  - `scopeActive()` — `stripe_status = 'active' AND ends_at > now()`
  - `scopeExpired()` — `ends_at <= now()`
  - `scopeExpiringSoon($days = 7)` — active subscriptions expiring within N days

#### `PaymentDetail` Model

- **Table**: `payment_details`
- **Key Fields**: `user_id`, `stripe_session_id`, `stripe_payment_id`, `product_name`,
  `amount`, `quantity`, `currency`, `payment_status`, `customer_email`,
  `customer_name`, `shipping_address`
- **Casts**: `shipping_address` → `array`, `amount` → `decimal:2`
- **Scopes**: `scopeDateRange()`, `scopeByCurrency()`, `scopeByStatus()`

#### `DeviceReturn` Model

- **Table**: `device_returns`
- **Key Fields**: `device_id`, `user_id`, `tracking_id`, `reason`, `status`,
  `remarks`, `admin_confirmed_at`
- **Status Values**: `pending`, `approved`, `rejected`, `acknowledged`
- **Scopes**: `scopePending()`, `scopeApproved()`, `scopeRejected()`

#### `Asset` Model

- **Table**: `assets`
- **Key Fields**: `user_id`, `asset_name`, `device_id`, `description`
- **Relationships**: `belongsTo(User)`, `belongsTo(Device)`
- **Purpose**: Maps a user-friendly name (e.g., "Delivery Van #3") to a device IMEI.

#### `UserRoleAudit` Model

- **Table**: `user_role_audit`
- **Key Fields**: `user_id`, `user_type`, `role_id`, `action`, `changes`,
  `changed_by_id`, `changed_by_type`
- **Casts**: `changes` → `array`
- **Relationships**: `user()` (MorphTo), `role()` (BelongsTo), `changedBy()` (MorphTo)
- **Purpose**: Audit trail for all role assignments/removals. Records who made the
  change (polymorphic — can be a User or Admin) and what changed.

### 5.4 Services Layer

#### `DeviceLocationService`

| Method | Parameters | Description |
|--------|-----------|-------------|
| `getLatestDeviceResponse()` | `$userId = null` | Fetches the most recent device response with valid GPS coordinates. If `$userId` is provided, filters to that user's devices only. |
| `getAllUserDeviceResponses()` | `$userId = null` | Returns a collection of all device responses with location data for the user (or all users if null). Used on the admin dashboard. |
| `hasValidCoordinates()` | `$deviceResponse` | Checks if lat/lng values are non-null, non-zero, and within valid ranges (-90 to 90, -180 to 180). |
| `getLocationName()` | `$latitude, $longitude` | Returns a geocoded address string. Uses **caching** (`Cache::remember`) to avoid repeated API calls for the same coordinates. |
| `fetchLocationFromApi()` | `$latitude, $longitude` | Makes the actual HTTP call to OpenCage API. Parses the JSON response and extracts the `formatted` address field. |
| `getBatchLocations()` | `array $coordinates` | Processes multiple coordinate pairs in a single call, each leveraging the cache. |
| `clearLocationCache()` | `$latitude, $longitude` | Invalidates the cached location for specific coordinates. |

#### `DashboardStatisticsService`

Aggregates KPIs for the admin dashboard with **5-minute caching** on each:

| Method | Cache Key | Returns |
|--------|-----------|---------|
| `getUserStatistics()` | `dashboard_user_stats` | `all_users` count, `total_plans` count |
| `getPaymentStatistics()` | `dashboard_payment_stats` | `totalPayments` sum, `paymentsThisMonth`, `totalTransactions` |
| `getSubscriptionStatistics()` | `dashboard_subscription_stats` | `activeSubscriptions`, `expiringSubscriptions`, `totalSubscriptions` |
| `getDeviceStatistics()` | `dashboard_device_stats` | `totalDevices`, `activeDevices`, `inactiveDevices` |
| `getDeviceReturnStatistics()` | `dashboard_return_stats` | `totalReturns`, `pendingReturns`, `approvedReturns`, `rejectedReturns` |
| `clearCache()` | — | Invalidates all 5 cache keys |
| `getAllStatistics()` | — | Combines all of the above into a single array |

#### `PaymentService` (PayPal — Legacy)

| Method | Description |
|--------|-------------|
| `createOrder($planName)` | Creates a PayPal order with amount based on plan name (e.g., `uspro` → $49, `usgrowth` → $99). Stores order in repository. |
| `handleCallback($request)` | Captures the PayPal payment after buyer approval. Updates payment status. |
| `handleWebhook($webhookData)` | Processes PayPal webhook events (`CHECKOUT.ORDER.APPROVED`, `DECLINED`, `COMPLETED`, `VOIDED`). |

### 5.5 Helpers

#### `CommonHelper.php` (`app/Helpers/CommonHelper.php`)

Three global functions for timezone management:

```php
// Convert a UTC datetime string to user's timezone
function convertUtcToUserTimeZone($utcDatetime, $timezone)

// Update/format a datetime with timezone offset
function timezoneupdate($datetime, $offset)

// Detect user timezone based on IP address
function getUserTimeZone($ip)
```

**Usage in Controllers:**
```php
$userTimeZone = getUserTimeZone($request->ip());
Session::put('user_time_zone', $userTimeZone);
$localTime = convertUtcToUserTimeZone($deviceResponse->datetime, $userTimeZone);
```

#### `RoleHierarchyHelper.php` (`app/Helpers/RoleHierarchyHelper.php`)

Manages a role inheritance system:

| Function | Description |
|----------|-------------|
| `getRoleHierarchy()` | Returns the complete hierarchy of parent-child role relationships. |
| `getInheritedPermissions($role)` | Collects all permissions for a role, including those inherited from parent roles. |
| `canRoleInheritFrom($childRole, $parentRole)` | Checks if a specific inheritance relationship is valid. |
| `hasPermissionThroughHierarchy($role, $permission)` | Checks if a role has a permission either directly or through inheritance. |
| `getRoleHierarchyTree()` | Generates a visual tree representation of the role hierarchy. |

### 5.6 Middleware Stack

#### `CheckPermission` Middleware

**File**: `app/Http/Middleware/CheckPermission.php`
**Registration**: Used as `permission:X` in route definitions.

**Behavior:**
1. Supports both `admin` and `web` guards.
2. **Super Admin Bypass**: If the authenticated admin has the "Super Admin" role, all
   permission checks are skipped — full access is granted.
3. Extracts the required permission(s) from the route middleware parameter
   (e.g., `permission:roles.view,permissions.view` requires ANY of those permissions).
4. For admin guard: checks `$admin->hasAnyPermission($permissions)`.
5. For web guard: checks `$user->hasAnyPermission($permissions)`.
6. Returns `403 Forbidden` if the check fails.

**Route Usage Examples:**
```php
Route::middleware(['permission:roles.view'])->group(function () { ... });
Route::middleware(['permission:roles.manage'])->group(function () { ... });
Route::middleware(['permission:issues.view'])->group(function () { ... });
Route::middleware(['permission:roles.view,permissions.view'])->group(function () { ... });
```

#### `CheckAdminRole` Middleware

**File**: `app/Http/Middleware/CheckAdminRole.php`
**Registration**: Used as `admin.role` in admin route groups.

**Behavior:**
1. Verifies the user is authenticated with the `admin` guard.
2. Checks that the admin has at least one role with `guard_name = 'admin'`.
3. If not, logs the admin out and redirects to the admin login page with an error.

### 5.7 Console Commands

#### `InsertDataFromCurl` (`insert:curl-data`)

**Signature**: `insert:curl-data {imei?}`
**Schedule**: Every 15 minutes

This is the **primary IoT data ingestion pipeline**. It:

1. **Accepts optional IMEI argument** — if provided, processes only that device.
   Otherwise, fetches all unique IMEIs from both `assets` and `device_response` tables.

2. **Fetches telemetry** from `https://post.kkmiot.com:8092/lte/viewdata.jsp?imei={IMEI}`
   which returns an HTML table of device events.

3. **Parses the HTML** using `DOMDocument` to extract table rows.

4. **Processes rows in reverse chronological order** (oldest to newest) to
   correctly carry forward values like `latestTemp`, `latestHum`, `latestLat`, etc.

5. **Handles two message types**:
   - **`rpt` (Report)**: Contains `emg` (emergency/GPS events with lat/lng) and
     `evt` (environmental events with temp/hum). Extracts coordinates from
     `type:50` emergency events.
   - **`alive` (Heartbeat)**: Contains battery, uptime, temperature, humidity.

6. **Deduplication**: Checks existing records by IMEI + sequence number before inserting.

7. **Batch Insert**: Uses `insertOrIgnore()` in chunks of 100 for efficiency.

8. **Verification**: Counts inserted rows to confirm successful persistence.

**Data Fields Extracted:**
| Field | Source | Description |
|-------|--------|-------------|
| `imei` | Row cell 0 | Device IMEI number |
| `seq` | JSON `seq` | Sequence number (unique per device) |
| `datetime` | UTC timestamp | Converted to `Y-m-d H:i:s` format |
| `temp` | `evt[].temp` | Temperature in Celsius |
| `hum` | `evt[].hum` | Humidity percentage |
| `lat` | `emg[].lat` | Latitude (from GPS events) |
| `log` | `emg[].log` | Longitude (from GPS events) |
| `batt` | `batt` | Battery level in millivolts |
| `up` | `up` | Device uptime in seconds |
| `status` | Derived | `'active'` for rpt, `'alive'` for alive messages |

### 5.8 Views & Blade Templates

#### Layout Templates

**`resources/views/layouts/app.blade.php`** (User Layout)
- Provides HTML skeleton for user-facing pages.
- Includes `@csrf` meta tag for AJAX requests.
- Yields sections: `@yield('title')`, `@yield('meta-title')`, `@yield('keywords')`,
  `@yield('description')`, `@yield('content')`.
- Loads Bootstrap 5 CSS and jQuery from `public/assets/`.

**`resources/views/layouts/layout.blade.php`** (Admin Layout)
- Full-featured admin template with 800+ lines.
- Implements the "Switcher" off-canvas panel for theme customization.
- HTML attributes control layout: `data-nav-layout="vertical"`, `data-theme-mode="light"`,
  `data-toggled="close"`.
- Includes Google Tag Manager and Meta Pixel scripts (production only).
- Dynamic sidebar with permission-based menu item visibility.
- Top navbar with profile dropdown, notifications, and search.

---

## 6. Database Schema & Data Models

### 6.1 Entity Relationship Overview

```
┌─────────┐       ┌──────────────┐       ┌─────────────────────────┐
│  users  │──1:N──│ user_devices │──1:N──│   device_response       │
│         │       │  (devices)   │       │   (telemetry data)      │
└────┬────┘       └──────┬───────┘       └─────────────────────────┘
     │                   │
     │              1:N  │
     │                   ▼
     │            ┌──────────────┐
     │            │device_returns│
     │            └──────────────┘
     │
     ├──1:N──┌──────────────────────────────┐
     │       │ subscription_purchase_details │
     │       └──────────────┬───────────────┘
     │                      │ N:1
     │                      ▼
     │               ┌──────────┐
     │               │  plans   │
     │               └──────────┘
     │
     ├──1:N──┌────────────────┐
     │       │ payment_details│
     │       └────────────────┘
     │
     ├──1:N──┌────────┐       ┌──────────────┐
     │       │ assets │──N:1──│ user_devices  │
     │       └────────┘       └──────────────┘
     │
     └──M:N──┌───────┐──M:N──┌─────────────┐
             │ roles │       │ permissions │
             └───────┘       └─────────────┘

┌─────────┐       ┌───────┐
│ admins  │──M:N──│ roles │
│         │       │       │
└─────────┘       └───────┘
```

### 6.2 Users Table

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | Primary key |
| `name` | VARCHAR(255) | NOT NULL | User's full name |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Login identifier |
| `email_verified_at` | TIMESTAMP | NULLABLE | Email verification date |
| `password` | VARCHAR(255) | NOT NULL | Bcrypt hashed |
| `mobile_number` | VARCHAR(20) | NULLABLE | For OTP verification |
| `country_code` | VARCHAR(10) | NULLABLE | Phone country code |
| `profile_photo` | VARCHAR(255) | NULLABLE | Path to uploaded photo |
| `role` | VARCHAR(50) | DEFAULT 'user' | Legacy role field |
| `timezone` | VARCHAR(50) | NULLABLE | User's timezone |
| `stripe_id` | VARCHAR(255) | NULLABLE | Stripe Customer ID |
| `is_active` | BOOLEAN | DEFAULT true | Account status flag |
| `role_id` | BIGINT | FK, NULLABLE | Links to Spatie roles |
| `remember_token` | VARCHAR(100) | NULLABLE | "Remember me" token |
| `created_at` | TIMESTAMP | | Record creation |
| `updated_at` | TIMESTAMP | | Last modification |

### 6.3 Admins Table

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | Primary key |
| `name` | VARCHAR(255) | NOT NULL | Admin's name |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Login email |
| `email_verified_at` | TIMESTAMP | NULLABLE | Verification date |
| `password` | VARCHAR(255) | NOT NULL | Bcrypt hashed |
| `profile_photo` | VARCHAR(255) | NULLABLE | Photo path |
| `role_id` | BIGINT | FK, NULLABLE | Links to Spatie roles |
| `remember_token` | VARCHAR(100) | NULLABLE | Session token |
| `created_at` / `updated_at` | TIMESTAMP | | Timestamps |

### 6.4 Devices Table (`user_devices`)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | Primary key |
| `user_id` | BIGINT | FK → users.id | Device owner |
| `device_id` | VARCHAR(16) | NOT NULL | 16-digit numeric IMEI |
| `status` | ENUM | 'active', 'inactive' | Device status |
| `expiry_date` | DATE | NULLABLE | Device assignment expiry |
| `created_at` / `updated_at` | TIMESTAMP | | Timestamps |

### 6.5 Device Responses Table

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | BIGINT | PK, AUTO_INCREMENT | Primary key |
| `device_id` | VARCHAR(255) | NULLABLE | Legacy device reference |
| `asset_id` | BIGINT | NULLABLE | Asset reference |
| `imei` | VARCHAR(20) | NULLABLE | Device IMEI (new column) |
| `lattitude` | DECIMAL | NULLABLE | Legacy latitude field |
| `longitude` | DECIMAL | NULLABLE | Legacy longitude field |
| `lat` | DECIMAL | NULLABLE | Latitude (new column) |
| `log` | DECIMAL | NULLABLE | Longitude (new column) |
| `status` | VARCHAR(50) | | `'active'` or `'alive'` |
| `api_response` | TEXT | NULLABLE | Raw API response |
| `up` | BIGINT | NULLABLE | Device uptime (seconds) |
| `batt` | INT | NULLABLE | Battery (millivolts) |
| `temp` | DECIMAL | NULLABLE | Temperature (°C) |
| `hum` | DECIMAL | NULLABLE | Humidity (%) |
| `seq` | INT | NULLABLE | Sequence number |
| `datetime` | DATETIME | NULLABLE | Event timestamp |
| `received_at` | TIMESTAMP | NULLABLE | Server receive time |
| `created_at` / `updated_at` | TIMESTAMP | | Timestamps |

> **Performance Note**: This table can grow to millions of rows. Queries are optimized
> using `GROUP BY DATE(datetime)`, `MAX(datetime)`, and indexed on `imei` + `seq`.

### 6.6 Assets Table

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | BIGINT | PK | Primary key |
| `user_id` | BIGINT | FK → users.id | Asset owner |
| `asset_name` | VARCHAR(255) | NOT NULL | Display name |
| `device_id` | VARCHAR(255) | NOT NULL | Linked device IMEI |
| `description` | TEXT | NULLABLE | Asset description |
| `created_at` / `updated_at` | TIMESTAMP | | Timestamps |

### 6.7 Plans Table

| Column | Type | Description |
|--------|------|-------------|
| `plan_id` | BIGINT (PK) | Auto-incrementing ID |
| `plan_name` | VARCHAR(255) | Display name (e.g., "Basic Monthly") |
| `plan_type` | VARCHAR(50) | `monthly` or `yearly` |
| `description` | TEXT | Plan description |
| `price` | DECIMAL | Default price (CAD) |
| `price_usd` | DECIMAL | USD pricing |
| `price_cad` | DECIMAL | CAD pricing |
| `price_inr` | DECIMAL | INR pricing |
| `price_aed` | DECIMAL | AED pricing |
| `currency` | VARCHAR(10) | Default currency |
| `duration` | INT | Duration in days |
| `stripe_price_id` | VARCHAR(255) | Default Stripe Price ID |
| `stripe_price_id_usd` | VARCHAR(255) | USD Stripe Price ID |
| `stripe_price_id_cad` | VARCHAR(255) | CAD Stripe Price ID |
| `stripe_price_id_inr` | VARCHAR(255) | INR Stripe Price ID |
| `stripe_price_id_aed` | VARCHAR(255) | AED Stripe Price ID |
| `stripe_product_id` | VARCHAR(255) | Stripe Product ID |
| `status` | VARCHAR(20) | Plan visibility status |

### 6.8 Subscription Purchase Details

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT (PK) | Primary key |
| `user_id` | BIGINT (FK) | Subscriber |
| `plan_id` | BIGINT (FK) | Selected plan |
| `stripe_subscription_id` | VARCHAR(255) | Stripe Subscription ID |
| `stripe_status` | VARCHAR(50) | `active`, `canceled`, `past_due` |
| `starts_at` | DATETIME | Subscription start |
| `ends_at` | DATETIME | Subscription end |

### 6.9 Payment Details

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT (PK) | Primary key |
| `user_id` | BIGINT (FK) | Paying user |
| `stripe_session_id` | VARCHAR(255) | Checkout session |
| `stripe_payment_id` | VARCHAR(255) | Payment intent |
| `product_name` | VARCHAR(255) | Plan name |
| `amount` | DECIMAL(10,2) | Charged amount |
| `quantity` | INT | Number of items |
| `currency` | VARCHAR(10) | Payment currency |
| `payment_status` | VARCHAR(50) | `paid`, `pending`, `failed` |
| `customer_email` | VARCHAR(255) | Stripe customer email |
| `customer_name` | VARCHAR(255) | Stripe customer name |
| `shipping_address` | JSON | Address data |

### 6.10 Device Returns Table

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT (PK) | Primary key |
| `device_id` | BIGINT | Device being returned |
| `user_id` | BIGINT (FK) | Requesting user |
| `tracking_id` | VARCHAR(255) | Shipping tracking number |
| `reason` | TEXT | Return reason |
| `status` | VARCHAR(50) | `pending` → `approved`/`rejected` → `acknowledged` |
| `remarks` | TEXT | Admin remarks |
| `admin_confirmed_at` | DATETIME | Physical receipt confirmation |

### 6.11 Roles & Permissions (Spatie)

Spatie's `laravel-permission` creates these tables:

| Table | Purpose |
|-------|---------|
| `roles` | Role definitions (name, guard_name) |
| `permissions` | Permission definitions (name, guard_name) |
| `model_has_roles` | Polymorphic pivot linking users/admins to roles |
| `model_has_permissions` | Direct permission assignments |
| `role_has_permissions` | Role-to-permission mappings |
| `role_hierarchy` | Custom table for parent-child role inheritance |

### 6.12 User Role Audit Table

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT (PK) | Primary key |
| `user_id` | BIGINT | Affected user/admin ID |
| `user_type` | VARCHAR(255) | `App\Models\User` or `App\Models\Admin` |
| `role_id` | BIGINT (FK) | Role that was assigned/removed |
| `action` | VARCHAR(50) | `assigned`, `removed`, `changed` |
| `changes` | JSON | Before/after state |
| `changed_by_id` | BIGINT | Admin who made the change |
| `changed_by_type` | VARCHAR(255) | Polymorphic type |

### 6.13 Migration History

The project contains **50+ migrations** spanning from initial Laravel setup to
the latest RBAC additions. Key migration categories:

| Period | Migrations | Purpose |
|--------|-----------|---------|
| 2024-01 | `create_users_table`, `create_cache_table`, `create_jobs_table` | Laravel defaults |
| 2024-04 to 2024-08 | OTP table, mobile number, country code, profile photo, timezone | User registration enhancements |
| 2024-12 | Subscriptions, user_devices, assets, invoices, device_returns, device_response | Core business tables |
| 2025-01 | Payment details, subscription purchase details, plans, assets | Billing system |
| 2025-02 | Admins table, user_id to assets | Admin separation |
| 2025-12 | Status flags, device returns enhancements, multi-currency, IMEI/lat/log columns | Feature expansion |
| 2025-12 (Late) | Permission tables, modules, role hierarchy, role audit, role assignments | Full RBAC system |
| 2026-01 | Standard user role assignment to existing users | Data migration |

---

## 7. Authentication & Registration Module

### 7.1 User Registration Flow

The registration process is a **multi-step flow** managed by `RegisterController`:

```
Step 1: Form Display
├── GET /register → showRegistrationForm()
├── Shows form with: Name, Email, Mobile, Country Code, Password
└── AJAX validation on email and mobile (real-time)

Step 2: Real-Time Validation (AJAX)
├── GET /user-email?email=X → checkEmail()
│   ├── Checks users table for existing email
│   └── Also checks admins table (prevents admin emails from registering as users)
├── GET /mobile-no-check?mobile=X → MobileNocheck()
│   └── Validates mobile number uniqueness
└── Returns JSON success/error

Step 3: OTP Generation
├── POST /generate-otp → sendOtpToMobile()
│   ├── Generates a random numeric OTP
│   ├── Stores OTP in the `otps` table with expiry
│   ├── Sends OTP via Twilio SMS to user's mobile
│   └── Also sends OTP via email as backup
└── Returns success → frontend shows OTP input field

Step 4: OTP Verification
├── POST /verify-otp → verifyOtp()
│   ├── Checks OTP against `otps` table
│   ├── Validates OTP hasn't expired
│   └── Returns success → frontend enables submit button
└── On failure: returns error message

Step 5: Account Creation
├── POST /register → register()
│   ├── Re-validates all fields server-side
│   ├── Creates User record with hashed password
│   ├── Assigns default "Standard User" role via Spatie
│   ├── Sends email verification notification
│   └── Redirects to /home (or verification notice)
└── User is now logged in
```

### 7.2 OTP Verification via Twilio

The OTP system uses the Twilio SDK for SMS delivery:

```php
// In RegisterController::sendOtpToMobile()
$twilio = new \Twilio\Rest\Client(env('TWILIO_SID'), env('TWILIO_AUTH_TOKEN'));
$twilio->messages->create($mobileNumber, [
    'from' => env('TWILIO_FROM'),
    'body' => "Your RoadStat verification code is: {$otp}"
]);
```

**OTP Table Structure:**
- `id`, `mobile_number`, `otp_code`, `expires_at`, `verified`, `created_at`

### 7.3 Admin Login System

Admins use a completely separate login flow:

```
GET  /admin/login  → AdminLoginController@showLoginForm
POST /admin/login  → AdminLoginController@login
POST /admin/logout → AdminLoginController@logout
```

- Uses the `admin` guard: `Auth::guard('admin')->attempt($credentials)`
- Protected by `guest.admin` middleware (prevents logged-in admins from seeing login)
- On success, redirects to `/admin/dashboard`

### 7.4 Password Management

**Change Password Flow (ProfileController):**
1. User navigates to `/change-password`.
2. Submits: current password, new password, confirmation.
3. Controller validates current password matches using `Hash::check()`.
4. Updates the password (auto-hashed via model cast).

### 7.5 Email Verification

- Laravel's built-in email verification is enabled: `Auth::routes(['verify' => true])`
- The `verified` middleware ensures users verify email before accessing protected routes.
- Verification email uses Laravel's `MustVerifyEmail` contract on the User model.

---

## 8. Role-Based Access Control (RBAC)

### 8.1 Spatie Permission Package

The application uses `spatie/laravel-permission` v6.24 for managing roles and permissions.

**Key Concepts:**
- **Roles** are scoped to guards (`web` for users, `admin` for admins).
- **Permissions** are similarly guard-scoped.
- A user/admin can have multiple roles.
- A role can have multiple permissions.
- Permissions can be checked via `$user->hasPermissionTo('X')` or middleware.

**Example Permission Naming Convention:**
```
roles.view          — Can view roles list
roles.create        — Can create new roles
roles.edit          — Can edit existing roles
roles.delete        — Can delete roles
roles.manage        — Can manage role-permission assignments
permissions.view    — Can view permissions
permissions.create  — Can create permissions
permissions.edit    — Can edit permissions
permissions.delete  — Can delete permissions
issues.view         — Can view device return issues
issues.manage       — Can approve/reject device returns
```

### 8.2 Role Hierarchy System

RoadStat extends Spatie with a **custom role hierarchy** implemented in
`RoleHierarchyHelper.php` and the `role_hierarchy` table:

```
Super Admin (inherits all)
├── Admin (inherits Manager permissions + admin-specific)
│   └── Manager (inherits Standard User permissions + management)
│       └── Standard User (base permissions)
└── Viewer (read-only access)
```

**How Inheritance Works:**
```php
// RoleHierarchyHelper::getInheritedPermissions($role)
// 1. Get the role's direct permissions
// 2. Find all ancestor roles in the hierarchy
// 3. Merge permissions from all ancestors
// 4. Return the combined, deduplicated permission set
```

### 8.3 Permission Matrix UI

The **Permission Matrix** is a powerful admin tool accessed at `/admin/roles/permission-matrix`:

- **Controller**: `RolePermissionController@matrix`
- **View**: Renders a grid/table with roles as columns and permissions as rows.
- **Interaction**: Super Admins check/uncheck boxes to grant/revoke permissions.
- **Bulk Update**: `POST /admin/roles/permission-matrix/update` processes the entire matrix.

### 8.4 CheckPermission Middleware

**Detailed Logic Flow:**

```php
public function handle($request, Closure $next, ...$permissions)
{
    // 1. Determine active guard
    if (Auth::guard('admin')->check()) {
        $user = Auth::guard('admin')->user();
        $guard = 'admin';
    } elseif (Auth::guard('web')->check()) {
        $user = Auth::guard('web')->user();
        $guard = 'web';
    } else {
        abort(403, 'Unauthenticated');
    }

    // 2. Super Admin bypass
    if ($guard === 'admin' && $user->hasRole('Super Admin')) {
        return $next($request);  // Full access
    }

    // 3. Check permissions
    $requiredPermissions = explode(',', implode(',', $permissions));
    if (!$user->hasAnyPermission($requiredPermissions)) {
        abort(403, 'Insufficient permissions');
    }

    return $next($request);
}
```

### 8.5 CheckAdminRole Middleware

Ensures only properly role-assigned admins can access the admin panel:

```php
public function handle($request, Closure $next)
{
    if (!Auth::guard('admin')->check()) {
        return redirect()->route('admin.login');
    }

    $admin = Auth::guard('admin')->user();
    $adminRoles = $admin->roles->where('guard_name', 'admin');

    if ($adminRoles->isEmpty()) {
        Auth::guard('admin')->logout();
        return redirect()->route('admin.login')
            ->with('error', 'You do not have admin access.');
    }

    return $next($request);
}
```

### 8.6 Super Admin Bypass

The Super Admin role has **unrestricted access** to all admin features. This is
enforced at two levels:

1. **Middleware Level**: `CheckPermission` skips all checks for Super Admins.
2. **UI Level**: Blade templates use `@role('Super Admin')` to show/hide elements.
3. **Controller Level**: Some actions (like `destroyAdmin`) have explicit Super Admin checks:
   ```php
   if (!$currentAdmin->hasRole('Super Admin')) {
       return redirect()->back()->with('error', 'Only Super Admin can delete admins.');
   }
   ```

### 8.7 Role Audit Trail

Every role change is logged to the `user_role_audit` table:

```php
UserRoleAudit::create([
    'user_id'        => $targetUser->id,
    'user_type'      => get_class($targetUser),  // User or Admin
    'role_id'        => $role->id,
    'action'         => 'assigned',               // or 'removed'
    'changes'        => ['from' => $oldRoles, 'to' => $newRoles],
    'changed_by_id'  => $currentAdmin->id,
    'changed_by_type'=> get_class($currentAdmin),
]);
```

---

## 9. Device Management & IoT Tracking

### 9.1 Device Registration by Admin

Admins register physical IoT devices into the system before they can be assigned:

**Endpoint**: `POST /admin/device/register`
**Controller**: `DeviceRegistrationController@store`

**Validation Rules:**
```php
$validator = Validator::make($request->all(), [
    'user_id'    => 'required|exists:users,id',
    'device_id'  => 'required|string|size:16|regex:/^[0-9]{16}$/',
    // ... other fields
]);
```

**Business Rules:**
1. Device ID must be exactly 16 numeric digits (IMEI format).
2. Device must not already be registered to another user.
3. User's subscription must allow additional devices:
   ```php
   $assignedDevices = Device::where('user_id', $request->user_id)
       ->where('expiry_date', '>=', now())
       ->count();

   if ($assignedDevices >= $allowedQuantity) {
       Alert::error('Device Limit Reached', "...");
       return redirect()->back();
   }
   ```

### 9.2 Device-to-User Assignment

The assignment chain follows:

```
Subscription Plan → Allowed Device Quantity
       ↓
Admin Registers Device → user_devices table (user_id, device_id, status)
       ↓
User Creates Asset → assets table (user_id, asset_name, device_id)
       ↓
IoT Device Sends Data → device_response table (imei, lat, log, temp, hum...)
       ↓
User Views Dashboard → Map + Charts showing device telemetry
```

### 9.3 Device Response Data Ingestion

Data flows into the system through two pathways:

**Pathway 1 — Automated CRON (`InsertDataFromCurl`)**
- Runs every 15 minutes.
- Fetches data for ALL registered IMEIs.
- Parses HTML response from KKM IoT API.
- Inserts deduplicated records.

**Pathway 2 — Legacy Manual (`ResponseController`)**
- Contains hardcoded sample data for development.
- Directly creates `DeviceResponse` records.
- Used for testing and initial data seeding.

### 9.4 InsertDataFromCurl Command — Deep Dive

This is the most critical background process. Full pipeline:

```
1. getAllUniqueImeis()
   ├── SELECT DISTINCT device_id FROM assets
   ├── SELECT DISTINCT imei FROM device_response
   └── MERGE + DEDUPLICATE → array of IMEIs

2. For each IMEI:
   ├── HTTP GET → kkmiot.com with IMEI
   ├── Parse HTML table → DOMDocument
   ├── Extract rows → remove header → REVERSE order
   │
   ├── For each row (3 cells: IMEI, JSON, Timestamp):
   │   ├── Decode JSON
   │   ├── Update global trackers: latestBatt, latestUp, latestLat, etc.
   │   │
   │   ├── IF msg == 'rpt':
   │   │   ├── Extract GPS from emg[] (type:50 events)
   │   │   ├── Extract temp/hum from evt[] (latest event)
   │   │   ├── Create data row with all fields
   │   │   └── ADD to dataRows array
   │   │
   │   └── IF msg == 'alive':
   │       ├── Extract batt, up, temp, hum directly
   │       ├── Create data row with status='alive'
   │       └── ADD to dataRows array
   │
   ├── DEDUPLICATE: Check existing seq numbers in DB
   ├── FILTER: Remove rows with existing seq
   ├── CHUNK: Split into batches of 100
   ├── INSERT: DB::table('device_response')->insertOrIgnore($chunk)
   └── VERIFY: Count inserted rows
```

### 9.5 Location Tracking & Geocoding

The `LocationController` handles user-facing tracking:

**`showLocation()` Method:**
1. Fetches authenticated user's devices.
2. Queries `device_response` for records matching the user's devices.
3. For each response with valid coordinates:
   - Calls OpenCage API for reverse geocoding.
   - Converts UTC datetime to user's timezone.
4. Returns paginated results to the Blade view.

**`searchData()` Method (AJAX):**
1. Accepts `start_date` and `end_date` from the frontend.
2. Filters `device_response` records within the date range.
3. Returns JSON array of location points for map plotting.

### 9.6 DeviceLocationService

This service encapsulates all location-related logic:

**Coordinate Validation:**
```php
public function hasValidCoordinates($deviceResponse)
{
    return !is_null($deviceResponse->lat)
        && !is_null($deviceResponse->log)
        && $deviceResponse->lat != 0
        && $deviceResponse->log != 0
        && abs($deviceResponse->lat) <= 90
        && abs($deviceResponse->log) <= 180;
}
```

**Geocoding with Caching:**
```php
public function getLocationName($latitude, $longitude)
{
    $cacheKey = "location_{$latitude}_{$longitude}";

    return Cache::remember($cacheKey, now()->addHours(24), function () use ($latitude, $longitude) {
        return $this->fetchLocationFromApi($latitude, $longitude);
    });
}
```

This caching strategy prevents redundant API calls for devices that remain stationary.

### 9.7 Timezone Handling

Device telemetry is stored in **UTC**. Conversion happens at display time:

```php
// In HomeController::index()
$userTimeZone = getUserTimeZone($request->ip());
Session::put('user_time_zone', $userTimeZone);

// Later, when displaying:
$localDatetime = convertUtcToUserTimeZone($response->datetime, $userTimeZone);
```

**`getUserTimeZone($ip)`** detects the user's timezone from their IP address using
an IP geolocation service, then stores it in the session for subsequent requests.

### 9.8 Device Return Workflow

The device return process involves both user and admin actions:

```
USER SIDE:
1. GET  /return-device           → View return form + existing requests
2. POST /return-device           → Submit new return request
   ├── Validates device belongs to user
   ├── Checks no pending request exists for this device
   ├── Creates DeviceReturn record (status: 'pending')
   └── Stores tracking_id and reason
3. GET  /return-device/{id}      → View specific request details
4. DELETE /return-device/{id}    → Cancel a pending request

ADMIN SIDE:
1. GET  /admin/device-returns    → View all return requests (permission: issues.view)
2. GET  /admin/device-returns/{id} → View request details
3. PUT  /admin/device-returns/{id}/status → Approve or reject (permission: issues.manage)
4. PUT  /admin/device-returns/{id}/acknowledge → Confirm physical receipt
   ├── Sets admin_confirmed_at timestamp
   └── Updates device status to 'inactive'
```

---

## 10. Asset Management Module

### 10.1 Asset Creation

Assets provide a **user-friendly abstraction layer** over raw device IMEIs. Instead
of users seeing "Device 8617720201234567", they see "Delivery Van #3".

**User Flow:**
1. User navigates to `/manage-asset`.
2. Clicks "Add Asset" → form appears with:
   - Asset Name (required, max 255 chars)
   - Device ID (dropdown of user's registered devices)
   - Description (optional, text area)
3. Submits form → `ManageAssetController@store` validates and creates.
4. Asset now appears in the user's asset list.

### 10.2 Asset-Device Linking

Each asset is linked to exactly one device via the `device_id` column:

```php
// Asset model relationships
public function user()
{
    return $this->belongsTo(User::class);
}

public function device()
{
    return $this->belongsTo(Device::class, 'device_id', 'device_id');
}
```

**Constraint**: A device can only be linked to one asset per user. The controller
checks for duplicates:
```php
$existing = Asset::where('user_id', auth()->id())
    ->where('device_id', $request->device_id)
    ->first();

if ($existing) {
    return redirect()->back()->with('error', 'Device already assigned to an asset.');
}
```

### 10.3 Asset CRUD Operations

| Operation | Route | Method | Validation |
|-----------|-------|--------|------------|
| List | `GET /manage-asset` | `index()` | Filtered by `auth()->id()` |
| Create | `POST /manage-asset` | `store()` | Name required, device must belong to user |
| Edit | `GET /manage-asset/{id}/edit` | `edit()` | Authorization check |
| Update | `PUT /manage-asset/{id}` | `update()` | Name required |
| Delete | `DELETE /manage-asset/{id}` | `destroy()` | Authorization check |

**Important**: When a user requests account deletion, ALL assets must be removed
first. The `AccountDeletionController` validates this:
```php
$assetCount = Asset::where('user_id', $user->id)->count();
if ($assetCount > 0) {
    return response()->json([
        'valid' => false,
        'message' => 'Please remove all assets before deleting your account.'
    ]);
}
```

---

## 11. Subscription & Billing System

### 11.1 Plan Architecture

Plans are the foundation of the billing system. Each plan defines:

```
Plan
├── Name (e.g., "Basic Monthly", "Pro Yearly")
├── Type (monthly / yearly)
├── Duration (in days)
├── Multi-Currency Pricing
│   ├── CAD price + Stripe Price ID
│   ├── USD price + Stripe Price ID
│   ├── INR price + Stripe Price ID
│   └── AED price + Stripe Price ID
├── Allowed Device Quantity
├── Stripe Product ID (shared across currencies)
└── Status (active / inactive)
```

### 11.2 Multi-Currency Support

The `Plan` model dynamically resolves the correct price and Stripe Price ID
based on the user's detected currency:

```php
// Plan.php
public function getPriceForCurrency($currency)
{
    return match(strtolower($currency)) {
        'usd' => $this->price_usd,
        'cad' => $this->price_cad,
        'inr' => $this->price_inr,
        'aed' => $this->price_aed,
        default => $this->price,
    };
}

public function getStripePriceIdForCurrency($currency)
{
    return match(strtolower($currency)) {
        'usd' => $this->stripe_price_id_usd,
        'cad' => $this->stripe_price_id_cad,
        'inr' => $this->stripe_price_id_inr,
        'aed' => $this->stripe_price_id_aed,
        default => $this->stripe_price_id,
    };
}
```

### 11.3 Stripe Checkout Flow

The complete payment flow using Stripe Checkout:

```
1. User browses plans → GET /plans → StripeController@index
   └── Display all active plans with currency-appropriate pricing

2. User selects plan → POST /checkout → StripeController@checkout
   ├── Resolve plan by ID
   ├── Get correct Stripe Price ID for user's currency
   ├── Create Stripe Checkout Session:
   │   ├── mode: 'subscription'
   │   ├── line_items: [{ price: stripe_price_id, quantity: 1 }]
   │   ├── success_url: /checkout/success?session_id={CHECKOUT_SESSION_ID}
   │   ├── cancel_url: /checkout/cancel
   │   ├── customer_email: user's email
   │   └── metadata: { user_id, plan_id }
   └── Redirect user to Stripe hosted checkout page

3. User completes payment on Stripe → Redirect back
   └── GET /checkout/success?session_id=X → StripeController@success
       ├── Retrieve Stripe Session details
       ├── Extract payment info (amount, currency, status)
       ├── Create PaymentDetail record
       ├── Create SubscriptionPurchaseDetail record
       │   ├── Set stripe_status = 'active'
       │   ├── Calculate starts_at and ends_at from plan duration
       │   └── Store stripe_subscription_id
       └── Redirect to /home with success message

4. Stripe sends webhook → POST /stripe/webhook
   └── StripeController@handleWebhook (see Section 11.4)
```

### 11.4 Webhook Processing

The application handles these Stripe webhook events:

| Event | Handler Logic |
|-------|--------------|
| `checkout.session.completed` | Creates/updates payment record, activates subscription |
| `customer.subscription.updated` | Updates stripe_status on subscription record |
| `customer.subscription.deleted` | Sets subscription status to 'canceled' |
| `invoice.payment_succeeded` | Logs successful recurring payment |
| `invoice.payment_failed` | Marks subscription as 'past_due' |

**Webhook Security:**
```php
// Verify webhook signature
$payload = $request->getContent();
$sigHeader = $request->header('Stripe-Signature');
$event = \Stripe\Webhook::constructEvent(
    $payload, $sigHeader, config('stripe.webhook_secret')
);
```

### 11.5 Subscription Lifecycle

```
┌─────────────┐     ┌──────────┐     ┌──────────┐     ┌──────────────┐
│  No Plan    │────▶│ Checkout │────▶│  Active  │────▶│   Expired    │
│  (new user) │     │  (Stripe)│     │          │     │ (ends_at <=  │
└─────────────┘     └──────────┘     │          │     │  now())      │
                                     │          │     └──────────────┘
                                     │          │
                                     │          │────▶ Manual Cancel
                                     │          │     (stopSubscription)
                                     │          │     └──▶ Canceled
                                     └──────────┘
```

**Cancellation (`stopSubscription`):**
```php
public function stopSubscription(Request $request)
{
    $subscription = SubscriptionPurchaseDetail::find($request->subscription_id);
    
    // Cancel on Stripe
    $stripe = new \Stripe\StripeClient(config('stripe.secret'));
    $stripe->subscriptions->cancel($subscription->stripe_subscription_id);
    
    // Update local record
    $subscription->update([
        'stripe_status' => 'canceled',
        'ends_at' => now(),
    ]);
    
    return redirect()->back()->with('success', 'Subscription canceled.');
}
```

### 11.6 Invoice Generation

Users can download PDF invoices for their payments:

**Route**: `GET /user-payments/download-invoice/{id}`
**Controller**: `UserPaymentController@downloadInvoice`

Uses `barryvdh/laravel-dompdf` to generate PDFs:
```php
$pdf = PDF::loadView('invoices.template', ['payment' => $payment]);
return $pdf->download("invoice_{$payment->id}.pdf");
```

**Prerequisite**: The `storage/fonts` directory must exist for DomPDF's font cache.

### 11.7 PayPal Integration (Legacy)

The `PaymentService` provides an alternative PayPal payment pathway:

**Configuration:** `config/paypal.php` with client_id, secret, and mode (sandbox/live).

**Flow:**
1. `createOrder($planName)` → Creates PayPal order with plan-based amount.
2. User is redirected to PayPal for approval.
3. `handleCallback($request)` → Captures payment on return.
4. `handleWebhook($webhookData)` → Processes async PayPal events.

> **Note**: PayPal is currently a legacy integration. Stripe is the primary
> payment processor for new subscriptions.

---

## 12. User Dashboard & Features

### 12.1 Home Dashboard (`HomeController`)

The user home page (`/home`) displays a personalized dashboard:

**Logic Flow:**
```php
public function index(Request $request)
{
    // 1. Check if user is admin → redirect to admin dashboard
    if (auth()->user()->hasRole('Super Admin') || auth()->user()->role === 'admin') {
        return redirect()->route('admin.device.index');
    }

    // 2. Check active subscription
    $activeSubscription = SubscriptionPurchaseDetail::where('user_id', auth()->id())
        ->where('stripe_status', 'active')
        ->where('ends_at', '>', now())
        ->first();

    // 3. Get user's devices
    $devices = Device::where('user_id', auth()->id())->active()->get();

    // 4. Get latest device responses
    $deviceLocationService = new DeviceLocationService();
    $latestResponse = $deviceLocationService->getLatestDeviceResponse(auth()->id());

    // 5. Convert timezone
    $userTimeZone = getUserTimeZone($request->ip());
    Session::put('user_time_zone', $userTimeZone);

    // 6. Return view with data
    return view('home', compact(
        'activeSubscription', 'devices', 'latestResponse', 'userTimeZone'
    ));
}
```

**Dashboard Widgets:**
| Widget | Data Source | Description |
|--------|-----------|-------------|
| Active Subscription | `SubscriptionPurchaseDetail` | Shows plan name, expiry date, status |
| Device Count | `Device::active()` | Number of active devices |
| Latest Location | `DeviceLocationService` | Last known device position on map |
| Recent Activity | `DeviceResponse` | Recent telemetry readings |

### 12.2 Consolidated Map View

**Route**: `GET /consolidated-map`
**Controller**: `HomeController@consolidatedMap`

Displays ALL of the user's active devices on a single map at once.
Each device is represented by a marker with its latest coordinates.
Clicking a marker shows device details (name, battery, temperature, last update).

### 12.3 Profile Management

**Controller**: `ProfileController`

**Available Actions:**

| Action | Route | Description |
|--------|-------|-------------|
| View Profile | `GET /profile` | Displays current profile information |
| Update Name | `PUT /profile` | Changes display name |
| Update Email | `PUT /profile` | Changes email (triggers re-verification) |
| Upload Photo | `PUT /profile` | Uploads profile photo to `storage/app/public/` |
| Change Password | `PUT /change-password` | Requires current password verification |

**Email Change Protection:**
```php
// ProfileController@update
if ($request->email !== $user->email) {
    // Check if new email is already taken
    $existingUser = User::where('email', $request->email)->first();
    if ($existingUser) {
        return redirect()->back()->with('error', 'Email already in use.');
    }
    $user->email = $request->email;
    $user->email_verified_at = null;  // Require re-verification
    $user->sendEmailVerificationNotification();
}
```

### 12.4 User Payments Page

**Route**: `GET /user-payments`
**Controller**: `UserPaymentController@index`

Displays a paginated table of all payments made by the user:
- Transaction ID
- Plan name
- Amount with currency symbol
- Payment status (colored badges: green=paid, red=failed, yellow=pending)
- Date
- Download Invoice button

### 12.5 Account Deletion

**Controller**: `AccountDeletionController`

The account deletion is a **multi-step safety process**:

```
Step 1: Pre-Validation (AJAX)
├── GET /account-deletion → Show deletion page
├── POST /account-deletion/validate → validateDeletion()
│   ├── Check: No active assets exist
│   ├── Check: No pending device returns
│   └── Return JSON { valid: true/false, message: "..." }

Step 2: Deletion Execution
├── DELETE /account-deletion → destroy()
│   ├── Verify password (Hash::check)
│   ├── Delete ALL related data:
│   │   ├── DeviceResponse::where('device_id', in user's devices)->delete()
│   │   ├── DeviceReturn::where('user_id', $user->id)->delete()
│   │   ├── Device::where('user_id', $user->id)->delete()
│   │   ├── PaymentDetail::where('user_id', $user->id)->delete()
│   │   ├── SubscriptionPurchaseDetail::where('user_id', $user->id)->delete()
│   │   └── Asset::where('user_id', $user->id)->delete()
│   ├── Anonymize user record:
│   │   ├── $user->name = 'Deleted User'
│   │   ├── $user->email = "deleted_{$user->id}@roadstat.com"
│   │   ├── $user->mobile_number = null
│   │   └── $user->is_active = false
│   ├── Send admin notification email
│   ├── Logout user
│   └── Redirect to login with success message
```

> **Design Decision**: User records are **anonymized** rather than hard-deleted.
> This preserves referential integrity in historical reports and audit logs.

### 12.6 FAQ & Help Center

**Controller**: `FaqController@index`

The FAQ page is driven by a hardcoded array of question-answer objects organized
by category:

**Categories covered:**
- Getting Started (account creation, first login)
- Subscription & Billing (plans, upgrades, cancellation)
- Device Setup & Connectivity (pairing, troubleshooting)
- Tracking & Maps (accuracy, history, zones)
- Account Management (profile updates, deletion)
- Security & Privacy (encryption, data handling)
- Pricing (tiers, enterprise plans)

**Data Structure:**
```php
return view('faq', ['faqs' => [
    [
        'category' => 'Getting Started',
        'question' => 'How do I create an account?',
        'answer'   => 'Visit the registration page and provide your name...'
    ],
    // ... 40+ entries
]]);
```

### 12.7 Contact Form

**Controller**: `ContactController`

Simple contact form with email sending:
- **Fields**: Name, Email, Subject, Message
- **Validation**: All fields required, email must be valid format
- **Action**: Sends email to configured admin email address

---

## 13. Admin Panel — Comprehensive Guide

### 13.1 Admin Dashboard (`AdminController`)

The admin dashboard (`/admin/dashboard`) provides a bird's-eye view of the
entire platform:

**Data Sources:**
```php
public function showDashboard()
{
    $statsService = new DashboardStatisticsService();
    $stats = $statsService->getAllStatistics();

    $locationService = new DeviceLocationService();
    $allDeviceResponses = $locationService->getAllUserDeviceResponses();

    return view('admin.dashboard', compact('stats', 'allDeviceResponses'));
}
```

**Dashboard Panels:**
1. **KPI Cards** (top row):
   - Total Users
   - Total Plans
   - Total Payments (sum of paid amounts)
   - Payments This Month
   - Active Subscriptions
   - Active Devices
   - Pending Device Returns

2. **Device Map** (main area):
   - Shows ALL registered devices across ALL users
   - Each device marker shows latest telemetry data
   - Geocoded addresses via OpenCage

3. **Recent Activity** (sidebar):
   - Latest device responses
   - Recent payment transactions
   - Pending actions requiring admin attention

### 13.2 DashboardStatisticsService

All statistics are **cached for 5 minutes** to reduce database load:

```php
// Example: Payment Statistics
public function getPaymentStatistics(): array
{
    return Cache::remember('dashboard_payment_stats', now()->addMinutes(5), function () {
        $paidPayments = PaymentDetail::where('payment_status', 'paid');
        return [
            'totalPayments'     => (float) $paidPayments->sum('amount'),
            'paymentsThisMonth' => (float) PaymentDetail::where('payment_status', 'paid')
                ->whereMonth('created_at', Carbon::now()->month)
                ->whereYear('created_at', Carbon::now()->year)
                ->sum('amount'),
            'totalTransactions' => $paidPayments->count(),
        ];
    });
}
```

**Cache Invalidation:**
The `clearCache()` method can be called to force-refresh statistics when data
changes significantly (e.g., after processing a batch of payments).

### 13.3 User Management (`UserListController`)

The most feature-rich admin controller with **800+ lines of code**.

**User List Page (`GET /admin/users`)**:
- Paginated list of all registered users.
- **Search**: Real-time AJAX search by name or email.
- **Filters**:
  - User Type: Standard User / Admin / All
  - Date Range: Registration date filter (Flatpickr date picker)
  - Subscription Type: Active / Expired / No Subscription
- **Actions per user**:
  - View Details → modal with full user info + devices
  - Assign Role → modal with role selector
  - Promote to Admin → creates admin record
  - Delete → removes user (requires confirmation)

**Search Suggestions (AJAX):**
```php
public function searchSuggestions(Request $request)
{
    $query = $request->get('query');
    $users = User::where('name', 'like', "%{$query}%")
        ->orWhere('email', 'like', "%{$query}%")
        ->limit(10)
        ->get(['id', 'name', 'email']);
    return response()->json($users);
}
```

### 13.4 Admin User Management

**Promote User to Admin (`promoteToAdmin`):**
```php
public function promoteToAdmin($userId)
{
    $user = User::findOrFail($userId);

    // Check if admin already exists with this email
    $existingAdmin = Admin::where('email', $user->email)->first();
    if ($existingAdmin) {
        return redirect()->back()->with('error', 'Admin with this email already exists.');
    }

    // Create admin record
    Admin::create([
        'name'     => $user->name,
        'email'    => $user->email,
        'password' => $user->password,  // Copy hashed password
    ]);

    return redirect()->back()->with('success', 'User promoted to admin.');
}
```

**Demote Admin to User (`demoteToUser`):**
- Removes the admin record from the `admins` table.
- Revokes all admin-guard roles.
- Does NOT delete the user record in the `users` table.

**Delete Admin (`destroyAdmin`):**
- **Restricted to Super Admin only.**
- Cannot delete yourself.
- Removes admin record and all associated roles/permissions.

### 13.5 Device Registration (Admin)

**Controller**: `DeviceRegistrationController`

**Registration Page (`GET /admin/device/index`):**
- Table of all registered devices across all users.
- Shows: IMEI, User Name, Status, Expiry Date.
- Actions: Edit, Unregister.

**AJAX Availability Check:**
```php
// GET /admin/device/check-availability?device_id=XXXX
public function checkAvailability(Request $request)
{
    $deviceId = $request->get('device_id');
    $existing = Device::where('device_id', $deviceId)->first();

    if ($existing) {
        return response()->json([
            'available' => false,
            'message' => "Device already registered to {$existing->user->name}"
        ]);
    }

    return response()->json(['available' => true]);
}
```

**Subscription Limit Check:**
```php
// GET /admin/device/user-subscription?user_id=X
public function getUserSubscription(Request $request)
{
    $userId = $request->get('user_id');
    $subscription = SubscriptionPurchaseDetail::where('user_id', $userId)
        ->where('stripe_status', 'active')
        ->where('ends_at', '>', now())
        ->first();

    if (!$subscription) {
        return response()->json(['hasSubscription' => false]);
    }

    $plan = Plan::find($subscription->plan_id);
    $assignedCount = Device::where('user_id', $userId)->active()->count();

    return response()->json([
        'hasSubscription' => true,
        'planName'        => $plan->plan_name,
        'allowedDevices'  => $plan->allowedQuantity,
        'assignedDevices' => $assignedCount,
        'remainingSlots'  => $plan->allowedQuantity - $assignedCount,
    ]);
}
```

### 13.6 Device Returns (Admin)

**Controller**: `Admin\DeviceReturnController`
**Permissions**: `issues.view` (list), `issues.manage` (approve/reject)

**Status Flow:**
```
pending → approved → acknowledged (device set to 'inactive')
pending → rejected (with admin remarks)
```

**Acknowledge Receipt:**
When an admin confirms physical receipt of a returned device:
```php
public function acknowledgeReceipt($id)
{
    $return = DeviceReturn::findOrFail($id);
    $return->update([
        'status' => 'acknowledged',
        'admin_confirmed_at' => now(),
    ]);

    // Deactivate the device
    $device = Device::where('device_id', $return->device_id)->first();
    if ($device) {
        $device->update(['status' => 'inactive']);
    }

    return redirect()->back()->with('success', 'Device return acknowledged.');
}
```

### 13.7 Payment Dashboard

**Controller**: `Admin\PaymentDashboardController`

Provides comprehensive payment analytics:

**Metrics Displayed:**
| Metric | Source | Description |
|--------|--------|-------------|
| Total Revenue | `PaymentDetail::sum('amount')` | All-time paid amount |
| This Month | `PaymentDetail::whereMonth(...)` | Current month revenue |
| Total Transactions | `PaymentDetail::count()` | Number of payments |
| By Currency (chart) | `GROUP BY currency` | Revenue distribution pie chart |
| By Status (chart) | `GROUP BY payment_status` | Paid vs pending vs failed |
| Recent Transactions | Latest 20 records | Scrollable table with details |

**Filtering Options:**
- Date range (start date → end date)
- Currency (USD, CAD, INR, AED, All)
- Status (paid, pending, failed, All)

### 13.8 Plan Management

**Controller**: `Admin\PlanController`

Admin CRUD for subscription plans:

| Action | Route | Fields |
|--------|-------|--------|
| List | `GET /admin/plans` | All plans in table format |
| Create | `POST /admin/plans` | Name, type, duration, 4 currency prices, 4 Stripe IDs |
| Edit | `PUT /admin/plans/{id}` | All fields editable |
| Delete | `DELETE /admin/plans/{id}` | Confirmation required |

### 13.9 Roles & Permissions Management

Multiple admin controllers work together for comprehensive RBAC management:

**Role Management (`RoleController`):**
- Create, edit, delete roles with guard assignment.
- Each role must have a unique name per guard.

**Permission Management (`PermissionController`):**
- Create, edit, delete individual permissions.
- Permissions follow a naming convention: `module.action` (e.g., `users.delete`).

**Permission Matrix (`RolePermissionController`):**
- Visual grid showing all roles vs. all permissions.
- Checkbox interface for bulk assignment.
- Processes the entire matrix in a single POST request.

**User Role Assignment (`UserRoleController`):**
- Assign roles to specific users or admins.
- Supports both `web` and `admin` guard roles.
- Creates audit trail entries for every change.

### 13.10 Admin Profile

**Controller**: `Admin\AdminProfileController`

Similar to user profile management but for admin accounts:
- Update name and email.
- Upload/change profile photo.
- Password changes.

---

## 14. AI Chatbot Integration

### 14.1 Architecture Overview

The chatbot follows a **three-tier retrieval strategy**:

```
User Message
    │
    ▼
┌──────────────────────────────────────┐
│  1. Generate Embedding               │
│     Azure OpenAI → text-embedding    │
│     Convert user question → vector   │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  2. Semantic Search (Pinecone)       │
│     Query vector DB for similar FAQs │
│     If match score ≥ threshold:      │
│        → Return matched answer       │
└──────────────────┬───────────────────┘
                   │ No match
                   ▼
┌──────────────────────────────────────┐
│  3. Fallback: Azure AI Agent         │
│     Send message to GPT-4 with       │
│     system prompt (RoadStat context) │
│     → Return AI-generated response   │
└──────────────────────────────────────┘
```

### 14.2 Azure OpenAI Integration

**Configuration:**
```env
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
AZURE_OPENAI_DEPLOYMENT=gpt-4
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-ada-002
```

**Embedding Generation:**
```php
// ChatbotController::handleMessage()
$embeddingResponse = Http::withHeaders([
    'api-key' => config('openai.api_key'),
    'Content-Type' => 'application/json',
])->post($endpoint . '/openai/deployments/text-embedding-ada-002/embeddings?api-version=2023-05-15', [
    'input' => $userMessage,
]);

$embedding = $embeddingResponse->json()['data'][0]['embedding'];
```

### 14.3 Pinecone Vector Search

The application uses Pinecone as a vector database for FAQ matching:

```php
// Query Pinecone with the user's embedding
$pinecone = new \Probots\Pinecone\Client(config('pinecone.api_key'));
$results = $pinecone->index(config('pinecone.index'))->query([
    'vector'    => $embedding,
    'topK'      => 5,
    'includeMetadata' => true,
]);

// Check if results meet the confidence threshold
foreach ($results['matches'] as $match) {
    if ($match['score'] >= 0.85) {
        return response()->json([
            'answer' => $match['metadata']['answer'],
            'source' => 'faq',
        ]);
    }
}
```

### 14.4 Fallback to AI Agent

When no FAQ match is found, the chatbot falls back to Azure OpenAI's chat API:

```php
$chatResponse = Http::withHeaders([
    'api-key' => config('openai.api_key'),
])->post($endpoint . '/openai/deployments/gpt-4/chat/completions?api-version=2023-05-15', [
    'messages' => [
        ['role' => 'system', 'content' => 'You are a helpful RoadStat customer support assistant...'],
        ['role' => 'user', 'content' => $userMessage],
    ],
    'max_tokens' => 500,
    'temperature' => 0.7,
]);

$aiReply = $chatResponse->json()['choices'][0]['message']['content'];

// Clean the response (remove Azure markdown artifacts)
$cleanedReply = $this->cleanAzureReply($aiReply);
```

**Response Cleaning:**
The `cleanAzureReply()` method removes common Azure AI output artifacts like
citation markers `【†source】`, excessive markdown formatting, and internal
reference tags that would confuse end users.

---

## 15. Frontend Architecture — Deep Dive

### 15.1 No-Build Philosophy Explained

**Why No-Build?**

The decision to forego a modern frontend build pipeline (Webpack, Vite, etc.)
was made for the following strategic reasons:

1. **Deployment Simplicity**: The application deploys to shared hosting environments
   (cPanel) where Node.js is not available. A no-build approach means the application
   can be deployed by simply uploading files via FTP.

2. **Team Familiarity**: The development team works primarily with PHP/jQuery. Using
   a build pipeline would add complexity without proportional benefit.

3. **Cache-Friendly**: Pre-minified assets can be served with long cache headers
   without worrying about build hash inconsistencies.

4. **Reduced CI/CD Complexity**: No build step needed in deployment pipelines.

**What `package.json` Contains:**
Despite existing in the repository, `package.json` is a **Laravel scaffold artifact**.
The `devDependencies` (Vite, Axios, etc.) are NEVER installed or used. The project
does not have a `node_modules` directory.

### 15.2 Layout System

#### User Layout (`app.blade.php`)

**Structure:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="csrf-token" content="{{ csrf_token() }}">
    <title>@yield('title', 'RoadStat')</title>
    <meta name="description" content="@yield('description')">
    <meta name="keywords" content="@yield('keywords')">

    <!-- Bootstrap CSS -->
    <link href="{{URL::asset('assets/css/styles.min.css')}}" rel="stylesheet">
    <!-- Custom CSS -->
    @yield('styles')
</head>
<body>
    @include('layouts.components.navbar')
    @yield('content')
    @include('layouts.components.footer')

    <!-- jQuery -->
    <script src="{{URL::asset('assets/js/jquery-3.5.1.min.js')}}"></script>
    <!-- Bootstrap JS -->
    <script src="{{URL::asset('assets/js/bootstrap.bundle.min.js')}}"></script>
    @yield('scripts')
</body>
</html>
```

#### Admin Layout (`layout.blade.php`)

**Key Characteristics:**
- **800+ lines** of HTML with dynamic attributes.
- **Theme Switcher**: Off-canvas panel for theme configuration.
- **Data Attributes** on `<html>` tag control layout behavior:
  ```html
  <html dir="ltr"
        data-nav-layout="vertical"
        data-theme-mode="light"
        data-header-styles="light"
        data-toggled="close"
        data-nav-style="menu-click">
  ```
- **Dynamic Sidebar**: Permission-based menu visibility:
  ```php
  @can('device.view')
      <li class="slide">
          <a href="{{ route('admin.device.index') }}" class="side-menu__item">
              <i class="bx bx-devices"></i>
              <span class="side-menu__label">Devices</span>
          </a>
      </li>
  @endcan
  ```

### 15.3 Theme Customization Engine

The admin panel supports extensive visual customization:

| Feature | Options | Storage |
|---------|---------|---------|
| Theme Mode | Light / Dark | LocalStorage |
| Direction | LTR / RTL | LocalStorage |
| Navigation Layout | Vertical / Horizontal | LocalStorage |
| Navigation Style | Menu Click / Menu Hover / Icon Click | LocalStorage |
| Page Style | Default / Classic / Modern | LocalStorage |
| Width | Full Width / Boxed | LocalStorage |
| Menu Positioning | Fixed / Scrollable | LocalStorage |
| Header Positioning | Fixed / Scrollable | LocalStorage |
| Primary Color | 6 preset options + custom | LocalStorage |

All theme state is persisted via `custom-switcher.min.js` using the browser's
`localStorage` API. No server-side storage is required.

### 15.4 Asset Loading Strategy

Assets are organized into three loading tiers:

**Tier 1 — Global Assets** (loaded on every page):
```
assets/css/styles.min.css          → Core Bootstrap + custom styles
assets/js/main.js                  → Navigation, sidebar, theme logic
assets/js/jquery-3.5.1.min.js      → DOM manipulation library
assets/libs/simplebar/simplebar.js → Custom scrollbars
```

**Tier 2 — Page-Specific Libraries** (loaded via `@yield('scripts')`):
```
assets/libs/apexcharts/            → Dashboard charts
assets/libs/flatpickr/             → Date pickers (filters, forms)
assets/libs/choices.js/            → Enhanced select boxes
assets/libs/datatables/            → Tabular data pages
assets/libs/swiper/                → Carousels (landing page)
assets/libs/sweetalert2/           → Confirmation dialogs
```

**Tier 3 — Inline Scripts** (page-specific JavaScript in `@section('scripts')`):
```javascript
@section('scripts')
<script>
    // Initialize ApexChart for this specific page
    var options = {
        chart: { type: 'line', height: 350 },
        series: [{ name: 'Temperature', data: @json($tempData) }],
        xaxis: { categories: @json($dates) },
    };
    new ApexCharts(document.querySelector("#temp-chart"), options).render();
</script>
@endsection
```

### 15.5 Analytics & Tracking Scripts

The admin layout conditionally loads analytics scripts in production:

```php
@if(config('app.env') === 'production')
    <!-- Google Tag Manager -->
    <script>
        (function(w,d,s,l,i) { /* GTM script */ })(window,document,'script','dataLayer','GTM-XXXXXXX');
    </script>

    <!-- Meta Pixel (Facebook) -->
    <script>
        !function(f,b,e,v,n,t,s) { /* Meta Pixel script */ }
        fbq('init', 'XXXXXXXXXXXXXX');
        fbq('track', 'PageView');
    </script>

    <!-- Microsoft Clarity -->
    <script>
        (function(c,l,a,r,i,t,y) { /* Clarity script */ })
    </script>

    <!-- FullStory -->
    <script>
        window['_fs_host'] = 'fullstory.com';
        /* FullStory initialization */
    </script>
@endif
```

---

## 16. Routing & URL Reference

### 16.1 Public Routes

| Method | URI | Controller | Name | Description |
|--------|-----|-----------|------|-------------|
| GET | `/` | — | `welcome` | Landing page |
| GET | `/login` | `LoginController@showLoginForm` | `login` | User login form |
| POST | `/login` | `LoginController@login` | — | Process login |
| GET | `/register` | `RegisterController@showRegistrationForm` | `register` | Registration form |
| POST | `/register` | `RegisterController@register` | — | Process registration |
| GET | `/user-email` | `RegisterController@checkEmail` | — | AJAX email check |
| GET | `/mobile-no-check` | `RegisterController@MobileNocheck` | — | AJAX mobile check |
| POST | `/generate-otp` | `RegisterController@sendOtpToMobile` | — | Send OTP SMS |
| POST | `/verify-otp` | `RegisterController@verifyOtp` | — | Verify OTP code |
| POST | `/logout` | `LoginController@logout` | `logout` | User logout |
| POST | `/stripe/webhook` | `StripeController@handleWebhook` | — | Stripe webhook |
| GET | `/pricing` | — | `pricing` | Public pricing page |
| GET | `/about` | — | `about` | About us page |
| GET | `/contact` | `ContactController@index` | `contact` | Contact page |
| POST | `/contact` | `ContactController@sendEmail` | — | Send contact email |

### 16.2 Authenticated User Routes

All routes below require `auth` and `verified` middleware:

| Method | URI | Controller | Name |
|--------|-----|-----------|------|
| GET | `/home` | `HomeController@index` | `home` |
| GET | `/device_location` | `LocationController@showLocation` | `location.show` |
| POST | `/search-data` | `LocationController@searchData` | `search.data` |
| GET | `/profile` | `ProfileController@index` | `profile.index` |
| PUT | `/profile` | `ProfileController@update` | `profile.update` |
| PUT | `/change-password` | `ProfileController@changePassword` | `password.change` |
| GET | `/manage-asset` | `ManageAssetController@index` | `asset.index` |
| POST | `/manage-asset` | `ManageAssetController@store` | `asset.store` |
| PUT | `/manage-asset/{id}` | `ManageAssetController@update` | `asset.update` |
| DELETE | `/manage-asset/{id}` | `ManageAssetController@destroy` | `asset.destroy` |
| GET | `/plans` | `StripeController@index` | `plans.index` |
| POST | `/checkout` | `StripeController@checkout` | `checkout` |
| GET | `/checkout/success` | `StripeController@success` | `checkout.success` |
| POST | `/stop-subscription` | `StripeController@stopSubscription` | `subscription.stop` |
| GET | `/return-device` | `ReturnDeviceController@index` | `return.index` |
| POST | `/return-device` | `ReturnDeviceController@store` | `return.store` |
| DELETE | `/return-device/{id}` | `ReturnDeviceController@cancel` | `return.cancel` |
| GET | `/user-payments` | `UserPaymentController@index` | `payments.index` |
| GET | `/account-deletion` | `AccountDeletionController@index` | `account.deletion` |
| DELETE | `/account-deletion` | `AccountDeletionController@destroy` | `account.destroy` |
| POST | `/chatbot/message` | `ChatbotController@handleMessage` | `chatbot.message` |
| GET | `/faq` | `FaqController@index` | `faq` |
| GET | `/consolidated-map` | `HomeController@consolidatedMap` | `map.consolidated` |
| GET | `/user-devices` | `UserDeviceController@index` | `user.devices` |

### 16.3 Admin Routes

All routes below require `auth:admin` and `admin.role` middleware:

| Method | URI | Controller | Name |
|--------|-----|-----------|------|
| GET | `/admin/login` | `AdminLoginController@showLoginForm` | `admin.login` |
| POST | `/admin/login` | `AdminLoginController@login` | `admin.login.post` |
| POST | `/admin/logout` | `AdminLoginController@logout` | `admin.logout` |
| GET | `/admin/dashboard` | `AdminController@showDashboard` | `admin.dashboard` |
| GET | `/admin/device/index` | `DeviceRegistrationController@index` | `admin.device.index` |
| POST | `/admin/device/register` | `DeviceRegistrationController@store` | `admin.device.store` |
| GET | `/admin/users` | `UserListController@index` | `admin.users.index` |
| GET | `/admin/users/{id}` | `UserListController@show` | `admin.users.show` |
| DELETE | `/admin/users/{id}` | `UserListController@destroy` | `admin.users.destroy` |
| POST | `/admin/users/{id}/promote` | `UserListController@promoteToAdmin` | `admin.users.promote` |
| GET | `/admin/admins` | `UserListController@adminList` | `admin.admins.index` |
| GET | `/admin/payments` | `PaymentDashboardController@index` | `admin.payments.index` |
| GET | `/admin/profile` | `AdminProfileController@index` | `admin.profile` |

### 16.4 Permission-Protected Admin Routes

Routes with additional `permission:X` middleware:

| Permission | Routes |
|-----------|--------|
| `roles.view` | `/admin/roles`, `/admin/permissions` |
| `roles.create` | `POST /admin/roles` |
| `roles.edit` | `PUT /admin/roles/{id}` |
| `roles.delete` | `DELETE /admin/roles/{id}` |
| `roles.manage` | `/admin/roles/permission-matrix`, `POST .../update` |
| `permissions.create` | `POST /admin/permissions` |
| `permissions.edit` | `PUT /admin/permissions/{id}` |
| `permissions.delete` | `DELETE /admin/permissions/{id}` |
| `issues.view` | `/admin/device-returns` |
| `issues.manage` | `PUT /admin/device-returns/{id}/status`, `.../acknowledge` |

---

## 17. Security Considerations

### 17.1 CSRF Protection

All forms include the `@csrf` Blade directive, generating a hidden input field:
```html
<form method="POST" action="{{ route('somewhere') }}">
    @csrf
    <!-- form fields -->
</form>
```

For AJAX requests, the CSRF token is read from a meta tag:
```javascript
$.ajaxSetup({
    headers: { 'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content') }
});
```

### 17.2 Input Validation Patterns

The application uses Laravel's validation throughout:

**Registration Validation:**
```php
$validator = Validator::make($request->all(), [
    'name'          => 'required|string|max:255',
    'email'         => 'required|email|unique:users,email',
    'mobile_number' => 'required|string|unique:users,mobile_number',
    'password'      => 'required|string|min:8|confirmed',
]);
```

**Device Registration Validation:**
```php
$validator = Validator::make($request->all(), [
    'user_id'   => 'required|exists:users,id',
    'device_id' => 'required|string|size:16|regex:/^[0-9]{16}$/',
]);
```

**Profile Update Validation:**
```php
$validator = Validator::make($request->all(), [
    'name'          => 'required|string|max:255',
    'email'         => 'required|email|unique:users,email,' . auth()->id(),
    'profile_photo' => 'nullable|image|mimes:jpeg,png,jpg|max:2048',
]);
```

### 17.3 SQL Injection Prevention

The application uses Eloquent ORM exclusively for database queries, with
the exception of `InsertDataFromCurl` which uses `DB::table()->insertOrIgnore()`.
Both approaches use parameterized queries:

```php
// Eloquent (parameterized by default)
$user = User::where('email', $request->email)->first();

// Query Builder (also parameterized)
DB::table('device_response')->insertOrIgnore($dataRows);
```

No raw SQL strings with user input are used anywhere in the application.

### 17.4 Data Anonymization on Deletion

When users delete their accounts, personal data is **anonymized** rather than
completely removed:

```php
$user->update([
    'name'           => 'Deleted User',
    'email'          => "deleted_{$user->id}@roadstat.com",
    'mobile_number'  => null,
    'profile_photo'  => null,
    'stripe_id'      => null,
    'is_active'      => false,
]);
```

This approach:
- Preserves referential integrity for historical payment records.
- Complies with data retention requirements.
- Prevents the email from being reused for registration.

### 17.5 Admin Email Protection

During user registration, the system checks if the email is already used by
an admin account:

```php
// RegisterController::checkEmail()
$adminExists = Admin::where('email', $request->email)->exists();
if ($adminExists) {
    return response()->json([
        'exists' => true,
        'message' => 'This email is already associated with an admin account.'
    ]);
}
```

This prevents users from registering with admin email addresses, which could
cause confusion in the dual-guard authentication system.

---

## 18. Troubleshooting & Common Issues

### Issue 1: "Location Not Found" / Map Shows No Data

**Symptoms**: Device location page is blank, no markers on map.

**Possible Causes & Fixes:**
| Cause | Fix |
|-------|-----|
| OpenCage API key missing | Set `OPENCAGE_API_KEY` in `.env` |
| OpenCage quota exceeded | Check usage at opencagedata.com dashboard |
| No device responses in DB | Run `php artisan insert:curl-data` manually |
| Device has no GPS fix | Check `lat`/`log` columns for 0 or NULL values |
| Timezone mismatch | Verify `getUserTimeZone()` returns valid timezone |

### Issue 2: Invoice Generation Fails (DomPDF Error)

**Symptom**: Error when downloading invoice: "Font cache directory not writable"

**Fix:**
```bash
mkdir storage\fonts
# On Linux: chmod 775 storage/fonts
```

### Issue 3: Styles/Assets Not Loading (404 Errors)

**Symptom**: Page loads without styling, browser console shows 404 for CSS/JS files.

**Possible Causes:**
| Cause | Fix |
|-------|-----|
| `APP_URL` mismatch | Ensure `APP_URL` in `.env` matches browser URL |
| Missing `public/` in URL | Access via `http://localhost/roadstat_webapp/public` |
| Symlink not created | Run `php artisan storage:link` |

### Issue 4: OTP Not Sending

**Symptom**: Registration stalls at OTP step.

**Debug Steps:**
1. Check `storage/logs/laravel.log` for Twilio errors.
2. Verify `TWILIO_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` in `.env`.
3. Ensure the phone number includes country code.
4. Check Twilio account balance and trial restrictions.

### Issue 5: Stripe Payments Not Processing

**Symptom**: Checkout redirects but payment record not created.

**Debug Steps:**
1. Verify `STRIPE_KEY` and `STRIPE_SECRET` in `.env`.
2. Check `STRIPE_WEBHOOK_SECRET` matches Stripe Dashboard configuration.
3. Ensure webhook URL is registered in Stripe: `https://yourdomain.com/stripe/webhook`.
4. Check `storage/logs/laravel.log` for webhook signature verification errors.
5. For local development, use `stripe listen --forward-to localhost:8000/stripe/webhook`.

### Issue 6: Scheduled Tasks Not Running

**Symptom**: Device data not updating, `insert:curl-data` not executing.

**Fix:**
1. Verify CRON is set up:
   ```bash
   crontab -e
   # Add: * * * * * cd /path-to-project && php artisan schedule:run >> /dev/null 2>&1
   ```
2. Check scheduler heartbeat in logs:
   ```bash
   grep "scheduler heartbeat" storage/logs/laravel.log
   ```
3. Run manually to test: `php artisan insert:curl-data`

### Issue 7: Memory Exhaustion During Data Import/Export

**Symptom**: PHP memory limit errors during `ExportDeviceResponse` or data import.

**Fix:**
```ini
; In php.ini
memory_limit = 512M
max_execution_time = 300
```

### Issue 8: Admin Cannot Access Dashboard

**Symptom**: Admin redirected to login page repeatedly.

**Possible Causes:**
1. Admin has no role assigned → Assign a role in the `model_has_roles` table.
2. Role has wrong guard → Ensure role `guard_name` is `'admin'`.
3. Session expired → Clear browser cookies and re-login.
4. `CheckAdminRole` middleware rejecting → Check admin's roles collection.

### Routine Maintenance Commands

| Command | Purpose |
|---------|---------|
| `php artisan optimize:clear` | Clear all caches (config, route, view, app) |
| `php artisan cache:clear` | Clear application cache only |
| `php artisan config:clear` | Clear config cache |
| `php artisan route:clear` | Clear route cache |
| `php artisan view:clear` | Clear compiled Blade templates |
| `php artisan queue:work` | Process queued jobs (emails, notifications) |
| `php artisan migrate:status` | Check migration status |
| `php artisan tinker` | Interactive PHP REPL for debugging |
| `php artisan insert:curl-data {imei?}` | Manual data ingestion |
| `php artisan export:device-response` | Manual data export |

---

## 19. Glossary

| Term | Definition |
|------|-----------|
| **IMEI** | International Mobile Equipment Identity — a 15-16 digit unique identifier for IoT devices. In RoadStat, device IDs are stored as 16-digit numeric strings. |
| **Telemetry** | Data transmitted by IoT devices including GPS coordinates, temperature, humidity, battery level, and uptime. |
| **OTP** | One-Time Password — a verification code sent via SMS (Twilio) during user registration. |
| **Guard** | A Laravel authentication mechanism. RoadStat uses `web` (users), `admin` (administrators), and `sanctum` (API tokens). |
| **Spatie** | The `spatie/laravel-permission` package used for role and permission management. |
| **RBAC** | Role-Based Access Control — the permission system where users are assigned roles, and roles have permissions. |
| **Eloquent** | Laravel's Object-Relational Mapper (ORM) for database interaction. |
| **Blade** | Laravel's templating engine used for HTML views. |
| **Stripe Checkout** | A hosted payment page by Stripe where users enter card details. |
| **Webhook** | A server-to-server callback URL that Stripe or PayPal calls to notify of events (e.g., payment success). |
| **Geocoding** | The process of converting GPS coordinates (latitude/longitude) into human-readable addresses using the OpenCage API. |
| **Reverse Geocoding** | Converting coordinates to an address (as opposed to forward geocoding which converts addresses to coordinates). |
| **KKM IoT** | The IoT hardware provider whose devices transmit telemetry data to `post.kkmiot.com`. |
| **Pinecone** | A vector database service used for semantic similarity search in the chatbot feature. |
| **Azure OpenAI** | Microsoft's hosted version of OpenAI's GPT models, used for chat completions and text embeddings. |
| **Embedding** | A numerical vector representation of text, used for semantic search. |
| **DomPDF** | A PHP library for generating PDF files from HTML, used for invoice generation. |
| **Cashier** | `laravel/cashier` — Laravel's official package for Stripe billing integration. |
| **Sanctum** | `laravel/sanctum` — Laravel's lightweight authentication for SPAs and mobile apps. |
| **No-Build Pipeline** | An approach where frontend assets (CSS/JS) are pre-minified and served directly without a build tool like Webpack or Vite. |
| **Middleware** | Code that runs between receiving a request and reaching the controller, used for authentication, authorization, and request modification. |
| **Scope** | An Eloquent query scope — a reusable query constraint (e.g., `Device::active()` filters to active devices). |
| **Migration** | A PHP class that defines database schema changes, run via `php artisan migrate`. |
| **Seeder** | A PHP class that populates database tables with initial/sample data, run via `php artisan db:seed`. |
| **Service Class** | A PHP class that encapsulates business logic, keeping controllers thin and focused. |
| **Helper Function** | A globally available PHP function defined in `app/Helpers/` and autoloaded via `composer.json`. |
| **Audit Trail** | A record of who changed what and when, implemented via the `user_role_audit` table. |
| **Polymorphic Relationship** | An Eloquent relationship where a model can belong to multiple types of models (e.g., `UserRoleAudit.user` can be a `User` or `Admin`). |

---

## Appendix A: Configuration Files Reference

### `config/auth.php` — Guards Definition
```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
    'admin' => [
        'driver' => 'session',
        'provider' => 'admins',
    ],
    'sanctum' => [
        'driver' => 'sanctum',
        'provider' => null,
    ],
],

'providers' => [
    'users' => [
        'driver' => 'eloquent',
        'model' => App\Models\User::class,
    ],
    'admins' => [
        'driver' => 'eloquent',
        'model' => App\Models\Admin::class,
    ],
],
```

### `config/permission.php` — Spatie Configuration
```php
'models' => [
    'permission' => Spatie\Permission\Models\Permission::class,
    'role' => Spatie\Permission\Models\Role::class,
],
'table_names' => [
    'roles' => 'roles',
    'permissions' => 'permissions',
    'model_has_permissions' => 'model_has_permissions',
    'model_has_roles' => 'model_has_roles',
    'role_has_permissions' => 'role_has_permissions',
],
```

---

## Appendix B: Data Flow Diagrams

### B.1 User Registration Data Flow
```
Browser                    Server                      External
──────                    ──────                      ────────
  │                          │                            │
  ├── POST /register ───────▶│                            │
  │   (name, email, mobile)  │                            │
  │                          ├── Validate email ──────────│
  │                          ├── Generate OTP             │
  │                          ├── Store in otps table      │
  │                          ├── Send SMS ────────────────▶ Twilio
  │                          ├── Send Email ──────────────▶ SMTP
  │◀── JSON {otp_sent:true}──┤                            │
  │                          │                            │
  ├── POST /verify-otp ─────▶│                            │
  │   (otp_code)             ├── Check otps table         │
  │◀── JSON {verified:true}──┤                            │
  │                          │                            │
  ├── POST /register ───────▶│                            │
  │   (all fields + otp)     ├── Create User record       │
  │                          ├── Assign 'Standard User'   │
  │                          ├── Login user                │
  │◀── Redirect /home ───────┤                            │
```

### B.2 Payment Flow
```
User           App Server         Stripe           Webhook
────           ──────────         ──────           ───────
 │                 │                 │                 │
 ├─ Select Plan ──▶│                 │                 │
 │                 ├─ Create Session▶│                 │
 │◀─ Redirect ─────┤                 │                 │
 │                 │                 │                 │
 ├─ Pay on Stripe ─────────────────▶│                 │
 │◀─ Redirect Success ──────────────┤                 │
 │                 │                 │                 │
 ├─ GET /success ─▶│                 │                 │
 │                 ├─ Retrieve ─────▶│                 │
 │                 │◀─ Session data──┤                 │
 │                 ├─ Save Payment   │                 │
 │                 ├─ Save Sub       │                 │
 │◀─ Show Success──┤                 │                 │
 │                 │                 │                 │
 │                 │                 ├── Webhook ─────▶│
 │                 │                 │                 ├─ POST /stripe/webhook
 │                 │◀─────────────────────────────────┤
 │                 ├─ Verify signature                 │
 │                 ├─ Update records                   │
```

### B.3 Device Data Ingestion Flow
```
KKM IoT Server              Laravel Scheduler              Database
──────────────              ─────────────────              ────────
       │                           │                          │
       │                    Every 15 minutes:                 │
       │                    insert:curl-data                  │
       │                           │                          │
       │                           ├── Get all unique IMEIs──▶│
       │                           │◀── IMEI list ───────────┤
       │                           │                          │
       │  For each IMEI:           │                          │
       │◀── HTTP GET viewdata.jsp──┤                          │
       ├── HTML response ─────────▶│                          │
       │                           ├── Parse HTML             │
       │                           ├── Extract JSON           │
       │                           ├── Process rpt/alive      │
       │                           ├── Check duplicates ─────▶│
       │                           │◀── Existing seq IDs ────┤
       │                           ├── Filter new records     │
       │                           ├── Batch insert ─────────▶│
       │                           │                          ├── Insert rows
       │                           ├── Verify count ─────────▶│
       │                           │◀── Row count ───────────┤
       │                           ├── Log results            │
```

---

## Appendix C: Common Artisan Commands Quick Reference

```bash
# Application Setup
composer install                      # Install PHP dependencies
php artisan key:generate              # Generate application key
php artisan migrate                   # Run database migrations
php artisan db:seed                   # Seed database with initial data
php artisan storage:link              # Create public storage symlink

# Cache Management
php artisan optimize:clear            # Clear ALL caches
php artisan cache:clear               # Clear app cache
php artisan config:clear              # Rebuild config cache
php artisan route:clear               # Rebuild route cache
php artisan view:clear                # Clear compiled views

# Development
php artisan serve                     # Start development server
php artisan tinker                    # Interactive REPL
php artisan make:controller Name      # Create new controller
php artisan make:model Name -m        # Create model + migration
php artisan make:migration name       # Create new migration

# Data Operations
php artisan insert:curl-data          # Fetch ALL device data
php artisan insert:curl-data 1234     # Fetch specific IMEI data
php artisan export:device-response    # Export device data to file

# Database
php artisan migrate:status            # Check migration status
php artisan migrate:rollback          # Undo last migration batch
php artisan migrate:fresh --seed      # Reset DB + re-seed (DESTRUCTIVE)

# Queue & Scheduling
php artisan queue:work                # Process queued jobs
php artisan schedule:run              # Run scheduled tasks
php artisan schedule:list             # List scheduled tasks
```

---

*This documentation is proprietary to SMADLYTICS / RoadStat.*
*Use for internal development, onboarding, and reference only.*
*Last updated: February 2026*
