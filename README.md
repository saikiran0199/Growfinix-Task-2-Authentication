# Growfinix — Login & Registration (Frontend Development Internship · Task 2)

A premium, fully responsive authentication experience built with **React**, **TypeScript**, **Tailwind CSS** and **React Router**. It includes a Login page, a Registration page, working form validation with error and success feedback, navigation between pages, and a professional dashboard shown after a successful login.

## Features

### Login page
- Email and password fields with show/hide password toggle
- Inline validation with clear error messages under each field
- Error alert for invalid credentials, loading state on the button
- "Remember me" checkbox and "Forgot password?" link
- **Demo dashboard button** — instantly signs in as a demo user (no account needed)
- Link to the Registration page

### Registration page
- Full name, email, password and confirm password fields
- Real-time validation: required fields, email format, minimum 8 characters with at least one uppercase letter and one number, and matching confirmation
- Live password strength meter (Very weak → Excellent)
- Detects duplicate accounts and shows a friendly error
- On success, the account is saved and you are redirected to the dashboard

### Dashboard (after login)
- Personalized welcome header with avatar initials
- Stat cards, weekly activity bar chart, and account details
- Working log out that returns to the Login page

### Design
- Dark premium theme with emerald-green gradients, glassmorphism cards and animated glow blobs
- Smooth entrance animations, hover states and micro-interactions
- Clean typography (Sora for headings, Inter for body)
- Fully responsive: mobile, tablet and desktop layouts

## Tech stack
- [React 18](https://react.dev) + [TypeScript](https://www.typescriptlang.org)
- [Vite](https://vitejs.dev) for the dev server and builds
- [Tailwind CSS](https://tailwindcss.com) for styling
- [React Router](https://reactrouter.com) for page navigation
- [Lucide React](https://lucide.dev) for icons

## Demo accounts & data

This is a frontend-only demo. Accounts created on the Registration page are stored in your browser's local storage (passwords are stored in plain text — **do not** reuse a real password). Two ways to get in:

1. **Create an account** on the Register page, then you're taken straight to the dashboard.
2. **Click "Try the demo dashboard"** on the Login page to sign in instantly as *Demo User* (`demo@growfinix.com`). This demo session doesn't need a password.

To reset everything, clear the site's local storage in your browser dev tools.

## Getting started

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev

# 3. Build for production
npm run build

# 4. Preview the production build locally
npm run preview
```

## Project structure

```
src/
├── App.tsx                  # Routing + session state
├── main.tsx                 # Entry point
├── index.css                # Tailwind layers + custom form styles
├── lib/
│   ├── auth.ts              # Demo auth store (register, login, session, logout)
│   └── validation.ts        # Field validators + password strength
├── components/
│   ├── AuthBackground.tsx   # Animated gradient background
│   └── ui/
│       ├── Alert.tsx        # Success / error alert banner
│       ├── Button.tsx       # Primary / ghost buttons with loading state
│       ├── Logo.tsx         # Growfinix brand mark
│       └── TextField.tsx    # Input with show/hide password + errors
├── layouts/
│   └── AuthLayout.tsx       # Split brand/form shell for auth pages
└── pages/
    ├── LoginPage.tsx
    ├── RegisterPage.tsx
    └── Dashboard.tsx
```

## Deployment

The build output in `dist/` is a static site, ready for GitHub Pages, Vercel, Netlify or any static host. For GitHub Pages, deploy the `dist` folder after running `npm run build`.
