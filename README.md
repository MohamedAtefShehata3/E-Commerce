<div align="center">

# 🛒 FreshCart — Modern E-Commerce Platform

### A Scalable, Production-Ready E-Commerce Web Application Built with Angular

[![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Flowbite](https://img.shields.io/badge/Flowbite-1C64F2?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://flowbite.com)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://e-commerce-sigma-inky.vercel.app)

**[🌐 Live Demo](https://e-commerce-sigma-inky.vercel.app)** &nbsp;|&nbsp; **[📋 Report Bug](mailto:mohamedatefabdelgayedshehata@gmail.com)** &nbsp;|&nbsp; **[💡 Request Feature](mailto:mohamedatefabdelgayedshehata@gmail.com)**

</div>

---

## 📖 Overview

**FreshCart** is a high-performance, responsive, and modular E-Commerce web application engineered with **Angular** and **TypeScript**. Built using modern standalone architecture, Server-Side Rendering (**SSR**), reactive state flows, and custom HTTP interceptors, it delivers a seamless end-to-end online shopping experience—from product discovery to secure checkout.

🔗 **Explore Live Application:** [https://e-commerce-sigma-inky.vercel.app](https://e-commerce-sigma-inky.vercel.app)

---

## ✨ Key Features

| Module | Capabilities & Highlights |
| :--- | :--- |
| **🔐 Authentication & Security** | Complete auth lifecycle (**Login**, **Register**, **Forgot Password**), route protection via custom `AuthGuard`, and automated JWT token attachment using `header-interceptor`. |
| **🛍️ Storefront & Discovery** | Interactive **Home** landing page, full **Shop** catalog, dedicated **Categories** & **Brands** browsing, and detailed **Product Details** views. |
| **🛒 Smart Shopping Cart** | Real-time cart state synchronization—add items, adjust quantities, remove products, and view live price calculations. |
| **❤️ Wishlist Management** | Save and manage favorite items seamlessly across sessions with dedicated wishlist services. |
| **💳 Checkout & Orders** | Streamlined **Check-out** workflow with shipping details, payment integration, and complete **Orders** history tracking. |
| **⚡ Interceptors & UX** | Global loading indicator (`loading-interceptor`), centralized API error catching & notifications (`error-interceptor`), and custom **404 Page Not Found**. |
| **📱 Responsive UI** | Mobile-first, sleek interface crafted with **Tailwind CSS** and **Flowbite** components (`product-card`, `navbar`, `footer`). |

---

## 🧠 Tech Stack

### Core & Architecture
| Technology | Role |
| :--- | :--- |
| **Angular** | Standalone Component Architecture, Routing & Reactive Forms |
| **TypeScript** | Strict static typing with domain-driven interfaces (`Product`, `Cart`, `Category`) |
| **Angular SSR** | Server-Side Rendering (`app.config.server.ts`) for enhanced SEO & initial load speed |
| **RxJS** | Asynchronous data streams and reactive state management |

### Styling, UI & Deployment
| Tool / Platform | Role |
| :--- | :--- |
| **Tailwind CSS & Flowbite** | Utility-first styling and interactive UI components |
| **HTTP Interceptors** | Automated request headers, global spinners, and error handling |
| **Vercel** | Continuous deployment and high-speed edge hosting |

---

## 🧩 Project Architecture

The codebase follows a clean, enterprise-grade **Core / Features / Layouts / Shared** architecture for maximum maintainability and scalability:

```text
src/
├── app/
│   ├── core/                          # Application-wide singletons & business logic
│   │   ├── auth/
│   │   │   ├── guards/                # Route protection (auth-guard.ts)
│   │   │   └── services/              # Authentication service (auth.service.ts)
│   │   ├── interceptors/              # HTTP middleware pipeline
│   │   │   ├── error-interceptor.ts   # Global HTTP error handling
│   │   │   ├── header-interceptor.ts  # Automatic token/header injection
│   │   │   └── loading-interceptor.ts # Global loading spinner triggers
│   │   ├── models/                    # Strong TypeScript contracts
│   │   │   ├── cart.interface.ts
│   │   │   ├── category.interface.ts
│   │   │   └── product.interface.ts
│   │   └── services/                  # Domain API services
│   │       ├── cart/
│   │       ├── categories/
│   │       ├── flowbite/
│   │       ├── product/
│   │       └── wishlist/
│   │
│   ├── features/                      # Self-contained feature views & pages
│   │   ├── brands/                    # Brand directory & filtered products
│   │   ├── cart/                      # Shopping cart management
│   │   ├── categories/                # Category showcase
│   │   ├── check-out/                 # Order placement & payment flow
│   │   ├── details/                   # Single product overview & specs
│   │   ├── forget-password/           # Password recovery workflow
│   │   ├── home/                      # Main storefront & featured sections
│   │   ├── login/                     # User sign-in
│   │   ├── orders/                    # Past orders & status tracking
│   │   ├── page-not-found/            # Custom 404 fallback view
│   │   ├── register/                  # New user registration
│   │   ├── shop/                      # Full product catalog
│   │   └── wishlist/                  # Saved user favorites
│   │
│   ├── layouts/                       # Persistent structural wrappers
│   │   ├── footer/
│   │   └── navbar/
│   │
│   ├── shared/                        # Reusable presentational components
│   │   └── ui/
│   │       └── product-card/          # Modular product card component
│   │
│   ├── app.config.ts                  # Client application providers
│   ├── app.config.server.ts           # SSR server configuration
│   └── app.html                       # Root template
└── public/                            # Static public assets
