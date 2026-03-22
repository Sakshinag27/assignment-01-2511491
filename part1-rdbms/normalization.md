## Anomaly Analysis

### 1. Insert Anomaly
Columns involved: product_id, product_name, category, unit_price, order_id

In the current table, product information is dependent on order_id.
This means we cannot insert a new product without creating an order.

Example:
It is not possible to insert a new product (e.g., “Webcam”) independently unless the corresponding order_id and customer details are also provided, since product information is stored together with order data.


### 2. Update Anomaly
Columns involved: customer_id, customer_name, customer_email, city

Customer details are repeated across multiple rows.

Example:
Customer records such as “Priya Sharma” or “Kavya Rao” appear in multiple rows. If the customer’s email is updated in one row but not in others, it can result in data inconsistency across the database.


### 3. Delete Anomaly
Columns involved: product_id, Product_name, category

Deleting a row can remove important product information.

Example:
If a product such as “Webcam” appears only once in the table, deleting that row will also remove the associated order_id, leading to a complete loss of information related to that product.


## Normalization Justification

At first, keeping all the data in one table might feel easier and more convenient. But in reality, it creates a lot of problems when managing the data. In the given dataset (orders_flat.csv), we can clearly see different types of anomalies that show why normalization is important.
For example, customer details like customer_name, customer_email, and city are repeated again and again in multiple rows. If a customer’s email changes, we have to update it everywhere it appears. If we miss even one row, the data becomes inconsistent. The same issue happens with product details like product_name and unit_price, which are also repeated across different orders, leading to unnecessary duplication.
There are also issues when adding new data. We cannot simply add a new product or a new sales representative unless there is an order linked to it, because everything depends on order_id. This makes the database less flexible. Similarly, deleting data can also cause problems. If we delete an order that is the only record for a particular product or sales representative, we end up losing all the related information as well.
To avoid these problems, the data should be divided into separate tables such as customers, products, sales_reps, orders, and order_items. This way, each type of data is stored only once, making the database cleaner and easier to manage.
So, normalization is not just an extra step, it is actually necessary to keep the data accurate, organized, and reliable in the long run.