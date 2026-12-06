# Products API

## Overview

The Products API provides access to the product collection exposed by the application.

## Get All Products

**Endpoint:** `GET /api/products`

Returns a JSON list of products.

### Product Fields

| Field | Description |
|---|---|
| `id` | Product identifier |
| `name` | Product name |
| `description` | Product description |
| `price` | Product price |
| `currency` | Currency used for the price |
| `stock` | Available stock quantity |

### Example Response

```json
[
  {
    "id": 1,
    "name": "Example product",
    "description": "Example product description",
    "price": 25.00,
    "currency": "USD",
    "stock": 10
  }
]
