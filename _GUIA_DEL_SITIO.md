# Guía completa de tomasjarufe.site

> **Para quien siga trabajando en este sitio (persona o IA):** léelo entero antes de tocar nada.
> Aquí está cómo se publica la página, cómo está armada, los colores y las reglas para no romper nada.
> Este archivo empieza con `_`, así que **no se publica** en el sitio: es solo para trabajar.
>
> Última actualización: 19 de diciembre de 2026.

---

## 1. Qué es el sitio

Es el sitio personal de **Tomás Jarufe Urzúa**, estudiante de Ingeniería Civil Industrial en la Universidad
Técnica Federico Santa María (USM), Valparaíso, Chile. Tiene tres usos:

1. **CV / portafolio:** sobre mí, proyectos (Vectigal), experiencia, educación, logros y habilidades.
2. **Material de estudio para compañeros:** PDF de apuntes, ensayos, pautas y guías, ordenados por ramo.
3. **Herramientas interactivas:** calculadora de promedio, preguntas conceptuales de Física con
   animaciones y la guía interactiva de ICOFI.

- **Dominio principal:** https://tomasjarufe.site (GitHub Pages)
- **Copia para la red eduroam** (que bloquea el dominio principal): https://tomasjarufe.tomasjarufeurzua.workers.dev (Cloudflare)
- **Repositorio:** `tomasjarufeurzua-lab/tomasjarufeurzua-lab.github.io` en GitHub
- **Idioma de todo el sitio:** español de Chile (textos, comentarios del código y mensajes de commit).

---

## 2. Cómo se publica (lo más importante)

### La rama que publica
- **Todo se publica desde la rama `claude/youthful-mayer-nwoi6w`.** Cada `push` a esa rama actualiza
  tomasjarufe.site en unos 50 segundos (GitHub Pages) y también la copia de Cloudflare.
- La rama por defecto del repositorio es `claude/hola-2s1w9p`, pero **no** es la que se ve en el sitio.
  Existe un pull request (#2) de `claude/youthful-mayer-nwoi6w` hacia `claude/hola-2s1w9p`: **no hace falta
  fusionarlo** para que algo se vea; basta con subir a `claude/youthful-mayer-nwoi6w`.
- No hay proceso de compilación ni dependencias: es HTML, CSS y JavaScript puros. Lo que está en el
  repositorio es lo que se sirve.

### Las dos copias
| Copia | Quién la arma | Notas |
|---|---|---|
| **GitHub Pages** (tomasjarufe.site) | GitHub, con Jekyll | `CNAME` contiene `tomasjarufe.site`. Jekyll genera `material.json` (la lista de PDF). |
| **Cloudflare** (workers.dev) | `python3 _cloudflare_build.py` copia todo a `_cf/` y escribe `material.json` | `wrangler.jsonc` la configura. El Worker `_worker/index.js` atiende `/api/*`. |

### Qué se publica y qué no
- **Todo archivo o carpeta cuyo nombre empieza con `_` o `.` NO se publica** (regla de Jekyll, y el script
  de Cloudflare la imita). Por eso existen `_worker/`, `_cloudflare_build.py`, `_verificar_icofi_c3*` y esta guía.
- `.gitignore` excluye `_cf/`, `.wrangler/`, `node_modules/` y `material_icofi/` (material de trabajo privado).
- `robots.txt` le pide a los buscadores no indexar `/r/` (enlaces privados de PDF).

### Caché de los archivos
- `material.json` trae la fecha de la última publicación; la página la agrega a cada enlace de PDF como
  `?v=...`. Así, si se **reemplaza** un PDF con el mismo nombre, todos descargan la versión nueva.
- Las subpáginas (`conceptuales-c3/`, `estudio/icofi-c3/`) cargan sus `.js` con `?v=N`. **Si cambias un
  `.js` de una subpágina, sube ese número en su `index.html`**, o el navegador puede seguir usando el viejo.

---

## 3. Mapa del repositorio

```
/
├── index.html                  Página principal (todo en un archivo: HTML + CSS + JS, ~2.650 líneas)
├── 404.html                    Página "no encontrada"
├── cifrar.html                 Herramienta para cifrar el contenido de las secciones con clave
├── privado.enc.json            Contenido cifrado de la sección privada
├── skills.enc.json             Contenido cifrado de la sección "Skills"
├── material.json               Plantilla Jekyll que genera la lista de archivos de material/
├── material/                   TODOS los PDF de estudio (ver sección 6)
├── conceptuales-c3/            Preguntas conceptuales de Física (Certamen 3) con animaciones
├── estudio/icofi-c3/           Guía interactiva de ICOFI (Certamen 3)
├── img/                        preview.png (vista previa al compartir), toxic-data.jpg (libro), vectigal.webp, abyss.webp
├── r/<código>/                 PDF compartidos solo por enlace (no aparecen en la página)
├── CNAME                       tomasjarufe.site
├── robots.txt                  Bloquea /r/
├── wrangler.jsonc              Configuración de Cloudflare (Worker + base D1 "avisos")
├── _worker/index.js            Worker de Cloudflare: votos, reportes y panel (no se publica)
├── _cloudflare_build.py        Arma la copia de Cloudflare (no se publica)
├── _verificar_icofi_c3.mjs     Verificador de las respuestas de la guía ICOFI (no se publica)
├── _verificar_icofi_c3/        Módulos del verificador (no se publica)
├── CLAUDE.md, .rtk/            Configuración de una herramienta de la sesión anterior (se puede ignorar)
└── _GUIA_DEL_SITIO.md          Esta guía (no se publica)
```

---

## 4. La página principal (`index.html`)

Todo está en un solo archivo, en este orden: `<head>` con metadatos → `<style>` con todo el CSS →
el HTML → varios `<script>` al final. El código está comentado en español.

### 4.1 Distribución
- **Computador (≥ 1024 px):** dos columnas. A la izquierda (`<header class="side">`, fija) van el nombre,
  la descripción, los botones de la portada, el índice de secciones (`nav.toc`) y los íconos de redes.
  A la derecha (`<main>`), las secciones una tras otra. El índice marca la sección que se está viendo.
  En notebooks bajos (alto ≤ 900 px) la columna izquierda se compacta.
- **Celular y tablet (< 1024 px):** al entrar solo se ve la portada (nombre, descripción, redes y
  botones), y **todo debe caber en la pantalla sin bajar**. Los tamaños se ajustan a la altura visible
  con unidades `dvh` (bloque CSS "Celular: la portada entera… cabe en la pantalla"). Un botón de menú (☰)
  arriba a la izquierda abre cada sección por separado (script "Menú plegable para celular y tablet").
- **Pantallas muy grandes (≥ 1800 px y ≥ 2400 px):** todo un poco más grande y más ancho.
- **Al imprimir:** sale como un CV en blanco y negro (sin material, calculadora ni botones).

### 4.2 Secciones (en orden) y su `id`
| Sección | `id` | Contenido |
|---|---|---|
| Sobre mí | `sobre-mi` | 4 párrafos + "Leyendo ahora" (Toxic Data, Nexus) |
| Proyectos | `proyectos` | Tarjetas destacadas, en este orden: **Abyss: Last Shift** (juego hecho con IA, Astra 6.3, para Astra Games de YC Labs; botón ▶ sobre la imagen) y **Vectigal** (vectigal.cl) |
| Experiencia | `experiencia` | Ayudante de Álgebra Lineal (Matemática, sept 2026–hoy); Ayudante de Física (mar–ago 2026) |
| Educación | `educacion` | USM (2025–hoy); Lycée Jean D'Alembert, Bac francés (2020–2024) |
| Logros | `logros` | Beca Excellence-Major (AEFE), 1000 en M1 PAES, 20/20 en el Bac, certificaciones de Anthropic |
| Habilidades | `habilidades` | Aptitudes e idiomas + enlace a LinkedIn |
| Material | `material` | Videos cortos (Instagram @math_scroll), aviso eduroam, lista de PDF, secciones con clave |
| Calculadora | `calculadora` | Calculadora de promedio por ramo |

**Para agregar una sección nueva:** se necesitan 3 cosas. (1) El `<section id="...">` dentro de
`<main>`. (2) Un `<li>` en `nav.toc`. (3) Agregar el `id` en el script del menú de celular: la lista
`SOBRE_MI` (si va con las secciones del CV) o el objeto `PAGINAS`.

### 4.3 Botones de la portada
Están **duplicados**: una copia en `.go-fila.go-desktop` (computador) y otra en `.go-fila.go-mobile`
(celular). **Siempre hay que cambiar los dos.**
- **"Ver apuntes y material ↓"** (dorado, clase `go-material`): baja a la sección Material. Fijo.
- **Botón azul** (clase `go-material go-azul`): se usa para lo más urgente de la semana, por ejemplo una
  pauta, un simulacro o una guía. Hoy dice **"Estudio ICOFI interactivo"** y lleva a `/estudio/icofi-c3/`.
- **Botón temporal** (clase `go-temporal`, oculto con `hidden`): un script al final de la página lo
  muestra **en lugar del botón ICOFI** hasta una fecha y hora (`LIMITE`). Hoy apunta a "Ver precertamen
  estadística", con fecha límite 26 nov 2026, que ya pasó, así que no se ve.
- Si se agregan botones, revisa en celular que la portada siga cabiendo sin bajar.

### 4.4 Scripts al final de `index.html`
1. **Columna izquierda en computador:** se desplaza con la página si no cabe de alto.
2. **Luz que sigue al mouse** y **marca en el índice la sección visible**.
3. **Lista de material** (el más grande): lee `material.json` y arma la sección Material (ver sección 6).
4. **Calculadora de promedio** (ver sección 7).
5. **Menú plegable de celular.**
6. **Secciones con clave** (ver sección 8).
7. **Servicios del Worker:** "¿Te sirvió?", reportar errores y panel privado (ver sección 9).
8. **Botón temporal de la portada.**

---

## 5. Diseño: colores, tipografía y componentes

### 5.1 Estilo general
**Gris metalizado oscuro**, inspirado en el "Machine Gray" de Mazda, con **acentos turquesa** y
**brillos dorados**. Sobrio, elegante y "premium". El fondo es un degradado grafito con un brillo
diagonal suave, como el reflejo en una pintura metalizada. En computador, una luz suave sigue al mouse.
**El sitio es solo oscuro: no tiene modo claro.**

### 5.2 Colores (variables CSS en `:root`)
| Variable | Valor | Uso |
|---|---|---|
| `--bg` | `#34383c` | Fondo base |
| `--text` | `#c3c8cd` | Texto normal |
| `--heading` | `#f1f3f5` | Títulos y texto destacado (casi blanco) |
| `--dim` | `#a3a9af` | Texto secundario (fechas, notas) |
| `--accent` | `#5eead4` | **Turquesa**: enlaces, etiqueta "Importante", resaltados |
| `--accent-bg` | `rgba(45,212,191,0.12)` | Fondo turquesa suave |
| `--card-hover` | `rgba(255,255,255,0.06)` | Fondo al pasar el mouse por una fila |
| `--metal` | degradado `#5d6268 → #42464b → #30343a → #52575d` | Fondo de botones y etiquetas metalizadas |
| `--metal-borde` | `rgba(255,255,255,0.28)` | Borde de botones |
| `--metal-glow` | `0 0 9px rgba(212,175,55,0.4)` | **Brillo dorado** de los botones |
| `--metal-glow-fuerte` | `0 0 14px rgba(212,175,55,0.6)` | Brillo dorado al pasar el mouse |
| `--oro` | `#e9d58f` | **Dorado**: íconos de botones, cifras destacadas, detalles |

Fondo de la página (`body::before`): `linear-gradient(160deg, #3c4044 0%, #2f3236 45%, #2a2d31 70%, #36393d 100%)`
más un brillo diagonal blanco muy suave.

Otros colores en uso:
- **Azul del botón azul:** brillo `rgba(96,165,250,0.5)` (0.75 al pasar el mouse) e ícono `#93c5fd`.
- **Niveles de ensayos:** turquesa (`--accent`) "Nivel certamen pasado", amarillo `#facc15` "Nivel medio",
  rojo `#f87171` "Más difícil".
- **Tarjeta de proyecto:** borde con degradado dorado (`rgba(233,213,143,…)`) y turquesa
  (`rgba(94,234,212,…)`), fondo `#2d3135 → #24272b`.
- **Títulos de sección** (barra pegajosa en celular): fondo `rgba(46,49,53,0.96)`.
- **Animaciones de Física:** corriente `#f87171`, campo B `#60a5fa`, campo E `#fb923c`, inducido `#4ade80`,
  fuerza `#c084fc`.

### 5.3 Tipografía
- **Inter** (Google Fonts, pesos 400, 500, 600 y 700). Se carga sin bloquear: primero se ve la letra del
  sistema y luego cambia.
- Nombre en la portada: 2,5 rem y peso 700. Títulos de sección: 0,85 rem en mayúsculas, con espaciado de
  letras 0,1 em. Cuerpo: interlineado 1,65.
- Fórmulas (en las subpáginas): **KaTeX 0.16.9** desde cdnjs.

### 5.4 Componentes reutilizables (clases CSS)
| Clase | Qué es |
|---|---|
| `.go-material` | Botón grande redondeado y metalizado con brillo dorado, ícono SVG y flecha |
| `.go-material.go-azul` | El mismo botón con brillo azul |
| `.tags li` | Etiquetas (pastillas) metalizadas con brillo dorado |
| `.cta` | Enlace de llamada a la acción ("Ver perfil completo en LinkedIn →") |
| `.list .item` | Fila de experiencia, educación o logros: fecha a la izquierda y contenido a la derecha |
| `.proyecto` | Tarjeta premium de proyecto: imagen, metadatos dorados, cifras y etiquetas |
| `.marca-importante` | Etiqueta pequeña al lado de un archivo ("Importante", niveles) |
| `.aviso-red` | Recuadro de aviso (el de eduroam) |
| `.social` | Fila de íconos de redes |
| `.privado` | Sección desplegable con candado y clave |

**Regla de estilo:** cualquier cosa nueva debe reutilizar estas variables y clases para que se vea parte
del sitio. Nada de colores nuevos sin motivo.

---

## 6. Sección Material: cómo funciona y cómo subir archivos

### 6.1 Funciona sola
La página **no tiene una lista escrita a mano de los PDF**. Lee `material.json`, que GitHub genera al
publicar con todo lo que hay en `material/`. Si `material.json` no está, le pregunta a la API de GitHub
(`usuario`, `repo` y `RAMA` están al inicio del script).
**Para subir un archivo basta con ponerlo en la carpeta correcta y hacer push.** No hay que tocar `index.html`.

### 6.2 Estructura de carpetas
```
material/
├── <Ramo>/                         → cada carpeta de primer nivel es un ramo (una "sección" de Material)
│   ├── 0 - Certamen 3/             → categoría (desplegable)
│   │   ├── 1 - Ensayo 1.pdf
│   │   ├── 1 - Ensayo 1 (Pauta).pdf → se muestra como botón "Pauta" en la fila de "Ensayo 1"
│   │   └── Subcarpeta/             → subcategoría (puede anidarse)
│   └── Archivo suelto.pdf
```
Ramos actuales: **Ayudantía Laboratorio Álgebra Lineal**, **Ecuaciones Diferenciales**,
**Electricidad y Magnetismo** (Física), **ICOFI** y **Probabilidad y Estadística**.

### 6.3 Reglas de nombres (muy importantes)
- **`N - ` al inicio ordena y no se muestra.** Ejemplo: `1 - Ensayo 1.pdf` aparece como "Ensayo 1". Lo que
  tiene número va primero y por número; lo que no tiene número va después, los archivos antes que las
  carpetas, en orden alfabético. `0 - …` queda primero.
- `_` y `-` sueltos se muestran como espacio, y ` - ` (con espacios) se muestra como raya ` — `.
- **`X (Pauta).pdf`** junto a **`X.pdf`** en la misma carpeta se une en una sola fila con un botón "Pauta".
- Un archivo **`.html`** dentro de `material/` se muestra con la etiqueta **"Interactivo"** y una flecha →,
  y se abre en la misma pestaña. Así se enlazan las páginas interactivas: el `.html` es una
  **redirección** de pocas líneas a la página real, por ejemplo `/conceptuales-c3/` o `/estudio/icofi-c3/`.
- Los archivos que empiezan con `.` y los `README.md` no se muestran.
- **Renombrar o mover un archivo cambia su enlace** (el enlace viejo deja de funcionar). Si el archivo se
  usa en un botón de la portada o en `ARCHIVOS_IMPORTANTES` o `NIVELES`, hay que actualizarlo ahí también.

### 6.4 Listas configurables (en el script de material de `index.html`)
| Constante | Para qué sirve |
|---|---|
| `PRIMERAS` | Ramos que van primero, en ese orden (hoy: Álgebra Lineal y Electricidad y Magnetismo); el resto va en orden alfabético |
| `ARCHIVOS_IMPORTANTES` | Archivos con etiqueta turquesa **"Importante"** (por título visible o ruta completa) |
| `SECCIONES_IMPORTANTES` | Subcarpetas con "Importante" en su título |
| `NIVELES` | Etiqueta de nivel de un ensayo: `pasado`, `medio` o `dificil` (clave = ruta dentro de material/, sin extensión) |
| `ABIERTAS` | Categorías siempre abiertas (las demás empiezan cerradas) |
| `SUBCARPETAS_VISIBLES` | Categorías cuyas subcarpetas se ven como subtítulos, sin plegarse |
| `EVALUACIONES` | **Cuenta regresiva** al lado de cada ramo: `{ nombre, fecha: 'AAAA-MM-DD' }`, o `{ nombre, semana: 'AAAA-MM-DD' }` con el lunes de esa semana. Solo se muestra la próxima. Hoy todas las fechas ya pasaron, así que no se ve ninguna. |

### 6.5 Extras del material
- **GoatCounter** cuenta cada descarga como evento (`descarga/<ruta>`) y cada visita a una página interactiva (`pagina/<ruta>`).
- Después de descargar un PDF aparece **"¿Te sirvió?"** (👍/👎) y un enlace para **reportar un error**.
  Ambos van al Worker de Cloudflare (sección 9).
- **Aviso eduroam:** la red de la universidad bloquea tomasjarufe.site; el aviso da la dirección de la copia.

---

## 7. Calculadora de promedio
- Ramos con ponderación fija: **Probabilidad y Estadística** y **Ecuaciones Diferenciales**, más **"Otro"**,
  donde el usuario define controles, certámenes, laboratorio y descartes.
- Notas de 0 a 100, redondeo USM (desde 54,5 cuenta como 55). No guarda nada: al recargar se borra.
- Muestra "**Llevas X si te sacas 0 en todo lo que falta**", la nota mínima necesaria cuando falta una sola
  evaluación, si vas a global y cuánto necesitas en el global.
- Los modelos de cada ramo están en el objeto `MODELOS` del script "Calculadora de promedio".

---

## 8. Secciones con clave ("Candado")
Al final de Material hay una categoría con candado que contiene tres secciones:
1. **Skills:** contenido cifrado en `skills.enc.json`.
2. **Sección privada:** contenido cifrado en `privado.enc.json`.
3. **Panel:** estadísticas (votos y reportes) que entrega el Worker con su propia clave.

**Cómo funciona el cifrado:** el contenido se cifra en el navegador con **AES-GCM de 256 bits** y una llave
derivada de la clave con **PBKDF2 (SHA-256)**. Se descifra en el navegador al escribir la clave; nada se
guarda y todo se borra al cerrar, a los 10 minutos o al salir. Para editar ese contenido se usa
**`cifrar.html`** (`cifrar.html?s=skills` para Skills). **Nunca subas contenido privado sin cifrar ni
escribas las claves en el repositorio.**

`r/<código>/archivo.pdf`: PDF que solo se comparten por enlace directo; no aparecen en la página y
`robots.txt` los excluye de los buscadores.

---

## 9. Servicios de Cloudflare (`_worker/index.js`)
API en `https://tomasjarufe.tomasjarufeurzua.workers.dev/api`, con una base de datos D1 llamada `avisos`:
| Ruta | Qué hace |
|---|---|
| `POST /api/voto` | Voto "¿Te sirvió?" de un PDF (+1/−1, uno por persona y archivo) |
| `POST /api/reporte` | Reporte de un error en un PDF (con captcha Turnstile) |
| `POST /api/panel` | Números para el panel privado (requiere la clave de administrador) |

Los secretos están **en el panel de Cloudflare, no en el código**: `TURNSTILE_SECRET`, `AVISO_TOKEN`,
`ADMIN_CLAVE` y, opcionales, `ADMIN_CORREO` y `RESEND_API_KEY`. La clave pública de Turnstile
(`TURNSTILE_SITEKEY`) sí está en `index.html`, y eso es correcto.

---

## 10. Páginas interactivas

### 10.1 `conceptuales-c3/`: preguntas conceptuales de Física (Certamen 3)
- 20 preguntas (Parte A, las más probables: 1–16; Parte B, de Ampère: 17–20). Se ve una a la vez,
  con "Ver respuesta", una animación interactiva por pregunta (la 3 no tiene), progreso y ⭐ guardados en
  `localStorage`, y atajos ← → y Espacio.
- Archivos: `datos.js` (todo el texto, editable sin tocar el código), `motor.js` (lienzo, controles,
  lecturas, gráficos y rótulos KaTeX sobre el lienzo), `anim-a.js`, `anim-b.js` y `anim-c.js` (las
  animaciones), `app.js` (navegación) e `index.html` (estilos).
- Se enlaza desde `material/Electricidad y Magnetismo/0 - Certamen 3/0 - Preguntas conceptuales · Certamen 3.html`.

### 10.2 `estudio/icofi-c3/`: guía interactiva de ICOFI (Certamen 3)
- Módulos de lecciones y ejercicios con corrección automática (formato chileno de números: punto de
  miles y coma decimal), rangos, simulacro y formulario.
- `datos/*.js` (contenido, un archivo por módulo), `motor.js` (corrección), `app.js` (interfaz),
  `diagramas.js` e `index.html`.
- `node _verificar_icofi_c3.mjs` recalcula y comprueba todas las respuestas.
- Se enlaza desde `material/ICOFI/1 - Certamen 3/0 - Estudio ICOFI interactivo.html` y desde el botón
  azul de la portada.

Ambas usan **los mismos colores y la misma tipografía** que la página principal (copian las variables de
`:root`). Una página interactiva nueva debería seguir el mismo patrón: su carpeta en la raíz, un `.html`
de redirección en `material/<ramo>/…` y, si corresponde, el botón azul de la portada.

---

## 11. Recetas rápidas

| Quiero… | Cómo |
|---|---|
| Subir un PDF | Ponerlo en `material/<Ramo>/<Categoría>/`, con `N - ` si importa el orden. Push. |
| Reemplazar un PDF | Mismo nombre y misma carpeta. Push (el `?v=` evita la caché). |
| Crear una categoría nueva | Crear la carpeta con su número, por ejemplo `0 - Certamen 4/`, y poner archivos dentro. |
| Agregar un ramo | Crear `material/<Nombre del ramo>/`. Si debe ir primero, agregarlo a `PRIMERAS`. |
| Marcar "Importante" | Agregar el título visible o la ruta completa a `ARCHIVOS_IMPORTANTES`. |
| Poner una cuenta regresiva | Agregar la evaluación a `EVALUACIONES` bajo el nombre del ramo. |
| Cambiar el botón azul de la portada | Editar los **dos** `<a class="go-material go-azul …">` (computador y celular): `href`, texto e ícono. Para un PDF, usar `target="_blank" rel="noopener"` y codificar la ruta (espacios → `%20`). |
| Cambiar textos del CV | Editar directamente las secciones de `<main>` y la `tagline` de la portada. |
| Agregar un proyecto | Copiar el bloque `<article class="proyecto">` dentro de `#proyectos`. |

---

## 12. Reglas para no romper nada (checklist)
1. **Siempre subir a la rama `claude/youthful-mayer-nwoi6w`**: es la que publica. Antes de editar, traer
   lo último (`git pull`): otras sesiones también suben cambios.
2. **Probar en celular y en computador** antes de dar algo por terminado: que no haya scroll horizontal y
   que **la portada en celular quepa entera sin bajar**.
3. **Los botones de la portada están duplicados** (computador y celular): cambiar ambos.
4. Reutilizar las variables de color y las clases existentes; nada de estilos sueltos con otros colores.
5. Textos en español de Chile, cálidos y directos. Los comentarios del código también en español.
6. Lo que no deba publicarse va en archivos o carpetas que empiecen con `_`.
7. Nunca escribir claves ni secretos en el repositorio.
8. En subpáginas, subir el `?v=N` de los scripts cuando se modifiquen.
9. Si renombras o mueves un PDF que usa un botón o una lista de configuración, actualiza también esa referencia.
10. Mensajes de commit claros, en español, que digan qué cambió (por ejemplo: "Física: Pauta Certamen 3").

---

## 13. Estado actual y pendientes (al 19 dic 2026)
- **Inglés:** la página dice "intermedio". LinkedIn lo marca como "profesional", pero su texto "Acerca de"
  también dice intermedio. Falta decidir cuál usar.
- **Botón temporal** (precertamen de estadística): su fecha ya pasó; se puede borrar del HTML y su script.
- **`EVALUACIONES`:** todas las fechas ya pasaron; hay que actualizarlas al empezar el próximo semestre.
- **Descripción para buscadores y vista previa** (`<meta name="description">` y `og:description`): todavía
  dice "ayudante de Álgebra Lineal". Conviene revisarla si cambia el cargo.
- **Pull request #2** abierto hacia `claude/hola-2s1w9p`: no afecta al sitio.
