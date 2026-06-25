<br />
<div align="center">
<h3 align="center">Growth Hub by Pragma — Plazoleta de Comidas</h3>
  <p align="center">
    Repositorio central de configuración de entornos, colecciones de Postman y documentación del proyecto para el sistema de microservicios de restaurantes de Growth Hub by Pragma.
  </p>
</div>

---

## Descripción General del Proyecto

Plazoleta de Comidas es un sistema backend construido con arquitectura de microservicios para gestionar una cadena de restaurantes con múltiples sucursales. Maneja autenticación de usuarios, gestión de restaurantes y platos, procesamiento de pedidos, notificaciones SMS y trazabilidad de órdenes.

### Microservicios

| Servicio | Puerto | Base de Datos | Descripción |
|---|---|---|---|
| `micro-usuarios` | `8081` | MySQL | Gestión de usuarios y autenticación JWT |
| `micro-plazoleta` | `8082` | MySQL | Restaurantes, platos y pedidos |
| `micro-mensajeria` | `8083` | — (sin estado) | Notificaciones SMS vía Twilio |
| `micro-trazabilidad` | `8084` | MongoDB | Logs del ciclo de vida de pedidos e informes de eficiencia |

### Comunicación entre Servicios

```
micro-plazoleta ──────► micro-usuarios      (validar roles, obtener datos de empleado/teléfono)
micro-plazoleta ──────► micro-mensajeria    (enviar SMS al cambiar estado del pedido)
micro-plazoleta ──────► micro-trazabilidad  (registrar logs del ciclo de vida del pedido)
micro-usuarios  ──────► micro-plazoleta     (validar propiedad del restaurante)
micro-mensajeria ─────► micro-usuarios      (obtener teléfono del cliente)
```

---

## Estructura de Directorios

```
infra-docs-reto1/
├── env/                        # Variables de entorno por microservicio
│   ├── micro-usuarios/
│   │   └── dev.env
│   ├── micro-plazoleta/
│   │   └── dev.env
│   ├── micro-mensajeria/
│   │   └── dev.env
│   └── micro-trazabilidad/
│       └── dev.env
├── postman-colletions/         # Colecciones de Postman para pruebas de API
│   ├── micro-usuarios.postman_collection.json
│   ├── micro-plazoleta.postman_collection.json
│   ├── micro-mensajeria.postman_collection.json
│   └── micro-trazabilidad.postman_collection.json
└── requeriments/               # Requerimientos del proyecto y documentación de arquitectura
    ├── ARQUITECTURA/
    ├── contexto-negocio.docx
    └── historias-de-usuario.xlsx
```

---

## Primeros Pasos

### Prerrequisitos

- JDK 17
- Gradle
- MySQL (para `micro-usuarios` y `micro-plazoleta`)
- MongoDB (para `micro-trazabilidad`)
- Cuenta de Twilio (para `micro-mensajeria`)

### Orden de Arranque

Los servicios deben iniciarse en este orden para evitar fallos de dependencia:

1. `micro-usuarios` (puerto `8081`)
2. `micro-plazoleta` (puerto `8082`)
3. `micro-mensajeria` (puerto `8083`)
4. `micro-trazabilidad` (puerto `8084`)

### Aplicar Variables de Entorno

Copia el archivo `dev.env` correspondiente al directorio raíz de cada microservicio, o exporta las variables manualmente antes de ejecutar:

```sh
# Ejemplo para micro-plazoleta
export $(cat env/micro-plazoleta/dev.env | xargs)
cd ../micro-plazoleta
./gradlew bootRun
```

---

## Referencia de Variables de Entorno

### micro-usuarios (puerto 8081)

| Variable | Descripción |
|---|---|
| `SERVER_PORT` | Puerto en el que corre el servicio |
| `SPRING_PROFILES_ACTIVE` | Perfil activo (`dev`) |
| `DB_URL` | URL de conexión JDBC a MySQL |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |
| `JWT_SECRET` | Clave secreta para firma y validación de JWT |
| `JWT_EXPIRATION` | Tiempo de expiración del token en milisegundos |
| `PLAZOLETA_SERVICE_URL` | URL base de micro-plazoleta |

### micro-plazoleta (puerto 8082)

| Variable | Descripción |
|---|---|
| `SERVER_PORT` | Puerto en el que corre el servicio |
| `SPRING_PROFILES_ACTIVE` | Perfil activo (`dev`) |
| `DB_URL` | URL de conexión JDBC a MySQL |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |
| `JWT_SECRET` | Clave secreta para validación de JWT |
| `USERS_SERVICE_URL` | URL base de micro-usuarios |
| `MESSAGING_SERVICE_URL` | URL base de micro-mensajeria |
| `TRACEABILITY_SERVICE_URL` | URL base de micro-trazabilidad |

### micro-mensajeria (puerto 8083)

| Variable | Descripción |
|---|---|
| `SERVER_PORT` | Puerto en el que corre el servicio |
| `SPRING_PROFILES_ACTIVE` | Perfil activo (`dev`) |
| `JWT_SECRET` | Clave secreta para validación de JWT |
| `TWILIO_ACCOUNT_SID` | SID de la cuenta Twilio |
| `TWILIO_AUTH_TOKEN` | Token de autenticación de Twilio |
| `TWILIO_PHONE_NUMBER` | Número de teléfono remitente de Twilio |
| `USERS_SERVICE_URL` | URL base de micro-usuarios |

### micro-trazabilidad (puerto 8084)

| Variable | Descripción |
|---|---|
| `SERVER_PORT` | Puerto en el que corre el servicio |
| `SPRING_PROFILES_ACTIVE` | Perfil activo (`dev`) |
| `MONGODB_URI` | URI de conexión a MongoDB |
| `JWT_SECRET` | Clave secreta para validación de JWT |
| `PLAZOLETA_SERVICE_URL` | URL base de micro-plazoleta |

---

## Colecciones de Postman

Importa cualquier colección desde `postman-colletions/` en Postman para probar los endpoints de la API.

El flujo de pruebas recomendado es:

1. **micro-usuarios** — registrar un usuario administrador, iniciar sesión y copiar el token JWT
2. **micro-plazoleta** — crear un restaurante, agregar platos, realizar y gestionar pedidos
3. **micro-mensajeria** — verificar que se envían notificaciones SMS al cambiar el estado del pedido
4. **micro-trazabilidad** — consultar el historial de pedidos e informes de eficiencia del restaurante

Configura el encabezado `Authorization` con el valor `Bearer <token>` en Postman, o usa una variable a nivel de colección para reutilizar el token en todas las peticiones.

---

## Tecnologías Utilizadas

* ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=java&logoColor=white)
* ![Spring](https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
* ![Gradle](https://img.shields.io/badge/Gradle-02303A.svg?style=for-the-badge&logo=Gradle&logoColor=white)
* ![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
* ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
