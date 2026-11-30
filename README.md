# FutFem11

Web estática (HTML + JS, sin build ni dependencias). Se despliega tal cual en Vercel.

## Estructura
- `index.html` → la web (juegos Top 10 y Trayectoria)
- `data/retos.js` → los 31 retos de diciembre 2026 (Top 10 y Trayectoria)
- `img/equipos/` → un escudo por equipo, con el nombre de `LISTA_EQUIPOS.txt` (p. ej. `fc-barcelona.webp`)
- `img/jugadoras/` → una foto por jugadora, con el nombre de `LISTA_JUGADORAS.txt` (p. ej. `alexia-putellas.webp`)
- `vercel.json` → caché

Si falta un escudo se dibuja uno provisional con las iniciales; si falta una foto sale la inicial
de la jugadora. Formato recomendado: .webp (también acepta .png, .jpg y .jpeg).

## Reto diario
No hay que redesplegar cada día: los 31 días ya están en `data/retos.js` y la web elige el de hoy
según la fecha de España (cambia a las 0:00). Si se acaban las fechas, el ciclo se repite.
Para enero: añade entradas nuevas a `data/retos.js` (misma estructura, con su `fecha`) y haz commit.

## Subir a GitHub
1. Crea un repositorio nuevo en github.com (vacío, sin README).
2. "Add file → Upload files": arrastra TODO el contenido de esta carpeta (incluida `data` e `img`) y haz Commit.

## Publicar en Vercel
1. vercel.com → "Add New… → Project" → importa el repositorio de GitHub.
2. Framework Preset: **Other**. Build Command y Output Directory: vacíos. Deploy.
3. Cada commit nuevo en GitHub se publica solo (así se suben las fotos y los retos de enero).
