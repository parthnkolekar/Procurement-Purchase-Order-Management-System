# ProcureFlow: Procurement & Purchase Order Management System

ProcureFlow is a full-stack web application for managing the procurement cycle: suppliers and products, purchase requisitions, supplier quotations and purchase orders, with a dashboard that summarises what is open. It was built as an academic project with **Angular**, **Spring Boot** and **MySQL**.

## Features

- **Dashboard:** open requisitions, quotations awaiting review, open purchase orders and their total value, plus supplier and product counts.
- **Suppliers and Products:** create, search, edit, and deactivate or delete.
- **Requisitions:** raise a request for a product, edit it, and update its business status.
- **Quotations:** capture supplier offers against a requisition and compare amount and delivery days.
- **Purchase Orders:** create orders from a supplier and requisition, and update expected delivery date and status.
- **Validation:** unique business keys, positive amounts and quantities, and a clear error when a delete would break a reference.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Angular 20 (standalone components), Bootstrap 5, Chart.js, RxJS |
| Backend | Spring Boot 3.5, Spring Web, Spring Data JPA, Bean Validation |
| Database | MySQL 8+ |
| Language and build | Java 21, Maven, Node.js and npm |

## Project structure

```
Procurement-Purchase-Order-Management-System/
├── backend/                     Spring Boot REST API
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/procureflow/
│       │   ├── ProcurementApplication.java
│       │   ├── controller/      REST controller and exception handler
│       │   ├── dto/             Request DTOs
│       │   ├── entity/          Supplier, Product, PurchaseRequisition, Quotation, PurchaseOrder
│       │   ├── repository/      Spring Data JPA repositories
│       │   └── service/         Business rules and dashboard logic
│       └── resources/
│           ├── application.properties
│           └── schema-reference.sql
├── frontend/                    Angular single-page app
│   ├── src/app/                 Component, models and API service
│   ├── proxy.conf.json          Dev proxy: /api -> http://localhost:8080
│   └── package.json
├── docs/                        ER diagram, test cases, Postman API docs
└── postman/                     Postman collection and environment
```

## Prerequisites

- Java 21 or later
- Maven 3.9 or later
- Node.js 20.19 or later (or 22.12 or later) and npm
- MySQL 8 or later

## Getting started

### 1. Create the database

```sql
CREATE DATABASE procurement_db;
```

Tables are created and updated automatically on startup (`spring.jpa.hibernate.ddl-auto=update`). `backend/src/main/resources/schema-reference.sql` documents the schema.

### 2. Configure the database connection

Edit `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/procurement_db
spring.datasource.username=<your-mysql-username>
spring.datasource.password=<your-mysql-password>
```

> **Do not commit real credentials.** The file currently contains a placeholder local password. Replace it with your own, and keep it out of version control (or use environment variables such as `SPRING_DATASOURCE_PASSWORD`).

### 3. Run the backend

From the terminal:

```bash
cd backend
mvn spring-boot:run
```

Or open `backend` as a Maven project in IntelliJ IDEA and run `ProcurementApplication.java`.

The API is served at `http://localhost:8080/api`.

### 4. Run the frontend

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:4200`. The dev server proxies `/api` requests to the backend on port 8080.

> If you received this project as a zip, `frontend/node_modules` is not included to keep the archive small. `npm install` restores it exactly from `package-lock.json`.

## API reference

Base URL: `http://localhost:8080/api`

| Resource | Endpoints |
|---|---|
| `/suppliers` | `GET /`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| `/products` | `GET /`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| `/requisitions` | `GET /`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| `/quotations` | `GET /`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| `/purchase-orders` | `GET /`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| `/dashboard` | `GET` only |

`POST` returns `201 Created`, `DELETE` returns `204 No Content`, and validation or integrity errors return `400` with a message.

### Example requests

Create a supplier:

```http
POST http://localhost:8080/api/suppliers
Content-Type: application/json

{
  "supplierCode": "SUP-1001",
  "companyName": "Apex Industrial Supplies",
  "contactPerson": "Riya Sharma",
  "email": "sales@apex.example",
  "phone": "9876543210",
  "address": "Peenya Industrial Area",
  "city": "Bengaluru",
  "status": "ACTIVE"
}
```

Create a product:

```json
{
  "sku": "PRD-1001",
  "productName": "Industrial Motor",
  "description": "3-phase motor, 2 HP",
  "unit": "Nos",
  "standardPrice": 12500,
  "active": true
}
```

Create a requisition (one product per requisition):

```json
{
  "requestNumber": "REQ-1001",
  "requestDate": "2026-12-06",
  "department": "Maintenance",
  "requestedBy": "Aarav Rao",
  "requiredDate": "2026-12-20",
  "status": "SUBMITTED",
  "remarks": "Replacement motor",
  "productId": 1,
  "quantity": 2,
  "estimatedPrice": 12500
}
```

A ready-made Postman collection is in `postman/collections` and `docs/`.

## Data model

Five persistent entities:

```mermaid
erDiagram
    SUPPLIER ||--o{ QUOTATION : submits
    SUPPLIER ||--o{ PURCHASE_ORDER : receives
    PRODUCT ||--o{ PURCHASE_REQUISITION : requested_in
    PURCHASE_REQUISITION ||--o{ QUOTATION : receives
    PURCHASE_REQUISITION ||--o{ PURCHASE_ORDER : converted_to
```

Full column-level detail is in [`docs/ER-diagram.md`](docs/ER-diagram.md).

## Business rules

- Supplier codes, SKUs, request numbers, quotation numbers and PO numbers must be unique.
- A supplier cannot be deleted while quotations or purchase orders reference it.
- Amounts and quantities must be positive.
- A requisition holds one product per record, which keeps the model to five entities.
- Approval is represented by a status field only. There is no login or security module.
- Payments, stock accounting and ERP integration are out of scope.

## Testing

Manual test cases (TC-01 to TC-10) are listed in [`docs/TEST-CASES.md`](docs/TEST-CASES.md). They cover creating records, duplicate and negative-value rejection, update persistence, and referential-integrity deletes. Run them against a live backend and record the actual results.

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Backend fails with `Access denied for user` | Wrong MySQL username or password in `application.properties`. |
| Backend fails with `Unknown database 'procurement_db'` | Create the database first (step 1). |
| Frontend shows network errors | The backend is not running on port 8080, or you started Angular without `npm start` (which applies the proxy). |
| `npm install` or `ng` errors about Node version | Use Node.js 20.19 or later, or 22.12 or later. |
| Browser blocks API calls | CORS allows `http://localhost:4200` only. Run the frontend on that port. |

## License

Academic project. Add a licence here if you plan to publish or share it.
