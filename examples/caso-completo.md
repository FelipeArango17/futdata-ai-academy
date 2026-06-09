# Caso completo — Sub-12 / Semana del 2 al 8 de junio

Este ejemplo muestra cómo fluyen los 3 prompts con datos ficticios de una semana real. Úsalo para entender el sistema antes de aplicarlo con datos reales.

---

## El contexto

**Categoría:** Sub-12  
**Semana:** 2 al 8 de junio de 2026  
**Secretario:** Felipe García  
**Situación:** Semana con dos entrenamientos y partido el sábado. Un jugador no pudo ir al partido, otro tiene cuota pendiente.

---

## Prompt 1 — Variables rellenas

```
CATEGORÍA: Sub-12
SEMANA: 2 al 8 de junio de 2026
RESPONSABLE: Felipe García

ENTRENAMIENTOS DE LA SEMANA:
Cantidad de sesiones: 2

- Juan Martínez — Asistió / Asistió
- Carlos López — Asistió / No asistió
- Andrés Ríos — Asistió / Asistió
- Samuel Torres — No asistió / No asistió
- Miguel Herrera — Asistió / Asistió
- David Castro — Asistió / Asistió
- Sebastián Mora — Asistió / Asistió

PARTIDO:
¿Hubo partido esta semana? Sí
- Rival: Escuela de Fútbol Norte
- Resultado: 3 - 1
- ¿Dónde?: Local
- Jugadores que asistieron: Juan Martínez, Andrés Ríos, Miguel Herrera,
  David Castro, Sebastián Mora, Carlos López
- Jugadores que no asistieron: Samuel Torres — los papás avisaron que
  tenía compromiso familiar

NOVEDADES:
- Samuel Torres tiene la cuota de mayo sin pagar
- Carlos López llegó tarde al entrenamiento del jueves sin avisar
```

---

## Output del Prompt 1

```
REPORTE ESTRUCTURADO — Sub-12
Semana: 2 al 8 de junio de 2026
Responsable: Felipe García

1. ENCABEZADO
Categoría: Sub-12 | Semana: 2–8 junio 2026 | Responsable: Felipe García

2. ASISTENCIA A ENTRENAMIENTOS
Sesiones realizadas: 2 (martes y jueves)

- Juan Martínez — Asistió ambas
- Carlos López — Asistió martes / No asistió jueves (llegó tarde)
- Andrés Ríos — Asistió ambas
- Samuel Torres — No asistió ninguna
- Miguel Herrera — Asistió ambas
- David Castro — Asistió ambas
- Sebastián Mora — Asistió ambas

Total: 5 de 7 jugadores con asistencia completa.

3. PARTIDO
Resultado: Victoria 3–1 vs Escuela de Fútbol Norte (Local)
Asistieron: Juan Martínez, Andrés Ríos, Miguel Herrera, David Castro,
Sebastián Mora, Carlos López (6 de 7)
No asistió: Samuel Torres — compromiso familiar (avisado con anticipación)

4. NOVEDADES
- Samuel Torres: cuota de mayo pendiente de pago
- Carlos López: inasistencia al entrenamiento del jueves sin aviso previo

5. PENDIENTES
- Contactar a los papás de Samuel Torres por la cuota pendiente
- Hablar con Carlos López o sus papás sobre la ausencia del jueves
```

---

## Output del Prompt 2 — Registro semanal

```
REGISTRO SEMANAL — Sub-12
Semana: 2 al 8 de junio de 2026
Elaborado por: Felipe García

ASISTENCIA A ENTRENAMIENTOS
- Juan Martínez ✓✓
- Carlos López ✓✗
- Andrés Ríos ✓✓
- Samuel Torres ✗✗
- Miguel Herrera ✓✓
- David Castro ✓✓
- Sebastián Mora ✓✓

Asistencia completa: 5 de 7 jugadores.

PARTIDO
Victoria 3–1 frente a Escuela de Fútbol Norte (local).
Participaron 6 de 7 jugadores. Samuel Torres avisó con anticipación.

NOVEDADES
- Samuel Torres tiene cuota de mayo pendiente.
- Carlos López no llegó al entrenamiento del jueves sin avisar.

PENDIENTES PARA LA PRÓXIMA SEMANA
- Hablar con los papás de Samuel Torres por el pago pendiente.
- Recordarle a Carlos que debe avisar cuando no pueda llegar.
```

---

## Output del Prompt 3 — Mensajes a padres

**Tipo marcado:** Convocatoria al partido (para la siguiente jornada)

---

**Mensaje de convocatoria — Sub-12:**

> "Buenas tardes, papás de la Sub-12 🟢
>
> Les informamos que el próximo partido es:
>
> 📅 Sábado 14 de junio
> ⏰ Presentación: 2:00 PM
> 📍 Estadio Municipal del Sur (Visitante)
> 🆚 Rival: Deportivo Sur
>
> Por favor confirmennos si su hijo puede asistir respondiendo este mensaje con ✅ o ❌.
>
> Cualquier novedad avísennos con anticipación.
> — Secretaría | Club Deportivo"

---

**Mensaje de recordatorio de pago — papás de Samuel Torres:**

> "Buenas tardes, les recordamos que la cuota del mes de mayo de Samuel está pendiente.
>
> Por favor comuníquense con la secretaría para ponerse al día. Cualquier duda con gusto les ayudamos.
> — Secretaría | Club Deportivo"

---

*Este ejemplo muestra cómo el Prompt 1 se ejecuta una vez y su output alimenta tanto el registro semanal (Prompt 2) como los mensajes a los padres (Prompt 3), sin tener que repetir información.*