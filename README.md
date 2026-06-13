# Aplicación Flask de clasificación de clientes

Aplicación web en Flask que recibe los ingresos y gastos de un cliente y devuelve el grupo asignado por un modelo KMeans entrenado con datos de ejemplo.

## Requisitos

- Python 3.13
- pip
- Git

## Instalación

Se recomienda usar un entorno virtual para no mezclar dependencias con otros proyectos:

```bash
python -m venv .venv
```

En Windows PowerShell:

```bash
.\.venv\Scripts\Activate.ps1
```

Instala las dependencias:

```bash
pip install -r requirements.txt
```

## Ejecución local

```bash
python app.py
```

Luego abre el navegador en:

```text
http://127.0.0.1:5000
```

## Uso

1. Ingresa un valor para ingresos.
2. Ingresa un valor para gastos.
3. Presiona Clasificar.
4. La app mostrará el grupo asignado por el modelo.

## Ejecución con gunicorn

Para entornos Linux/macOS o servicios de despliegue que soporten gunicorn:

```bash
gunicorn app:app
```

En Windows, para desarrollo local, usa:

```bash
python app.py
```

## Estructura

```text
.
|-- app.py
|-- modelo.py
|-- modelo_kmeans.pkl
|-- requirements.txt
|-- templates/
|   `-- index.html
`-- README.md
```

## Git y GitHub

El repositorio local ya está inicializado. Para conectarlo con un repositorio remoto de GitHub, crea primero el repositorio vacío en GitHub y luego ejecuta:

```bash
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DEL_REPO.git
git push -u origin main
```

## Estado

La aplicación fue probada con el cliente de Flask en las rutas:

- `GET /`
- `POST /predict` con datos válidos
- `POST /predict` con datos inválidos
