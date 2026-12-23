# Store Dashboard

A responsive dashboard for a shop: sales charts, a product list with details and reviews, and a sign-in page. Products and sign-in come from the public [DummyJSON](https://dummyjson.com) API.

**[Live demo](https://frontend-tassk.vercel.app)**. Choose **Continue as Guest** to look around without an account.

## What it does

- Dashboard with sales, transaction and product charts, an orders heatmap and a schedule
- Product list as a grid or a table, with pages
- Product page with details and reviews
- Pages behind sign-in redirect to the login page
- Light and dark theme

## Built with

React 19, TypeScript, Vite, React Router 7, React Bootstrap, ECharts and Recharts.

## Run it locally

```bash
git clone https://github.com/MINALOTFY10/frontend-task.git
cd frontend-task
npm install
```

Create a `.env.local` file:

```env
VITE_API_URL=https://dummyjson.com
```

```bash
npm run dev
```

Open http://localhost:5173.

### With Docker

```bash
docker compose up --build
```

Open http://localhost:8080.

## Where things are

- `src/pages`: dashboard, products, product details and login
- `src/components`: charts, cards and tables, grouped by page
- `src/hooks`: loading data for each part of the screen
- `src/services`: calls to the API
- `src/context`: sign-in and theme
