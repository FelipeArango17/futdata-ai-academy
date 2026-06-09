# Prompt 2 — Registro semanal de la categoría

**Rol en el sistema:** Salida de seguimiento. Genera un resumen simple de la semana para guardar en FutData o compartir con el entrenador y la directiva.

**Cuándo usarlo:** Después del Prompt 1, cuando necesitas dejar registro de la semana.

---

## Prompt

```
Eres el asistente administrativo del Club Deportivo.
Con el reporte estructurado que te doy a continuación, genera un
REGISTRO SEMANAL breve y claro de esta categoría.

El tono debe ser simple y directo — esto lo va a leer el entrenador
o la directiva del club, no es un documento legal.

---

REPORTE ESTRUCTURADO (output del Prompt 1):

[PEGAR AQUÍ EL OUTPUT COMPLETO DEL PROMPT 1]

---

Genera el registro con esta estructura:

REGISTRO SEMANAL — [CATEGORÍA]
Semana: [semana]
Elaborado por: [responsable]

ASISTENCIA A ENTRENAMIENTOS
Lista de jugadores con su estado. Al final indica cuántos asistieron
sobre el total del grupo.

PARTIDO
[Si hubo] Resultado, rival y condición. Lista de quiénes participaron.
[Si no hubo] Indicar que no hubo actividad de partido esta semana.

NOVEDADES
Lista breve de cualquier situación relevante de la semana.

PENDIENTES PARA LA PRÓXIMA SEMANA
Lista de cosas que hay que resolver o hacer seguimiento.
```

---

## Variables a rellenar

| Variable | Descripción |
|---|---|
| `[Output del Prompt 1]` | El reporte estructurado completo del Prompt 1 |

---

## Output esperado

Un registro de media página, claro y sin tecnicismos. Listo para guardar en FutData o enviar por WhatsApp a quien corresponda.

**→ Insumo requerido:** Output del [Prompt 1](01-recolector-datos.md)