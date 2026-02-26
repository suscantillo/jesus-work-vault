# Claude en Chrome — Documento General

> **Herramienta:** Claude en Chrome (extensión, beta)  
> **Contexto:** Back office universitario, analítica y uso docente  
> **Objetivo:** Consolidar qué puede hacer Claude Chrome, qué no puede, y dónde tiene valor real.

--
## ¿Qué es Claude en Chrome?

Claude en Chrome es un agente de navegación. Opera el navegador como lo haría un humano: toma screenshots, interpreta lo que ve, hace clic, navega entre páginas, llena formularios y extrae información de forma autónoma.

**No tiene acceso a APIs de los servicios que visita** — ve la página visualmente y actúa sobre ella. Esto define tanto sus capacidades como sus límites.

---

## Cómo funciona por dentro

Cada acción de Claude Chrome sigue este ciclo:

```
Navegar → Tomar screenshot → Interpretar visualmente → 
Decidir acción → Ejecutar → Tomar screenshot → repetir
```

Esto significa que **consume tokens de forma intensiva** — cada screenshot es procesado por el modelo. A mayor volumen de páginas o elementos a revisar, mayor tiempo y mayor costo en tokens.

---

## Limitaciones conocidas

- **No soporta conexiones MCP** — no puede conectarse a servicios externos mediante protocolo
- **Interacción con UI limitada** — puede confundirse con autocompletados, sugerencias de la interfaz o elementos dinámicos
- **No viable para alto volumen** — leer 20+ correos, procesar cientos de registros o navegar muchas páginas es lento y costoso
- **Compatibilidad variable** — funciona mejor en interfaces HTML estándar, peor en sistemas con JavaScript dinámico, iFrames o estructuras no convencionales
- **Beta** — el comportamiento puede variar entre sesiones y actualizaciones

---

## Compatibilidad con sistemas

|Sistema|Comportamiento|Por qué|
|---|---|---|
|**Outlook**|✅ Bueno|HTML semántico, interfaz estándar y accesible|
|**Google Analytics / dashboards**|✅ Bueno|Estructura de datos visual clara|
|**Brightspace (LMS)**|⚠️ Tosco|JavaScript dinámico, iFrames, estructura no estándar|
|**Portales administrativos complejos**|⚠️ Variable|Depende de la estructura del sistema|

**Estrategia para sistemas complejos:** dar contexto explícito antes de navegar, guiar paso a paso y usar URLs directas a secciones específicas en lugar de dejar que Claude navegue desde el inicio.

---

## Casos de uso probados en vivo

### Prueba 1 — Clasificación de bandeja de entrada (tarea de volumen)

**Prompt:**

```
Lee mis últimos 20 correos en bandeja y dime cuál requieren respuesta
```

**Cómo operó:** 52 pasos — click → wait → screenshot → leer → siguiente correo → repetir.

**Lo que identificó correctamente:**

|Correo|Clasificación|
|---|---|
|Comunicaciones Uninorte — Saber Pro|Marketing, no requiere respuesta|
|Certificado Ciberseguridad|Informativo, no requiere respuesta|
|Inducciones virtuales obligatorias|⚠️ Acción requerida|
|Recordatorio Álgebra Lineal II|⚠️ Acción académica requerida|
|Invitación LinkedIn|Requiere aceptar/rechazar|
|Taller Ecuaciones Diferenciales — límite 13 marzo|🔴 Urgente|

**Resultado:** Precisión alta, tiempo +5 minutos. No viable para uso cotidiano.

---

### Prueba 2 — Búsqueda y resumen por contacto

**Prompt:**

```
Busca todos los correos del profesor Ricardo Villanueva Polanco 
y hazme un resumen general de la información
```

**Resultado:** ~3 minutos, resumen completo y ejecutivo de menos de 30 correos. Precisión alta, sin errores. Viabilidad media-alta — útil para ponerse al día antes de una reunión o transferir contexto a otro miembro del equipo.

---

### Prueba 3 — Búsqueda temática en rango de fechas

**Prompt:**

```
En el último mes, busca todos los correos referentes 
a mi trabajo de estudiante semillero en DTIC
```

**Resultado:** Lento. La combinación de filtro temporal + búsqueda semántica por tema obliga a Claude a revisar más correos antes de poder clasificar cuáles aplican. A mayor volumen y criterios simultáneos, mayor tiempo de ejecución.

---

### Prueba 4 — Redacción y envío puntual

**Prompt:**

```
Redacta y envía un correo a jesuscantillocode@gmail.com 
con asunto "Test Claude Chrome" y el cuerpo "Prueba de automatización."
```

**Resultado:** Buena velocidad. Error detectado: Claude escribió correctamente el destinatario en su razonamiento interno, pero el autocompletado de Outlook sugirió un contacto similar ("tillo code") y Claude lo aceptó sin verificar.

**Lección:** En tareas con datos críticos (destinatarios, fechas), Claude Chrome puede ser víctima del autocompletado de la UI. Verificar siempre antes de ejecutar acciones irreversibles.

---

### Prueba 5 — Comparación de precios entre tiendas

**Prompt:**

```
Busca en Google el precio de una licencia anual de Microsoft 365 
Business Basic. Revisa los primeros 3 resultados y dime cuál 
tiene el mejor precio y dónde comprarlo.
```

**Resultado:** _(pendiente)_

---

## Workflows avanzados documentados

Más allá de las pruebas puntuales, Claude Chrome puede ejecutar workflows completos y repetibles. Estos casos vienen de uso real:

### Reporte semanal automatizado

Cada lunes, en lugar de copiar manualmente métricas de múltiples dashboards (Google Analytics, Mixpanel, Stripe), Claude entra a cada uno, extrae los números clave, compila el reporte en un formato estándar y lo guarda.

**Valor:** ~100 minutos ahorrados al mes. Elimina el olvido de tareas recurrentes.

**Aplicación universitaria:** Consolidar métricas de sistemas académicos, reportes de uso de plataformas o indicadores de gestión que hoy se hacen manualmente cada semana.

### Seguimiento de correos sin respuesta

```
Revisa mis correos enviados del último mes. Encuentra mensajes 
que debieron recibir respuesta pero no la tuvieron. 
Redacta seguimientos apropiados para mi revisión.
```

Claude navega la carpeta de enviados, identifica hilos sin respuesta y redacta follow-ups con contexto. Útil para equipos pequeños donde los correos importantes se pierden entre el volumen diario.

### Automatización de formularios repetitivos

Claude puede grabar un workflow de llenado de formulario una vez y repetirlo automáticamente. Útil para procesos administrativos con pasos siempre iguales: portales de compras, sistemas de solicitudes, formularios de reporte.

**Cómo:** Ejecutar el proceso una vez diciéndole a Claude que lo memorice como workflow, luego invocarlo con "ejecuta el workflow de [nombre]."

### Comparación UI vs mockup

Abrir dos pestañas — una con el mockup (HTML) y otra con la aplicación real — y pedirle a Claude que navegue ambas y genere un documento describiendo diferencias de UX/UI. Útil para equipos de desarrollo que necesitan validar implementaciones contra diseños.

---

## Mapa de viabilidad — Back Office universitario

|Tarea|Viabilidad|Tiempo estimado|
|---|---|---|
|Redactar y enviar un correo específico|✅ Alta|~1 min|
|Buscar correos de un contacto y resumir|✅ Alta|~3 min / 30 correos|
|Crear evento en calendario con asistentes|✅ Alta|~1 min|
|Comparación de precios entre sitios web|✅ Alta|~2-3 min|
|Automatizar formularios repetitivos|✅ Alta|Depende del formulario|
|Comparación UI vs mockup|✅ Alta|~5 min|
|Reporte semanal desde múltiples dashboards|⚠️ Media|~10-15 min|
|Búsqueda temática en rango de fechas|⚠️ Media|Variable|
|Clasificar bandeja de entrada completa|❌ Baja|+5 min / 20 correos|
|Procesar alto volumen de registros|❌ Baja|No viable|
|Navegar Brightspace sin guía explícita|❌ Baja|Comportamiento tosco|

---

## Conclusión

Claude en Chrome es una herramienta de **tareas puntuales y acotadas**. Su mayor valor está en automatizar acciones específicas que hoy requieren navegación manual repetitiva — no en procesar volumen.

El patrón que funciona es: **tarea clara + scope definido + sistema con interfaz estándar.**

Enseñarle un workflow una vez y que lo repita es posible y es donde más valor genera para back office — convierte tareas manuales recurrentes en comandos de una línea.

---

_Herramienta en beta — comportamiento puede variar entre sesiones y actualizaciones._