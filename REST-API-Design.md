# REST API Design — Online Store

## Step 1: Conceptual Setup

### 1.1 Resource Identification

| # | Resource   | Description                        |
|---|------------|------------------------------------|
| 1 | `products` | Items available for purchase       |
| 2 | `orders`   | Purchase transactions by users     |
| 3 | `users`    | Registered customer accounts       |
| 4 | `reviews`  | Product ratings left by users      |
| 5 | `categories` | Product groupings/classifications |

### 1.2 Base URI & Versioning

```
https://api.onlinestore.com/v1
```

- `v1` ensures **backward compatibility** — future breaking changes go to `v2`
- All endpoints are prefixed with this base URI

---

## Step 2: Read Operations (GET)

### 2.1 Retrieve Collection
```
GET /v1/products
```
- Returns an array of all products
- Response: `200 OK`

### 2.2 Retrieve Single Resource (Path Parameter)
```
GET /v1/products/:id
GET /v1/products/101
```
- Returns one product by its unique ID
- Response: `200 OK` | `404 Not Found`

### 2.3 Filtering, Sorting & Pagination (Query Parameters)
```
GET /v1/products?category=electronics&sort=price_asc&limit=10&page=1
```

| Query Param | Purpose              | Example             |
|-------------|----------------------|---------------------|
| `category`  | Filter by category   | `category=electronics` |
| `sort`      | Sort results         | `sort=price_asc`    |
| `limit`     | Items per page       | `limit=10`          |
| `page`      | Pagination           | `page=2`            |

---

## Step 3: Write Operations (POST, DELETE)

### 3.1 Create Resource (POST)
```
POST /v1/orders
Content-Type: application/json
```
Request body:
```json
{
  "userId": 5,
  "items": [
    { "productId": 101, "quantity": 2 },
    { "productId": 204, "quantity": 1 }
  ],
  "paymentMethod": "credit_card"
}
```
- Response: `201 Created`

### 3.2 Remove Resource (DELETE)
```
DELETE /v1/orders/:id
DELETE /v1/orders/88
```
- Response: `200 OK` or `204 No Content` | `404 Not Found`

---

## Step 4: Nested Resources

### 4.1 All Orders Belonging to a User
```
GET /v1/users/:userId/orders
GET /v1/users/5/orders
```
- Fetches orders scoped to user ID 5
- Response: `200 OK` | `404 Not Found`

### 4.2 Reviews for a Product
```
GET /v1/products/:productId/reviews
GET /v1/products/101/reviews
```
- Fetches all reviews linked to product ID 101
- Response: `200 OK` | `404 Not Found`

---

## Step 5: HTTP Status Codes

| Scenario                                      | Status Code             |
|-----------------------------------------------|-------------------------|
| Resource fetched successfully                 | `200 OK`                |
| New resource created successfully             | `201 Created`           |
| Request accepted, no content to return        | `204 No Content`        |
| Invalid request / bad input from client       | `400 Bad Request`       |
| User not authenticated (not logged in)        | `401 Unauthorized`      |
| User authenticated but lacks permission       | `403 Forbidden`         |
| Resource not found                            | `404 Not Found`         |
| Server encountered an unexpected error        | `500 Internal Server Error` |

---

## Full Endpoint Summary

| Method   | Endpoint                            | Description                    |
|----------|-------------------------------------|--------------------------------|
| GET      | /v1/products                        | List all products               |
| GET      | /v1/products/:id                    | Get product by ID               |
| GET      | /v1/products?category=&sort=&limit= | Filter / sort / paginate        |
| POST     | /v1/orders                          | Create a new order              |
| DELETE   | /v1/orders/:id                      | Delete an order                 |
| GET      | /v1/users/:userId/orders            | Get all orders for a user       |
| GET      | /v1/products/:productId/reviews     | Get all reviews for a product   |
