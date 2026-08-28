# GoCart E-Commerce Web App

GoCart is a React + TypeScript e-commerce storefront focused on a smooth shopping experience.  
Users can browse products, view product details, manage a cart and wishlist, and authenticate with Firebase.

- **Live demo:** https://e-commerce-three-tau-54.vercel.app
- **Custom domain:** https://gocartshop.me

## Project overview

This project includes:
- Product listing and product details pages
- Cart and wishlist management
- Firebase-based authentication (sign in/sign up)
- Firebase/Firestore-backed user data sync
- Checkout and place-order flow UI

## Tech stack

- **Frontend:** React 19, TypeScript, Vite
- **Routing:** React Router
- **State management:** Redux Toolkit + React Redux
- **Forms/validation:** React Hook Form, Formik, Zod
- **Styling:** Tailwind CSS
- **Backend services:** Firebase Auth + Firestore

## Prerequisites

Before running locally, make sure you have:

- **Node.js** 20+ (latest LTS recommended)
- **npm** (installed with Node.js)
- A **Firebase project** (for auth and Firestore configuration)

## Installation

From the repository root:

```bash
npm install
```

## Configuration

Create a local environment file at the project root:

```bash
cp .env.example .env.local
```

Then set these variables in `.env.local`:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_MESSAGING_SENDER=your_messaging_sender_id
VITE_APP_ID=your_app_id
```

> The app reads these values in `src/firebase.ts`.  
> Variable names must match exactly, including `VITE_MESSAGING_SENDER`.

## Running locally

Start the development server:

```bash
npm run dev
```

By default, Vite serves the app at `http://localhost:5173`.

## Development workflow

Useful scripts:

```bash
npm run dev      # start local dev server
npm run build    # type-check and create production build
npm run preview  # preview production build locally
npm run lint     # run ESLint
```

## Testing

There is currently no automated `npm test` script in this repository.  
For now, verify changes using:
- `npm run lint`
- `npm run build`
- manual testing through `npm run dev`

## Deployment notes

- The project is deployed on **Vercel** (see live demo link above).
- Ensure all required `VITE_*` Firebase variables are configured in the deployment environment.
- `CNAME` is configured for `gocartshop.me`.

## Additional setup guide

For a quick onboarding checklist, see [SETUP.md](./SETUP.md).
