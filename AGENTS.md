# AGENTS.md

Guía de contexto rápido para agentes y desarrolladores que trabajen en `drawveBackend`.

## Arquitectura actual

- **Tipo de aplicación:** API REST monolítica en Node.js (CommonJS) con Express y persistencia en MongoDB mediante Mongoose.
- **Entrada única:** `index.js` inicializa `dotenv`, CORS, parsers JSON/URL-encoded (límite `50mb`), conexión a MongoDB (`database/config.js`), archivos estáticos (`public/`), las 14 rutas `/api/*` y el fallback SPA hacia `public/index.html`.
- **Autenticación y multi-tenant:** Basada en JWT enviado en el header `x-token`. El middleware `middlewares/validar-jwt.js` valida el token y adjunta `req.uid`, `req.userRole` y `req.adminId` (resolución multi-tenant por administrador propietario). También existe `validarJWTClient` para sesiones de clientes.
- **Servicios externos activos:**
  - Correo SMTP mediante `nodemailer` (`helpers/send-mail.js` y `helpers/mails-templates.js`).
  - Firma de integridad SHA-256 para checkout de Wompi en `controllers/ventas.controller.js` (`createVenta`).
- **Componentes retirados (no reintroducir sin requerimiento explícito):** No se utiliza Redis, BullMQ/colas de envío, `node-cron`, verificación manual/polling de Wompi ni integración con Skydropx.

## Stack tecnológico

- **Runtime y framework:** Node.js (CommonJS), Express `^4.18.2`
- **Base de datos:** MongoDB + Mongoose `^8.1.0`
- **Seguridad y validación:** `jsonwebtoken`, `bcryptjs`, `express-validator`, `cors`, `dotenv`
- **Archivos, imágenes y documentos:** `express-fileupload`, `sharp`, `pdfkit`, `short-uuid`
- **Correo:** `nodemailer`, `nodemailer-smtp-transport`

## Comandos principales

```bash
# Instalar dependencias
npm install

# Desarrollo (recarga automática con nodemon)
npm run start:dev

# Producción
npm start
```

## Estructura de carpetas

```text
drawveBackend/
├── index.js                 # Punto de entrada del servidor Express y montaje de rutas
├── package.json             # Dependencias y scripts
├── database/
│   └── config.js            # Conexión a MongoDB vía Mongoose (DB_CNN)
├── routes/                  # Definición de endpoints Express (/api/*)
│   ├── auth.route.js        # /api/login
│   ├── clientes.route.js    # /api/clients
│   ├── method.route.js      # /api/metodos
│   ├── movimientos.route.js # /api/movimientos
│   ├── payments.route.js    # /api/payments
│   ├── products.route.js    # /api/products
│   ├── rifa.route.js        # /api/rifas
│   ├── ruta.route.js        # /api/rutas
│   ├── search.route.js      # /api/search
│   ├── sms.route.js         # /api/sms
│   ├── ticket.route.js      # /api/tickets
│   ├── uploads.route.js     # /api/uploads
│   ├── users.route.js       # /api/users
│   └── venta.route.js       # /api/sales
├── controllers/             # Lógica de negocio por dominio (14 controladores)
├── models/                  # Esquemas de Mongoose (11 modelos)
├── middlewares/
│   ├── validar-jwt.js       # Validación JWT y contexto multi-tenant (req.adminId)
│   ├── validar-campos.js    # Manejo de errores de express-validator
│   └── validateHost.js      # Middleware opcional de validación de host
├── helpers/
│   ├── create-tikects.js    # Generación masiva/agrupada de tickets
│   ├── jwt.js               # Emisión de tokens JWT
│   ├── mails-templates.js   # Plantillas HTML de correo
│   ├── send-mail.js         # Transporte SMTP con nodemailer
│   └── update-image.js      # Gestión de archivos e imágenes en uploads/
├── public/                  # Bundle compilado del frontend (SPA servido por Express)
└── uploads/                 # Almacenamiento local de imágenes (payments, portada, rifa, user)
```

## Variables de entorno requeridas

Definir en `.env` (ignorado por Git; nunca commitear credenciales ni valores reales):

- **Servidor y base de datos:** `PORT`, `DB_CNN`, `SECRET_SEED_JWT`, `ACTIVA`
- **Correo SMTP:** `SMTP_HOST`, `SMTP_PORT`, `EMAIL`, `EMAILP`, `EMAILF`
- **URLs públicas:** `BASE_URL`, `LOCAL_URL`
- **Checkout Wompi:** `WOMPI_INTEGRITY_SECRET`

## Convenciones de trabajo

- No trabajar directamente sobre `main`; usar ramas descriptivas (`feat/...`, `fix/...`, `refactor/...`) y commits con *Conventional Commits*.
- Mantener el aislamiento multi-tenant filtrando consultas sensibles por `req.adminId`.
- Verificar que todos los módulos carguen sin errores y que no se introduzcan secretos antes de hacer commit o push.
