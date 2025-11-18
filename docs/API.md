# API Documentation

This document provides detailed information about the REST API endpoints available in the Django E-Commerce application.

## Base URL

All API endpoints are prefixed with `/api/`.

```
Base URL: http://127.0.0.1:8000/api/
```

## API Framework

This application uses **Django Ninja**, a modern, fast web framework for building APIs with Django and Python 3.7+ type hints.

### Interactive Documentation

Django Ninja provides auto-generated interactive API documentation:

- **Swagger UI**: http://127.0.0.1:8000/api/docs
- **ReDoc**: http://127.0.0.1:8000/api/redoc

## Authentication

Currently, the API endpoints do not require authentication. For production use, implement authentication using:
- Django Ninja's built-in authentication
- JWT tokens
- API keys
- OAuth2

## Endpoints

### Shop Endpoints

#### Get All Products

Retrieve a list of all products with complete related data.

**Endpoint:**
```
GET /api/Shop/product
```

**Query Parameters:** None

**Response Status Codes:**
- `200 OK` - Success

**Response Body:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Wireless Mouse",
    "description": "Ergonomic wireless mouse with 2.4GHz connection",
    "cost": "15.00",
    "price": "29.99",
    "discounted_price": "24.99",
    "qty": 100,
    "weight": "0.15",
    "width": "6.0",
    "height": "3.5",
    "length": "11.0",
    "vendor": {
      "id": "660e8400-e29b-41d4-a716-446655440001",
      "name": "TechSupply Co.",
      "image": "/media/vendors/techsupply.jpg"
    },
    "merchant": {
      "id": "770e8400-e29b-41d4-a716-446655440002",
      "name": "Electronics Hub"
    },
    "category": {
      "id": "880e8400-e29b-41d4-a716-446655440003",
      "name": "Computer Accessories"
    },
    "label": {
      "id": "990e8400-e29b-41d4-a716-446655440004",
      "name": "Best Seller"
    }
  }
]
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Unique product identifier |
| name | string | Product name |
| description | string | Product description |
| cost | decimal | Base cost of the product |
| price | decimal | Selling price |
| discounted_price | decimal | Discounted price (optional) |
| qty | integer | Available quantity in stock |
| weight | decimal | Product weight (kg) |
| width | decimal | Product width (cm) |
| height | decimal | Product height (cm) |
| length | decimal | Product length (cm) |
| vendor | object | Vendor information |
| vendor.id | UUID | Vendor identifier |
| vendor.name | string | Vendor name |
| vendor.image | string | Vendor image URL |
| merchant | object | Merchant information |
| merchant.id | UUID | Merchant identifier |
| merchant.name | string | Merchant name |
| category | object | Category information |
| category.id | UUID | Category identifier |
| category.name | string | Category name |
| label | object | Label information |
| label.id | UUID | Label identifier |
| label.name | string | Label name |

**Example Request:**
```bash
curl -X GET http://127.0.0.1:8000/api/Shop/product
```

**Example using JavaScript (Fetch API):**
```javascript
fetch('http://127.0.0.1:8000/api/Shop/product')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

**Example using Python (requests):**
```python
import requests

response = requests.get('http://127.0.0.1:8000/api/Shop/product')
products = response.json()
print(products)
```

---

#### Get All Addresses

Retrieve a list of all customer addresses with user and city information.

**Endpoint:**
```
GET /api/Shop/address
```

**Query Parameters:** None

**Response Status Codes:**
- `200 OK` - Success

**Response Body:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440005",
    "work_address": "Home",
    "address1": "123 Main Street",
    "address2": "Apartment 4B",
    "phone": "+1-555-0123",
    "user": {
      "first_name": "John"
    },
    "city": {
      "name": "New York"
    }
  }
]
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Unique address identifier |
| work_address | string | Address type/label (e.g., Home, Office) |
| address1 | string | Primary address line |
| address2 | string | Secondary address line (optional) |
| phone | string | Contact phone number |
| user | object | User information |
| user.first_name | string | User's first name |
| city | object | City information |
| city.name | string | City name |

**Example Request:**
```bash
curl -X GET http://127.0.0.1:8000/api/Shop/address
```

**Example using JavaScript (Fetch API):**
```javascript
fetch('http://127.0.0.1:8000/api/Shop/address')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

**Example using Python (requests):**
```python
import requests

response = requests.get('http://127.0.0.1:8000/api/Shop/address')
addresses = response.json()
print(addresses)
```

---

## Error Handling

### Error Response Format

When an error occurs, the API returns a JSON response with error details:

```json
{
  "detail": "Error message description"
}
```

### Common HTTP Status Codes

| Status Code | Description |
|-------------|-------------|
| 200 OK | Request successful |
| 400 Bad Request | Invalid request parameters |
| 404 Not Found | Resource not found |
| 500 Internal Server Error | Server error |

## Rate Limiting

Currently, there is no rate limiting implemented. For production use, consider implementing rate limiting using:
- Django Ratelimit
- Django REST Framework throttling
- API Gateway rate limiting

## CORS (Cross-Origin Resource Sharing)

To enable CORS for accessing the API from different domains, configure Django CORS headers:

```bash
pip install django-cors-headers
```

Add to `settings.py`:
```python
INSTALLED_APPS = [
    ...
    'corsheaders',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    ...
]

CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "http://127.0.0.1:3000",
]
```

## API Versioning

Currently, the API is not versioned. For future development, consider implementing versioning:

```python
# URL-based versioning
GET /api/v1/Shop/product

# Header-based versioning
GET /api/Shop/product
Accept: application/json; version=1.0
```

## Future Endpoints

Planned endpoints for future development:

### Product Endpoints
- `POST /api/Shop/product` - Create a new product
- `GET /api/Shop/product/{id}` - Get a single product by ID
- `PUT /api/Shop/product/{id}` - Update a product
- `DELETE /api/Shop/product/{id}` - Delete a product
- `GET /api/Shop/product?category={id}` - Filter products by category
- `GET /api/Shop/product?search={query}` - Search products

### Order Endpoints
- `POST /api/Shop/order` - Create a new order
- `GET /api/Shop/order` - Get all orders
- `GET /api/Shop/order/{id}` - Get a single order
- `PUT /api/Shop/order/{id}/status` - Update order status
- `GET /api/Shop/order?user={id}` - Get orders by user

### Address Endpoints
- `POST /api/Shop/address` - Create a new address
- `GET /api/Shop/address/{id}` - Get a single address
- `PUT /api/Shop/address/{id}` - Update an address
- `DELETE /api/Shop/address/{id}` - Delete an address

### Category Endpoints
- `GET /api/Shop/category` - Get all categories
- `GET /api/Shop/category/{id}` - Get a single category
- `GET /api/Shop/category/{id}/products` - Get products in a category

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh authentication token

## Testing the API

### Using cURL

```bash
# Get all products
curl -X GET http://127.0.0.1:8000/api/Shop/product

# Get all addresses
curl -X GET http://127.0.0.1:8000/api/Shop/address

# Pretty print JSON output
curl -X GET http://127.0.0.1:8000/api/Shop/product | python -m json.tool
```

### Using Postman

1. Import the API endpoints into Postman
2. Set the base URL to `http://127.0.0.1:8000`
3. Create requests for each endpoint
4. Save as a collection for easy testing

### Using HTTPie

```bash
# Install HTTPie
pip install httpie

# Get all products
http GET http://127.0.0.1:8000/api/Shop/product

# Get all addresses
http GET http://127.0.0.1:8000/api/Shop/address
```

## Best Practices

When using this API:

1. **Always validate data** on the client side before sending requests
2. **Handle errors gracefully** with appropriate error messages
3. **Use HTTPS** in production environments
4. **Implement authentication** for sensitive operations
5. **Cache responses** when appropriate to reduce server load
6. **Respect rate limits** (when implemented)
7. **Keep API keys secure** (when implemented)
8. **Use appropriate HTTP methods** (GET for reading, POST for creating, etc.)

## Support

For API-related questions or issues:
- Check the interactive documentation at `/api/docs`
- Review the source code in `commerce/controllers.py`
- Open an issue in the repository
- Contact the development team

---

**Last Updated:** 2025-11-18
