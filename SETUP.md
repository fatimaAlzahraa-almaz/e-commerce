# Setup Guide

Use this checklist to get the app running quickly.

## 1) Install dependencies

From the repository root:

```bash
npm install
```

## 2) Configure environment variables

Create your local env file:

```bash
cp .env.example .env.local
```

Fill in all Firebase values in `.env.local`:

| Variable | Description |
| --- | --- |
| `VITE_FIREBASE_API_KEY` | Firebase Web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `VITE_MESSAGING_SENDER` | Firebase messaging sender ID |
| `VITE_APP_ID` | Firebase app ID |

These are required by `src/firebase.ts`.

## 3) Run the app

```bash
npm run dev
```

Open: `http://localhost:5173`

## 4) Validate your changes

```bash
npm run lint
npm run build
```

## 5) Helpful commands

```bash
npm run preview
```

Runs the production build locally after `npm run build`.
