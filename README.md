BILAL-ZONE

A modern, dark-themed, responsive full-stack e-commerce web application built for quality electronics, accessories, and everyday clothing.

Live Website: https://www.bilalzone.com

Project Summary

Bilal-Zone is built to deliver a fast, mobile-first storefront experience with smooth category navigation, stock-aware product filtering, wishlist support, and account registration. Under the hood, it pairs a React/Tailwind frontend with a Node.js & Express.js backend and MongoDB, supported by Firebase services, Cloudflare DNS, Vercel hosting, and Google Search Console / Analytics tracking.

What Is Included (Tech Stack)

Frontend: React, Vite, Tailwind CSS, React Router, JavaScript (ES6+)

Backend: Node.js, Express.js (REST APIs)

Database: MongoDB (products, users, and orders)

Auth & Edge: Firebase, Cloudflare DNS

SEO & Analytics: Google Search Console, Google Analytics (gtag.js) / Tag Manager

Deployment: Vercel / configured hosting environment

What Is Not Included

NeonDB / PostgreSQL: Not used in this repository's database layer.

External 3D / Embedded Form Builders: Excluded from the core project dependencies.

Key Features & Routes

Hero Banner Slider: Full-width promotional carousel with navigation indicators.

Featured Categories: Horizontally scrollable category strip with hover effects and query filtering (/products?category=...).

Dynamic Product Filtering: Filter products by category and availability (In Stock / Out of Stock).

Storefront Routes: Home (/), Products (/products), Wishlist (/wishlist), and Registration (/register).

SEO & Indexing: Custom favicon setup, HTTPS routing, sitemap/URL inspection, and analytics tags.

Step-by-Step Local Setup

Clone the repository

git clone https://github.com/your-username/bilal-zone.git
cd bilal-zone


Install dependencies

npm install


Configure environment variables
Create .env file(s) for your MongoDB URI, API base URL, and Firebase configuration.

Run the development server

npm run dev


Build for production

npm run build


Contact & Location

Website: www.bilalzone.com

Location: Sreemangal, Sylhet, Bangladesh