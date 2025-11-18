# Development Guide

This guide provides detailed information for developers working on the Django E-Commerce application.

## Table of Contents

- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Database Management](#database-management)
- [Working with Models](#working-with-models)
- [Creating API Endpoints](#creating-api-endpoints)
- [Frontend Development](#frontend-development)
- [Testing](#testing)
- [Code Style Guide](#code-style-guide)
- [Debugging](#debugging)
- [Common Tasks](#common-tasks)

## Getting Started

### Development Environment Setup

1. **Install Python 3.8+**
   ```bash
   python --version  # Should be 3.8 or higher
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # or
   venv\Scripts\activate  # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install django==3.2.3
   pip install django-ninja
   pip install Pillow
   ```

4. **Set up the database**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

5. **Run the development server**
   ```bash
   python manage.py runserver
   ```

### IDE Setup

#### VS Code
Recommended extensions:
- Python
- Django
- Pylance
- SQLite Viewer

Recommended settings (`.vscode/settings.json`):
```json
{
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": true,
  "python.formatting.provider": "black",
  "editor.formatOnSave": true,
  "[python]": {
    "editor.defaultFormatter": "ms-python.python"
  }
}
```

#### PyCharm
- Enable Django support in settings
- Configure Python interpreter to use virtual environment
- Set Django project root

## Project Structure

```
03-commerce/
├── config/                   # Project configuration
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL configuration
│   ├── wsgi.py              # WSGI entry point
│   └── asgi.py              # ASGI entry point
├── account/                  # Account management app
│   ├── models.py
│   ├── views.py
│   ├── admin.py
│   └── migrations/
├── commerce/                 # Main e-commerce app
│   ├── models.py            # Data models
│   ├── controllers.py       # API endpoints
│   ├── admin.py             # Admin configuration
│   ├── migrations/          # Database migrations
│   └── tests.py             # Unit tests
├── templates/               # HTML templates
│   └── home.html
├── static/                  # Static files
│   ├── css/
│   ├── js/
│   ├── fonts/
│   └── images/
├── docs/                    # Documentation
│   ├── API.md
│   └── DEVELOPMENT.md
├── db.sqlite3              # SQLite database
├── manage.py               # Django CLI
└── README.md
```

## Development Workflow

### Creating a New Feature

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Update models if needed
   - Create/update views or API endpoints
   - Add tests
   - Update documentation

3. **Test your changes**
   ```bash
   python manage.py test
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add feature: description"
   ```

5. **Push and create pull request**
   ```bash
   git push origin feature/your-feature-name
   ```

### Git Workflow

We follow a simplified Git Flow:
- `main` - Production-ready code
- `develop` - Development branch
- `feature/*` - Feature branches
- `bugfix/*` - Bug fix branches
- `hotfix/*` - Urgent fixes for production

## Database Management

### Migrations

#### Creating Migrations
After modifying models:
```bash
python manage.py makemigrations
```

#### Applying Migrations
```bash
python manage.py migrate
```

#### Viewing Migration SQL
```bash
python manage.py sqlmigrate commerce 0001
```

#### Checking Migration Status
```bash
python manage.py showmigrations
```

#### Rolling Back Migrations
```bash
python manage.py migrate commerce 0002  # Migrate to specific migration
```

### Database Shell

Access the Django database shell:
```bash
python manage.py dbshell
```

### Django Shell

Access the Django Python shell:
```bash
python manage.py shell
```

Example usage:
```python
from commerce.models import Product, Vendor, Category

# Query all products
products = Product.objects.all()

# Create a new product
vendor = Vendor.objects.first()
category = Category.objects.first()
product = Product.objects.create(
    name="New Product",
    description="Description",
    price=99.99,
    vendor=vendor,
    category=category
)

# Update a product
product.price = 89.99
product.save()

# Delete a product
product.delete()
```

## Working with Models

### Model Best Practices

1. **Always inherit from Entity base class** for UUID and timestamp support:
   ```python
   class MyModel(Entity):
       name = models.CharField(max_length=255)
   ```

2. **Use descriptive field names**:
   ```python
   # Good
   discounted_price = models.DecimalField(max_digits=10, decimal_places=2)

   # Avoid
   dp = models.DecimalField(max_digits=10, decimal_places=2)
   ```

3. **Add string representation**:
   ```python
   def __str__(self):
       return self.name
   ```

4. **Use related_name for relationships**:
   ```python
   vendor = models.ForeignKey(Vendor, on_delete=models.CASCADE, related_name='products')
   ```

### Creating a New Model

1. **Define the model in `models.py`**:
   ```python
   class Review(Entity):
       product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name='reviews')
       user = models.ForeignKey(User, on_delete=models.CASCADE)
       rating = models.IntegerField(choices=[(1,1), (2,2), (3,3), (4,4), (5,5)])
       comment = models.TextField()

       def __str__(self):
           return f"{self.user.username} - {self.product.name}"
   ```

2. **Register in admin.py**:
   ```python
   from django.contrib import admin
   from .models import Review

   admin.site.register(Review)
   ```

3. **Create and apply migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

## Creating API Endpoints

### Django Ninja Basics

API endpoints are defined in `commerce/controllers.py` using Django Ninja decorators.

### Simple GET Endpoint

```python
@api.get("/Shop/categories")
def get_categories(request):
    categories = Category.objects.all()
    result = []
    for category in categories:
        result.append({
            'id': str(category.id),
            'name': category.name,
            'parent': {
                'id': str(category.parent.id) if category.parent else None,
                'name': category.parent.name if category.parent else None
            }
        })
    return result
```

### POST Endpoint with Schema

```python
from ninja import Schema

class ProductSchema(Schema):
    name: str
    description: str
    price: float
    vendor_id: str

@api.post("/Shop/product")
def create_product(request, payload: ProductSchema):
    vendor = Vendor.objects.get(id=payload.vendor_id)
    product = Product.objects.create(
        name=payload.name,
        description=payload.description,
        price=payload.price,
        vendor=vendor
    )
    return {"id": str(product.id), "name": product.name}
```

### Path Parameters

```python
@api.get("/Shop/product/{product_id}")
def get_product(request, product_id: str):
    try:
        product = Product.objects.get(id=product_id)
        return {
            'id': str(product.id),
            'name': product.name,
            'price': str(product.price)
        }
    except Product.DoesNotExist:
        return {"error": "Product not found"}, 404
```

### Query Parameters

```python
@api.get("/Shop/products/search")
def search_products(request, q: str = None, category: str = None):
    products = Product.objects.all()

    if q:
        products = products.filter(name__icontains=q)

    if category:
        products = products.filter(category_id=category)

    return [{"id": str(p.id), "name": p.name} for p in products]
```

## Frontend Development

### Template Structure

Templates are located in the `templates/` directory.

Example template (`templates/products.html`):
```html
{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>Products</title>
    <link rel="stylesheet" href="{% static 'css/main.css' %}">
</head>
<body>
    <div class="container">
        <h1>Products</h1>
        {% for product in products %}
            <div class="product">
                <h2>{{ product.name }}</h2>
                <p>{{ product.description }}</p>
                <p>Price: ${{ product.price }}</p>
            </div>
        {% endfor %}
    </div>
    <script src="{% static 'js/main.js' %}"></script>
</body>
</html>
```

### Static Files

- CSS files: `static/css/`
- JavaScript files: `static/js/`
- Images: `static/images/`
- Fonts: `static/fonts/`

Collecting static files:
```bash
python manage.py collectstatic
```

## Testing

### Writing Tests

Create tests in `commerce/tests.py`:

```python
from django.test import TestCase
from .models import Product, Vendor

class ProductModelTest(TestCase):
    def setUp(self):
        self.vendor = Vendor.objects.create(name="Test Vendor")

    def test_create_product(self):
        product = Product.objects.create(
            name="Test Product",
            price=99.99,
            vendor=self.vendor
        )
        self.assertEqual(product.name, "Test Product")
        self.assertEqual(product.price, 99.99)
```

### Running Tests

```bash
# Run all tests
python manage.py test

# Run tests for specific app
python manage.py test commerce

# Run specific test class
python manage.py test commerce.tests.ProductModelTest

# Run with verbosity
python manage.py test --verbosity=2
```

## Code Style Guide

### Python Style (PEP 8)

- Use 4 spaces for indentation
- Maximum line length: 79 characters
- Use snake_case for functions and variables
- Use PascalCase for classes
- Add docstrings to functions and classes

Example:
```python
def calculate_total_price(items: list) -> float:
    """
    Calculate the total price for a list of items.

    Args:
        items: List of Item objects

    Returns:
        Total price as a float
    """
    total = sum(item.product.price * item.item_qty for item in items)
    return float(total)
```

### Django Best Practices

1. **Keep views/controllers thin** - Business logic in models or services
2. **Use QuerySet methods** - Avoid loops when possible
3. **Use select_related/prefetch_related** - Optimize database queries
4. **Validate data** - Use model validation and forms
5. **Handle exceptions** - Always catch specific exceptions

## Debugging

### Django Debug Toolbar

Install for detailed debugging information:
```bash
pip install django-debug-toolbar
```

Add to `settings.py`:
```python
INSTALLED_APPS = [
    ...
    'debug_toolbar',
]

MIDDLEWARE = [
    'debug_toolbar.middleware.DebugToolbarMiddleware',
    ...
]

INTERNAL_IPS = ['127.0.0.1']
```

### Logging

Configure logging in `settings.py`:
```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['console'],
            'level': 'INFO',
        },
    },
}
```

Use in code:
```python
import logging
logger = logging.getLogger(__name__)

logger.debug('Debug message')
logger.info('Info message')
logger.error('Error message')
```

## Common Tasks

### Create a Superuser
```bash
python manage.py createsuperuser
```

### Change Password
```bash
python manage.py changepassword username
```

### Clear Database
```bash
python manage.py flush
```

### Load Fixture Data
```bash
python manage.py loaddata fixture.json
```

### Dump Database to JSON
```bash
python manage.py dumpdata > backup.json
python manage.py dumpdata commerce.Product > products.json
```

### Check for Issues
```bash
python manage.py check
```

### Create Requirements File
```bash
pip freeze > requirements.txt
```

### Install from Requirements
```bash
pip install -r requirements.txt
```

## Performance Optimization

### Database Query Optimization

1. **Use select_related for foreign keys**:
   ```python
   products = Product.objects.select_related('vendor', 'category').all()
   ```

2. **Use prefetch_related for many-to-many**:
   ```python
   orders = Order.objects.prefetch_related('items').all()
   ```

3. **Use only() to limit fields**:
   ```python
   products = Product.objects.only('id', 'name', 'price')
   ```

4. **Use values() for dictionaries**:
   ```python
   products = Product.objects.values('id', 'name', 'price')
   ```

### Caching

Implement caching for frequently accessed data:
```python
from django.core.cache import cache

def get_product(product_id):
    cache_key = f'product_{product_id}'
    product = cache.get(cache_key)

    if not product:
        product = Product.objects.get(id=product_id)
        cache.set(cache_key, product, 300)  # Cache for 5 minutes

    return product
```

## Security Checklist

Before deploying to production:

- [ ] Set `DEBUG = False`
- [ ] Use environment variables for `SECRET_KEY`
- [ ] Configure `ALLOWED_HOSTS`
- [ ] Use HTTPS
- [ ] Implement authentication for API endpoints
- [ ] Add CSRF protection
- [ ] Configure CORS properly
- [ ] Use secure password hashing
- [ ] Implement rate limiting
- [ ] Validate all user inputs
- [ ] Use parameterized queries (Django ORM does this by default)
- [ ] Keep dependencies up to date

## Additional Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [Django Ninja Documentation](https://django-ninja.rest-framework.com/)
- [Django Best Practices](https://django-best-practices.readthedocs.io/)
- [Two Scoops of Django](https://www.feldroy.com/books/two-scoops-of-django-3-x)

## Getting Help

- Check the Django and Django Ninja documentation
- Search existing issues in the repository
- Ask questions in team chat
- Open a new issue with detailed information

---

**Happy Developing!**
