AI Tourism Marketing System

Sistema web automatizado para generación de contenido publicitario turístico mediante Inteligencia Artificial.

Descripción

Este proyecto es una plataforma web orientada a PYMES turísticas de Cancún que permite:

Gestión de usuarios y autenticación.
Registro de empresas turísticas.
Generación automática de campañas de marketing con IA.
Generación de slogans, descripciones y contenido para redes sociales.
Historial de contenido generado.
Gestión de favoritos.
Estadísticas de uso.
Arquitectura basada en Docker.

Tecnologías utilizadas

Frontend
React
Vite
Zustand
React Router DOM
TailwindCSS
Backend
Node.js
Express.js
Sequelize ORM
JWT Authentication
Express Validator
Winston Logger
Base de datos
MySQL 8
phpMyAdmin
Inteligencia Artificial
OpenAI API
GPT-4o-mini
DALL·E 3
DevOps

Requisitos para ejecutar el proyecto

La persona que quiera ejecutar el sistema en su computadora necesita tener instalado:

Software requerido
1. Docker Desktop

Descargar desde:

https://www.docker.com/products/docker-desktop/

Node.js (opcional para desarrollo local)

Descargar desde:

https://nodejs.org/

Git

Descargar desde:

https://git-scm.com/downloads

Recomendaciones importantes
Desactivar MySQL de XAMPP

Si se usa XAMPP y MySQL está activo, Docker puede fallar porque el puerto 3306 ya está ocupado.

Antes de ejecutar el proyecto:

Abrir XAMPP.
Detener MySQL.


Cómo ejecutar el proyecto
1. Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd ai-tourism-marketing-system

Ejecutar Docker

Desde la raíz del proyecto:
docker compose up --build
Ejecutar con herramientas adicionales (phpMyAdmin)
docker compose --profile tools up --build
Credenciales iniciales
Correo:
admin@turismocancun.mx

Contraseña:
Admin123!



Docker
Docker Compose
Nginx
