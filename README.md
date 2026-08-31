# <img src="/public/favicon.svg" width="24" alt="E-Commerce icon" /> E-Commerce Web Application

A modern, responsive e-commerce storefront built with React, TypeScript, and Firebase. It includes core shopping flows (catalog, product details, cart, wishlist, authentication, and checkout) and is ready for local development or deployment.

[Live Demo](https://e-commerce-three-tau-54.vercel.app)

[![npm version](https://img.shields.io/badge/npm-v0.0.0-blue)](https://www.npmjs.com/)
[![license](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![build](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/fatimaAlzahraa-almaz/e-commerce/actions)

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Environment Variables](#environment-variables)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## <img src="/public/icons.svg" width="16" alt="Features icon" /> Features

- 🛍️ Product listing and category browsing
- 🔎 Product details with images and descriptions
- 🛒 Cart management (add, update, remove)
- ❤️ Wishlist/favorites support
- 🔐 Firebase authentication (sign up/sign in)
- 💳 Checkout flow and order placement
- 🔄 Real-time user data sync for cart and wishlist

## ⚙️ Tech Stack

- **Frontend:** React 19 + TypeScript + Vite
- **Styling:** Tailwind CSS
- **Routing:** React Router DOM
- **State Management:** Redux Toolkit + RTK Query + Context API
- **Validation & Forms:** react-hook-form + Zod
- **Backend Services:** Firebase Auth + Firestore

## 🗂️ Project Structure

```text
src/
├── app/                # Store, context, feature modules, services
├── components/         # Reusable and layout components
├── pages/              # Route-level pages
├── firebase.ts         # Firebase setup
├── App.tsx             # Routes and app composition
└── main.tsx            # Application bootstrap
public/
├── favicon.svg
├── icons.svg
└── screenshots/        # Add README screenshots here
```

## 🚀 How to Run

```bash
# 1) Install dependencies
npm install

# 2) Start development server
npm run dev

# 3) Build for production
npm run build

# 4) Preview production build
npm run preview

# 5) Lint source files
npm run lint
```

## 🔑 Environment Variables

Create a `.env` file in the repository root:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

Restart the dev server after updating environment values.

## 🖼️ Screenshots

Add screenshots to: `public/screenshots/`

Recommended filenames:

- `home.png`
- `product-details.png`
- `products.png`
- `cart.png`
- `checkout.png`

Example embeds:

```markdown
![Home Page](/public/screenshots/home.png)
![Product Details](/public/screenshots/product-details.png)
![Products Listing](/public/screenshots/products.png)
![Cart Page](/public/screenshots/cart.png)
![Checkout Page](/public/screenshots/checkout.png)
```

Rendered examples:

![Home Page](/public/screenshots/home.png)
![Product Details](/public/screenshots/product-details.png)

## 🤝 Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

## 📄 License

This project is released under the MIT License (placeholder). Add or update the `LICENSE` file as needed.

## 📬 Contact

- Repository owner: **@fatimaAlzahraa-almaz**
- For questions or feedback, please open a GitHub issue.
