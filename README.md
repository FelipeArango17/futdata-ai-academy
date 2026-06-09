# FutData Document System
### Sistema de prompts para la gestión semanal de un club deportivo de barrio

Sistema de 3 prompts interconectados para que el secretario de un club deportivo lleve el control semanal de cada categoría y se comunique con los padres de familia sin perder tiempo redactando desde cero.

---

## El problema que resuelve

El secretario de un club de barrio maneja varias categorías (Sub-9 a Sub-16), cada una con su grupo de jugadores y sus propios padres. Cada semana tiene que registrar asistencias, anotar el resultado del partido y mandar mensajes a los papás para convocatorias, cancelaciones o avisos.

Este sistema convierte ese proceso en minutos. El secretario ingresa la información una sola vez (Prompt 1) y a partir de ahí genera el registro semanal y los mensajes a los padres sin volver a escribir nada desde cero.

---

## Flujo del sistema

```
┌─────────────────────────────────────────┐
│  PROMPT 1                               │
│  Recolector de datos semanales          │  ← secretario ingresa info de la semana
│  (asistencias, partido, novedades)      │     por categoría
└──────────────┬──────────────────────────┘
               │ datos estructurados
               ▼
  ┌────────────┴──────────────┐
  │                           │
  ▼                           ▼
┌───────────────────┐   ┌──────────────────────────┐
│  PROMPT 2         │   │  PROMPT 3                │
│  Registro semanal │   │  Mensajes a padres        │
│  (para FutData    │   │  (convocatoria,           │
│  o directiva)     │   │  cancelación, avisos)     │
└───────────────────┘   └──────────────────────────┘
```

---

## Categorías que maneja el club

Sub-9 · Sub-10 · Sub-11 · Sub-12 · Sub-13 · Sub-14 · Sub-15 · Sub-16

Cada categoría tiene su propio grupo. El Prompt 1 se ejecuta una vez por categoría por semana.

---

## Prompts del sistema

### Prompt 1 — Recolector de datos semanales

**Cuándo usarlo:** Al cierre de cada semana, una vez por categoría.

**Input:** Categoría, asistencias a entrenamientos, resultado del partido, novedades.

**Output:**
- Lista de asistencia con estado de cada jugador
- Registro del partido (si hubo)
- Novedades de la semana
- Pendientes para hacer seguimiento

→ [Ver prompt completo](prompts/01-recolector-datos.md)

---

### Prompt 2 — Registro semanal

**Cuándo usarlo:** Después del Prompt 1, para dejar constancia de la semana.

**Input:** Output del Prompt 1.

**Output:**
- Resumen breve listo para guardar en FutData o enviar a la directiva
- Asistencia, partido y pendientes en formato claro

→ [Ver prompt completo](prompts/02-registro-semanal.md)

---

### Prompt 3 — Mensajes a padres de familia

**Cuándo usarlo:** Cuando necesitas notificar a los padres — convocatoria, cancelación o cualquier aviso.

**Input:** Output del Prompt 1 + tipo de mensaje que necesitas.

**Output:**
- Mensaje listo para copiar en WhatsApp
- Tipos: convocatoria al partido (con confirmación), cancelación de entrenamiento, aviso general, recordatorio de pago

→ [Ver prompt completo](prompts/03-mensajes-padres.md)

---

## Ejemplo completo

Ver [`examples/caso-completo-semana-tipo.md`](examples/caso-completo-semana-tipo.md) para un walkthrough de los 3 prompts con la categoría Sub-12 en una semana con partido ganado, un jugador ausente y un pago pendiente.

---

## Cómo usarlo

1. Abre el **Prompt 1** al cierre de la semana
2. Rellena las variables en `[CORCHETES]` con la info real de esa categoría
3. Pega el prompt en Claude, ChatGPT, Gemini o Copilot
4. Copia el output y úsalo en el **Prompt 2** para el registro, o en el **Prompt 3** para los mensajes
5. Revisa y envía

No requiere conocimientos técnicos. Funciona desde el celular.

---

## Estructura del repositorio

```
futdata-ai-academy/
├── README.md
├── prompts/
│   ├── 01-recolector-datos.md
│   ├── 02-registro-semanal.md
│   └── 03-mensajes-padres.md
├── examples/
│   └── caso-completo-semana-tipo.md
└── docs/
    └── flujo-sistema.md
```

---

## Resultado concreto

| Tarea | Tiempo manual | Con el sistema |
|---|---|---|
| Organizar info de la semana | 20–30 min | 5 min |
| Redactar registro semanal | 15–20 min | 3 min |
| Escribir mensajes a padres | 15–20 min | 3 min |
| **Total semanal por categoría** | **~1 hora** | **~10 min** |

Con 8 categorías activas: ahorro estimado de 6 a 7 horas semanales para la secretaría del club.

---

## Proyecto

Desarrollado como parte del reto de productividad con IA — Platzi AI Academy.
Proyecto 1 de 5: Sistema de prompts para gestión deportiva.

Contexto: Este sistema es parte del portafolio de FutData, software de administración para clubes deportivos.