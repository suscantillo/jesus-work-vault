# Claude Code — Revisión Técnica

> Documento interno · Departamento de Innovación Versión: 25/02/2026

--
## ¿Qué es Claude Code?

Claude Code es una herramienta agéntica de desarrollo que opera directamente desde la terminal. A diferencia de un asistente de chat que sugiere código, Claude Code **actúa**: lee tu codebase, edita archivos, ejecuta comandos, corre tests y usa git de forma autónoma. El desarrollador define el objetivo; Claude planifica y ejecuta.

Está disponible como CLI, extensión de VS Code / JetBrains, aplicación de escritorio y en browser vía `claude.ai/code`.

---

## El Loop Agéntico

El comportamiento central de Claude Code se basa en un ciclo de tres fases que se repiten hasta completar la tarea:

```
Tu prompt → Recopilar contexto → Tomar acción → Verificar resultados → (repetir)
```

1. **Recopilar contexto** — Lee archivos, busca patrones, entiende la estructura del proyecto.
2. **Tomar acción** — Edita código, crea archivos, ejecuta comandos.
3. **Verificar resultados** — Corre tests, revisa errores, compara outputs.

El loop es interrumpible en cualquier momento. Si Claude va por el camino incorrecto, basta con escribir una corrección y presionar Enter — no hay que esperar a que termine ni reiniciar.

---

## Herramientas Built-in

Claude Code tiene acceso a cinco categorías de herramientas nativas:

|Categoría|Capacidades|
|---|---|
|**Operaciones de archivos**|Leer, editar, crear, renombrar y reorganizar archivos|
|**Búsqueda**|Buscar archivos por patrón, contenido con regex, explorar codebases|
|**Ejecución**|Correr comandos de shell, iniciar servidores, ejecutar tests, usar git|
|**Web**|Buscar en la web, obtener documentación, buscar mensajes de error|
|**Code intelligence**|Ver errores de tipo y warnings post-edición, ir a definiciones, encontrar referencias _(requiere plugin)_|

Ejemplo del loop en acción al decirle "arregla los tests fallidos":

1. Ejecuta el test suite → lee el error
2. Busca los archivos relevantes
3. Lee el código para entender el contexto
4. Edita los archivos
5. Corre los tests de nuevo para verificar

---

## Sesiones

### Cómo funcionan

Cada sesión es independiente: inicia con contexto fresco, sin historial de conversaciones anteriores. El historial se guarda localmente, lo que permite retomar, bifurcar o revertir sesiones.

Las sesiones están atadas al **directorio** donde se lanza `claude`, no a la branch de git. Cambiar de branch dentro de la misma sesión mantiene el historial de conversación, pero Claude verá los archivos de la nueva branch.

### Comandos clave

```bash
claude --continue          # Retoma la sesión más reciente del directorio actual
claude --resume            # Abre un selector de sesiones anteriores
claude --resume auth-fix   # Retoma por nombre
claude --continue --fork-session  # Bifurca la sesión actual (nuevo ID, mismo historial)
```

Desde dentro de una sesión activa:

```
/rename auth-refactor     # Nombrar la sesión actual
/resume                   # Abrir selector de sesiones
```

### Sesiones paralelas con Git Worktrees

Para trabajar en múltiples tareas simultáneamente sin que las sesiones interfieran entre sí, Claude Code se integra con git worktrees: directorios separados con su propia branch, compartiendo el historial del repositorio.

```bash
claude --worktree feature-auth    # Crea worktree en .claude/worktrees/feature-auth/
claude --worktree bugfix-123      # Segunda sesión completamente aislada
claude --worktree                 # Nombre autogenerado
```

Cleanup automático: si la sesión no generó cambios, el worktree y su branch se eliminan al salir. Si hay cambios, Claude pregunta si mantener o eliminar.

> **Tip:** Agrega `.claude/worktrees/` a tu `.gitignore`.

---

## La Ventana de Contexto

### Qué ocupa espacio

La ventana de contexto contiene: historial de conversación, contenido de archivos leídos, outputs de comandos, el `CLAUDE.md`, skills cargados e instrucciones del sistema. Se llena rápido — una sesión de debug intensiva puede consumir decenas de miles de tokens.

**El rendimiento de Claude degrada a medida que el contexto se llena.** Instrucciones dadas al inicio pueden "perderse" cuando la ventana está casi llena.

### Gestión automática vs. manual

Claude compacta automáticamente cuando se acerca al límite: primero limpia outputs antiguos de herramientas, luego resume la conversación. Instrucciones detalladas dadas en el chat pueden perderse en este proceso.

**Regla clave:** Las instrucciones persistentes van en `CLAUDE.md`, no en el chat.

Comandos para gestión manual:

```
/context              # Ver qué está consumiendo espacio
/compact              # Compactar manualmente
/compact focus on the API changes   # Compactar con foco específico
/clear                # Resetear el contexto completamente
```

Para ver el costo por servidor MCP conectado:

```
/mcp
```

---

## CLAUDE.md — Persistencia y Configuración

### Qué es

`CLAUDE.md` es el archivo de configuración central de Claude Code. Se carga automáticamente al inicio de cada sesión. Es el mecanismo principal para que Claude "recuerde" cosas entre sesiones.

### Dónde vive

|Ubicación|Alcance|
|---|---|
|`~/.claude/CLAUDE.md`|Global — aplica a todas las sesiones del usuario|
|`./CLAUDE.md` (raíz del proyecto)|Por proyecto — se versiona con git|
|`./CLAUDE.local.md`|Por proyecto, personal — se gitignore|
|`./src/module/CLAUDE.md`|Por subdirectorio — se carga al trabajar en ese directorio|

Los archivos de todos los niveles se cargan de forma aditiva. Si hay conflictos entre instrucciones, Claude prioriza las más específicas.

### Qué incluir

```markdown
# Comandos del proyecto
- Para correr tests: `npm run test:unit`
- Para build: `npm run build`
- Usar pnpm, no npm

# Estilo de código
- ES modules (import/export), nunca CommonJS (require)
- Destructuring en imports cuando sea posible
- TypeScript estricto

# Workflow
- Correr typecheck después de cada serie de cambios
- Nunca modificar archivos en /migrations sin aprobación explícita
- Antes de hacer commit, correr lint

# Arquitectura
- Los servicios viven en /src/services
- Los controllers solo orquestan, no tienen lógica de negocio
```

### Qué NO incluir

- Cosas que Claude puede inferir del código
- Convenciones estándar del lenguaje que Claude ya conoce
- Documentación detallada de APIs (mejor linkear)
- Información que cambia frecuentemente
- Explicaciones largas o tutoriales

**Regla de tamaño:** Mantener bajo ~500 líneas. Si crece demasiado, mover contenido de referencia a Skills.

### Compactar con instrucciones personalizadas

Se puede controlar qué preserva Claude durante la compactación automática:

```markdown
# Compact Instructions
Cuando compactes, siempre preserva:
- La lista completa de archivos modificados
- Los comandos de test usados
- Las decisiones de arquitectura tomadas en la sesión
```

### Auto-memoria entre sesiones

Claude puede persistir aprendizajes entre sesiones usando auto-memoria. Esto se configura en el `CLAUDE.md` especificando qué debe recordar automáticamente de cada sesión.

### Importar archivos externos

```markdown
# CLAUDE.md
Ver @README.md para el overview del proyecto.
Ver @package.json para los comandos disponibles.

# Instrucciones adicionales
- Git workflow: @docs/git-workflow.md
- Convenciones de API: @docs/api-conventions.md
```

### Generar el CLAUDE.md inicial

```
/init
```

Claude analiza la codebase y genera un `CLAUDE.md` base detectando: sistema de build, test framework, patrones de código existentes. Se usa como punto de partida para refinar.

---

## Extensiones del Loop Agéntico

Más allá de las herramientas built-in, Claude Code tiene una capa de extensión que permite personalizar su comportamiento, conectarlo a servicios externos y automatizar workflows.

### Resumen de extensiones

|Extensión|Qué hace|Cuándo usar|
|---|---|---|
|**CLAUDE.md**|Contexto persistente que carga cada sesión|Convenciones, reglas "siempre hacer X"|
|**Skills**|Instrucciones y workflows reutilizables|Documentación de referencia, tareas repetibles con `/comando`|
|**Subagents**|Workers con contexto aislado que retornan resúmenes|Tareas que leen muchos archivos, trabajo paralelo|
|**Agent Teams**|Múltiples sesiones independientes que se coordinan|Investigación con hipótesis paralelas, features complejos|
|**MCP**|Conexión a servicios externos|Bases de datos, Slack, Figma, sistemas propios|
|**Hooks**|Scripts determinísticos que corren en eventos específicos|Automatización sin IA: linting, logging, notificaciones|
|**Plugins**|Empaquetado de todo lo anterior para distribución|Reutilizar configuración entre repos o en equipo|

---

## Skills

### Qué son

Un Skill es un archivo markdown que contiene conocimiento, instrucciones o workflows que Claude puede usar. Se invocan con un slash command (`/deploy`, `/review`) o Claude los carga automáticamente cuando detecta que son relevantes.

### Estructura

```
.claude/
  skills/
    api-conventions/
      SKILL.md
    deploy/
      SKILL.md
```

```markdown
---
name: api-conventions
description: Convenciones REST para nuestros servicios
---
# Convenciones de API
- kebab-case para paths de URL
- camelCase para propiedades JSON
- Siempre incluir paginación en endpoints de lista
- Versionar APIs en el path (/v1/, /v2/)
```

### Skills como workflows invocables

```markdown
---
name: fix-issue
description: Arregla un issue de GitHub dado su número
disable-model-invocation: true
---
Analiza y corrige el issue de GitHub: $ARGUMENTS.

1. Usar `gh issue view` para ver los detalles
2. Buscar archivos relevantes en la codebase
3. Implementar los cambios necesarios
4. Escribir y correr tests
5. Verificar lint y typecheck
6. Crear commit descriptivo y abrir PR
```

```
/fix-issue 1234
```

`disable-model-invocation: true` hace que el skill sea invisible para Claude hasta que el usuario lo invoque manualmente. Útil para workflows con side effects.

### Skills vs CLAUDE.md

||CLAUDE.md|Skill|
|---|---|---|
|Cuándo carga|Siempre, al inicio|Bajo demanda|
|Puede disparar workflows|No|Sí, con `/<name>`|
|Mejor para|Reglas "siempre"|Referencia ocasional, tareas repetibles|

---

## Subagents

### Qué son

Workers que corren en su propio contexto, completamente separado del contexto principal. Hacen el trabajo y retornan un resumen. Lo que lean y ejecuten no consume el contexto de la sesión principal.

### Cuándo usarlos

- Investigación que requiere leer muchos archivos
- Tareas paralelas independientes
- Workers especializados (security review, performance analysis)
- La sesión principal tiene el contexto lleno

### Uso

```
> Usa subagents para investigar cómo funciona nuestro sistema de autenticación
> y si tenemos alguna utilidad OAuth que pueda reutilizar.
```

```
> Use a subagent to review this code for security issues
```

### Crear un subagent custom

```markdown
<!-- .claude/agents/security-reviewer.md -->
---
name: security-reviewer
description: Revisa código en busca de vulnerabilidades de seguridad
tools: Read, Grep, Glob, Bash
model: opus
---
Eres un senior security engineer. Revisa el código buscando:
- Vulnerabilidades de inyección (SQL, XSS, command injection)
- Fallas de autenticación y autorización
- Secrets o credenciales en el código
- Manejo inseguro de datos

Provee referencias de línea específicas y sugerencias de fix.
```

### Subagents con worktrees

Para trabajo verdaderamente paralelo sin conflictos de archivos:

```markdown
---
name: parallel-worker
isolation: worktree
---
```

Cada subagent obtiene su propio worktree, limpiado automáticamente al terminar.

---

## MCP — Model Context Protocol

Protocolo abierto para conectar Claude Code a servicios externos. Sin MCP, Claude no puede consultar tu base de datos, postear a Slack, o interactuar con APIs propias.

```bash
claude mcp add         # Conectar un servidor MCP
/mcp                   # Ver servidores conectados y su costo en tokens
```

### Combinación MCP + Skill

El patrón más potente: MCP provee la **conexión** al servicio externo, el Skill provee el **conocimiento** de cómo usarlo bien.

Ejemplo:

- MCP server conecta Claude a la base de datos
- Skill documenta el schema, patrones de query comunes y qué tablas usar para qué casos

### Consideración de rendimiento

Los servidores MCP cargan todas sus definiciones de herramientas al inicio de cada sesión. Varios servidores conectados pueden consumir contexto significativo antes de empezar a trabajar. Desconectar los que no se usen activamente.

---

## Hooks

Scripts determinísticos que corren en eventos específicos del ciclo de vida de Claude Code. A diferencia de las instrucciones en `CLAUDE.md` (que son sugerencias), los hooks **garantizan** que la acción ocurre.

```
/hooks     # Configuración interactiva
```

Eventos disponibles:

|Evento|Cuándo dispara|
|---|---|
|Post file edit|Después de cada edición de archivo|
|Pre commit|Antes de hacer commit|
|Notification|Cuando Claude necesita tu atención|
|WorktreeCreate / Remove|Al crear/eliminar worktrees|

### Ejemplo: ESLint automático después de cada edición

```json
// .claude/settings.json
{
  "hooks": {
    "PostFileEdit": ["npx eslint --fix $FILE"]
  }
}
```

### Ejemplo: Notificaciones de escritorio

Útil para tareas largas donde te alejas de la terminal:

**macOS:**

```
osascript -e 'display notification "Claude Code necesita tu atención" with title "Claude Code"'
```

**Linux:**

```
notify-send 'Claude Code' 'Claude Code necesita tu atención'
```

---

## Modos de Operación y Permisos

### Modos disponibles

Ciclar con `Shift+Tab`:

|Modo|Comportamiento|
|---|---|
|**Default**|Claude pide permiso antes de editar archivos y correr comandos|
|**Auto-accept edits**|Edita archivos sin preguntar, sigue pidiendo permiso para comandos|
|**Plan Mode**|Solo herramientas de lectura — Claude crea un plan que el usuario aprueba antes de ejecutar|

### Plan Mode en detalle

Útil para tareas complejas o cuando no se conoce bien el código que se va a modificar:

```bash
claude --permission-mode plan    # Iniciar en plan mode
```

```
> Analiza nuestro sistema de autenticación y propón un plan para migrar a OAuth2.
```

`Ctrl+G` — Abrir el plan en el editor de texto para editarlo antes de que Claude proceda.

Configurar como default:

```json
// .claude/settings.json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

### Checkpoints

Antes de cada edición de archivo, Claude hace un snapshot. Si algo sale mal:

- `Esc` × 2 o `/rewind` — abrir el menú de rewind para restaurar archivos, conversación o ambos
- Los checkpoints son locales a la sesión, independientes de git
- Persisten entre sesiones

---

## Comandos de Referencia

### Diagnóstico y configuración

```
/doctor          # Diagnóstico de la instalación
/init            # Generar CLAUDE.md inicial
/agents          # Ver y configurar subagents
/model           # Cambiar modelo en la sesión actual
/config          # Configuración global
/permissions     # Ver y modificar permisos
```

### Gestión de contexto y sesión

```
/context         # Ver qué consume espacio en el contexto
/compact         # Compactar manualmente
/compact focus on X    # Compactar con foco
/clear           # Resetear contexto completamente
/rewind          # Abrir menú de checkpoints
/rename <name>   # Nombrar la sesión actual
/resume          # Selector de sesiones anteriores
```

### Git y PRs

```
/commit-push-pr  # Commit + push + abrir PR en un paso
```

### Uso headless (scripts/CI)

```bash
claude -p "tu prompt"                           # Respuesta directa sin sesión interactiva
claude -p "prompt" --output-format json         # Output en JSON
claude -p "prompt" --output-format stream-json  # JSON en tiempo real
cat error.log | claude -p "explica este error"  # Piping de datos
```

---

## Patrones de Uso Efectivo

### Explorar → Planificar → Implementar → Commit

Para tareas complejas o código desconocido:

1. **Entrar en Plan Mode** y pedir a Claude que lea los archivos relevantes sin tocar nada
2. **Pedir un plan detallado** — qué archivos cambian, cuál es el flujo
3. **Salir de Plan Mode** y dejar que Claude implemente, verificando contra el plan
4. **Commit con PR**

### Dar criterios de verificación

Claude rinde significativamente mejor cuando puede verificar su propio trabajo:

```
> Implementa validateEmail. 
> Casos de test: 'user@example.com' → true, 'invalid' → false, 'user@.com' → false.
> Corre los tests después de implementar.
```

### Prompts específicos

Incluir: archivo específico, constraint, patrón de referencia existente.

```
> El checkout falla para usuarios con tarjetas vencidas.
> El código relevante está en src/payments/, especialmente el token refresh.
> Escribe un test que reproduzca el issue, luego corrígelo.
```

### Gestión de contexto en sesiones largas

- Usar `/clear` entre tareas no relacionadas
- Delegar investigación a subagents para no llenar el contexto principal
- Si Claude comete el mismo error dos veces, `/clear` y reformular con un prompt más específico
- Las instrucciones persistentes van siempre en `CLAUDE.md`, no en el chat

---

## Instalación

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

# Homebrew
brew install --cask claude-code
```

Iniciar en cualquier proyecto:

```bash
cd tu-proyecto
claude
```

---

_Recursos:_

- _Documentación oficial: https://code.claude.com/docs/en/overview_
- _Curso práctico: https://www.deeplearning.ai/short-courses/claude-code-a-highly-agentic-coding-assistant/_