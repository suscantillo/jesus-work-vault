# Caso de Uso — Claude en Chrome · Back Office

> **Herramienta:** Claude en Chrome (extensión, beta)  
> **Contexto:** Gestión de correo corporativo y sistemas web universitarios  
> **Objetivo:** Explorar qué tareas de back office puede automatizar Claude operando el navegador de forma autónoma.

---

## ¿Qué es Claude en Chrome?

Claude en Chrome es un agente de navegación. A diferencia de Claude Code que opera en la terminal, Claude Chrome **opera el navegador** como lo haría un humano: toma screenshots, interpreta lo que ve, hace clic, navega entre páginas, llena formularios y extrae información.

No tiene acceso a APIs de los servicios que visita — ve la página visualmente y actúa sobre ella. Esto define tanto sus capacidades como sus límites.

---

## Comportamiento al entrar a una página

Al abrir Outlook y preguntarle a Claude qué puede hacer, respondió con un mapa completo de capacidades sin necesidad de instrucciones adicionales:

**Lo que puede hacer:**

- Leer y buscar correos en bandeja de entrada y carpetas
- Redactar y enviar nuevos correos
- Responder o reenviar correos existentes
- Mover correos entre carpetas o archivarlos
- Marcar correos como leídos/no leídos
- Crear carpetas de organización
- Filtrar correos por fecha, categoría, remitente
- Navegar entre secciones (Correo, Calendario, Contactos)
- Ver y crear eventos de calendario

**Lo que no hace por seguridad:**

- Eliminar correos permanentemente
- Compartir o cambiar permisos de archivos adjuntos
- Ingresar contraseñas o datos financieros sensibles

**Observación:** Claude identifica automáticamente el contexto de la página y adapta sus capacidades declaradas. No requiere que el usuario le explique qué es Outlook.

---

## Prueba 1 — Clasificación de bandeja de entrada (tarea de volumen)

### Prompt usado

```
Lee mis últimos 20 correos en bandeja y dime cuál requieren respuesta
```

### Cómo opera Claude internamente

Claude ejecutó 52 pasos para completar la tarea. El flujo real por correo fue:

```
Abrir bandeja → Screenshot → Leer página → Click en correo → 
Wait 1-2s → Screenshot → Leer contenido → Click siguiente → repetir
```

### Lo que identificó correctamente

|Correo|Clasificación de Claude|
|---|---|
|Comunicaciones Uninorte — Saber Pro|Marketing, no requiere respuesta|
|Capacitación — Certificado Ciberseguridad|Informativo, no requiere respuesta|
|Confirmación inscripción curso|Informativo, no requiere respuesta|
|Inducciones virtuales obligatorias|⚠️ Acción requerida|
|Recordatorio Álgebra Lineal II — Primer Informe|⚠️ Acción académica requerida|
|Invitación LinkedIn de Carlos Cirilo|Requiere aceptar/rechazar|
|Taller Ecuaciones Diferenciales — fecha límite 13 marzo|🔴 Urgente, acción académica|

### Resultado

- **Precisión:** Alta — clasificó correctamente cada correo y detectó los urgentes
- **Tiempo:** +5 minutos para 20 correos
- **Viabilidad:** Baja para uso cotidiano — el tiempo no justifica el valor

### Conclusión

Claude Chrome puede leer e interpretar correos con buena precisión, pero opera por screenshots secuenciales, no por API. Procesar volumen no es un caso de uso viable.

---

## Prueba 2 — Búsqueda y resumen de conversación por contacto

### Prompt usado

```
Busca todos los correos del profesor Ricardo Villanueva Polanco 
y hazme un resumen general de la información
```

### Cómo operó Claude

Navegó la bandeja buscando correos del contacto, tomó screenshots secuenciales, extrajo el texto de cada correo y consolidó la información en un resumen ejecutivo. Workflow: buscar → screenshot → leer → siguiente correo → repetir → generar resumen.

### Resultado

- **Velocidad:** ~3 minutos para menos de 30 correos
- **Precisión:** Alta — generó un resumen completo y ejecutivo de toda la conversación
- **Errores:** Ninguno reportado
- **Viabilidad:** Media-Alta — el tiempo es aceptable para una tarea que normalmente requeriría que el usuario leyera todos los correos manualmente

### Cuándo tiene sentido

Cuando necesitas ponerte al día rápidamente con un hilo de conversación largo con un contacto específico — antes de una reunión, para hacer seguimiento a una solicitud, o para transferir contexto a otro miembro del equipo.

---

## Prueba 3 — Búsqueda temática en rango de fechas

### Prompt usado

```
En el último mes, busca todos los correos que sean referentes 
a mi trabajo de estudiante semillero en DTIC
```

### Cómo operó Claude

_(en ejecución)_

### Resultado

- **Velocidad:** Lenta — tarea de volumen con doble criterio (rango de fecha + tema)
- **Observación:** La combinación de filtro temporal + búsqueda semántica por tema obliga a Claude a revisar más correos antes de poder clasificar cuáles aplican. A mayor volumen y criterios de filtrado, mayor tiempo de ejecución.
- **Viabilidad:** Por determinar según resultado final

---

## Prueba 4 — Redacción y envío puntual

### Prompt usado

```
Redacta y envía un correo a [correo de prueba] con asunto 
"Test Claude Chrome" y el cuerpo "Prueba de automatización."
```

### Resultado

- **Velocidad:** Buena — significativamente más rápido que la tarea de volumen
- **Error detectado:** Claude escribió correctamente el destinatario en su razonamiento interno, pero al interactuar con el campo de Outlook, el autocompletado del navegador sugirió un contacto similar ("tillo code") y Claude lo aceptó sin verificar que coincidía exactamente con la instrucción original
- **Tipo de error:** Interacción con autocompletado de UI — Claude ve una sugerencia visual y la acepta sin contrastarla contra el dato original

### Lección

En tareas con datos críticos (destinatarios, fechas, nombres), Claude Chrome puede ser víctima del autocompletado de la interfaz. Siempre verificar antes de ejecutar acciones irreversibles como enviar un correo.

---

## Compatibilidad con otros sistemas — Brightspace

Al probar Claude Chrome en el LMS Brightspace de la universidad, el comportamiento fue notablemente más tosco que en Outlook.

**Por qué funciona mejor en Outlook:**

- Estructura HTML semántica y estándar
- Interfaz construida para ser accesible y parseable
- Patrones de UI reconocibles para el modelo

**Por qué funciona peor en Brightspace:**

- Interfaces con carga dinámica de JavaScript
- iFrames anidados
- Estructura menos estándar y más compleja
- Claude ve la página pero le cuesta interpretar qué elemento hace qué

**Nota:** Claude en Chrome está en beta. La compatibilidad con sistemas complejos mejorará con versiones futuras.

**Estrategias para mejorar el comportamiento en sistemas complejos:**

- Dar contexto explícito antes de navegar: _"Estás en el LMS, el menú está a la izquierda, los cursos aparecen como tarjetas"_
- Guiar paso a paso en lugar de tareas abiertas
- Usar URLs directas a secciones específicas

---

## Mapa de viabilidad — Back Office universitario

|Tarea|Viabilidad|Notas|
|---|---|---|
|Redactar y enviar un correo específico|✅ Alta|Tarea puntual, rápida|
|Buscar un correo por remitente o asunto|✅ Alta|Scope definido|
|Crear evento en calendario|✅ Alta|Tarea puntual|
|Llenar formulario web puntual|✅ Alta|Depende del sistema|
|Clasificar bandeja de entrada completa|❌ Baja|Demasiado lento por volumen|
|Procesar 20+ correos|❌ Baja|No viable en tiempo real|
|Navegar Brightspace (beta)|⚠️ Media|Requiere guía explícita|

---

## Conclusión

Claude en Chrome es una herramienta de **tareas puntuales y acotadas**, no de procesamiento de volumen. Su valor real en back office universitario está en automatizar acciones específicas que hoy requieren navegación manual: enviar un correo con contexto, crear un evento, buscar información específica en un sistema web.

El limitante actual es arquitectónico — opera por visión de pantalla, no por API — lo que hace que tareas de volumen sean lentas. Esto mejorará con versiones futuras de la herramienta.

---

_Herramienta en beta — comportamiento puede variar entre sesiones y actualizaciones._