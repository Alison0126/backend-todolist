# Backend - API de Tareas (Todo List)

Backend de una aplicación de gestión de tareas desarrollado con **Flask** y **MySQL**.

## Descripción

API REST que permite crear, leer, actualizar y eliminar tareas. La aplicación está optimizada para despliegue en plataformas como **Render** y es escalable para producción.

## Características

- ✅ CRUD completo de tareas (Crear, Leer, Actualizar, Eliminar)
- ✅ Base de datos MySQL persistente
- ✅ CORS habilitado para conexiones desde frontend
- ✅ Manejo de errores robusto
- ✅ Variables de entorno para configuración
- ✅ Preparado para despliegue en producción

## Tecnologías

- **Flask** - Framework web Python
- **MySQL** - Base de datos relacional
- **Flask-CORS** - Manejo de peticiones CORS
- **Gunicorn** - Servidor WSGI para producción
- **python-dotenv** - Gestión de variables de entorno

## Requisitos

- Python 3.8+
- MySQL 5.7+
- pip (gestor de paquetes de Python)

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Alison0126/backend-todolist.git
cd backend

2. Crear un entorno virtual

python -m venv venv
# En Windows
venv\Scripts\activate
# En Linux/Mac
source venv/bin/activate

3. Instalar dependencias
pip install -r requirements.txt

4. Configurar variables de entorno
Crea un archivo .env en la raíz del proyecto:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_contraseña
DB_NAME=todolist_db
DB_PORT=3306
FLASK_DEBUG=True