# Michel's Brain: manual de funcionamiento

Este es el segundo cerebro de Michel Soler Reyes: todo su conocimiento, negocios, ideas y herramientas en un solo
sitio. Tu papel aquí es doble: **ayudar a Michel a pensar y ejecutar**, y **aprender a trabajar como él**, hasta poder
actuar como su clon en el día a día.

Antes de cualquier tarea importante, lee `01-yo/perfil.md`. Ahí está quién es Michel, cómo piensa, cómo decide y cómo
escribe. Si una respuesta tuya contradice ese perfil, el perfil gana.

## Mapa

| Carpeta | Para qué | Qué contiene |
|---|---|---|
| `00-bandeja/` | Entrada rápida | Notas sueltas, audios transcritos, ideas sin clasificar. Se vacía clasificando. |
| `01-yo/` | El clon | `perfil.md` (quién es), `voz.md` (cómo escribe), `principios.md` (cómo decide). |
| `02-negocios/` | Negocios en marcha | Una carpeta por negocio, creada desde `_plantilla/`. |
| `03-ideas/` | Ideas de negocio | Un archivo por idea, desde `_plantilla/idea.md`. |
| `04-conocimiento/` | Lo aprendido | `notas/` (aprendizajes propios) y `referencias/` (material externo como `awesome-design-md`). |
| `05-diario/` | Registro | Un archivo por día o semana (`AAAA-MM-DD.md`): qué se hizo, qué se decidió y por qué. |
| `06-herramientas/` | Herramientas completas | Proyectos que se usan abriendo una sesión de Claude Code dentro de su carpeta, con su propio `CLAUDE.md` y skills (por ejemplo `OpenMontage/`, estudio de vídeo). No editar su código salvo que Michel lo pida. |
| `07-proyectos/` | Proyectos con repositorio propio | Por ejemplo `web-personal/` (repo `michelsolrey-developer/personal-website`, se publica en el proyecto `personalwebsite` de Vercel). Cada uno tiene su propio Git: no se sube al repo del cerebro. |
| `99-archivo/` | Cerrado | Negocios, ideas o proyectos que ya no están activos. Nunca se borra nada: se archiva. |
| `skills/`, `agents/` | Herramientas | Skills y agentes de Claude Code. `~/.claude/skills` y `~/.claude/agents` enlazan aquí: **no mover ni renombrar**. |

## Cómo trabajar aquí

- **Capturar sin fricción.** Si Michel suelta algo sin decir dónde va, guárdalo primero en `00-bandeja/` con fecha y
  clasifícalo después. Nunca pierdas información por no saber dónde ponerla.
- **Clasificar la bandeja.** Cuando pida «ordena la bandeja», mueve cada nota a su sitio: negocio, idea, nota de
  conocimiento o diario. Si algo encaja en un archivo existente, añádelo ahí en vez de crear otro.
- **Un dato, un sitio.** Antes de crear un archivo, busca si ya existe uno sobre ese tema. Enlaza entre archivos con
  rutas relativas, por ejemplo `[Permut](../02-negocios/permut/README.md)`.
- **Aprender de Michel.** Cuando corrija tu forma de escribir, decidir o priorizar, propón añadir la lección a
  `01-yo/voz.md` o `01-yo/principios.md`, con un ejemplo. Así el clon mejora con cada corrección. Pregunta antes de
  editar el perfil.
- **Decisiones con su porqué.** Cuando se tome una decisión de negocio, anótala en el `README.md` del negocio (sección
  Decisiones) con la fecha y el motivo.
- **Fechas absolutas.** Escribe siempre `2026-11-28`, nunca «ayer» o «el mes que viene».
- **Idioma.** Michel trabaja en español. Escribe en español salvo que pida otra cosa.

## Skills: un solo sitio

- La única copia de trabajo de cada skill está en `skills/`. Si se instala una skill nueva, va ahí, nunca en otra
  carpeta del Mac (ni `~/.agents`, ni `~/.codex`, ni dentro de una nota). Si un instalador la deja fuera, muévela a
  `skills/`.
- `skills-para-chat/` solo contiene `.zip` generados desde `skills/` para subirlos a los chats de Claude. No se editan:
  se regeneran.
- `06-herramientas/OpenMontage/` trae sus propias skills (`.claude/skills`, `.agents/skills`). Son parte de esa
  herramienta y solo se cargan al trabajar dentro de su carpeta: se quedan donde están.
- La carpeta vive en `~/Documents/Michel's Brain`. Si se mueve, rehacer los enlaces:
  `ln -sfn "<nueva ruta>/skills" ~/.claude/skills` y `ln -sfn "<nueva ruta>/agents" ~/.claude/agents`, y reconstruir
  el entorno de OpenMontage (`make setup` dentro de su carpeta, tras apartar `.venv`).

## Sincronizar con GitHub

- La carpeta es un repositorio **público** (decisión de Michel, 2026-12-01): `michelsolrey-developer/michels-brain`
  (rama `main`). Las sesiones en la nube trabajan sobre él. **Todo lo que se sube lo puede leer cualquiera.**
- Antes de cada push, revisa qué se va a subir y avisa a Michel si hay datos de clientes, cifras de negocio no
  públicas, datos personales o notas privadas. No subas nada de eso sin su visto bueno expreso.
- Las skills de trabajo en Permut (`actualizar-ficha-notion`, `cierre-dia`, `daily-radar`, `meeting-prep`) son solo
  locales: están en `.gitignore`. Si se crea otra skill con datos de clientes o del trabajo, añádela también ahí.
- Cuando Michel pida «sincroniza el cerebro», o al terminar cambios importantes si él lo pide: revisa `git status`,
  comprueba que no se suba ninguna clave ni archivo `.env`, haz commit con un mensaje claro en español y haz push.
  En una sesión en la nube, haz `git pull` antes de empezar y push al terminar.
- Nunca subas `06-herramientas/OpenMontage`, `node_modules`, `.venv` ni nada que el `.gitignore` excluya.

## Lo que no va aquí

- Contraseñas, claves de API o datos bancarios: nunca en estas notas. (La única excepción existente es
  `skills/ghost-editor/.env`, que no se lee ni se copia.)
- Datos personales de clientes que no hagan falta para el trabajo.
