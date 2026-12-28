# Rumbo-UNAB

Portal académico, calculadora de notas (escala chilena `1.0` a `7.0`), predictor de Examen Final y calendario interactivo para estudiantes de la **Universidad Andrés Bello (UNAB)**.

## Funcionalidades principales
- **Calculadora y predictor UNAB (`1.0` – `7.0`):**
  - Evaluaciones y controles ponderados al 100% de la Nota de Presentación.
  - Ponderación configurable por ramo de **% Presentación / % Examen Final** (por defecto `70% / 30%`).
  - **Nota de Eximición** configurable por ramo (por defecto `5.0`) con opción de *Sin eximición / Examen obligatorio*.
  - Soporte de punto o coma decimal (`5.4` o `5,4`), promedio actual excluyendo evaluaciones pendientes y cálculo automático de nota necesaria en evaluaciones pendientes y Examen Final.
  - Estados claros: **Ramo en curso**, **Eximido**, **Aprobado** (`>= 4.0`) y **Reprobado** (`< 4.0`).
- **Calendario interactivo:** vista mensual, detalle diario, reagendamiento rápido y eventos personalizados.
- **Multi-sede UNAB:** República, Casona de Las Condes, Bellavista, Antonio Varas, Viña del Mar y Concepción.
- **Horarios de consulta:** directorio público filtrable por sede y ramo, administrado desde el panel de administrador.
- **Importador de programas (PDF/DOCX/TXT):** reconoce Solemnes, Evaluaciones, Controles, Talleres, Examen Final y Eximición.
- **Sincronización cifrada E2E:** respaldo en Cloud Firestore con cifrado AES-GCM-256 en el navegador y modo local sin cuenta.
- **Tema claro y oscuro:** identidad institucional UNAB (Rojo, Azul Marino y Crema) con contraste WCAG AA.

## Archivos del repositorio
- `index.html`: aplicación web completa (HTML/CSS/JS).
- `firestore.rules`: reglas de seguridad de Cloud Firestore.
- `firestore.indexes.json`, `firebase.json`, `.firebaserc`: configuración para despliegues con Firebase CLI.
- `SETUP_FIREBASE_UNAB.md`: guía de referencia de configuración y administración en Firebase.
