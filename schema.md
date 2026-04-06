## Eraser Diagram Code
```
users (From Instagram) [icon: user] {
  id serial pk
  username varchar(50) unique not null
  email varchar(50) unique not null
  phone char(20)
  dob date
  password varchar(256)
  bio text
  pofile_picture text
}

customer [icon: azure-my-customers] {
  id serial pk
  address text
  customer_id int fk
}

product [icon: gcp-producer-portal] {
  id serial pk
  name varchar(50) unique not null
  description text
  product_type enum [thrifted, handmade]
  price decimal(10,2) not null
  category varchar(20) not null
  size varchar(20)
  weight decimal(10,2)
  color varchar(30)
}

thrifted_product {
  id serial pk
  product_id int fk
  condition enum [new, good, fair, poor]
  sourced_from varchar(100)
}

handmade_product {
  id serial pk
  product_id int fk
  materials_used text
  restock_possible boolean
}

inventory [icon: gcp-os-inventory-management] {
  id serial pk
  product_qty int
  product_id int fk
}

order [icon: d365-intelligent-order-management] {
  id serial pk
  customer_id int fk
  total_amount decimal(10,2)
  order_date date
  order_status enum [pending, processing, shipped, cancelled]
}

orderitem [icon: d365-intelligent-order-management] {
  id serial pk
  order_id int fk
  product_id int fk
  quantity int
  unit_price decimal(10,2)
}

payment [icon: payment] {
  id serial pk
  order_id int fk
  paid_amount decimal(10,2)
  payment_method enum [razorpay, stripe, cod]
  payment_date date
  payment_status enum [pending, paid, failed, refunded]
}

shipping [icon: ship] {
  id serial pk
  order_id int fk
  courier_id int fk (not show here)
  tracking_number varchar(20) unique
  shipped_date date
  delivery_status enum [not_shipped, shipped, out_for_delivery, delivered, failed_delivery, returned]
}

users (From Instagram).id - customer.customer_id
customer.id < order.customer_id
order.id < orderitem.order_id
product.id < orderitem.product_id
product.id - inventory.product_id
product.id - thrifted_product.product_id
product.id - handmade_product.product_id
order.id - payment.order_id
order.id - shipping.order_id
```
