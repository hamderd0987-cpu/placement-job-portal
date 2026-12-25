# placement job portal
A job portal Application Tracker Portal , built as part of a Full-Stack web developer interships

## Tech Stack
. laravel 13
. php 8.4
. mysql
. vue 3 and Inertia.js
. tailwind CSS


## Requirements
- PHP 8.3 or later, with the `pdo_mysql` extension
- Composer
- Node.js 22 or later
- MySQL

## Setup
Create a MySQL database named `placement_job_portal`, then run:

```powershell
git clone https://github.com/hamderd0987-cpu/placement-job-portal.git
cd placement-job-portal
composer install
copy .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
php artisan serve
```

Open http://127.0.0.1:8000

If your MySQL username or password differs, update `.env` before running the migration.

## Branches
- `main`: initial and stable code
- `develop`: integration branch
- `feat/*`: feature branches, merged into `develop` through pull requests
