# 🌍 Toursite

![Development CI](https://github.com/smabdullah958/Toursite_App/actions/workflows/ci.yml/badge.svg)

Toursite is a full-stack travel booking application. Travelers can explore destinations and tour packages, make bookings, and complete payments. The application is built with a Next.js frontend, an Express API, and MongoDB.

## ✨ Features

- 🏝️ Browse and search travel destinations.
- 🎒 Explore and book tour packages.
- 🚗 Make destination and package bookings.
- 👤 Register, log in, and manage authentication.
- 💳 Process payments with Stripe.
- ☁️ Manage uploaded images with Cloudinary.
- ✉️ Send password-reset emails with Resend.
- 📱 Responsive frontend built with Next.js and React.

## 🧰 Technology

| Area | Technologies |
| --- | --- |
| Frontend | Next.js, React, Tailwind CSS, Redux Toolkit |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Integrations | Stripe, Cloudinary, Resend |
| Containerization | Docker, Docker Compose |
| Automation | GitHub Actions |

## 🏗️ Application architecture

```mermaid
flowchart LR
    Traveler[Traveler] --> Frontend[Next.js frontend]
    Frontend -->|HTTP requests| Backend[Express API]
    Backend --> Database[(MongoDB)]
    Backend --> Cloudinary[Cloudinary image storage]
    Backend --> Resend[Resend email service]
    Frontend --> Stripe[Stripe payments]
```

### 📂 Repository structure

This overview follows the project structure:

```text
Toursite_App/
├── .github/
│   └── workflows/
│       ├── ci.yml                 # Lint and build checks
│       └── deploy.yml             # Production deployment workflow
├── Backend/
│   ├── Config/                    # MongoDB and Cloudinary configuration
│   ├── Controllers/
│   │   ├── Auth/                  # Sign-up, login, and password reset
│   │   ├── Destination/
│   │   │   └── GetImages/         # Destination image queries
│   │   ├── DestinationBookNow/    # Destination booking and payment flows
│   │   ├── Packages/
│   │   │   └── GetPackages/       # Package queries
│   │   ├── PackageBookNow/        # Package booking and payment flows
│   │   └── Team/                  # Team information management
│   ├── MiddleWare/                # Authentication, authorization, validation
│   ├── Models/                    # MongoDB schemas for users, tours, bookings
│   ├── Routes/                    # Express API route definitions
│   ├── Validator/                 # Request validation
│   ├── utils/                     # Shared utilities and email delivery
│   ├── Server.js                  # API entry point
│   ├── .env.example               # Backend configuration template
│   ├── dockerfile                 # Backend container image
│   └── package.json
├── frontend/
│   ├── app/
│   │   ├── (SharedRoute)/         # Public destination, package, team, and auth pages
│   │   ├── AdminDashboard/        # Admin pages and booking management
│   │   ├── StoreProvider.js       # Redux provider
│   │   └── layout.jsx             # Root layout
│   ├── Components/
│   │   ├── AdminHeader/           # Admin navigation
│   │   ├── Buttons/               # Login, logout, CRUD, and payment actions
│   │   ├── Form/                  # Login, booking, Stripe, and team forms
│   │   ├── UserHeader/            # Public-site navigation
│   │   └── yupValidation/         # Form validation schemas
│   ├── Libraries/
│   │   └── ReduxToolkit/
│   │       ├── AsyncThunck/       # Async API actions, grouped by feature
│   │       │   ├── Auth/
│   │       │   ├── Destination/
│   │       │   ├── DestinationBookNow/
│   │       │   ├── PackagaBookNow/
│   │       │   ├── Packages/
│   │       │   └── Team/
│   │       ├── Slices/            # Redux state, grouped by feature
│   │       └── Store.js
│   ├── public/                    # Static assets
│   ├── .env.example               # Frontend configuration template
│   ├── dockerfile                 # Frontend container image
│   └── package.json
└── docker-compose.yml             # Frontend and backend services
```

## 🚀 Getting started

Clone the repository once, then choose either the **without Docker** or **with Docker** setup below.

```bash
git clone https://github.com/smabdullah958/Toursite_App.git
cd Toursite_App
```

### 🔧 Option 1: Run without Docker

**Prerequisites:** Node.js 22 or later, npm, and a MongoDB database reachable from your computer.

#### 1. Configure environment files

In PowerShell, from the repository root:

```powershell
Copy-Item Backend\.env.example Backend\.env
Copy-Item frontend\.env.example frontend\.env
```

Edit `Backend/.env` and `frontend/.env` with the values for your setup. Replace the example database URL, service credentials, and frontend/backend URLs as needed. These are the only two local `.env` files used by the project; there is no root `.env`. Do not commit files containing real credentials.

The backend `.env.example` contains:

```dotenv
Cloudinary_API_Key=your_cloudinary_api_key
Cloudinary_API_SECRET=your_cloudinary_api_secret
Cloudinary_Cloud_Name=your_cloudinary_cloud_name
Connection=mongodb_connection_string
FrontendURL=your_frontend_url
Port=your_backend_port
Publishable_Key=your_publishable_key
Resend_API_Key=your_resend_api_key
SecretKey=your_secret_key
Stirpe_Secret_key=your_stripe_secret_key
Render_Deploy_Hook=your_render_deploy_hook_from_render_dashboard
```

The frontend `.env.example` contains:

```dotenv
NEXT_PUBLIC_BackendURL=BackendURL
NEXT_PUBLIC_Publishable_Key=your_publishable_key
Vercel_Deploy_Hook=your_vercel_deploy_hook_from_vercel_dashboard
```

`Stirpe_Secret_key` is spelled this way in the current application configuration. `NEXT_PUBLIC_` values are exposed in the browser bundle; use only public values there, never private API keys. The Vercel and Render deploy hooks are configured as GitHub Actions **Secrets** for the deployment workflow.

#### 2. Install and start the backend

Open a terminal at the repository root:

```powershell
cd Backend
npm ci
npm run dev
```

#### 3. Install and start the frontend

Open a second terminal at the repository root:

```powershell
cd frontend
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The backend listens on port `4567` by default.

### 🐳 Option 2: Run with Docker Compose

**Prerequisites:** Docker Desktop (or Docker Engine) with the Compose plugin, and a MongoDB database accessible to the backend container.

Docker Compose uses the same two local environment files: `Backend/.env` and `frontend/.env`. Create them from the examples:

```powershell
Copy-Item Backend\.env.example Backend\.env
Copy-Item frontend\.env.example frontend\.env
```

Update both files with the appropriate values, then pass the frontend env file to Compose so its `NEXT_PUBLIC_` values are available as frontend build arguments. Run from the repository root:

```powershell
docker compose --env-file frontend\.env up --build
```

- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend: [http://localhost:4567](http://localhost:4567)

Stop the containers with `Ctrl+C`. To remove the containers afterward:

```powershell
docker compose down
```

> **Docker filename note:** The Compose file refers to `Dockerfile`, while the supplied files are named `dockerfile` (lowercase). Docker builds may be case-sensitive, depending on the environment. If Compose cannot find a Dockerfile, align the filename in `docker-compose.yml` with the actual filename. This README documents the current repository and does not change the Compose configuration.

## ✅ GitHub Actions: automated checks

The workflow at `.github/workflows/ci.yml` runs on pushes to branches other than `main` and on pull requests targeting `main`. For both the frontend and backend, it uses Node.js 22, installs dependencies with `npm ci`, and runs:

```bash
npm run lint
npm run build
```

These are automated lint and build checks; the workflow does not currently run a separate unit-test suite. The frontend build receives `NEXT_PUBLIC_BackendURL` and `NEXT_PUBLIC_Publishable_Key` from GitHub Actions **Variables**. Add those variables in the repository settings for CI builds.

The workflow at `.github/workflows/deploy.yml` handles deployment on pushes to `main`. Configure `Vercel_Deploy_Hook` and `Render_Deploy_Hook` as GitHub Actions **Secrets** if using those deployment hooks.

## 📜 Available commands

Run commands from the `Backend/` or `frontend/` directory:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run build` | Build the frontend or syntax-check the backend |

## 👤 Author

Created by [@smabdullah958](https://github.com/smabdullah958).

⭐ If you find this project useful, please consider starring the repository!
