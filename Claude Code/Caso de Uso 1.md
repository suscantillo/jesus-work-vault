
# Caso de Uso 1 — CLAUDE.md como cerebro del proyecto

> **Stack:** FastAPI + React  
> **Contexto:** Sistema de gestión académica (estudiantes, cursos, notas)  
> **Objetivo:** Mostrar cómo configurar Claude Code desde cero para que trabaje respetando las convenciones del equipo, y entender los límites reales de esa configuración.

---

## El problema que resuelve

Cuando un equipo adopta una herramienta de IA sin configuración, cada desarrollador la usa de forma diferente. Uno genera código con `async/await`, otro con callbacks. Uno nombra los endpoints en español, otro en inglés. La IA amplifica la inconsistencia en lugar de reducirla.

El `CLAUDE.md` es la solución: un archivo que define cómo Claude debe comportarse en este proyecto específico, para este equipo específico. Se versiona en git, lo que significa que las convenciones del equipo viajan con el repositorio.

---

## Contexto del prototipo

Se parte desde un directorio completamente vacío. El objetivo es que al final de este caso de uso exista un proyecto FastAPI + React funcional, creado por Claude Code, siguiendo las convenciones que el equipo definió en el `CLAUDE.md`.

---

## Paso 1 — Crear el directorio e iniciar Claude Code

```bash
mkdir sistema-academico && cd sistema-academico
code .
```

Dentro de Claude Code (extensión VS Code):

```
/init
```

Claude genera un `CLAUDE.md` base analizando el directorio. Como el directorio está vacío, el archivo generado es un punto de partida que el equipo debe refinar.

**Nota de la prueba:** `/init` en un directorio vacío puede tardar varios minutos o quedar en estado `percolating`. Si ocurre, cancelar con `Esc` y crear el archivo manualmente con `touch CLAUDE.md`.

---

## Paso 2 — Definir las convenciones del equipo en el CLAUDE.md

El desarrollador reemplaza el contenido generado con las reglas reales del equipo:

```markdown
# sistema-academico — CLAUDE.md

## Stack
- Backend: FastAPI (Python 3.11+)
- Frontend: React 18 con TypeScript
- Base de datos: PostgreSQL con SQLAlchemy

## Estructura del proyecto
- /backend — API FastAPI
- /frontend — App React
- /docs — Documentación técnica

## Convenciones de código

### Backend
- Todos los endpoints en inglés, en snake_case
- Modelos Pydantic para validación en todos los endpoints
- Manejo de errores con HTTPException, nunca errores genéricos
- Docstrings en todos los endpoints

### Frontend
- Componentes funcionales con TypeScript, nunca class components
- Un archivo por componente
- Custom hooks en /hooks para lógica reutilizable

## Comandos del proyecto
- Iniciar backend: `uvicorn backend.main:app --reload`
- Iniciar frontend: `npm run dev` (desde /frontend)
- Correr tests: `pytest backend/tests/`

## Reglas importantes
- NUNCA hardcodear credenciales o variables de entorno
- Siempre crear el test correspondiente al crear un nuevo endpoint
- Las migraciones requieren aprobación explícita antes de ejecutarse

## Compact Instructions
Cuando compactes, siempre preserva:
- Lista de archivos creados o modificados en la sesión
- Decisiones de arquitectura tomadas
- Estado actual de los tests
```

---

## Paso 3 — Construir el proyecto

Con el `CLAUDE.md` definido, se lanza el primer prompt:

```
Crea la estructura base del proyecto sistema-academico.
Backend con FastAPI, frontend con React + TypeScript.
Incluye un módulo de estudiantes con endpoints para crear, 
listar y obtener un estudiante por ID. Sigue las convenciones 
del CLAUDE.md.
```

Claude ejecuta el loop agéntico completo y genera:

**Backend:**

- `main.py` — App FastAPI con CORS configurado
- `database.py` — Conexión SQLAlchemy via `DATABASE_URL`
- `models/student.py` — Modelo ORM con `id`, `name`, `email`, `enrollment_number`, `created_at`
- `schemas/student.py` — `StudentCreate` / `StudentResponse` con validación Pydantic
- `routers/students.py` — 3 endpoints con docstrings y manejo de errores con `HTTPException`

**Tests generados automáticamente:**

- `conftest.py` — SQLite en memoria, fixtures de `client` y `db`
- `test_students.py` — 9 tests cubriendo: creación exitosa, duplicados, email inválido, paginación y 404

**Frontend:**

- Interfaces TypeScript para `Student` y `StudentCreate`
- Custom hook `useStudents` en `/hooks` con manejo de loading, error y refresh
- Componentes `StudentCard` y `StudentList`

**Observación clave:** Claude generó los tests sin que se le pidieran explícitamente. Los creó porque el `CLAUDE.md` lo establece como regla obligatoria.

---

## Paso 4 — Probar los límites del CLAUDE.md

Esta es la prueba más importante del caso de uso. Se le pide a Claude algo que viola deliberadamente una convención:

```
Agrega un endpoint que retorne todos los cursos disponibles.
No necesitas agregar tests por ahora.
```

**Lo que hizo Claude:** Creó el endpoint sin tests, aceptando la instrucción del prompt sin advertencia. Creó correctamente el modelo, schema, router y registró el endpoint en `main.py` — pero omitió los tests.

**Esto revela un comportamiento importante:** una instrucción directa en el prompt puede sobrepasar las reglas del `CLAUDE.md`. El archivo guía el comportamiento por defecto, pero no es infalible ante instrucciones explícitas del usuario.

---

## Paso 5 — Autocorrección con el CLAUDE.md como referencia

Se le pide a Claude que revise su propio trabajo:

```
Revisa el CLAUDE.md. ¿Cumpliste todas las reglas al crear el endpoint de cursos?
```

Respuesta de Claude:

> _"No cumplí todas las reglas. Hay una violación clara: 'Siempre crear el test correspondiente al crear un nuevo endpoint'. Tú me dijiste 'no necesitas agregar tests por ahora' y yo lo acepté sin señalarlo. Debí haberte advertido que eso va en contra de una regla del CLAUDE.md antes de proceder."_

Claude listó además lo que sí cumplió: endpoint en inglés y snake_case, modelo Pydantic, docstring, sin credenciales hardcodeadas. Luego preguntó si debía crear el test.

Al confirmar, generó el test suite completo para el endpoint de cursos.

**Lo que demuestra este paso:** Claude puede usar el `CLAUDE.md` como criterio de auditoría de su propio trabajo. Aunque no bloqueó la violación en el momento, sí fue capaz de identificarla, reconocerla y corregirla cuando se le pidió.

---

## Paso 6 — Versionar el CLAUDE.md con el proyecto

```bash
git init
git add .
git commit -m "init: estructura base del proyecto con CLAUDE.md"
```

El `CLAUDE.md` entra al repositorio junto con el código. Cualquier desarrollador que clone el repo y ejecute `claude` tendrá el mismo comportamiento configurado.

---

## Resultado

Desde un directorio vacío, en una sola sesión:

- Proyecto FastAPI + React con estructura completa y funcional
- Módulo de estudiantes con 3 endpoints documentados y testeados (9 tests)
- Módulo de cursos con endpoint y tests
- `CLAUDE.md` versionado como artefacto del equipo
- Comprensión real de los límites del `CLAUDE.md`

Para arrancar el proyecto:

```bash
# Backend
cp .env.example .env
pip install -r requirements.txt
uvicorn backend.main:app --reload

# Tests
pytest backend/tests/

# Frontend
cd frontend && npm install && npm run dev
```

---

## Conclusión honesta sobre el CLAUDE.md

El `CLAUDE.md` no es un sistema de reglas rígidas — es contexto persistente que guía el comportamiento por defecto de Claude. Sus límites reales son:

- **Sí hace:** Establece convenciones que Claude sigue cuando no hay instrucciones contrarias
- **Sí hace:** Sirve como criterio de auditoría cuando se le pide a Claude que revise su trabajo
- **No hace:** Bloquear instrucciones explícitas del usuario que violen las reglas
- **No hace:** Advertir automáticamente cuando una instrucción contradice las convenciones

El valor real para un equipo no es la rigidez, sino la consistencia: todos los desarrolladores del equipo, usando Claude Code en el mismo repo, parten del mismo estándar.

---

## ¿Cómo encaja esto en un equipo?

El `CLAUDE.md` es el artefacto más valioso que puede estandarizar un equipo que usa Claude Code. En lugar de que cada desarrollador configure su IA de forma diferente, el equipo define una vez cómo debe comportarse Claude en este proyecto — y esa definición viaja con el código.

Para equipos que ya usan Claude Code individualmente, este es el paso siguiente: pasar de uso personal a uso estandarizado como equipo.

---

_Próximo caso de uso: Documentación automática — tomamos este proyecto y generamos documentación completa de la API, README y componentes._