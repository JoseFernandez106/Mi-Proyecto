# José Fernández — Sitio Web Profesional (HTML + CSS + JS + Firebase)

## Qué incluye este proyecto
- **SPA sin recargas:** Navegación instantánea entre Inicio, Acerca de mí, Servicios, Tienda de Cursos, Contacto, Perfil y Panel Admin.
- **3 Temas:** Oscuro (`dark`), Claro (`light`) y Clásico (`classic`).
- **Multilenguaje:** Español (`ES`) e Inglés (`EN`).
- **Firebase ya configurado** con tu `firebaseConfig`:
  - Autenticación con Correo/Contraseña, Google, GitHub y recuperación de contraseña.
  - Base de datos Firestore para bloques editables, cursos y estadísticas.
- **Panel Admin visual (tipo Wix):** Solo accesible para:
  - `contacto@josefernandez.dpdns.org`
  - `fernandezsuarezjosedavid.106@gmail.com`
- **Contacto directo (`mailto:`):** Al enviar el formulario, abre automáticamente Gmail o la app de correo del visitante dirigida a `contacto@josefernandez.dpdns.org`.

## Pasos rápidos en Firebase Console
1. En **Authentication → Sign-in method**, habilita:
   - Email/Password
   - Google
   - GitHub (opcional: requiere OAuth App de GitHub)
2. En **Authentication → Settings → Authorized domains**, agrega `josefernandez.dpdns.org` y `josefernandez106.github.io`.
3. En **Firestore Database**, crea la base de datos y copia las reglas del archivo `firestore.rules`.
4. Sube el contenido de esta carpeta a tu repositorio de **GitHub Pages** y ¡listo!
