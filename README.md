# BILAL-ZONE

<p align="center">
  <strong>Modern Dark-Themed Full-Stack E-Commerce Platform</strong><br/>
  Electronics • Accessories • Everyday Apparel
</p>

<p align="center">
  <a href="https://www.bilalzone.com">Live Demo</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a>
</p>

---

## Overview

**Bilal-Zone** is a responsive, dark-themed e-commerce web application built for fast mobile-first shopping. It combines a React & Tailwind CSS storefront with a Node.js, Express.js, and **MongoDB** backend, supported by Firebase authentication, Cloudflare DNS, Vercel deployment, and Google Search Console / Analytics tracking.

## Key Features

- **Hero Banner Slider:** Full-width promotional carousel with slide indicators.
- **Featured Categories:** Horizontally scrollable category bar with hover states and query filtering (`/products?category=...`).
- **Dynamic Filtering:** Filter items by category and stock status (`In Stock` / `Out of Stock`).
- **Core Storefront Routes:** Storefront (`/products`), saved items (`/wishlist`), and registration (`/register`).
- **SEO & Tracking:** Favicon configuration, sitemap/URL indexing checks, and Google Analytics / Tag Manager integration.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, React Router, JavaScript (ES6+) |
| **Backend** | Node.js, Express.js (REST APIs) |
| **Database** | MongoDB (products, users, orders) |
| **Auth & Edge** | Firebase, Cloudflare DNS |
| **Hosting & SEO** | Vercel, Google Search Console, Google Analytics (`gtag.js`) |

> **Scope Note:** This project uses **MongoDB** as its database layer (not PostgreSQL/NeonDB) and keeps external form builders out of the core codebase.

## Project Routes

- `/` — Landing page & featured showcase
- `/products` — Full catalog & category/stock filtering
- `/wishlist` — Saved items
- `/register` — User registration flow

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/humainislam11/bilal-zone.git](https://github.com/humainislam11/bilal-zone.git)
   cd bilal-zone