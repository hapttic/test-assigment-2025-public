# 📊 Campaign Analytics Dashboard

A high-performance **Campaign Analytics Dashboard** built with **Next.js** as part of the **Hapttic Frontend Challenge**.

The application processes raw **hourly campaign data** on the client side, dynamically aggregates it into **Hourly, Daily, Weekly, and Monthly** views, and visualizes performance using a **custom SVG chart** — without relying on chart or UI libraries.

---

## 🚀 Project Goals

- Demonstrate strong **frontend architecture**
- Perform **time-series aggregation** without backend assistance
- Build a **custom charting solution**
- Maintain performance while processing large datasets
- Follow professional **Git workflows**

---

## ✨ Features

### 🔁 Dynamic Data Aggregation
- Client-side merging of campaign metadata and hourly metrics
- Supports **Hourly / Daily / Weekly / Monthly** aggregation
- Instant updates without page reloads
- Careful handling of date grouping and boundaries

### 📈 Custom SVG Chart
- Built from scratch (no chart libraries)
- Dynamic scaling for X/Y axes
- Reacts to aggregation changes in real time
- Visualizes performance over time (Clicks / Revenue)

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
- Data processing separated from UI rendering
- Smooth interaction when switching aggregation levels

---

## 🏗 Architecture

- **Next.js App Router**
- Pure data-processing utilities
- Strong **TypeScript typing (strict mode)**
- Clear separation of logic and presentation
- Reusable, predictable components

---

## 🛠 Tech Stack

- **Next.js**
- **TypeScript**
- **React (Hooks & Functional Components)**
- **Custom SVG rendering**
- **Tailwind CSS / CSS Modules**
- **No UI or chart libraries**

---

## 🔐 Git Workflow

- Fork-based development
- Feature branch: `feat/campaign-dashboard`
- **Conventional Commits**
  - `feat: implement aggregation logic`
  - `fix: correct weekly bucket calculation`
  - `refactor: extract svg scaling utilities`
- Commit history intentionally preserved

---

## ▶️ Running the Project

```bash
npm install
npm run dev
