# DentalOps – Internal Operations & Order Management System

DentalOps is a full-stack internal web application built with **TypeScript, React, Node.js, Express, and SQLite**. It is designed to simulate the kind of internal software a wholesale dental supplier would use to manage order workflows, inventory visibility, and internal support requests.

This project is intentionally business-focused. Instead of being a generic CRUD app, it demonstrates how software can improve operational workflows, help internal users, and solve real business problems.

## Why this project fits the role

This project highlights the exact skills the job asks for:

- **TypeScript-first development** across frontend and backend
- **Node.js runtime** with Express APIs
- **Web fundamentals** with HTML and CSS
- **Git-friendly project structure**
- **SQL-based database work** using SQLite
- **Internal tools mindset** with orders, inventory, and support tickets
- **Stakeholder-oriented problem solving** through workflow-driven features
- **Cross-functional ownership** across frontend, backend, data, and troubleshooting

## Features

### 1. Order workflow management
- Create new dental supply orders
- Track status changes from Pending to Completed
- Support operational visibility for fulfillment teams

### 2. Inventory visibility
- Show current stock by SKU and category
- Highlight products at or below reorder threshold
- Model supply planning needs for internal users

### 3. Internal support ticketing
- Log walk-in or department issues
- Update support ticket status through resolution
- Demonstrate internal user support workflows

### 4. Dashboard metrics
- Total orders
- Open support tickets
- Low-stock items
- Fulfillment progress snapshot

## Tech stack

### Frontend
- React
- TypeScript
- Vite
- HTML/CSS

### Backend
- Node.js
- Express
- TypeScript

### Database
- SQLite
- SQL queries and schema design

### Tooling
- Git / GitHub
- npm workspaces

## Project structure

```text
DentalOps/
├── client/                  # React + TypeScript frontend
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── styles.css
│   │   └── types.ts
├── server/                  # Node.js + Express + TypeScript API
│   ├── src/
│   │   ├── db/
│   │   ├── routes/
│   │   ├── utils/
│   │   ├── index.ts
│   │   └── types.ts
├── docs/
├── package.json             # workspace root
└── README.md
```

## Getting started

### Prerequisites
- Node.js 20+
- npm 10+

### Install dependencies

```bash
npm install
```

### Run the application

```bash
npm run dev
```

That starts:
- API at `http://localhost:4000`
- Frontend at `http://localhost:5173`

## Key API endpoints

### Health
- `GET /api/health`

### Dashboard
- `GET /api/dashboard`

### Orders
- `GET /api/orders`
- `POST /api/orders`
- `PATCH /api/orders/:id/status`

### Products
- `GET /api/products`

### Tickets
- `GET /api/tickets`
- `POST /api/tickets`
- `PATCH /api/tickets/:id/status`

## Example talking points for interviews

- “I chose a dental supplier internal tool because it mirrors the kind of operational software your team builds.”
- “I used TypeScript on both the frontend and backend because the role specifically values strong TypeScript experience.”
- “The project focuses on internal workflows, not consumer UI, because the company builds business tools used by internal stakeholders.”
- “I structured the app so I could discuss architecture, API design, SQL work, debugging, and stakeholder value in one project.”

## Future improvements

- Add authentication and role-based access
- Add Docker and Docker Compose
- Add unit and integration tests
- Replace SQLite with PostgreSQL
- Add CSV import/export for supplier data
- Add audit logs and activity timeline

## Suggested GitHub repo description

> Full-stack TypeScript internal operations platform for a dental supplier, built with React, Node.js, Express, and SQL to manage orders, inventory, and support workflows.
