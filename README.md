# Oficina Web (Repair Shop Web)

English | [Português](README.pt-BR.md)

Web system for managing car repair shops, built with Django.

## Features

- Customer registration and management
- Vehicle registration and management
- Mechanic registration
- Supplier registration
- Parts and stock control
- Service registration
- Work orders
- Financial control
- Reports
- Django admin area

## Technologies

- Python
- Django
- Django REST Framework
- SQLite
- HTML and CSS

## Running the project

### 1. Clone the repository

```bash
git clone https://github.com/diegovitor90/oficina-web.git
cd oficina-web
```

### 2. Create and activate the virtual environment

On Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the dependencies

```bash
pip install django djangorestframework django-jazzmin
```

### 4. Run the migrations

```bash
python manage.py migrate
```

### 5. Create an administrator

```bash
python manage.py createsuperuser
```

Enter the username, email and password when asked.

### 6. Start the server

```bash
python manage.py runserver
```

Open the system at `http://127.0.0.1:8000/`. The admin panel is at `http://127.0.0.1:8000/admin/`.

## Main routes

| Route | Area |
| --- | --- |
| `/clientes/` | Customers |
| `/veiculos/` | Vehicles |
| `/mecanicos/` | Mechanics |
| `/pecas/` | Parts |
| `/servicos/` | Services |
| `/fornecedores/` | Suppliers |
| `/estoque/` | Stock |
| `/ordens-servico/` | Work orders |
| `/financeiro/` | Finance |
| `/relatorios/` | Reports |
| `/admin/` | Django admin |

## Running the tests

To run all tests:

```bash
python manage.py test
```

To test a single app:

```bash
python manage.py test cliente
python manage.py test mecanicos
python manage.py test veiculos
```

## Checking the project

```bash
python manage.py check
```

## Project structure

App folders keep their Portuguese names; the routes table gives the translations.

```text
oficina_web/
├── cliente/
├── core/
├── estoque/
├── financeiros/
├── fornecedores/
├── mecanicos/
├── ordens_servicos/
├── pecas/
├── relatorios/
├── servicos/
├── templates/
├── veiculos/
├── manage.py
└── README.md
```

## Notes

The SQLite database and the local virtual environment should not be pushed to GitHub. Both are already listed in `.gitignore`.

## Author

Diego Vitor
