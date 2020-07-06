# Database Schema
## `vendors`
column name|data type|details
:---|:---|:---
id|string|not null, primary key
business_name|string|not null, indexed, unique
email|string|not null, unique
phone number|integer|not null
street_address|string|not null
zip_code|integer|not null
state|string|not null
order_ids|string|
category_ids|string|
item_ids|string|
created_at|datetime|not null
updated_at|datetime|not null
* index on `business_name, unique: true`
* `order_ids` references `orders`
* `category_ids` references `categories`
* `item_ids` references `items`

## `customers`
column name|data type|details
:---|:---|:---
id|string|not null, primary key
user_name|string|not null
email|string|not null, unique
phone number|integer|not null
street_address|string|not null
zip_code|integer|not null, indexed
state|string|not null
payment|string|
order_id|string|
bookmark|string|
created_at|datetime|not null
updated_at|datetime|not null
* `order_id` references `orders`
* `bookmark` references `vendors`

## `categories`
column name|data type|details
:---|:---|:---
id|string|not null, primary key
business_id|string|not null
category_name|string|not null
item_ids|string|
created_at|datetime|not null
updated_at|datetime|not null
* `business_id` references `business`
* `item_ids` references `items`

## `items`
column name|data type|details
:---|:---|:---
id|string|not null, primary key
business_id|string|not null
item_name|string|not null
price|integer|not null
picture|string|
category|string|
description|string|
stocks|integer|
created_at|datetime|not null
updated_at|datetime|not null
* `business_id` references `business`

## `orders`
column name|data type|details
:---|:---|:---
id|string|not null, primary key
buesiness_id|string|not null
customer_id|string|not null
item_ids|string|not null
total|integer|not null
status|string|not null
created_at|datetime|not null
updated_at|datetime|not null
* `business_id` references `business`
* `customer_id` references `customers`
* `item_ids` references `items`