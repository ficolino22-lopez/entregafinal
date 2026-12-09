# ⚽ FulboMatch

Aplicación web desarrollada en **Django** para conectar grupos de fútbol amateur con jugadores disponibles en su zona, facilitando la organización de partidos, la gestión de solicitudes y la administración de canchas.

🌐 **Aplicación en producción:** [https://fulbomatch.pythonanywhere.com/](https://fulbomatch.pythonanywhere.com/)  
📦 **Repositorio oficial:** [https://github.com/ficolino22-lopez/fulbomatch](https://github.com/ficolino22-lopez/fulbomatch)

---

## ✨ Funcionalidades Principales

* **Autenticación Dual:** Registro e inicio de sesión tradicional con usuario/contraseña y autenticación social mediante **Google OAuth 2.0** (`django-allauth`).
* **Perfiles de Usuario (Host y Jugador):** Selección de rol dinámico para publicar partidos faltantes de jugadores o postularse a encuentros abiertos.
* **Gestión de Partidos y Solicitudes:** Creación de partidos con filtro por zona, nivel de juego, modalidad (mixto/masculino/femenino), estadio y dirección, junto con flujo de aprobación/rechazo de solicitudes.
* **Geolocalización con Google Maps:** Visualización de ubicación y direcciones de los predios deportivos integradas en la plataforma.
* **Notificaciones en Tiempo Real (UI):** Alertas interactivas y feedback visual mediante **Toastr.js**.
* **Panel de Administración:** Gestión interna de partidos, usuarios, sitios y mensajes de contacto.
* **Cumplimiento Legal (Ley N° 25.326):** Secciones dedicadas de Política de Privacidad, Términos y Condiciones y ejercicio de derechos **ARCO** (Acceso, Rectificación, Cancelación y Oposición) conforme a la legislación argentina de Protección de Datos Personales.

---

## 🛠️ Stack Tecnológico y Librerías

* **Backend:** Python 3.12+ | Django 6.1.1
* **Autenticación OAuth:** `django-allauth` 65.19.5 | `PyJWT` 2.15.1
* **Base de Datos:** SQLite3 (`db.sqlite3`)
* **Frontend:** HTML5, Tailwind CSS, JavaScript, Toastr.js, Google Maps API
* **Servidor / Despliegue:** PythonAnywhere (WSGI)

### Dependencias (`requirements.txt`)
```text
asgiref==3.12.1
certifi==2026.7.22
charset-normalizer==3.5.1
Django==6.1.1
django-allauth==65.19.5
idna==3.20
PyJWT==2.15.1
requests==2.34.2
sqlparse==0.6.0
tzdata==2026.3
urllib3==2.8.0


Plaintext
tinder_futbol/
├── administrador/          # App de gestión interna y detalle de partidos
├── cliente/                # App principal (auth, perfiles, partidos, legales, contacto)
│   ├── static/cliente/img/ # Recursos gráficos y favicon.ico
│   └── templates/cliente/  # Plantillas HTML (login, panel_host, legales, etc.)
├── tinder_futbol/          # Configuración global del proyecto (settings, urls, wsgi)
├── db.sqlite3              # Base de datos SQLite
├── manage.py               # Utilidad de línea de comandos de Django
└── requirements.txt        # Dependencias del entorno


1. Clonar el repositorio
Bash
git clone [https://github.com/ficolino22-lopez/fulbomatch.git](https://github.com/ficolino22-lopez/fulbomatch.git)
cd fulbomatch


2. Crear y activar el entorno virtual (Python 3.12+)
En Windows (PowerShell / CMD):

Bash
python -m venv venv
venv\Scripts\activate


En Linux / macOS:

Bash
python3.12 -m venv venv
source venv/bin/activate

Instalar dependencias
Bash
pip install -r requirements.txt


4. Aplicar migraciones y recolectar archivos estáticos
Bash
python manage.py migrate
python manage.py collectstatic --noinput
5. Crear un superusuario (opcional, para acceder a /admin/)
Bash
python manage.py createsuperuser
6. Levantar el servidor de desarrollo
Bash
python manage.py runserver
Acceder desde el navegador a: http://127.0.0.1:8000/

🔐 Configuración de Google OAuth (django-allauth)
Para habilitar el botón "Continuar con Google" en un entorno nuevo:

Crear un proyecto y credenciales OAuth 2.0 (Aplicación Web) en Google Cloud Console.

Configurar los Orígenes autorizados de JavaScript:

http://127.0.0.1:8000 (desarrollo)

https://fulbomatch.pythonanywhere.com (producción)

Configurar las URIs de redireccionamiento autorizadas:

http://127.0.0.1:8000/accounts/google/login/callback/

https://fulbomatch.pythonanywhere.com/accounts/google/login/callback/

Ingresar al panel de administración de Django (/admin/):

En Sitios (Sites), verificar que el registro con ID = 1 corresponda al dominio activo (127.0.0.1:8000 o fulbomatch.pythonanywhere.com).

En Aplicaciones de redes sociales (Social applications), cargar el Client ID y Secret key de Google y vincularlo al sitio correspondiente.

☁️ Despliegue en Producción (PythonAnywhere)
Comandos utilizados en la consola Bash de PythonAnywhere para el despliegue:

Bash
# 1. Crear entorno virtual con Python 3.12 e instalar paquetes
mkvirtualenv --python=/usr/local/bin/python3.12 fulbo-venv
pip install -r requirements.txt

# 2. Sincronizar base de datos y archivos estáticos
python manage.py migrate
python manage.py collectstatic --noinput
Configuración en la pestaña Web:

Source code & Working directory: /home/fulbomatch/tinder_futbol

Virtualenv: /home/fulbomatch/.virtualenvs/fulbo-venv

Static files: URL /static/ apuntando a /home/fulbomatch/tinder_futbol/staticfiles

WSGI: Apuntando a tinder_futbol.settings

👨‍💻 Autor
Desarrollado por Federico Ezequiel Lopez (@ficolino22-lopez) — Proyecto Final de Desarrollo Web con Python & Django (2026).
