# Cómo publicar el sistema en Netlify
## (Accesible desde cualquier PC o celular con internet)

---

## PASO 1 — Crear cuenta en GitHub (gratis)

1. Abre tu navegador y ve a: **https://github.com**
2. Haz clic en **"Sign up"** (esquina superior derecha)
3. Ingresa:
   - Tu correo electrónico
   - Una contraseña
   - Un nombre de usuario (ej: `fumisa-cacao`)
4. Verifica tu correo cuando GitHub te envíe un mensaje
5. Elige el plan **Free** (gratis)

---

## PASO 2 — Crear un repositorio en GitHub

1. Una vez dentro de GitHub, haz clic en el botón verde **"New"** o en **"+"** arriba a la derecha
2. Llena el formulario:
   - **Repository name:** `control-cacao`
   - **Description:** Sistema de Control de Cacao FUMISA
   - Selecciona **Public**
   - Marca ✅ **"Add a README file"**
3. Haz clic en **"Create repository"**

---

## PASO 3 — Subir los archivos del sistema a GitHub

1. Dentro del repositorio que creaste, haz clic en **"uploading an existing file"**
   (o en **"Add file" → "Upload files"**)
2. Abre el Explorador de Windows y navega a:
   ```
   C:\Users\Ing. Luis Moran\OneDrive\Documentos\control-cacao\sistema\
   ```
3. **Selecciona TODOS los archivos y carpetas** de esa carpeta:
   - `index.html`
   - `netlify.toml`
   - Carpeta `css/`
   - Carpeta `js/`
4. Arrástralos todos al navegador donde está GitHub
5. En la parte de abajo escribe: `Subida inicial del sistema` y haz clic en **"Commit changes"**
6. Espera a que termine de subir

---

## PASO 4 — Crear cuenta en Netlify (gratis)

1. Ve a: **https://www.netlify.com**
2. Haz clic en **"Sign up"**
3. Elige **"Sign up with GitHub"** — esto conecta Netlify con tu cuenta de GitHub automáticamente
4. Autoriza la conexión cuando te lo pida

---

## PASO 5 — Publicar el sistema en Netlify

1. Dentro de Netlify, haz clic en **"Add new site"** → **"Import an existing project"**
2. Selecciona **"Deploy with GitHub"**
3. Autoriza Netlify a acceder a tus repositorios
4. Busca y selecciona el repositorio **`control-cacao`**
5. En la configuración de despliegue:
   - **Branch to deploy:** `main`
   - **Build command:** (dejar en blanco)
   - **Publish directory:** `.` (un punto)
6. Haz clic en **"Deploy site"**
7. Espera 1-2 minutos mientras Netlify publica el sitio

---

## PASO 6 — Obtener tu URL

Cuando termine, Netlify te dará una URL como:
```
https://nombre-aleatorio-123.netlify.app
```

Puedes cambiarla a algo más fácil:
1. Ve a **"Site settings"** → **"Change site name"**
2. Escribe: `fumisa-control-cacao`
3. Tu URL quedará: **https://fumisa-control-cacao.netlify.app**

---

## PASO 7 — Compartir con tu equipo

Comparte esa URL con todos en tu empresa.
Cualquier persona con internet puede acceder desde:
- Computadora de oficina
- Laptop
- Celular o tablet

**Usuarios del sistema:**
| Usuario   | Contraseña | Rol            |
|-----------|------------|----------------|
| admin     | admin123   | Administrador  |
| operador  | op123      | Operador       |

> ⚠️ **Importante:** Cambia las contraseñas después del primer ingreso
> desde el módulo **Administración → Usuarios**

---

## Actualizar el sistema cuando hagas cambios

Cuando modifiques algo en los archivos locales:
1. Ve a GitHub → tu repositorio `control-cacao`
2. Haz clic en el archivo que quieres actualizar
3. Haz clic en el ícono del lápiz ✏️ (Edit)
4. Pega el nuevo contenido
5. Haz clic en **"Commit changes"**
6. Netlify se actualiza automáticamente en 1-2 minutos

---

## ¿Problemas?

Escríbele al soporte en el chat del sistema o contacta al desarrollador.
