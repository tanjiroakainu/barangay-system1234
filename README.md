# Barangay Management System

A comprehensive TypeScript React + Tailwind CSS application for managing barangay operations, including resident management, document requests, and user administration.

## Features

- **Role-Based Access Control**: Admin, Staff, and Resident roles with different permissions
- **Resident Management**: Register and manage resident records
- **Document Request System**: Request and track various barangay documents (Indigency Clearance, Barangay Clearance, etc.)
- **User Management**: Admin can create and manage staff and resident accounts
- **Responsive Design**: Fully responsive for mobile, tablet, and desktop devices
- **Authentication**: Secure login system with session persistence

## Tech Stack

- **React 18** with TypeScript
- **Vite** for build tooling
- **Tailwind CSS** for styling
- **React Router DOM** for routing
- **LocalStorage** for data persistence

## Getting Started

### Prerequisites

- Node.js 16+ and npm

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd Barangay
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:3000`

## Default Credentials

- **Admin**: `admin@gmail.com` / `admin123`
- **Staff**: `staff@gmail.com` / `staff123`
- **Resident**: `resident@gmail.com` / `resident123`

## Building for Production

```bash
npm run build
```

The build output will be in the `dist` directory.

## Deployment to Vercel

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. Push your code to GitHub, GitLab, or Bitbucket
2. Go to [Vercel Dashboard](https://vercel.com/dashboard)
3. Click "Add New Project"
4. Import your Git repository
5. Vercel will auto-detect the Vite configuration
6. Click "Deploy"

The `vercel.json` file is already configured with:
- Build command: `npm run build`
- Output directory: `dist`
- Framework: `vite`
- SPA routing rewrites

### Option 2: Deploy via Vercel CLI

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Deploy:
```bash
vercel
```

4. For production deployment:
```bash
vercel --prod
```

**Note**: If you encounter the `gitSource` error, ensure:
- Your project is connected to a Git repository
- You're logged into Vercel CLI
- The repository is accessible from Vercel

## Project Structure

```
Barangay/
├── public/              # Static assets
├── src/
│   ├── components/     # Reusable components
│   ├── contexts/        # React contexts (Auth)
│   ├── pages/           # Page components
│   ├── roles/           # Role-specific pages
│   │   ├── admin/      # Admin pages
│   │   ├── staff/      # Staff pages
│   │   └── resident/   # Resident pages
│   ├── types/           # TypeScript type definitions
│   └── utils/           # Utility functions
├── vercel.json          # Vercel deployment configuration
└── package.json         # Dependencies and scripts
```

## Features by Role

### Admin
- Dashboard with statistics
- User management (create/edit/delete users)
- Resident management
- View all document requests
- Register new residents

### Staff
- Dashboard with request statistics
- View and manage document requests
- Approve/reject document requests
- Add remarks to requests

### Resident
- Dashboard with personal request statistics
- Request documents
- View request history
- Search requests by hash code

## Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## License

This project is for barangay management purposes.

