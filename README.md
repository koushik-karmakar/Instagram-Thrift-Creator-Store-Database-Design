# Instagram Thrift Creator Store — Database Design

> Database design project for a small Instagram-based thrift and handmade product store.

---

## ER Diagram

![ER Diagram](https://res.cloudinary.com/db7qmdfr2/image/upload/v1775477037/diagram-export-4-6-2026-5_21_00-PM_kul4ht.png)

---

## What This Models

A creator-run store that sells **thrifted** and **handmade** items via Instagram DMs and WhatsApp. The database handles products, inventory, orders, payments, and shipping.

---

## Entities

- **users** — Instagram account info
- **customer** — extended profile with delivery address
- **product** — all products with type, price, size, color
- **thrifted_product** — condition and source (linked to product)
- **handmade_product** — materials and restock info (linked to product)
- **inventory** — stock quantity per product
- **order** — a placed order by a customer
- **orderitem** — junction table linking orders and products
- **payment** — payment method and status per order
- **shipping** — courier, tracking number, and delivery status

---

## Key Design Decisions

- Thrifted and handmade products use **separate subtables** for clean separation of concerns
- **OrderItem** handles the many-to-many relationship between orders and products
- **Payment** and **Shipping** are separate entities, each with their own independent status

---

## Status Values

**order_status** — `pending` · `processing` · `shipped` · `cancelled`

**payment_status** — `pending` · `paid` · `failed` · `refunded`

**delivery_status** — `not_shipped` · `shipped` · `out_for_delivery` · `delivered` · `failed_delivery` · `returned`

---

## Tool Used

Designed using [Eraser.io](https://eraser.io) — no SQL, backend, or frontend included.
