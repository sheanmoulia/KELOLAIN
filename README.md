# KELOLAIN — Smart Food Inventory & Waste Management System

KELOLAIN is a web-based food inventory management application designed to help users organize food supplies, monitor estimated shelf life, prioritize food consumption, and track food waste.

The application aims to reduce food waste caused by poor inventory management, forgotten food supplies, and a lack of awareness about food storage duration.

**Live Demo:** https://kelolain-app.vercel.app/  
**GitHub Repository:** https://github.com/sheanmoulia/KELOLAIN

---

## Overview

Managing food inventory can be challenging, especially for students, households, and small culinary businesses. Food items are often forgotten, stored without proper tracking, or left unused until they are no longer suitable for consumption.

KELOLAIN provides a simple digital solution to help users:

- Organize food inventory in one place.
- Monitor estimated food shelf life.
- Identify food items that should be consumed first.
- Record food waste.
- Estimate financial losses caused by wasted food.

## Features

### 1. Dashboard

Provides an overview of food inventory and waste management activities, including:

- Total food items.
- Items approaching their estimated shelf-life limit.
- Expired or overdue items based on the application's estimation.
- Estimated financial losses.
- Inventory priorities.
- Shelf-life visualization.

### 2. Food Inventory Management

Allows users to manage their food supplies through:

- Adding new food items.
- Viewing inventory details.
- Editing existing items.
- Deleting inventory records.
- Searching food items.
- Filtering inventory by category.

Each inventory record includes information such as food name, category, quantity, unit, purchase price, purchase date, and storage location.

### 3. Shelf-Life Estimation

Provides an estimated storage duration based on food category and storage location.

The estimation helps users identify which food items should be prioritized for consumption.

**Note:** Shelf-life information is an estimation for inventory management purposes and should not be treated as an official food safety guideline.

### 4. Waste Tracker

Allows users to record food items that are wasted, including relevant quantities and disposal information.

This feature helps users monitor their food waste history.

### 5. Food Waste Cost Estimator

Calculates estimated financial losses based on the recorded value of wasted food.

The feature helps users understand the financial impact of food waste.

### 6. Risk Ranking Panel

Prioritizes food items based on estimated shelf-life urgency and economic value.

This feature helps users decide which food items should be consumed first.

### 7. Profile

Displays the user profile information available in the current prototype.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Building the user interface |
| TypeScript | Type-safe application development |
| Vite | Development server and build tool |
| CSS | Styling and responsive interface |
| Browser localStorage | Local data persistence |
| Git & GitHub | Version control and source code management |
| Vercel | Application deployment |

## Project Structure

```text
kelolain/
├── public/
│   └── assets/
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── style.css
│   └── kelolain-playful-theme.css
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

**Main files:**

- `src/App.tsx` — Main application component, feature logic, and application state.
- `src/main.tsx` — React application entry point.
- `src/style.css` — Main application styling.
- `src/kelolain-playful-theme.css` — Additional visual theme and styling.
- `package.json` — Project dependencies and development scripts.

---

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/sheanmoulia/KELOLAIN.git
```

### 2. Navigate to the project directory

```bash
cd KELOLAIN
```

### 3. Install dependencies

```bash
npm install
```

### 4. Run the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173/
```

### 5. Build for production

```bash
npm run build
```

The production-ready files will be generated in the `dist/` directory.

---

## Data Storage

The current implementation uses the browser's `localStorage` for data persistence.

This means:

- Data can remain available after refreshing the page.
- Data is stored locally in the browser.
- Data is not automatically synchronized across different devices.
- There is currently no centralized database or server-side data management.

The application is currently developed as a frontend prototype.

## Deployment

KELOLAIN is deployed using **Vercel** and connected to its GitHub repository.

**Live Application:** https://kelolain-app.vercel.app/

The deployment workflow allows updates to the application when new changes are pushed to the connected GitHub repository's `main` branch.

## Current Limitations

Although the main inventory and waste management features have been developed, several components remain outside the scope of the current prototype:

- No backend integration.
- No centralized relational database.
- No functional user authentication or registration system.
- No cross-device data synchronization.
- No automated email expiration reminders.
- Shelf-life calculations are estimates and require further validation.

## Future Development

The following improvements are planned for future development:

1. **Backend Integration:** Implement Laravel and PHP to handle application logic, validation, and server-side processing.
2. **Database Integration:** Introduce a relational database such as SQLite for centralized inventory and waste record storage.
3. **Authentication:** Develop functional login and registration features.
4. **Automated Notifications:** Implement expiration reminders to notify users before estimated shelf-life limits.
5. **Improved User Experience:** Further refine the interface, usability, and responsive design.
6. **Data Synchronization:** Enable users to access their inventory across multiple devices.

## Project Information

| Information | Details |
|---|---|
| Project Name | KELOLAIN |
| Full Name | Smart Food Inventory and Waste Management System |
| Developer | Sthefany Sheanmoulia |
| Faculty | Faculty of Computer Science |
| University | Universitas Brawijaya |
| Academic Year | 2026 |

---

**KELOLAIN — Manage Your Food, Reduce Your Waste.**
