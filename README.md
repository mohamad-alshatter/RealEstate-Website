<p align="center">
  <img src="assets/logo.svg" width="130" alt="Group 123 logo"/>
</p>

<h1 align="center">Group 123 — Real-Estate Website &amp; Admin Panel</h1>

<p align="center">
  <b>An Arabic (RTL) real-estate website with a full 7-page admin panel — built from scratch, no frameworks</b><br/>
  موقع شركة عقارات مع لوحة تحكم كاملة (7 صفحات) — مبني من الصفر بدون أي إطار عمل
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Responsive-2E7D32?style=for-the-badge"/>
</p>

> 🔒 **This is a project showcase.** The website was built for a real-estate client and is complete and working, ahead of launch. The source code is kept private; a live demo can be shown on request.

---

## 📌 Overview

A one-page luxury website for a real-estate development and investment company, paired with an admin panel that lets the client run the **entire site without touching code** — texts, images, sections, properties, users and settings are all editable from the dashboard.

**~2,200 lines of hand-written PHP, JavaScript and CSS** · 9-table MySQL database · no frameworks or libraries · Arabic RTL with custom animations · fully responsive.

---

## 📸 Screenshots

<p align="center"><b>Public website — hero</b><br/><img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/g123-hero.jpg" alt="Website hero"/></p>

| Property listings with live filters | Mobile view |
|---|---|
| <img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/g123-properties.jpg" alt="Properties"/> | <p align="center"><img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/g123-mobile.jpg" width="260" alt="Mobile"/></p> |

| Admin — statistics &amp; activity log | Admin — property management |
|---|---|
| <img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/g123-admin-dashboard.jpg" alt="Admin dashboard"/> | <img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/g123-admin-properties.jpg" alt="Admin properties"/> |

<p align="center"><b>Admin — edit any text or image on the site</b><br/><img src="https://raw.githubusercontent.com/mohamad-alshatter/mohamad-alshatter/main/screenshots/g123-admin-content.jpg" alt="Content editor"/></p>

> Screens use demo data.

---

## ✨ Public website

- **Hero, about, services, why-us, investment and testimonials sections**, all driven from the database
- **Property listings** with instant filtering by deal (sale / rent) and type (villa, apartment, office, penthouse, chalet, land), status badges and featured properties
- **Contact form** that saves leads to the database through an API endpoint, plus a floating **WhatsApp** button
- Animated skyline illustrations, scroll-reveal effects and a polished dark-and-gold identity
- Responsive layout from phones to large screens

## 🛠️ Admin panel (7 pages)

| # | Page | What it does |
|---|---|---|
| 1 | **Content editor** | Edit every text and image on the homepage, section by section |
| 2 | **Users** | Add, edit, suspend and delete users with **role-based permissions** (super admin / editor) |
| 3 | **Custom sections** | Add brand-new sections (cards, text + image, banner, centred text) and choose where they appear |
| 4 | **Properties** | Add, edit and delete listings with photos, prices, areas, status and "featured" flag |
| 5 | **Client messages** | Inbox for leads from the contact form, with one-click WhatsApp reply |
| 6 | **Site settings** | Name, logo, contact numbers, social links, show / hide sections, password change |
| 7 | **Statistics &amp; activity log** | Visits, messages and property stats with charts, plus a log of every change and who made it |

## 🔐 Security

- Passwords stored with `password_hash` / `password_verify`
- **CSRF tokens** on admin forms
- **Prepared statements (PDO)** for database queries
- Session-based authentication with role checks
- Upload size limits and a protected uploads folder

## 🧱 Architecture

```
index.php              Public one-page website
admin/                 7-page admin panel + login
api/contact.php        Contact-form endpoint (stores leads)
includes/              Database connection and shared helpers
assets/                CSS, JavaScript animations and SVG illustrations
database/group123.sql  Schema (9 tables) + demo data, auto-installed on first run
```

One-click setup script for Windows (XAMPP): creates the database and starts the site automatically.

---

<p align="center">
  Built by <a href="https://github.com/mohamad-alshatter"><b>Mohamad Alshatter</b></a> ·
  📫 <a href="mailto:mohamadalshatter182@gmail.com">mohamadalshatter182@gmail.com</a>
</p>
