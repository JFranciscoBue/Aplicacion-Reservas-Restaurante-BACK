# API REST - Sistema de Reservas para Restaurante

Backend de una aplicación web para gestionar reservas y contactos de clientes de un restaurante.

Desarrollado con NestJS y TypeScript, implementa una API REST conectada a PostgreSQL mediante TypeORM. Incluye funcionalidades para administrar reservas, gestionar administradores y procesar consultas de clientes.

## Funcionalidades

### Gestión de reservas
- Creación de nuevas reservas.
- Consulta de todas las reservas.
- Búsqueda de reservas según su estado.
- Cancelación de reservas.
- Actualización del estado de una reserva a finalizada.
- Eliminación de reservas.
- Registro y reutilización de datos de clientes.

### Administración y autenticación
- Registro de administradores.
- Inicio de sesión.
- Encriptación de credenciales mediante bcrypt.
- Generación de tokens JWT.
- Consulta y administración de registros de administradores.

### Contactos de clientes
- Recepción de consultas mediante formularios.
- Almacenamiento de mensajes de contacto.
- Consulta de mensajes recibidos.
- Eliminación de registros de contacto.

## Tecnologías utilizadas

- Node.js
- NestJS
- TypeScript
- PostgreSQL
- TypeORM
- JWT
- bcrypt
- class-validator
- Swagger
- Git

## Arquitectura

El backend utiliza una arquitectura modular basada en NestJS.

Principales módulos:

- `ReservationsModule`: gestión de reservas.
- `AdminsModule`: administración de usuarios administradores.
- `AuthModule`: registro y autenticación.
- `ClientContactsModule`: recepción y administración de consultas de clientes.

## Instalación y ejecución

### Requisitos previos

- Node.js
- npm
- PostgreSQL

### 1. Clonar el repositorio

```bash
git clone https://github.com/JFranciscoBue/Aplicacion-Reservas-Restaurante-BACK.git

cd Aplicacion-Reservas-Restaurante-BACK
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto:

```env
PORT=3000

BBDD_TYPE=postgres
BBDD=nombre_de_base_de_datos
BBDD_HOST=localhost
BBDD_PORT=5432
BBDD_USER=postgres
BBDD_PASSWORD=tu_password

JWT_SECRET=replace_with_a_secure_secret
```

Crear previamente la base de datos en PostgreSQL.

### 4. Iniciar el servidor

```bash
npm run start:dev
```

El servidor estará disponible en:

`http://localhost:3000`

## Documentación de la API

El proyecto incorpora Swagger para explorar y probar los endpoints disponibles.

Una vez iniciado el backend, acceder a:

`http://localhost:3000/api`

## Pruebas

Ejecutar las pruebas unitarias:

```bash
npm run test
```

Ejecutar las pruebas end-to-end:

```bash
npm run test:e2e
```

Generar reporte de cobertura:

```bash
npm run test:cov
```

## Repositorio relacionado

Frontend de la aplicación:

https://github.com/JFranciscoBue/Aplicacion-Reservas-Restaurante-FRONT

## Autor

Juan Francisco Bue

GitHub: https://github.com/JFranciscoBue
