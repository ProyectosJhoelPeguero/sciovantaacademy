# Kit del Estudiante — Módulo 1 (Sciovanta Academy)

Versión independiente, interactiva y lista para imprimir/PDF del **Kit del Estudiante — Módulo 1** (*Protección Radiológica para Personal de Salud*), sin barra ni enlaces de `claude.ai`.

## Archivos
- `kit-m1.html` — Archivo principal autocontenido (HTML + CSS + JS).
- `index.html` — Copia idéntica para servir automáticamente como portada.

## Publicar sin tu usuario/organización de GitHub en la URL (Opción B)

Repositorio fuente: `https://github.com/ProyectosJhoelPeguero/sciovantaacademy`

### Cloudflare Pages (recomendado, gratis)
1. Entra a [dash.cloudflare.com](https://dash.cloudflare.com/) → **Workers & Pages → Create → Pages → Connect to Git**.
2. Selecciona el repositorio `ProyectosJhoelPeguero/sciovantaacademy`.
3. Configuración de compilación:
   - **Project name:** `sciovantaacademy`
   - **Production branch:** `main`
   - **Build command:** *(dejar en blanco)*
   - **Build output directory:** `/`
4. Haz clic en **Save and Deploy**. Tu URL limpia será:
   - `https://sciovantaacademy.pages.dev/kit-m1.html`

### Netlify (alternativa igual de rápida, gratis)
1. Entra a [app.netlify.com](https://app.netlify.com/) → **Add new site → Import an existing project** (o arrastra la carpeta `kit-web` en **Deploy manually**).
2. Selecciona `ProyectosJhoelPeguero/sciovantaacademy` (rama `main`, *Build command* vacío, *Publish directory* `.`).
3. En **Site configuration → Change site name**, elige `sciovantaacademy`. Tu URL limpia será:
   - `https://sciovantaacademy.netlify.app/kit-m1.html`
