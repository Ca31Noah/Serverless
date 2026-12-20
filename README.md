# Serverless GT — Gestión de Taxi (Gestaxis)

Aplicación de gestión de taxis construida sobre Firebase. El repositorio combina un front-end web en React (`FrontGT/gestaxis`) con dos back-ends serverless en Node.js/Express desplegados como Firebase Cloud Functions: `usuarios` (registro e inicio de sesión) y `reserva` (reserva de taxis). La persistencia se apoya en Firebase Authentication y Firestore.

> Estado: proyecto de ejemplo/académico. Varias piezas tienen implementaciones incompletas o duplicadas; ver [Limitaciones conocidas](#limitaciones-conocidas).

## Arquitectura

```
Navegador  ──►  React (gestaxis)  ──HTTP (axios)──►  Cloud Functions (Express)
                                                       ├─ app   (usuarios): /api/auth/*
                                                       └─ apps  (reserva):  /api/reserva/*
                                                              │
                                                              ▼
                                                   Firestore + Firebase Auth
```

Piezas reales del repositorio:

| Pieza | Rol | Ubicación |
|-------|-----|-----------|
| Front-end React | Formularios de registro, login y reserva; consume las funciones por HTTP | `FrontGT/gestaxis` |
| Backend `usuarios` | API Express con rutas de registro y login sobre Firebase Auth | `usuarios` (y `usuarios/functions`) |
| Backend `reserva` | API Express con la ruta de reserva de taxi, escribe en Firestore | `reserva` (y `reserva/functions`) |
| Firebase Hosting | Publica el build estático del front-end | `FrontGT/gestaxis/firebase.json` |
| Firebase Functions | Ejecuta los dos back-ends Express como funciones HTTPS | `*/functions` |
| Firestore | Colección `reservas` (reservas) y `usuarios` (datos de usuario) | Reglas en `reserva/firestore.rules` |
| Firebase Auth | Alta y consulta de usuarios | Usado por los back-ends |
| Firebase Storage / Realtime Database | Configuradas con reglas, sin uso en el código | `reserva/storage.rules`, `reserva/database.rules.json` |

Cada back-end tiene el código dos veces: una copia en la raíz de su carpeta y otra dentro de `functions/`. Solo la de `functions/` es la que despliega Firebase, porque `firebase.json` declara `"source": "functions"`.

## Stack de tecnologías

Versiones tal como están declaradas en los `package.json`.

**Back-end (funciones)**

| Tecnología | Versión |
|------------|---------|
| Node.js (engines) | 20 |
| firebase-functions | ^4.3.1 |
| firebase-admin | ^11.8.0 |
| express | ^4.18.2 |
| cors | ^2.8.5 |
| body-parser | ^1.20.2 (solo `reserva`) |
| eslint / eslint-config-google | ^8.15.0 / ^0.14.0 (dev) |

**Back-end (copias en la raíz de cada app)**

| Tecnología | Versión |
|------------|---------|
| firebase-functions | ^4.6.0 |
| firebase-admin | ^12.0.0 |
| firebase-tools | ^13.0.3 (solo `usuarios`) |
| express | ^4.18.2 |

**Front-end**

| Tecnología | Versión |
|------------|---------|
| react / react-dom | ^18.2.0 |
| react-router-dom | ^6.22.0 |
| axios | ^1.6.7 |
| react-scripts (Create React App) | 5.0.1 |
| @testing-library/react | ^13.4.0 |
| web-vitals | ^2.1.4 |

## Estructura del proyecto

```
Serverless/
├── FrontGT/
│   └── gestaxis/                 # Front-end React (Create React App)
│       ├── public/               # index.html, favicon, manifest
│       ├── src/
│       │   ├── components/
│       │   │   ├── LoginForm.js
│       │   │   ├── RegistroForm.js
│       │   │   └── ReservaTaxiForm.js
│       │   ├── App.js            # Rutas: / (registro), /login, /reserva
│       │   └── index.js
│       ├── build/                # Build de producción ya generado (lo sirve Hosting)
│       ├── dockerfile            # Imagen Node 20 que compila y ejecuta la app
│       ├── firebase.json         # Hosting: public = "build"
│       └── .firebaserc           # Proyecto por defecto
├── usuarios/                     # Backend de autenticación
│   ├── functions/                # Código desplegable a Cloud Functions
│   │   ├── index.js              # exports.app = functions.https.onRequest(app)
│   │   ├── routes/               # login.js, registro.js
│   │   ├── controllers/          # loginController.js, registroController.js
│   │   ├── authMiddleware.js
│   │   └── package.json
│   ├── routes/ controllers/ middlewares/ models/   # Copia en la raíz (no desplegada)
│   ├── index.js                  # exports.app = functions.https.onRequest(app)
│   ├── firebase.json             # Functions + emuladores
│   ├── README.md                 # Nota mínima ("# Gestion_Taxi")
│   └── .firebaserc
├── reserva/                      # Backend de reservas
│   ├── functions/                # Código desplegable a Cloud Functions
│   │   ├── index.js              # exports.apps = functions.https.onRequest(app)
│   │   ├── routes/reservaRoutes.js
│   │   ├── controllers/reservaController.js
│   │   ├── model/reservaModel.js
│   │   ├── middlewares/authMiddleware.js
│   │   └── package.json
│   ├── controllers/ model/ routes/ middlewares/    # Copia en la raíz (no desplegada)
│   ├── index.js                  # exports.app = functions.https.onRequest(app)
│   ├── firestore.js              # Inicializa Admin SDK con serviceAccountKey.json
│   ├── firebase.json             # Functions, Firestore, Database, Storage, emuladores
│   ├── firestore.rules           # Lectura/escritura abiertas
│   ├── storage.rules             # Deniega todo
│   ├── database.rules.json       # Deniega todo
│   ├── firestore.indexes.json
│   └── .firebaserc
├── Open Nebula.txt               # Notas de instalación de OpenNebula (contexto, no es parte de la app)
└── SERVERLESS GCP.txt            # Notas de comandos de Firebase / GCP
```

## Requisitos previos

- Node.js 20 (lo exige `engines` en `*/functions/package.json`).
- npm.
- Firebase CLI: `npm install -g firebase-tools`.
- Una cuenta de Google/Firebase con acceso al proyecto `serverless-gt` (o tu propio proyecto).
- Una service account de Firebase con su archivo `serviceAccountKey.json` para el backend `usuarios` (ver [Configuración](#configuración)).

## Instalación

Cada aplicación tiene su propio `package.json`, así que se instala por separado:

```bash
# Front-end
cd FrontGT/gestaxis
npm install

# Backend usuarios (código desplegable)
cd usuarios/functions
npm install

# Backend reserva (código desplegable)
cd reserva/functions
npm install
```

Si quieres trabajar con las copias de la raíz de cada backend, instala también en `usuarios/` y `reserva/`.

## Configuración

### Proyecto de Firebase

Los tres `.firebaserc` apuntan al mismo proyecto por defecto:

```json
{ "projects": { "default": "serverless-gt" } }
```

Para usar otro proyecto, reemplaza `serverless-gt` por su ID o ejecuta `firebase use --add`.

### Service account

- `usuarios/functions/index.js` inicializa el Admin SDK con `admin.credential.cert("./serviceAccountKey.json")`. El archivo se descarga desde la consola de Firebase (Configuración del proyecto → Cuentas de servicio) y debe colocarse en `usuarios/functions/`.
- `reserva/firestore.js` (copia de la raíz) hace lo mismo con `./serviceAccountKey.json`.
- El controlador de `reserva/functions` usa `admin.initializeApp()` sin credenciales explícitas: en Cloud Functions toma las credenciales por defecto del entorno (ADC).

`serviceAccountKey.json` no está incluido en el repositorio. No lo subas con credenciales reales.

### Variables de entorno

No hay variables de entorno declaradas ni usadas en el código. La configuración se reduce a `.firebaserc`, a la service account y, en el front-end, a las URLs de las funciones escritas directamente en el código.

### Emuladores

Los puertos están definidos en cada `firebase.json`:

| Emulador | `usuarios` | `reserva` |
|----------|-----------|-----------|
| Auth | 9099 | 9104 |
| Functions | 5001 | 5004 |
| Firestore | 8090 | 8084 |
| Realtime Database | 9010 | 9004 |
| Storage | — | 9103 |
| UI | 7777 | 5050 |

Nota: en `reserva/firebase.json`, el emulador de Storage apunta `"rules": "firestore.rules"`.

## Ejecución local

### Front-end

```bash
cd FrontGT/gestaxis
npm start        # Create React App, http://localhost:3000
```

El servidor de desarrollo de Create React App escucha en el puerto 3000 por defecto (es el que expone el `dockerfile`). Las URLs de las funciones están fijas en el código, así que el front-end llama a producción salvo que las edites.

### Back-ends con emuladores

Desde la carpeta de cada backend (donde está su `firebase.json`):

```bash
# usuarios
cd usuarios
firebase emulators:start

# reserva
cd reserva
firebase emulators:start
```

También puedes emular solo funciones con el script `serve` de `*/functions/package.json`:

```bash
cd usuarios/functions
npm run serve    # firebase emulators:start --only functions
```

### Docker (solo front-end)

`FrontGT/gestaxis/dockerfile` usa `node:20`, ejecuta `npm install`, `npm run build` y luego `npm start`, exponiendo el puerto 3000.

## Despliegue

```bash
# 1. Autenticarse
firebase login

# 2. Front-end a Hosting (sirve la carpeta build/)
cd FrontGT/gestaxis
npm run build
firebase deploy --only hosting

# 3. Funciones de usuarios
cd usuarios
firebase deploy --only functions

# 4. Funciones y reglas de reserva
cd reserva
firebase deploy
```

`firebase deploy` en `reserva` despliega funciones, reglas de Firestore, de Realtime Database y de Storage, según su `firebase.json`. En `usuarios` solo hay funciones. El front-end solo tiene Hosting.

Las funciones desplegadas se llaman `app` (usuarios) y `apps` (reserva), por los `exports.app` y `exports.apps` de los respectivos `index.js`.

## Endpoints y funciones expuestas

Base en producción: `https://us-central1-serverless-gt.cloudfunctions.net`.

| Método | Función | Ruta Express | URL | Cuerpo esperado |
|--------|---------|--------------|-----|-----------------|
| POST | `app` | `/api/auth/registro` | `.../app/api/auth/registro` | `{ username, email, password }` |
| POST | `app` | `/api/auth/login` | `.../app/api/auth/login` | `{ email, password }` |
| POST | `apps` | `/api/reserva/reservar` | `.../apps/api/reserva/reservar` | `{ usuario, origen, destino }` |

Respuestas:

- Registro: `200` con `{ mensaje, id }` (o `400` si el usuario ya existe).
- Login: `200` con `{ message, uid, email }`.
- Reserva: `200` con `{ id, mensaje }`; `400` si faltan `usuario`, `origen` o `destino`.

La reserva se guarda en la colección `reservas` de Firestore con los campos `usuario`, `origen` y `destino`.

## Reglas de seguridad

| Archivo | Contenido |
|---------|-----------|
| `reserva/firestore.rules` | `allow read, write;` para todos los documentos (abierto). |
| `reserva/storage.rules` | `allow read, write: if false;` (deniega todo). |
| `reserva/database.rules.json` | `.read: false`, `.write: false`. |

## Limitaciones conocidas

- **Código duplicado**: cada backend existe en la raíz y en `functions/`; solo se despliega `functions/`. Las dos copias pueden divergir.
- **Autenticación de reservas sin efecto**: `reserva/*/middlewares/authMiddleware.js` solo llama a `next()`, sin validar token. La ruta `/reservar` queda sin autenticación real.
- **Login inseguro/incorrecto**: `usuarios/functions/controllers/loginController.js` hace `admin.auth().updateUser(uid, { password })`, es decir, cambia la contraseña enviada en lugar de verificarla. La copia de la raíz usa `admin.auth().comparePassword`, que no es una API del Admin SDK.
- **Reglas abiertas**: Firestore permite lectura/escritura a cualquiera en `reserva`.
- **Credenciales**: `serviceAccountKey.json` no está en el repo y es necesario para `usuarios/functions` (y para `reserva/firestore.js`).
- **Front-end acoplado a producción**: las URLs de las funciones están hardcodeadas en `src/components/*.js`; no hay configuración por entorno ni conexión a emuladores.
- **Scripts inexistentes**: `usuarios/functions/package.json` define `registro` y `login` como `node registro.js` / `node login.js`, archivos que no existen en el repo.
- **Sin tests reales**: los scripts `test` son placeholders (`echo "Error: no test specified" && exit 1`).
