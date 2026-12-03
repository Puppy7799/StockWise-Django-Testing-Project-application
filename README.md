# StockWise

StockWise is a small Django inventory-management application with a responsive dashboard, a product catalog, staff-only inventory changes, and a session-authenticated JSON API.

## Requirements and setup

- Python 3.10+
- Django (installed from `requirements.txt`)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000/` and sign in with the superuser account. Use `/admin/` to add or manage staff and viewer accounts. Staff users can add, edit, and remove products; all signed-in users can view inventory and the dashboard.

To populate a new or empty database with sample products, run `python manage.py seed_demo_data`. The command is safe to repeat and does not overwrite existing records. Demo SKUs use the `SW-` prefix.

## Database

The default database is SQLite at `db.sqlite3` (created by `migrate`). The `inventory_product` table stores:

| Field | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | integer | Primary key |
| `sku` | varchar(32) | Unique product identifier |
| `name` | varchar(120) | Product name |
| `category` | varchar(80) | Optional category |
| `quantity` | positive integer | Available stock; defaults to 0 |
| `unit_price` | decimal(10, 2) | Non-negative price |
| `reorder_level` | positive integer | Low-stock threshold; defaults to 5 |
| `created_at`, `updated_at` | datetime | Record timestamps |

Change the database through `DATABASES` in `stockwise/settings.py` if you want to use another Django-supported database.

## UI

- **Overview**: product count, total units, inventory value, and low-stock alerts.
- **Inventory**: searchable product table with stock status.
- **Product form**: staff-only add/edit forms with server-side validation.
- **Sign in**: Django session authentication; staff and viewer roles have different write access.

The responsive templates and styles live in `inventory/templates/` and `inventory/static/`.

## JSON API

All API routes use the same Django session login. JSON requests from another origin are not enabled.

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/products/` | Signed-in user | List products; optional `?q=` search |
| `POST` | `/api/products/` | Staff | Create a product from a JSON object |
| `GET` | `/api/products/<id>/` | Signed-in user | Retrieve one product |
| `POST` | `/api/products/<id>/adjust/` | Staff | Adjust quantity with `{"delta": -2}` |

The API returns `401` when signed out, `403` for non-staff write attempts, and `400` for invalid input or a stock adjustment that would make quantity negative.

## Tests

Run the unit, view/integration, API, and client-driven UI scenarios with:

```powershell
python manage.py test
```

The suite covers model calculations and validation, dashboard metrics, search, product creation and invalid form input, authentication/authorization, JSON response shapes, malformed payloads, and stock adjustment boundaries.

## Defects found and corrected

- The first Django startup check exposed an unsupported `raise_exception` argument on Django's `user_passes_test` decorator. This prevented URL loading. The staff-only page guard now raises `PermissionDenied` for authenticated non-staff users, while `login_required` redirects anonymous users to sign-in. The API returns JSON `401`/`403` responses for the equivalent authorization cases.
- Validation confirms that negative stock and prices are rejected, stock cannot be adjusted below zero, and zero quantity/price remain valid boundary values.

For deployment, set a private `DJANGO_SECRET_KEY`, set `DJANGO_DEBUG=0`, configure production `ALLOWED_HOSTS`, and use a production-ready database.
