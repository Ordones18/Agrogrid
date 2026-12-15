# AgroGrid

Plataforma web integral de comercio agrícola y logística inteligente desarrollada con **Flask**. Conecta a productores y compradores mediante un marketplace territorial por cantones, integrando cálculo de rutas de transporte con grafos geodésicos (`NetworkX`), recomendaciones de productos, analítica de ventas y un asistente conversacional con IA (`DeepSeek`).

## Características principales

- **Marketplace agrícola georreferenciado:** Gestión de productos por taxonomía (región, provincia, cantón, categoría y subcategoría), búsqueda avanzada, favoritos y órdenes de compra.
- **Logística y enrutamiento cantonal:** Cálculo de costos de envío y rutas óptimas entre cantones mediante grafos de transporte (`NetworkX`, datos GeoJSON y OpenRouteService).
- **Analítica e historial:** Paneles de estadísticas de ventas, historial de órdenes y visualización de métricas con `Pandas` y `Matplotlib`.
- **Asistente inteligente (Chatbot):** Integración con la API de `DeepSeek` y base de conocimiento propia para soporte a usuarios y productores.
- **Gestión de usuarios y transporte:** Autenticación con `Flask-Login`, recuperación de contraseña por correo (`Flask-Mail`), registro de vehículos, viajes y testimonios.

## Stack tecnológico

- **Lenguaje:** Python 3.9+
- **Backend y Web:** Flask 2.2, Flask-WTF, Flask-Login, Flask-Mail, Werkzeug
- **Base de datos y Migraciones:** SQLAlchemy, Flask-SQLAlchemy, Flask-Migrate (Alembic), SQLite (desarrollo) / PostgreSQL (producción)
- **Datos, ML y Grafos:** Pandas, NumPy, Scikit-learn, NetworkX, Matplotlib
- **APIs y Servicios Externos:** DeepSeek API, Requests, python-dotenv

## Estructura del proyecto

```text
Agrogrid/
├── app/
│   ├── __init__.py             # Inicialización de la aplicación Flask y extensiones
│   ├── models.py               # Modelos ORM (usuarios, productos, órdenes, viajes, etc.)
│   ├── routes.py               # Rutas y vistas de la aplicación
│   ├── controllers.py          # Lógica de negocio
│   ├── grafo_transporte.py     # Cálculo de rutas y costos entre cantones
│   ├── analytics.py            # Métricas y analítica de datos
│   ├── chatbot_knowledge.py    # Base de conocimiento del asistente IA
│   ├── static/                 # Archivos estáticos (CSS, JS, imágenes)
│   ├── templates/              # Plantillas HTML (Jinja2)
│   └── utils/                  # Recomendador y utilidades de ordenamiento
├── geojson/                    # Datos geográficos de cantones (cantons.geojson)
├── migrations/                 # Migraciones de base de datos (Alembic)
├── scripts/                    # Scripts auxiliares de exportación/importación JSON
├── .env.example                # Plantilla de variables de entorno
├── requirements.txt            # Dependencias del proyecto
└── run.py                      # Punto de entrada para ejecutar el servidor
```

## Capturas de pantalla

[Agregar captura aquí]

## Instalación y ejecución local

1. **Clonar el repositorio y acceder al directorio:**
```bash
git clone https://github.com/Ordones18/Agrogrid.git
cd Agrogrid
```

2. **Crear y activar un entorno virtual:**
```bash
python -m venv .venv
# En Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# En Linux / macOS:
source .venv/bin/activate
```

3. **Instalar dependencias:**
```bash
pip install -r requirements.txt
```

4. **Configurar variables de entorno:**
```bash
cp .env.example .env
# Editar .env con SECRET_KEY, credenciales de correo y API key de DeepSeek
```

5. **Aplicar migraciones y ejecutar la aplicación:**
```bash
flask db upgrade
python run.py
```

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)
