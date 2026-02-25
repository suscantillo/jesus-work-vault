# Caso de Uso 2 — Documentación automática con Plan Mode

> **Stack:** FastAPI + React  
> **Contexto:** Sistema de gestión académica (continuación del Caso 1)  
> **Objetivo:** Mostrar cómo Claude Code genera documentación completa sobre un proyecto existente, usando Plan Mode para analizar antes de actuar.

---

## El problema que resuelve

La documentación es lo primero que se pospone en un proyecto real. El código funciona, el equipo tiene prisa, y el README queda vacío indefinidamente. Cuando llega un desarrollador nuevo, no hay forma de entender el proyecto sin leer el código completo.

Claude Code resuelve esto en minutos: analiza el proyecto existente, identifica qué falta documentar y genera todo — docstrings, README, JSDoc — siguiendo las convenciones del equipo definidas en el `CLAUDE.md`.

---

## Contexto del prototipo

Se toma el proyecto creado en el Caso 1. El estado inicial es:

- README.md inexistente
- Modelos SQLAlchemy sin docstrings
- Schemas Pydantic sin docstrings
- Fixtures de pytest sin documentar
- Componentes React y hooks sin JSDoc
- Carpeta `/docs` referenciada en el `CLAUDE.md` pero vacía

Los routers del backend sí tienen docstrings — fueron generados con ellos en el Caso 1 porque el `CLAUDE.md` lo exigía.

---

## Paso 1 — Entrar en Plan Mode

Antes de tocar cualquier archivo, se activa Plan Mode con `Shift+Tab` (dos veces) o iniciando la sesión con:

```bash
claude --permission-mode plan
```

En Plan Mode Claude solo puede usar herramientas de lectura. No puede editar ni crear archivos. Esto garantiza que el desarrollador revisa y aprueba el plan antes de que ocurra cualquier cambio.

El prompt inicial:

```
Entra en Plan Mode y analiza todo el proyecto.
Quiero generar documentación completa: docstrings faltantes
en el backend, un README funcional y documentación de los
componentes React. No toques nada todavía, solo presenta
el plan.
```

---

## Paso 2 — Claude analiza y presenta el plan

Claude recorre el proyecto completo en modo lectura y genera un plan detallado. Lo que identificó:

- `README.md` no existe — debe crearse desde cero
- `backend/database.py` — `get_db()` sin docstring
- `backend/models/student.py` y `course.py` — clases ORM sin docstring
- `backend/schemas/` — todos los schemas sin docstring
- `backend/tests/conftest.py` — fixtures sin documentar
- `frontend/src/types/student.ts` — interfaces sin JSDoc
- `frontend/src/hooks/useStudents.ts` — hook sin JSDoc
- `frontend/src/components/` — todos los componentes sin JSDoc
- Los routers `students.py` y `courses.py` ya tienen docstrings completos — no se tocan

**Dos decisiones relevantes que tomó Claude por su cuenta:**

1. Los routers no aparecen en el plan porque ya están documentados. Claude los detectó y los excluyó sin que se le indicara.
2. La carpeta `/docs` está referenciada en el `CLAUDE.md` pero Claude decidió no crearla porque no había instrucción explícita del usuario para eso.

El plan incluye una tabla con cada archivo, la acción (CREAR o EDITAR) y qué se va a documentar en cada uno.

---

## Paso 3 — Aprobar el plan y ejecutar

Con el plan revisado, se le da luz verde:

```
El plan está bien. Procede con toda la documentación.
```

Claude sale de Plan Mode automáticamente y ejecuta. Lo generado:

**README.md (creado desde cero):**

- Descripción del proyecto
- Tabla de stack tecnológico
- Requisitos previos (Python 3.11+, Node.js 18+)
- Instrucciones de instalación paso a paso
- Comandos de uso (backend, frontend, tests)
- Árbol de carpetas del proyecto
- Tabla de endpoints de la API con método, ruta y descripción
- Referencia a variables de entorno

**Docstrings backend:**

|Archivo|Qué se documentó|
|---|---|
|`backend/database.py`|`get_db()` — dependency injector y ciclo de vida de la sesión|
|`backend/models/student.py`|Clase `Student` — todos los atributos del ORM|
|`backend/models/course.py`|Clase `Course` — todos los atributos del ORM|
|`backend/schemas/student.py`|`StudentBase`, `StudentCreate`, `StudentResponse`|
|`backend/schemas/course.py`|`CourseResponse`|
|`backend/tests/conftest.py`|Fixtures `setup_database`, `db`, `client`|

**JSDoc frontend:**

|Archivo|Qué se documentó|
|---|---|
|`frontend/src/types/student.ts`|Interfaces `Student` (con cada campo) y `StudentCreate`|
|`frontend/src/hooks/useStudents.ts`|Interfaz `UseStudentsReturn` y hook `useStudents`|
|`frontend/src/components/students/StudentCard.tsx`|Interfaz `StudentCardProps` y componente `StudentCard`|
|`frontend/src/components/students/StudentList.tsx`|Componente `StudentList`|
|`frontend/src/App.tsx`|Componente raíz `App`|

---

## Lo que demuestra el Plan Mode

Plan Mode no es solo un modo de seguridad — es una herramienta de comunicación entre el desarrollador y Claude. El plan generado revela cómo Claude interpreta la tarea antes de ejecutarla, lo que permite corregir el rumbo sin haber tocado nada.

En este caso particular, el plan mostró que Claude entendió el estado real del proyecto: sabía qué ya estaba documentado y qué no, tomó decisiones razonables sobre qué no tocar, y presentó el trabajo de forma que el desarrollador podía aprobar o ajustar cada parte.

---

## Resultado

Sobre un proyecto existente, en una sola sesión:

- README completo y funcional creado desde cero
- Docstrings en todos los modelos, schemas y fixtures del backend
- JSDoc en todas las interfaces, hooks y componentes del frontend
- Cero archivos de código funcional modificados — solo documentación añadida

El proyecto ahora puede ser clonado por cualquier desarrollador nuevo y entendido sin leer el código fuente.

---

## ¿Cómo encaja esto en un equipo?

La documentación generada por Claude no reemplaza la decisión humana de qué documentar — la ejecuta. El desarrollador define el estándar (en el `CLAUDE.md`), revisa el plan, y aprueba. Claude hace el trabajo repetitivo.

Para la universidad, esto significa que proyectos académicos o sistemas internos que históricamente quedan sin documentar pueden tenerla al día con costo mínimo de tiempo del desarrollador.

---

_Próximo caso de uso: Debug asistido — introducimos un bug real en el cálculo de promedios y usamos sesiones, fork y checkpoints para rastrearlo y resolverlo._