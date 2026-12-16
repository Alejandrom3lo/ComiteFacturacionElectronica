# Comité Mensual de Facturación Electrónica — FE/RE Sinco

App del comité conectada a Cloud Firestore (proyecto `comitemensual`), con sincronización en tiempo real.

## Publicar en GitHub Pages

1. Crea un repositorio en https://github.com/new (por ejemplo `comite-fe`). Debe ser **público** para usar GitHub Pages en el plan gratuito.
2. Sube el archivo `index.html` de esta carpeta (botón "Add file" → "Upload files" → Commit).
3. Ve a **Settings → Pages**.
4. En "Build and deployment": Source = **Deploy from a branch**, Branch = **main**, carpeta **/ (root)** → **Save**.
5. Espera 1-2 minutos. Tu app quedará en:

   `https://TU_USUARIO.github.io/comite-fe/`

## Notas

- La configuración de Firebase (`firebaseConfig` dentro de `index.html`) es un identificador público del proyecto; la seguridad la dan las **reglas de Firestore**.
- Reglas recomendadas (Consola Firebase → Firestore → Reglas):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /comitesFE/{doc} {
      allow read, write: if true;
    }
  }
}
```

- Cualquier persona con el enlace puede leer y escribir en la agenda. Para restringirlo al equipo, agregar Firebase Authentication (inicio de sesión con Google) y ajustar las reglas.
- Para actualizar la app: edita/reemplaza `index.html` en el repositorio y GitHub Pages se redespliega solo.

## Presentación del comité

La pestaña **Presentación** de la vista Comité (también se abre con `#/presentacion`) es un tablero para el Comité ABR con dos partes: **El mes en cifras** y **Logros**. Las cifras de la agenda (temas, nuevos, estados, áreas) se calculan del comité actual; la migración a .NET 10 y los logros son notas fijas en la constante `PRESENTACION` de `index.html`: actualízala cada mes. La versión del mes sale como *Pendiente* hasta que el comité tenga release. No guarda nada en Firestore.

## Referencias a Azure DevOps

Si el texto de un tema contiene `HU 12345`, se enlaza al work item en `dev.azure.com/sincosoftsas/FE`. Las referencias `HD` se resaltan sin enlace.

## Datos que la app ya no usa

El documento `comitesFE/main` puede tener las listas `tareas` y `miembros` (y `tareas` dentro de comités antiguos). La app ya no las muestra ni las modifica, pero las conserva tal cual en cada guardado.

## Restringir el acceso (pendiente, requiere la consola de Firebase)

Hoy cualquiera con el enlace puede leer y escribir. Para limitarlo al equipo:

1. En la consola de Firebase: **Authentication → Sign-in method → Google → Habilitar** y agregar el dominio de GitHub Pages en "Dominios autorizados".
2. Cambiar las reglas de Firestore a `allow read, write: if request.auth != null && request.auth.token.email.matches('.*@sinco[.]co');`.
3. Agregar en `index.html` el SDK `firebase-auth-compat.js` y un botón de inicio de sesión con `GoogleAuthProvider` antes de suscribirse a Firestore.

Mientras no se haga el paso 1, no debe cambiarse el código: la app dejaría de cargar para todos.
