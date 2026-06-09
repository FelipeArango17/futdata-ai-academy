# Prompt 1 — Recolector de datos semanales

**Rol en el sistema:** Entrada principal. Su output alimenta el Prompt 2 (registro semanal) y el Prompt 3 (mensajes a padres).

**Cuándo usarlo:** Al cierre de cada semana, una vez por categoría.

---

## Prompt

```
Eres el asistente administrativo del Club Deportivo.
Voy a darte la información de la semana de una categoría específica.
Organízala en un formato claro y estructurado que luego usaré para
generar el registro semanal y los mensajes a los padres de familia.

CATEGORÍA: [Sub-9 / Sub-10 / Sub-11 / Sub-12 / Sub-13 / Sub-14 / Sub-15 / Sub-16]
SEMANA: [número o fecha de la semana]
RESPONSABLE: [nombre del secretario o entrenador]

ENTRENAMIENTOS DE LA SEMANA:
Cantidad de sesiones: [N°]
- [Nombre del jugador] — [Asistió / No asistió / Falta justificada]
- [Nombre del jugador] — [Asistió / No asistió / Falta justificada]
(repetir por cada jugador)

PARTIDO (si hubo):
¿Hubo partido esta semana? [Sí / No]
- Rival: [nombre]
- Resultado: [nuestros goles] - [goles rival]
- ¿Dónde?: [Local / Visitante]
- Jugadores que asistieron al partido: [lista de nombres]
- Jugadores que no asistieron: [lista y motivo si se sabe]

NOVEDADES:
[Cualquier novedad relevante de la semana: lesión leve, jugador que
se retira, pago pendiente, documento faltante, lo que sea]

---

Con esta información genera un REPORTE ESTRUCTURADO con estas secciones:

1. ENCABEZADO (categoría, semana, responsable)
2. ASISTENCIA A ENTRENAMIENTOS (lista simple con estado de cada jugador)
3. PARTIDO (resultado y quiénes participaron — omitir si no hubo partido)
4. NOVEDADES (lista de cualquier situación relevante)
5. PENDIENTES (jugadores o situaciones que requieren seguimiento o mensaje)
```

---

## Variables a rellenar

| Variable | Ejemplo |
|---|---|
| Categoría | Sub-12 |
| Semana | Semana del 2 al 8 de junio |
| Responsable | Felipe García |
| Nombre del jugador | Juan Martínez |

---

## Output esperado

Un reporte limpio y organizado por secciones. Cópialo completo para usarlo en el Prompt 2 o el Prompt 3.

**→ Siguiente paso:** [Prompt 2](02-registro-semanal.md) para el resumen de la semana, o [Prompt 3](03-mensajes-padres.md) para los mensajes a padres.