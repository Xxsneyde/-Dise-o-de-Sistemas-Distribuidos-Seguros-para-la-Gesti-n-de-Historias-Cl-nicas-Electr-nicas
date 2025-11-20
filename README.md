# 🏥 Sistema Distribuido Seguro para la Gestión de Historias Clínicas Electrónicas (HCE)

Este proyecto implementa un sistema distribuido para la gestión de Historias Clínicas Electrónicas (HCE), haciendo uso de una arquitectura moderna que combina bases de datos fragmentadas, un middleware robusto y seguro, y despliegue sobre Kubernetes. El objetivo principal es ofrecer una solución escalable y segura para la administración de registros médicos, integrando autenticación por roles y capacidades de exportación segura de documentos.

## ✨ Características Principales

*   **Base de Datos Distribuida:** PostgreSQL con extensión Citus para fragmentación y escalabilidad horizontal.
*   **Middleware en Python (FastAPI):** API RESTful para la comunicación con la base de datos distribuida.
*   **Despliegue en Kubernetes (Minikube):** Contenerización con Docker y orquestación en un clúster local de Kubernetes.
*   **Seguridad OAuth2 con JWT:** Autenticación y autorización basada en roles para proteger el acceso a los recursos.
*   **Interfaces Gráficas Interactivas:** Cuatro interfaces HTML/Jinja2 adaptadas a distintos roles de usuario (Paciente, Admisionista, Médico).
*   **Exportación Segura a PDF:** Funcionalidad para generar y descargar historias clínicas en formato PDF, protegida por token JWT.
*   **Acceso Multiplataforma:** Capacidad para acceder al sistema desde la red local (incluyendo dispositivos móviles).

## 🚀 Tecnologías Utilizadas

*   **Base de Datos:** PostgreSQL + Citus
*   **Backend:** Python + FastAPI
*   **Seguridad:** OAuth2 + JWT
*   **Infraestructura:** Kubernetes (Minikube)
*   **Contenerización:** Docker
*   **Frontend:** HTML + Jinja2
*   **Generación de PDF:** WeasyPrint
*   **Control de Versiones:** Git / GitHub

## 🌐 Arquitectura del Sistema

El sistema se compone de los siguientes elementos clave:

1.  **Citus en Kubernetes:** Un clúster distribuido de PostgreSQL (coordinador y workers) para manejar el almacenamiento fragmentado de los datos de las HCE.
2.  **Middleware FastAPI:** Una aplicación Python que actúa como API REST, gestionando la lógica de negocio y la comunicación con el clúster Citus. Está desplegada como un microservicio en Kubernetes.
3.  **Capa de Seguridad OAuth2/JWT:** Protege los endpoints del middleware, asegurando que solo usuarios autenticados y autorizados puedan acceder a la información.
4.  **Interfaces HTML/Jinja2:** Plantillas servidas por FastAPI que proporcionan una interfaz de usuario interactiva para cada rol.

## 🧑‍🤝‍ Roles y Credenciales de Prueba

Para probar el sistema, se han configurado los siguientes roles con credenciales predeterminadas:

| Rol            | Usuario (Email)       | Contraseña     | Descripción                                |
| :------------- | :-------------------- | :------------- | :----------------------------------------- |
| 🩺 **Médico**   | `medico@hce.com`      | `password123`  | Puede registrar observaciones y consultar. |
| 📋 **Admisionista** | `admisionista@hce.com`| `password123`  | Gestiona ingresos y datos administrativos. |
| 👤 **Paciente** | `test@hce.com`        | `password123`  | Solo consulta su propia historia clínica.  |
| 📄 **Resultados** | (No tiene login directo) | (Ver Médico) | La capacidad de exportar PDF la posee un usuario autenticado (ej. Médico). |

## 🛠️ Configuración y Ejecución (Paso a Paso)

Sigue estos pasos para poner en marcha el proyecto en tu máquina local.

### **Requisitos Previos:**

Asegúrate de tener instalados los siguientes componentes en tu sistema:

*   **Docker:** Para la contenerización de la aplicación.
*   **Minikube:** Para crear un clúster local de Kubernetes.
*   **kubectl:** La herramienta de línea de comandos para interactuar con Kubernetes.
*   **Python 3.9+ y pip:** Para el desarrollo backend.
*   **git:** Para clonar el repositorio.

### **1. Clonar el Repositorio**

```bash
git clone https://github.com/tu-usuario/parcial2-hce-main.git  # Reemplaza con la URL de tu repo si es diferente
cd parcial2-hce-main
```

### **2. Configurar Entorno Virtual e Instalar Dependencias**

Es crucial usar un entorno virtual para gestionar las dependencias de Python.

```bash
# Crear el entorno virtual
python3 -m venv venv

# Activar el entorno virtual
source venv/bin/activate  # En Linux/macOS
# .\venv\Scripts\activate  # En Windows (PowerShell)

# Instalar las dependencias de Python
# Asegúrate de que el entorno virtual esté activado para que pip instale aquí
venv/bin/pip install -r backend/requirements.txt
```

### **3. Iniciar Minikube y Desplegar la Infraestructura**

Este es el paso más importante, ya que el script `setup.sh` se encarga de la construcción de la imagen, el despliegue en Kubernetes (Citus y FastAPI), la inicialización de la base de datos y la creación del archivo `.env` necesario para la conexión.

```bash
# Iniciar Minikube (si no está ya corriendo)
minikube start --memory=4096 --cpus=2 --kubernetes-version=v1.28.3

# Ejecutar el script de configuración principal
# Este script construirá la imagen Docker, aplicará los manifiestos de Kubernetes,
# configurará la base de datos Citus y generará el archivo .env.
bash setup.sh
```
Durante la ejecución de `setup.sh`, se te preguntará si deseas cargar datos de prueba (`infra/load_sample_data.sql`). Responde `s` o `S` si quieres poblar la base de datos con algunos registros iniciales.

### **4. Crear Usuarios de Prueba**

Una vez que la infraestructura esté desplegada y la base de datos inicializada, crea los usuarios con roles específicos.

```bash
# Asegúrate de que tu entorno virtual esté activado (ver paso 2)

# Crear usuario Paciente
venv/bin/python3 backend/scripts/create_test_user.py

# Crear usuario Admisionista
venv/bin/python3 backend/scripts/create_admisionista_user.py

# Crear usuario Médico
venv/bin/python3 backend/scripts/create_medico_user.py
```

### **5. Verificar el Despliegue (Opcional)**

Puedes verificar que todos los pods de Kubernetes estén corriendo correctamente con el siguiente comando:

```bash
kubectl get pods
```
Deberías ver los pods para `citus-coordinator`, `citus-worker-*` y `fastapi-app-*` en estado `Running`.

## 🧪 Uso y Acceso a la Aplicación

### **Acceso Local**

La URL para acceder a la aplicación localmente te será proporcionada por el script `setup.sh` al finalizar. Típicamente será similar a:

```
URL: http://<IP_DE_MINIKUBE>:<NODEPORT_DEL_SERVICIO_FASTAPI>
```
Ejemplo: `http://192.168.49.2:30000`

Abre esta URL en tu navegador web y dirígete a la ruta `/login` para iniciar sesión con las credenciales de prueba proporcionadas anteriormente.

### **Acceso Remoto (Desde Dispositivos Móviles)**

Para probar el acceso desde un dispositivo móvil (celular o tablet) conectado a la misma red local:

1.  Asegúrate de que tu entorno virtual esté activado (Paso 2).
2.  Ejecuta el script `remote_access.sh`:
    ```bash
    bash remote_access.sh
    ```
3.  El script te mostrará un **código QR**. Escanéalo con la cámara de tu dispositivo móvil para abrir la URL de la aplicación directamente en el navegador de tu teléfono.
4.  Para detener el acceso remoto y cerrar el túnel, presiona `Ctrl+C` en la terminal donde ejecutaste `remote_access.sh`.

## 🔒 Flujo de Seguridad – OAuth2 + JWT

El sistema implementa un flujo de seguridad basado en OAuth2 y JSON Web Tokens (JWT):

*   **`/login`**: Los usuarios se autentican enviando sus credenciales y, si son válidas, reciben un JWT.
*   **Rutas Protegidas (ej. `/paciente/{id}`, `/exportar_pdf/{id}`):** El acceso a estas rutas está restringido. Solo se permite el acceso si se envía un token JWT válido en el encabezado de la solicitud (`Authorization: Bearer <token>`).

## 📄 Exportación de Historias Clínicas a PDF

La funcionalidad de exportación de historias clínicas a PDF está disponible a través de una ruta protegida (`/exportar_pdf/{id}`). Esta operación requiere un token JWT válido para su ejecución, garantizando que solo usuarios autorizados puedan descargar documentos sensibles. Se utiliza `WeasyPrint` para la generación de los PDFs.

## 📁 Estructura del Proyecto

*   **`backend/`**: Contiene la aplicación FastAPI, modelos de base de datos, lógica de seguridad, scripts de usuario y plantillas Jinja2.
    *   `backend/core/`: Configuración y seguridad (OAuth2, JWT).
    *   `backend/db/`: Modelos SQLAlchemy y configuración de sesión.
    *   `backend/scripts/`: Scripts para la creación de usuarios de prueba.
    *   `backend/templates/`: Vistas HTML/Jinja2 para las interfaces de usuario.
*   **`infra/`**: Archivos de configuración de infraestructura.
    *   `infra/k8s/`: Manifiestos de Kubernetes para Citus y FastAPI.
    *   `infra/init.sql`: Script de inicialización del esquema de la base de datos.
    *   `infra/load_sample_data.sql`: Datos de prueba para la base de datos.
*   **`remote_access.sh`**: Script para facilitar el acceso remoto desde dispositivos móviles.
*   **`setup.sh`**: Script principal para la configuración automatizada y despliegue del proyecto.
