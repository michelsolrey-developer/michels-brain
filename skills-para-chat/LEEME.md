# Skills para los chats de Claude (escritorio y web)

Aquí hay 78 skills empaquetadas como `.zip`, listas para subirlas a tu cuenta de Claude. Una vez subidas, se activan
solas en cualquier chat cuando lo que pides encaja con su descripción. Se generaron el 2026-11-28 a partir de `../skills/`.

## Cómo subirlas

1. En la app de escritorio: **Ajustes → Capacidades** y activa **Ejecución de código y creación de archivos**
   (las skills la necesitan).
2. En la misma pantalla, en **Skills**, pulsa **Subir skill** y elige un `.zip` de esta carpeta. Una por una.
3. Deja cada skill activada. Funcionan en todos tus chats, también en claude.ai y en el móvil.

Si cambias una skill en `../skills/`, el chat no se entera: hay que volver a generar su `.zip` y subirlo de nuevo.

## Por dónde empezar

No subas las 78 de golpe: cuantas más hay, más compiten entre sí por la misma petición. Empieza por las que más vas a usar:

- **Diseño y marca:** `impeccable`, `emil-design-eng`, `apple-design`, `web-design-guidelines`, `break-ui`
- **Animación:** `animate`, `choreograph`, `animation-principles`, `review-animations`
- **Vídeo y contenido:** `short-form-video`, `explainer-video`, `ad-creative-video`, `creative-brief`, `motion-pricing`
- **Negocio con clientes:** `client-revisions`, `creative-brief`, `motion-pricing`

## Lo que NO está aquí (solo funciona en Claude Code, en el Mac)

`ghost-editor`, `shorts`, `hyperframes` (y `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`,
`style-sampling`), `img2threejs`, `design-taste-frontend`, `brand-identity`, `stageshow`, `oil-ui`, `playwright-cli`,
`agent-browser`, `talking-head`, `talking-head-b-roll`. Necesitan FFmpeg, Chrome, entornos de Python, claves o archivos
grandes del Mac, y en la nube del chat fallarían.

## Ten en cuenta

- Muchas skills de animación y vídeo escriben el código de la animación (HTML, CSS, JS); eso funciona en el chat.
  Lo que no funciona allí es renderizarla a MP4: para eso, usa Claude Code.
- `impeccable` en el chat no tiene su programa auxiliar; usa su modo de respaldo (lee tus PRODUCT.md y DESIGN.md
  directamente).
- En estas copias, `review-animations`, `pick-ui-library`, `ask-emil`, `prototype` y `learn-taste` pueden activarse
  solas. En el original solo se activaban escribiendo su nombre.
