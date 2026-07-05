# Guía de Subida a GitHub — Paso a paso

## Requisitos previos

- Cuenta en [github.com](https://github.com) (gratis)
- [Git](https://git-scm.com/downloads) instalado en tu computadora
- O usar la interfaz web de GitHub (sin instalar nada)

---

## Opción A — Interfaz web de GitHub (más fácil, sin instalar Git)

### 1. Crear el repositorio

1. Ve a [github.com](https://github.com) e inicia sesión
2. Clic en el botón **"+"** (esquina superior derecha) → **"New repository"**
3. Completa:
   - **Repository name:** `satellite-track`
   - **Description:** `Plataforma de mantenimiento predictivo para transporte minero`
   - Marca **Public** (necesario para GitHub Pages gratis)
   - Marca ✅ **"Add a README file"**
4. Clic en **"Create repository"**

### 2. Subir los archivos

1. En tu repositorio recién creado, clic en **"Add file"** → **"Upload files"**
2. Arrastra o selecciona todos los archivos de esta carpeta:
   - `index.html`
   - `README.md` (reemplaza el que se creó automáticamente)
   - `CONTEXT.md`
   - `.gitignore`
3. Para subir la carpeta `.github/workflows/deploy.yml`:
   - Clic en **"Add file"** → **"Create new file"**
   - En el nombre escribe: `.github/workflows/deploy.yml`
   - Pega el contenido del archivo `deploy.yml`
   - Clic en **"Commit changes"**
4. En el commit message escribe: `feat: initial deploy SATELLITE-TRACK v2.4`
5. Clic en **"Commit changes"**

### 3. Activar GitHub Pages

1. Ve a **Settings** (pestaña en tu repositorio)
2. En el menú lateral izquierdo clic en **"Pages"**
3. En **"Source"** selecciona **"GitHub Actions"**
4. Listo — el deploy se activa automáticamente

### 4. Ver tu app en vivo

Espera ~1 minuto y entra a:
```
https://TU-USUARIO.github.io/satellite-track/
```
(reemplaza `TU-USUARIO` con tu nombre de usuario de GitHub)

---

## Opción B — Terminal con Git (más rápido si tienes Git instalado)

```bash
# 1. Entra a la carpeta del proyecto
cd satellite-track/

# 2. Inicializa Git
git init
git branch -M main

# 3. Agrega todos los archivos
git add .

# 4. Primer commit
git commit -m "feat: initial deploy SATELLITE-TRACK v2.4"

# 5. Conecta con tu repositorio de GitHub
#    (primero créalo vacío en github.com sin README)
git remote add origin https://github.com/TU-USUARIO/satellite-track.git

# 6. Sube el código
git push -u origin main
```

Después activa GitHub Pages:
- **Settings → Pages → Source → GitHub Actions**

---

## Verificar el deploy

1. Ve a la pestaña **"Actions"** de tu repositorio
2. Verás el workflow **"Deploy to GitHub Pages"** ejecutándose
3. Cuando aparezca ✅ verde, tu app está en vivo

Si el workflow falla, ve a **Settings → Pages** y verifica que Source sea **"GitHub Actions"**.

---

## Actualizar la app en el futuro

### Con interfaz web:
1. Ve al archivo que quieres editar en GitHub
2. Clic en el ícono de lápiz ✏️
3. Edita y haz commit → el deploy se ejecuta solo

### Con terminal:
```bash
# Edita index.html con cualquier editor
git add index.html
git commit -m "fix: descripción del cambio"
git push
```

---

## Dominio personalizado (opcional)

Si tienes un dominio propio (ej. `miempresa.com`):

1. **Settings → Pages → Custom domain**
2. Escribe tu dominio y guarda
3. En tu proveedor de dominio, agrega un registro CNAME:
   - **Nombre:** `www` (o el subdominio que quieras)
   - **Valor:** `TU-USUARIO.github.io`

---

## Estructura final del repositorio

```
satellite-track/
├── .github/
│   └── workflows/
│       └── deploy.yml      ← GitHub Actions (deploy automático)
├── index.html              ← La aplicación completa
├── README.md               ← Documentación del proyecto
├── CONTEXT.md              ← Contexto técnico para desarrollo
├── DEPLOY-GUIDE.md         ← Esta guía
└── .gitignore              ← Archivos ignorados por Git
```

---

## Solución de problemas frecuentes

**La página muestra 404:**
- Verifica que el archivo se llame exactamente `index.html` (minúsculas)
- Verifica que GitHub Pages esté activado en Settings → Pages

**El workflow falla:**
- Ve a Actions → clic en el workflow fallido → lee el error
- El error más común es que Pages no esté configurado con "GitHub Actions" como Source

**Los íconos no cargan:**
- Verifica que tienes conexión a internet (la app carga íconos desde CDN)
- Si necesitas modo offline, solicita la versión con todo incrustado

**Las fuentes se ven diferentes:**
- Normal en la primera carga — Google Fonts tarda un segundo en cargar
- Se normaliza en cargas siguientes (quedan en caché del navegador)
