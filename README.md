# Michel's Brain

Mi segundo cerebro: skills, conocimiento, ideas de negocio y negocios en marcha, todo en un sitio, para optimizar y
construir un clon mío con Claude. Son archivos Markdown normales: se leen y editan con cualquier editor.

Las instrucciones para Claude están en `CLAUDE.md`. Este archivo es para mí.

## Estructura

| Carpeta | Qué hay |
|---|---|
| `00-bandeja/` | Todo lo que entra sin clasificar. Luego le pido a Claude «ordena la bandeja». |
| `01-yo/` | El clon: `perfil.md`, `voz.md`, `principios.md`. |
| `02-negocios/` | Una carpeta por negocio (copiar `_plantilla/`). |
| `03-ideas/` | Un archivo por idea (copiar `_plantilla/idea.md`). |
| `04-conocimiento/` | `notas/` con lo que aprendo y `referencias/` con material externo (`awesome-design-md`). |
| `05-diario/` | Qué hice y decidí cada día o semana. |
| `06-herramientas/` | Herramientas completas que se usan abriendo Claude Code dentro de su carpeta: `OpenMontage/` (estudio de vídeo con IA). |
| `99-archivo/` | Lo que ya no está activo. Se archiva, no se borra. |
| `skills/` | Todas las skills de Claude Code (`~/.claude/skills` enlaza aquí). **La única copia: todo lo nuevo va aquí.** |
| `skills-para-chat/` | `.zip` generados desde `skills/` para subirlos a los chats de Claude. Se regeneran, no se editan. |
| `agents/` | Los subagentes (`~/.claude/agents` enlaza aquí). |

## Cómo usarlo

- Abrir Claude Code en esta carpeta y hablar normal: «apunta esta idea…», «¿cómo va Permut?», «ordena la bandeja»,
  «escribe este email como lo escribiría yo».
- Para mejorar una skill, editar su `SKILL.md` o sus `references/`. Vale desde la siguiente sesión.

## Reglas

- No mover ni renombrar esta carpeta, ni `skills/` ni `agents/`: los enlaces de `~/.claude` dejarían de funcionar.
  Si hace falta moverla: `ln -sfn "<nueva ruta>/skills" ~/.claude/skills` y `ln -sfn "<nueva ruta>/agents" ~/.claude/agents`.
- Esta carpeta está en un repositorio **público** de GitHub (cualquiera puede leerlo): `michelsolrey-developer/michels-brain`. Las sesiones de
  Claude en la nube lo usan para tener mis skills, agentes y notas (vía `.claude/skills` y `.claude/agents`).
  Para subir cambios, pedirle a Claude «sincroniza el cerebro» (hace commit y push).
- No se suben: claves (`.env`), `node_modules`, entornos de Python ni `06-herramientas/OpenMontage`
  (se reinstala; ver `06-herramientas/README.md`).
- `ghost-editor`, `img2threejs` y `awesome-design-md` ya no son repositorios propios: su historial de Git está guardado en
  `~/.michels-brain-backups/git-anidados-2026-11-28/`. Para actualizarlos, volver a descargarlos y revisar qué cambió.
- Nada de contraseñas ni claves en las notas. `skills/ghost-editor/.env` tiene la clave de Gemini: no compartirla.

## Lo que vive fuera de esta carpeta

| Qué | Dónde |
|---|---|
| Entorno Python de claude-shorts | `~/.shorts-skill` |
| Entorno Python de ghost-editor | `~/.venvs/media` |
| Modelo de rembg | `~/.rembg` |
| Comandos `whisper`, `rembg`, `playwright-cli` | `~/.local/bin` |
| FFmpeg | Homebrew (`/opt/homebrew`) |
| Servidor MCP de Awwwards | `~/.claude.json` |
