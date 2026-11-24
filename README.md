# Easy Budget API

MVP built to standardize how budgets are created in the construction industry. Sellers register customers and materials, put together budgets, get the totals calculated automatically and generate a printable budget document.

Developed as a university project (Integrated Project 2).

## Highlights

- **Budgets** – Budgets linked to a seller and a customer, with materials and quantities.
- **Totals with aggregation** – Total amount, total quantity and item count calculated with a MongoDB aggregation pipeline.
- **Printable budget** – `GET /budgets/:id/html` returns the budget as an HTML document ready to print.
- **Materials catalog** – Products grouped by category (hydraulics, electrical, structural), with search and filters.
- **Customers** – Customer registry with CPF validation.
- **Auth** – JWT authentication with Passport.

## Stack

NestJS · TypeScript · MongoDB · Mongoose · JWT · Passport · Swagger · Vercel

## Main endpoints

| Method | Route | Description |
| --- | --- | --- |
| `*` | `/budgets` | Budgets (CRUD) |
| `GET` | `/budgets/:id/amounts` | Budget totals |
| `GET` | `/budgets/:id/html` | Printable budget |
| `GET` | `/budgets/seller/:id` | Budgets by seller |
| `*` | `/products-budgets` | Materials in a budget |
| `*` | `/products` | Materials catalog (search and filters) |
| `GET` | `/material-categories` | Material categories |
| `*` | `/customers` | Customers |
| `*` | `/users` | Users |

Swagger UI: `http://localhost:3000/docs`

## Running locally

```bash
cp .env.example .env      # fill in MONGO_URI and JWT settings
npm install
npm run start:dev
```

---

Built by [Silas Santos](https://github.com/silasoli) · [LinkedIn](https://www.linkedin.com/in/silasoli/)
