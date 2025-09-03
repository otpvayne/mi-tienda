# 🛍️ Mi Tienda API

API REST construida con **Django + Django REST Framework** para la gestión de productos.  
Incluye listado y creación de productos con soporte JSON.

---

## ✨ Características
- Backend en **Django 5 + DRF**.  
- Modelo `Producto` con: `nombre`, `descripcion`, `precio`, `imagen`, `stock`.  
- Endpoints RESTful (`GET` y `POST`).  
- Soporte **CORS** para consumo desde frontend.  
- Base de datos por defecto: **SQLite3**.  

---

## 🚀 Instalación rápida
```bash
# Clonar repositorio
git clone https://github.com/usuario/mi_tienda.git
cd mi_tienda

# Crear entorno virtual
python -m venv venv
source venv/bin/activate   # En Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Migraciones iniciales
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Ejecutar servidor
python manage.py runserver
