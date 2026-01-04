# 📊 Campaign Analytics Dashboard

A high-performance **Campaign Analytics Dashboard** built with **Next.js** as part of the **Hapttic Frontend Challenge**.

The application processes raw **hourly campaign data** on the client side, dynamically aggregates it into **Hourly, Daily, Weekly, and Monthly** views, and visualizes performance using a **custom SVG chart** — without relying on chart or UI libraries.

[![Next.js](https://img.shields.io/badge/Next.js-App%20Router-blue?logo=nextdotjs)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue?logo=typescript)](https://www.typescriptlang.org)
[![Frontend](https://img.shields.io/badge/Frontend-Challenge-purple)](#)
[![License](https://img.shields.io/github/license/giogocadze/campaign-analytics-dashboard)](LICENSE)

---

## 🚀 Featured

- 🔁 **Dynamic data aggregation** (Hourly / Daily / Weekly / Monthly)
- 📈 **Custom SVG chart** (built from scratch, no chart libraries)
- 📋 **Sortable analytics table**
- ⚡ **Performance-optimized client-side processing**
- 🎨 **Clean, responsive dashboard UI**

---

## ✨ Features

### 🔁 Dynamic Data Aggregation
- Client-side merging of campaign metadata and hourly metrics
- Supports **Hourly / Daily / Weekly / Monthly** aggregation
- Instant updates without page reloads
- Careful handling of time boundaries and grouping logic

### 📈 Custom SVG Chart
- Built entirely from scratch (no chart libraries)
- Dynamic X/Y axis scaling based on dataset range
- Reacts in real time to aggregation changes
- Visualizes **Clicks / Revenue** over time

### 📋 Analytics Table
- Aggregated rows based on selected timeframe
- Columns:
  - Date
  - Campaigns Active
  - Total Impressions
  - Total Clicks
  - Total Revenue
- Sortable by **Date** and **Revenue**

### ⚡ Performance
- Heavy computations memoized using `useMemo`
- Data processing isolated from UI components
- Smooth UI interaction when switching aggregation levels

---

## 🏗 Architecture

- **Next.js App Router**
- Pure, reusable **data-processing utilities**
- Strong **TypeScript typing (strict mode)**
- Clear separation of **logic vs presentation**
- Predictable, scalable component structure

---

## 🛠 Tech Stack

### Frontend
- **Next.js (App Router)**
- **React**
- **TypeScript**
- **Custom SVG rendering**
- **CSS Modules / Tailwind CSS**

### Data Processing
- Client-side aggregation logic
- Time-series grouping utilities
- Memoized selectors for performance

---

## 📸 Screenshots

> _Screenshots coming soon_

---

## ⚙️ Getting Started

1. **Clone the repository**

```bash
git clone https://github.com/giogocadze/campaign-analytics-dashboard.git
cd campaign-analytics-dashboard
Install dependencies

npm install


Run the development server

npm run dev


Open http://localhost:3000
 in your browser
