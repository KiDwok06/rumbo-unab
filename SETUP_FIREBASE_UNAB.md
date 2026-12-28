# Configuración de Firebase para Rumbo-UNAB

Esta guía describe paso a paso cómo crear un proyecto Firebase completamente nuevo e independiente para **Rumbo-UNAB**, activar **Authentication** y **Cloud Firestore**, conectar tus credenciales en `index.html` y publicar las reglas de seguridad (`firestore.rules`).

---

## 1. Crear un proyecto nuevo en Firebase Console

1. Ingresa a [Firebase Console](https://console.firebase.google.com/) con tu cuenta de Google.
2. Haz clic en **Agregar proyecto** (*Add project*).
3. Asigna un nombre al proyecto, por ejemplo: **`rumbo-unab`** (verifica que el ID del proyecto sea nuevo y distinto a `rumbo-usm`).
4. (Opcional) Activa o desactiva Google Analytics según prefieras y haz clic en **Crear proyecto**.

---

## 2. Registrar la aplicación Web y obtener `firebaseConfig`

1. Dentro de tu proyecto `rumbo-unab`, abre **Configuración del proyecto** (ícono de engranaje ⚙️ en la barra lateral → *Project settings*).
2. En la sección **Tus apps**, haz clic en el ícono **Web (`</>`)**.
3. Dale un apodo, por ejemplo `Rumbo-UNAB Web`, y haz clic en **Registrar app**.
4. Copia el objeto `firebaseConfig` que entrega Firebase (contiene `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId` y `measurementId`).

---

## 3. Pegar `firebaseConfig` en `index.html`

1. Abre [`index.html`](index.html) y busca el bloque `const firebaseConfig = { ... };`.
2. Reemplaza los valores placeholder (`"TU_API_KEY_UNAB"`, `"TU_PROJECT_ID_UNAB"`, etc.) por los valores reales de tu nuevo proyecto:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "rumbo-unab.firebaseapp.com",
  projectId: "rumbo-unab",
  storageBucket: "rumbo-unab.firebasestorage.app",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef123456",
  measurementId: "G-XXXXXXXXXX"
};
```

> **Nota:** Mientras los placeholders `TU_*` sigan presentes, Rumbo-UNAB funcionará en **modo local (sin cuenta)** sin generar errores de red. En cuanto pegues las credenciales reales, el inicio de sesión y la sincronización cifrada E2E se activarán automáticamente.

---

## 4. Activar Firebase Authentication (Correo / Contraseña)

1. En Firebase Console, ve a **Compilación → Authentication** y haz clic en **Comenzar**.
2. En la pestaña **Sign-in method**, selecciona **Correo electrónico/contraseña** (*Email/Password*).
3. Activa la primera opción (**Correo electrónico/contraseña**) y guarda los cambios.
4. En **Authentication → Settings → Authorized domains**, agrega el dominio donde hospedarás Rumbo-UNAB (por ejemplo, `tu-usuario.github.io` o tu dominio personalizado; `localhost` ya viene autorizado por defecto).

---

## 5. Crear la base de datos Cloud Firestore

1. En Firebase Console, ve a **Compilación → Firestore Database** y haz clic en **Crear base de datos**.
2. Elige la ubicación más cercana (por ejemplo, `southamerica-east1` — São Paulo o `us-central1`).
3. Selecciona **Iniciar en modo de producción** y haz clic en **Crear**.

Las colecciones que utiliza Rumbo-UNAB se crean automáticamente al usar la app:
- `/catalog/{courseId}`: catálogo global base de asignaturas UNAB (lectura pública, escritura solo admin).
- `/catalogSemesters/{semesterId}`: catálogo versionado por periodo (`2026-2`, `2027-VERANO`, `2027-1`, etc.; lectura pública, escritura solo admin).
- `/consultations/{consultationId}`: directorio de horarios de consulta por sede UNAB (lectura pública, escritura solo admin).
- `/users/{userId}`: bóveda privada cifrada E2E (AES-GCM-256) por usuario (acceso estricto solo al propietario `request.auth.uid == userId`).

---

## 6. Publicar `firestore.rules`

Tienes dos formas de publicar las reglas incluidas en [`firestore.rules`](firestore.rules):

### Opción A — Directamente desde Firebase Console (más rápido)
1. En Firebase Console, abre **Firestore Database → Reglas** (*Rules*).
2. Copia el contenido completo de [`firestore.rules`](firestore.rules) y pégalo en el editor reemplazando las reglas por defecto.
3. Haz clic en **Publicar** (*Publish*).

### Opción B — Con Firebase CLI
```bash
npm install -g firebase-tools
firebase login
firebase use --add   # Selecciona tu proyecto rumbo-unab
firebase deploy --only firestore:rules
```

---

## 7. Configurar los 2 correos de Administrador (tú y tu hermana)

El sistema multi-admin exige que el correo administrador esté listado tanto en el frontend como en `firestore.rules`, y además tenga el correo verificado (`email_verified == true`) en Firebase Auth.

1. **En `index.html`** (busca `const ADMIN_EMAILS`):
   ```js
   const ADMIN_EMAILS = [
     "jorqueragaspar58@gmail.com",
     "correo.hermana@ejemplo.com" // Reemplazar con el correo real de tu hermana
   ];
   ```
2. **En `firestore.rules`** (busca `function isAdmin()`):
   ```cel
   function isAdmin() {
     return request.auth != null
       && request.auth.token.email_verified == true
       && request.auth.token.email in [
         'jorqueragaspar58@gmail.com',
         'correo.hermana@ejemplo.com'
       ];
   }
   ```
3. **Publica nuevamente `firestore.rules`** en Firebase Console después de agregar el segundo correo.
4. **Verifica el correo del administrador:** al iniciar sesión por primera vez con una cuenta admin en Rumbo-UNAB, abre el panel **⚙️ Administrador** y haz clic en **Reenviar verificación** si aparece el aviso de correo no verificado; abre el enlace recibido en tu correo y vuelve a iniciar sesión.

---

## 8. Verificación rápida post-configuración

1. Abre `index.html` desde `http://localhost` o desde tu URL HTTPS (por ejemplo, GitHub Pages o Firebase Hosting) para habilitar Web Crypto (AES-GCM-256).
2. Registra una cuenta admin (con un correo en `ADMIN_EMAILS`) y verifica el correo electrónico.
3. Abre **⚙️ Administrador**, crea un ramo de prueba o importa un programa UNAB en PDF y confirma que aparece en Firestore bajo `/catalogSemesters/{periodo}` y `/catalog`.
4. Inicia sesión con una cuenta de estudiante normal y confirma que puede leer el catálogo, guardar sus notas cifradas en `/users/{uid}` y que el botón de Administrador permanece oculto.
