TPI-Programacion-II-Grupo-04
# 🚗 Sistema de Gestión de Alquiler de Vehículos

Proyecto final desarrollado en el marco de la Tecnicatura Universitaria en Programacion, orientado a la **gestión integral de vehículos de alquiler temporario**.
El sistema permite administrar vehículos, reservas, alquileres, pagos y disponibilidad, centralizando la información y facilitando la operación del negocio.

## 📌 Descripción general

El objetivo del proyecto es brindar una solución informática que permita:

- Registrar y administrar **vehículos disponibles para alquiler**

- Gestionar **reservas y alquileres activos**

- Registrar **pagos asociados a cada alquiler**

- Consultar **disponibilidad de vehículos** según fechas

- Centralizar la información de forma segura y estructurada

El sistema fue desarrollado bajo una **arquitectura cliente-servidor**, separando responsabilidades entre base de datos, backend y frontend.

## 🧱 Arquitectura del sistema

El proyecto está compuesto por tres capas principales:

### 🗄️ Base de Datos

- **Motor:** SQL Server

- **Diseño:** Modelo relacional normalizado

- **Responsabilidades:**

  - Persistencia de datos

  - Integridad referencial

  - Gestión de relaciones entre entidades (vehículos, alquileres, pagos, reservas, etc.)

### ⚙️ Backend

- **Lenguaje:** C#

- **Entorno:** Visual Studio

- **Tipo:** API REST

- **Responsabilidades:**

  - Lógica de negocio

  - Exposición de endpoints

  - Validaciones

  - Comunicación con la base de datos

### 🌐 Frontend

- **Editor:** Visual Studio Code

- **Tecnologías:**

  - HTML

  - CSS

  - JavaScript

  - Bootstrap (estilos y componentes)

- **Responsabilidades:**

  - Interfaz de usuario

  - Consumo de la API REST

  - Visualización y carga de datos

## 🧩 Funcionalidades principales

- 📋 Gestión de vehículos

- 📆 Registro de reservas

- 🔄 Control de alquileres activos e históricos

- 💳 Registro de pagos

- 🚘 Consulta de vehículos disponibles

- 🔍 Visualización de información detallada

## 🛠️ Tecnologías utilizadas

**Backend**

- C#

- .NET

- API REST

- SQL Server

**Frontend**

- HTML5

- CSS3

- JavaScript

- Bootstrap

**Herramientas**

- Visual Studio

- Visual Studio Code

- SQL Server Management Studio

- Git / GitHub

## 👥 Integrantes del equipo

- **Barabino Marco Ticiano**

- **Busceni valentina**

- **Carballo Juarez Mateo**

- **Garcia Maestri Aylen**

## 🎓 Contexto académico

Este proyecto fue desarrollado como **proyecto final de la materia**, aplicando conceptos de:

- Análisis y diseño de sistemas

- Bases de datos relacionales

- Programación backend

- Desarrollo frontend

- Arquitectura en capas

- Consumo de APIs REST

## 📄 Estado del proyecto

✔️ Proyecto finalizado

📦 Entregado y evaluado en el ámbito académico
