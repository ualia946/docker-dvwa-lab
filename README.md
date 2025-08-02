# Laboratorio de Pentesting con Docker Compose (DVWA)

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)

Este repositorio contiene la infraestructura como código para desplegar un laboratorio de pentesting completo y aislado basado en la aplicación **Damn Vulnerable Web Application (DVWA)**. El entorno se orquesta a través de **Docker Compose**, demostrando una aproximación moderna al despliegue de aplicaciones multi-contenedor.

---

### 🚀 Uso e Instalación

Para levantar el laboratorio, solo se necesita Docker y Docker Compose.

1.  **Clonar el repositorio:**

    ```bash
    git clone https://github.com/ualia946/docker-dvwa-lab
    cd docker-dvwa-lab
    ```

2.  **Crear el archivo de entorno:**
    Crea un archivo `.env` en la raíz del proyecto y añade las siguientes variables:

    ```
    DB_ROOT_PASSWORD=password_secreto
    DB_DATABASE=dvwa
    DB_USER=dvwa_user
    DB_PASSWORD=dvwa_password
    ```

3.  **Levantar los servicios:**
    Con un solo comando, se construye la imagen personalizada y se inician ambos contenedores en una red privada.

    ```bash
    docker-compose up -d --build
    ```

4.  **Acceder al laboratorio:**
    La aplicación web estará disponible en `http://localhost:8888`.

5.  **Detener el entorno:**
    Para detener y eliminar los contenedores, redes y volúmenes, ejecuta:
    ```bash
    docker-compose down
    ```

---

### 💡 Logros y Habilidades Demostradas

A través de este proyecto, he desarrollado y demostrado las siguientes capacidades técnicas:

- **Orquesté una aplicación multi-contenedor**, garantizando la correcta comunicación y dependencia entre un servicio web y su base de datos, mediante la definición de ambos en un único archivo `docker-compose.yml`.

- **Automaticé la creación de un entorno de software completo**, permitiendo su despliegue reproducible en cualquier máquina con un solo comando, a través de la escritura de un `Dockerfile` personalizado que instala todas las dependencias necesarias.

- **Aseguré la persistencia de los datos críticos de la aplicación**, protegiendo la información de la base de datos contra reinicios o eliminaciones del contenedor, mediante la configuración de **volúmenes de Docker** para el servicio de MariaDB.

- **Implementé una gestión segura de la configuración**, separando las contraseñas y datos sensibles del código fuente, utilizando un archivo `.env` y la inyección de **variables de entorno** en los servicios definidos en Docker Compose.

- **Diseñé una topología de red virtual personalizada**, aislando los servicios en una subred privada para mayor seguridad y control, mediante la definición de una **red `bridge` con IPAM** en Docker Compose.
