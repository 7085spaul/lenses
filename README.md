# Eyewear Order Management System

A full-stack order management app for an eyewear lab or store. It tracks orders through production stages, estimates turnaround time (TAT) with a rule-based model, monitors SLA deadlines, tracks lens inventory, and sends breach alerts by email.

## Features

### Lens Inventory
- Track lens stock by power (sphere, cylinder, axis), lens type, index, and coating
- Check whether a prescription is in stock before accepting an order
- Low-stock alerts
- Inventory is tied to store locations

### Orders
- Create orders and move them through 10 production stages
- Each order gets an SLA deadline based on lens type, index, and priority
- Filter orders by status, lens type, store location, and priority
- Order history log that records each status change

### TAT Prediction (Rule-Based)
The predicted completion time is calculated from:
- Lens type (single vision, bifocal, progressive)
- Index thickness multiplier
- Coating
- Current production stage
- Inventory availability
- Priority
- QC failure count

Each order is scored as high, medium, or low breach risk based on time remaining, inventory status, and QC failures.

This is a rule-based estimator with hand-set multipliers. It is not a trained machine learning model.

### Breach Alerts
- Auto-generate alerts for orders at risk of missing their SLA
- Email notifications via Nodemailer
- Create manual alerts for any order
- Alert history

### Planned: WhatsApp Alerts
WhatsApp alerts are not connected yet. A standalone test script (`backend/test-whatsapp.js`) checks Twilio credentials, but the alert routes only send email. Wiring Twilio into the alert routes is the next step.

## Tech Stack

**Backend**
- Node.js and Express (port 5000)
- SQLite (default database)
- Nodemailer for email

**Frontend**
- React 18 with Vite (port 3000)
- Tailwind CSS
- React Router
- Lucide React icons

A PostgreSQL adapter is included (`database-pg.js`, `db-adapter.js`) but is not wired into the routes yet.

## Getting Started

1. Clone the repository.
2. Install dependencies:
   ```bash
   npm install
   cd backend && npm install
   cd ../frontend && npm install
   ```
3. Configure environment variables:
   - Copy `backend/.env.example` to `backend/.env` and add your email credentials for alerts.
4. Start both servers:
   ```bash
   npm run dev
   ```
5. Open the app at `http://localhost:3000`. The backend runs on `http://localhost:5000`, and Vite forwards `/api` requests to it.

Sample inventory, SLA rules, and sample orders are seeded on first run.

## Production Configuration

The frontend's production backend URL is set in `frontend/src/config/api.js`. Before deploying:

1. Set the email variables from `backend/.env.example` on the backend host.
2. Make sure the URL in `frontend/src/config/api.js` points to your deployed backend.
3. SQLite stores data in a local file. On hosts with ephemeral storage, data resets on restart. Use a persistent disk, or switch to PostgreSQL for production.

## API Endpoints

**Orders**
- `GET /api/orders`: list orders (supports filters)
- `GET /api/orders/:id`: one order with its history
- `POST /api/orders`: create an order
- `PUT /api/orders/:id/status`: update order status
- `GET /api/orders/stats/overview`: summary statistics

**Inventory**
- `GET /api/inventory`: list inventory
- `POST /api/inventory`: add inventory
- `PUT /api/inventory/:id`: update inventory
- `POST /api/inventory/check`: check availability for a prescription
- `GET /api/inventory/alerts/low-stock`: low-stock items

**Predictions**
- `GET /api/predictions`: predictions for all orders
- `GET /api/predictions/:id`: prediction for one order
- `GET /api/predictions/at-risk`: orders at risk of breach

**Alerts**
- `POST /api/alerts`: create an alert
- `GET /api/alerts`: list alerts
- `GET /api/alerts/order/:order_id`: alerts for one order
- `POST /api/alerts/auto-generate`: generate breach alerts automatically

**Health**
- `GET /health`: server status

## Order Stages

1. `order_placed`
2. `inventory_check`
3. `lens_cutting`
4. `edging`
5. `coating`
6. `assembly`
7. `qc_check`
8. `packaging`
9. `ready_for_delivery`
10. `delivered`

## Default SLA Rules

Default SLAs by lens type and index. Priority orders get the shorter priority SLA.

| Lens Type | Index | Standard SLA | Priority SLA |
|---|---|---|---|
| Single Vision | 1.50 | 24 h | 12 h |
| Single Vision | 1.60 | 36 h | 18 h |
| Single Vision | 1.67 | 48 h | 24 h |
| Bifocal | 1.50 | 48 h | 24 h |
| Bifocal | 1.60 | 72 h | 36 h |
| Progressive | 1.50 | 72 h | 36 h |
| Progressive | 1.67 | 96 h | 48 h |
| Progressive | 1.74 | 120 h | 60 h |

## License

MIT
