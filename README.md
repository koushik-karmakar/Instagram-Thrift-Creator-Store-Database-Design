# Instagram-Thrift-Creator-Store-Database-Design
Instagram Thrift Creator Store — Database Design
A database design project for a small Instagram-based thrift and handmade product store.

ER Diagram
![Project Diagram](https://res.cloudinary.com/db7qmdfr2/image/upload/v1775477037/diagram-export-4-6-2026-5_21_00-PM_kul4ht.png)

Overview
This project models the database for a creator-run store that sells thrifted and handmade items through Instagram DMs and WhatsApp. The goal is to manage products, inventory, orders, payments, and shipping in a clean and normalized way.

Entities
EntityPurposeusersInstagram account info of customerscustomerExtended profile with addressproductAll products (thrifted or handmade)thrifted_productCondition and source details for thrift itemshandmade_productMaterials and restock info for handmade itemsinventoryStock quantity per productorderA customer's placed orderorderitemJunction table — products inside an orderpaymentPayment status and method per ordershippingCourier, tracking, and delivery status per order

Key Design Decisions

Two product types — thrifted_product and handmade_product are separate subtables linked to product via FK, keeping the design normalized.
OrderItem junction table — handles the many-to-many relationship between orders and products.
Separate Payment and Shipping — each tracks its own status independently from order_status.


Tech Stack

This is a database design task only. No SQL queries, backend, or frontend are included.


Designed using Eraser.io
