# GUIA FIREBASE - ChefPresupuesto

## 1. Crear proyecto en Firebase

1. Andá a https://console.firebase.google.com
2. Crear un proyecto → Nombre: `chef-presupuesto` → Continuar
3. Deshabilitar Google Analytics (opcional) → Crear proyecto

## 2. Obtener configuracion de Firebase

1. En Firebase Console → ⚙️ Configuracion del proyecto → General
2. En "Tus aplicaciones" → Agregar app → Web
3. Copiar el objeto `firebaseConfig` y pegarlo en `chef_presupuesto2.html`
   - Reemplazar las lineas 156-163 del archivo

## 3. Habilitar Authentication

1. Firebase Console → Build → Authentication → Get started
2. Pestana **Sign-in method** → Habilitar **Email/Password** → Guardar

## 4. Crear Firestore Database

1. Firebase Console → Build → Firestore Database → Create database
2. Elegir ubicacion → Siguiente
3. Elegir **Modo de prueba** → Crear

## 5. Reglas de seguridad (OBLIGATORIO)

En Firestore Database → Rules, reemplazar por:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Esto asegura que cada usuario solo vea y edite sus propios datos.

## 6. Opcion A — Subir a Firebase Hosting (recomendado por que ya usas Firebase)

1. Instalar Firebase CLI: `npm install -g firebase-tools`
2. En la carpeta del proyecto: `firebase login`
3. `firebase init hosting`
   - Elegir proyecto existente: `presupuesto-chef`
   - Carpeta publica: escribir `chef`
   - Configurar como SPA: No
   - Sobrescribir index.html: No
4. Subir: `firebase deploy`
5. La app queda en `https://presupuesto-chef.web.app`
6. **No hace falta agregar dominios autorizados** — Firebase lo hace solo

## 6. Opcion B — Subir a Netlify (como esta ahora)

1. Andá a https://app.netlify.com
2. Iniciar sesion (Google, GitHub o email)
3. Arrastrar `chef_presupuesto2.html` a "Drag and drop your site folder here"
4. Te va a preguntar si renombrarlo a `index.html` — **decile que si**
5. Copiar la URL que te da Netlify (ej: `https://relaxed-starlight-61ce8b.netlify.app`)

## 7. ⚠️ FUNDAMENTAL — Agregar dominio autorizado en Firebase (SOLO para Netlify)

**Si subiste a Netlify (Opcion B) es OBLIGATORIO hacer esto.** Si no, Firebase rechaza el login.

1. Firebase Console → Authentication → Settings → Authorized domains
2. Agregar dominio: el que te dio Netlify (ej: `relaxed-starlight-61ce8b.netlify.app`)

**Por que?** Firebase solo permite login desde dominios que autorices explicitamente. `localhost` ya esta autorizado por defecto para desarrollo, y los dominios de Firebase (`*.firebaseapp.com`, `*.web.app`) tambien. Pero Netlify es un dominio externo, asi que tenes que agregarlo a mano. Sin este paso, cualquier intento de login falla.

## 8. Compartir la app

Pasar la URL de Netlify a los usuarios. Cada uno:
- Abre la URL
- Hace clic en **Registrarse**
- Crea su cuenta con mail y contrasena
- Usa la app con sus propios datos (separados de los demas)

## ¿Hace falta pasar a produccion?

**No por ahora.** Mientras tengas las reglas de seguridad del paso 5, Firestore funciona bien en modo prueba para pocos usuarios. Firebase te va a avisar cuando quieras escalar, pero para uso normal no hace falta cambiar nada.

## Resumen del flujo

1. Usuario abre la URL de Netlify
2. Se registra con mail + contrasena
3. Firebase crea su cuenta en Authentication (uid unico)
4. La app guarda sus datos en Firestore en `usuarios/{su-uid}`
5. Cada vez que abre la app, Firebase lo autentica y carga solo sus datos
6. Nunca ve datos de otro usuario
