# mi_api – Proyecto de Pruebas Unitarias (Unidad 3)

## Requisitos
- Python 3.10 o superior
- pip

## Pasos para ejecutar las pruebas

### 1. Crear y activar el entorno virtual
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecutar todas las pruebas
```bash
pytest
```

### 4. Ejecutar solo una suite
```bash
pytest tests/test_modelos.py -v
pytest tests/test_estudiantes.py -v
pytest tests/test_auth.py -v
pytest tests/test_calificaciones.py -v
pytest tests/test_tienda.py -v
```

### 5. Ver reporte de cobertura HTML
Después de ejecutar pytest, abre:
```
reports/coverage/index.html
```

## Estructura del proyecto
```
mi_api/
├── app/
│   ├── __init__.py          ← App factory de Flask
│   ├── config.py            ← Configuraciones (Dev, Testing, Prod)
│   ├── models/              ← Modelos SQLAlchemy
│   └── routes/              ← Blueprints con los endpoints
├── tests/
│   ├── conftest.py          ← Fixtures compartidos
│   ├── test_modelos.py      ← Pruebas unitarias (Suite 1)
│   ├── test_estudiantes.py  ← CRUD estudiantes (Suite 2)
│   ├── test_auth.py         ← Autenticación JWT (Suite 3)
│   ├── test_calificaciones.py ← Kardex (Suite 4)
│   └── test_tienda.py       ← E2E TechStore (Suite 5)
├── requirements.txt
├── pytest.ini
└── run.py
```
