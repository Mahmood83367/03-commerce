# Django E-Commerce Application

A full-featured e-commerce web application built with Django and Django Ninja, providing both a traditional web interface and modern REST API endpoints for managing products, orders, vendors, and customer addresses.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Models Overview](#models-overview)
- [Admin Interface](#admin-interface)
- [Development](#development)
- [Contributing](#contributing)

## Features

- **Product Management**: Complete product catalog with pricing, inventory tracking, and specifications
- **Multi-Vendor Support**: Support for multiple vendors and merchants
- **Category System**: Hierarchical product categorization with parent-child relationships
- **Order Management**: Full order processing with status tracking (NEW, PROCESSING, SHIPPED, COMPLETED, REFUNDED)
- **Address Management**: Customer shipping address management with city support
- **REST API**: Modern, fast API endpoints using Django Ninja
- **Admin Interface**: Comprehensive Django admin panel for all models
- **Image Processing**: Automatic image resizing for product and vendor images
- **Responsive UI**: Bootstrap-based responsive design

## Tech Stack

### Backend
- **Django 3.2.3** - Python web framework
- **Django Ninja** - Modern REST API framework (faster alternative to Django REST Framework)
- **Pillow (PIL)** - Image processing and manipulation
- **SQLite3** - Database (development)

### Frontend
- **HTML/CSS/JavaScript** - Core web technologies
- **Bootstrap** - CSS framework for responsive design
- **jQuery 3.2.1** - JavaScript library
- **Font Awesome 4.7.0** - Icon library
- **Select2** - Advanced select/dropdown components

## Project Structure

```
03-commerce/
├── manage.py                 # Django management CLI
├── config/                   # Project configuration
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL routing
│   ├── wsgi.py              # WSGI application
│   └── asgi.py              # ASGI application
├── account/                  # User account management app
│   ├── models.py
│   ├── views.py
│   ├── admin.py
│   └── migrations/
├── commerce/                 # Main e-commerce app
│   ├── models.py            # Core data models
│   ├── controllers.py       # API endpoints
│   ├── admin.py             # Admin configuration
│   └── migrations/          # Database migrations
├── templates/               # HTML templates
│   └── home.html            # Main product listing page
├── static/                  # Static assets
│   ├── css/                 # Stylesheets
│   ├── js/                  # JavaScript files
│   ├── fonts/               # Custom fonts
│   └── images/              # Image assets
├── db.sqlite3              # SQLite database
└── README.md               # This file
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd 03-commerce
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install django==3.2.3
   pip install django-ninja
   pip install Pillow
   ```

4. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser (for admin access)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Collect static files** (optional for production)
   ```bash
   python manage.py collectstatic
   ```

## Running the Application

### Development Server

Start the Django development server:

```bash
python manage.py runserver
```

The application will be available at:
- Main site: http://127.0.0.1:8000/
- Admin panel: http://127.0.0.1:8000/admin/
- API docs: http://127.0.0.1:8000/api/docs

### Running Tests

```bash
python manage.py test
```

## API Documentation

All API endpoints are built using Django Ninja and are prefixed with `/api/`.

### Endpoints

#### Get All Products

Retrieve a list of all products with related vendor, merchant, category, and label information.

**Request:**
```http
GET /api/Shop/product
```

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Product Name",
    "description": "Product description",
    "cost": "100.00",
    "price": "150.00",
    "discounted_price": "120.00",
    "qty": 50,
    "weight": "1.5",
    "width": "10.0",
    "height": "5.0",
    "length": "15.0",
    "vendor": {
      "id": "uuid",
      "name": "Vendor Name",
      "image": "/path/to/image.jpg"
    },
    "merchant": {
      "id": "uuid",
      "name": "Merchant Name"
    },
    "category": {
      "id": "uuid",
      "name": "Category Name"
    },
    "label": {
      "id": "uuid",
      "name": "Label Name"
    }
  }
]
```

#### Get All Addresses

Retrieve a list of all customer addresses with user and city information.

**Request:**
```http
GET /api/Shop/address
```

**Response:**
```json
[
  {
    "id": "uuid",
    "work_address": "Office",
    "address1": "123 Main St",
    "address2": "Apt 4B",
    "phone": "+1234567890",
    "user": {
      "first_name": "John"
    },
    "city": {
      "name": "New York"
    }
  }
]
```

### API Documentation UI

Django Ninja provides interactive API documentation:
- Swagger UI: http://127.0.0.1:8000/api/docs
- ReDoc: http://127.0.0.1:8000/api/redoc

## Models Overview

### Core Models

#### Product
Manages product information including pricing, inventory, and specifications.

**Fields:**
- `name` - Product name
- `description` - Product description
- `cost` - Base cost
- `price` - Selling price
- `discounted_price` - Discounted price (optional)
- `qty` - Available quantity
- `weight`, `width`, `height`, `length` - Product dimensions
- `vendor` - Foreign key to Vendor
- `merchant` - Foreign key to Merchant
- `category` - Foreign key to Category
- `label` - Foreign key to Label

#### Order
Manages customer orders with status tracking.

**Fields:**
- `user` - Foreign key to User
- `address` - Foreign key to Address
- `items` - ManyToMany relationship with Item
- `total` - Order total
- `status` - Foreign key to OrderStatus
- `ref_code` - Reference code
- `note` - Order notes
- `ordered` - Boolean flag

**Properties:**
- `order_total` - Calculated total from all items

#### Address
Manages customer shipping addresses.

**Fields:**
- `user` - Foreign key to User
- `work_address` - Address type/label
- `address1` - Primary address line
- `address2` - Secondary address line
- `city` - Foreign key to City
- `phone` - Contact phone number

#### Item
Represents individual items in an order.

**Fields:**
- `user` - Foreign key to User
- `product` - Foreign key to Product
- `item_qty` - Quantity of this item
- `ordered` - Boolean flag

### Supporting Models

- **OrderStatus** - Order state management (NEW, PROCESSING, SHIPPED, COMPLETED, REFUNDED)
- **Category** - Product categories with parent-child hierarchy
- **Merchant** - Merchant/vendor business information
- **Vendor** - Product suppliers with image support
- **Label** - Product labels/tags
- **ProductImage** - Product images (auto-resized to 500x500)
- **City** - City reference data

### Base Entity

All models inherit from `Entity`, which provides:
- `id` - UUID primary key
- `created` - Timestamp of creation
- `updated` - Timestamp of last update

## Admin Interface

Access the Django admin interface at `/admin/` to manage:
- Products, vendors, and merchants
- Orders and order status
- Categories and labels
- Customer addresses and cities
- User accounts

## Development

### Database Migrations

After modifying models, create and apply migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

### Adding New API Endpoints

API endpoints are defined in `commerce/controllers.py` using Django Ninja decorators:

```python
@api.get("/Shop/endpoint")
def my_endpoint(request):
    # Your logic here
    return {"data": "value"}
```

### Code Style

- Follow PEP 8 guidelines for Python code
- Use meaningful variable and function names
- Add docstrings to functions and classes
- Keep functions focused and single-purpose

### Security Considerations

⚠️ **Important**: Before deploying to production:

1. Move `SECRET_KEY` to environment variable
2. Set `DEBUG = False`
3. Configure `ALLOWED_HOSTS`
4. Use a production database (PostgreSQL/MySQL)
5. Enable HTTPS
6. Configure CORS if API is accessed from different origins
7. Implement proper authentication and authorization

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

### Commit Message Guidelines

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit first line to 72 characters
- Reference issues and pull requests when relevant

## License

This project is part of the GIZ training program.

## Support

For questions or issues, please open an issue in the repository or contact the development team.

---

**Happy Coding!** 🚀
