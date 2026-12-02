# Task Manager Application (Laravel + MySQL + React)

A full-stack Task Management CRUD application built with **Laravel** (REST API + Sanctum authentication), **MySQL** (InnoDB with composite indexing), and **React (Vite + Tailwind CSS)**. The system supports user registration and login, Role-Based Access Control (`admin` vs. `user`), status filtering, pagination, and database query optimization.

---

## Tech Stack

- **Backend:** PHP 8.x, Laravel, Laravel Sanctum (Bearer Token Auth)
- **Database:** MySQL 8.0 (InnoDB, `utf8mb4_unicode_ci`)
- **Frontend:** React, Vite, React Router, Axios, Tailwind CSS v4
- **Local Environment:** Laragon (MySQL + PHP CLI)

---

## Setup & Run Instructions

> **Note on Docker (`docker-compose`):** Task 4 (containerization) was not attempted, so no `docker-compose.yml` is included. Follow the local setup instructions below using **Laragon** (or any local PHP 8.2+, Composer, MySQL, and Node.js 18+ environment).

### 1. Prerequisites
- **Laragon** (with MySQL running on port `3306` and PHP + Composer in PATH)
- **Node.js** (v18+) and **npm**

### 2. Backend Setup (`task-management-backend`)

1. Open a terminal and navigate to the backend directory:
   ```bash
   cd C:\laragon\www\task-management-backend
   ```
2. Install PHP dependencies and configure environment variables:
   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   ```
3. Create a MySQL database named `task_manager` (via phpMyAdmin at `http://localhost/phpmyadmin` or MySQL CLI) and update `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=task_manager
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. Run database migrations and seed default roles and test accounts:
   ```bash
   php artisan migrate
   php artisan db:seed
   ```
5. Start the Laravel API server on port `8000`:
   ```bash
   php artisan serve
   ```
   The backend API will be available at `http://127.0.0.1:8000/api`.

### 3. Frontend Setup (`task-management-frontend`)

1. Open a **second terminal tab** (in Laragon Terminal, press `Shift + Alt + 1`) and navigate to the frontend directory:
   ```bash
   cd C:\laragon\www\task-management-frontend
   ```
2. Install Node dependencies:
   ```bash
   npm install
   ```
3. Ensure the Axios base URL (`src/api/axios.js`) points to `http://localhost:8000/api` (or `http://127.0.0.1:8000/api`), then start the Vite dev server:
   ```bash
   npm run dev
   ```
4. Open `http://localhost:5173` in your browser. Both `php artisan serve` (port `8000`) and `npm run dev` (port `5173`) must run concurrently.

### Default Test Credentials (Seeded)

| Role | Email | Password | Permissions |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@example.com` | `password123` | View, edit, and delete tasks across all users (with owner info) |
| **User** | `user@example.com` | `password123` | Create, view, edit, and delete only their own tasks |

*(New accounts created via `/register` are assigned the `user` role by default.)*

---

## Completed Tasks

- **Task 1 — Core Backend API, Authentication & RBAC:**
  - Implemented token-based authentication (`/api/register`, `/api/login`, `/api/logout`, `/api/me`) with Laravel Sanctum and short-lived token expiration.
  - Built full RESTful Task CRUD (`/api/tasks`, `/api/tasks/{id}`) with `TaskRequest` form validation (`title`, `description`, `status`, `priority`, `due_date`).
  - Enforced Role-Based Access Control via `TaskPolicy` (`Gate::authorize`): regular users are scoped to their own tasks, while admins can view and manage all tasks.
- **Task 2 — React Frontend & Tailwind CSS UI:**
  - Built `LoginPage`, `RegisterPage`, `DashboardPage`, `TaskForm`, and `ProtectedRoute` with React Router and `AuthContext`.
  - Configured Axios interceptors to attach Bearer tokens automatically and clear expired sessions on `401 Unauthorized` responses.
  - Styled the entire interface with Tailwind CSS v4 (responsive grid layout, role badges, status/priority pills, inline status updates, status filter dropdown, and pagination controls).
- **Task 3 — Database Design & Query Optimization:**
  - Designed a normalized 3-table InnoDB schema (`roles`, `users`, `tasks`) with `ON DELETE RESTRICT` on `users.role_id`, `ON DELETE CASCADE` on `tasks.user_id`, and `ENUM` domain constraints.
  - Added composite B-Tree indexes (`idx_tasks_user_status_created` and `idx_tasks_status_created`) and eliminated $N+1$ queries using `Task::with('user:id,name,email')`.
  - Documented the ERD, DDL, optimized queries, and InnoDB `EXPLAIN` execution plans in `Task_3_Database_Design_and_Query_Optimization-v2.docx`.

---

## Bonus Tasks Status

| Bonus Task | Status | Notes |
| :--- | :--- | :--- |
| **Containerization (`docker-compose`)** | **Not Attempted** | Application runs locally via Laragon (MySQL/PHP) and Vite dev server. |
| **Backend Porting Guide (PHP/MySQL → Node.js/PostgreSQL)** | **Described / Documented** | Documented all schema/DDL changes (`IDENTITY`, `CHECK` constraints, `TIMESTAMPTZ`), `pg.Pool` connection pooling, stateless JWT middleware, RBAC ownership checks, and key architectural differences in `Backend_Porting_Guide_Laravel_MySQL_to_Node_PostgreSQL.docx`. |

---

## Time Spent

| Activity | Approx. Time |
| :--- | :--- |
| **Task 1:** Laravel setup, migrations, Sanctum auth, RBAC policies & Task CRUD API | 2.0 hrs |
| **Task 2:** React routing, `AuthContext`, Axios interceptors, Dashboard & Tailwind CSS UI | 2.5 hrs |
| **Task 3:** Schema formalization, composite indexing, `EXPLAIN` tuning & documentation | 1.5 hrs |
| **Bonus:** PHP/MySQL to Node.js/PostgreSQL porting guide & architectural comparison | 1.0 hr |
| **Total** | **7.0 hrs** |