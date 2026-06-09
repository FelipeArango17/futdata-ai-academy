# Flujo del sistema — FutData Document System

## Diagrama

```
┌──────────────────────────────────────────────────┐
│  SECRETARIO DEL CLUB                             │
│  Ingresa info de la semana por categoría         │
│  (asistencias, partido, novedades)               │
└─────────────────────┬────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────┐
│  PROMPT 1 — Recolector de datos                  │
│  INPUT:  info cruda de la semana                 │
│  OUTPUT: reporte estructurado en 5 secciones     │
└──────────────────┬───────────────────────────────┘
                   │
         ┌─────────┴──────────┐
         │                    │
         ▼                    ▼
┌─────────────────┐  ┌─────────────────────────────┐
│  PROMPT 2       │  │  PROMPT 3                   │
│  Registro       │  │  Mensajes a padres           │
│  semanal        │  │  (WhatsApp)                 │
└─────────────────┘  └─────────────────────────────┘
```

## Regla de uso

El Prompt 1 siempre va primero. Su output se copia completo al Prompt 2 o al Prompt 3.

Excepción: el Prompt 3 se puede usar solo para avisos urgentes (cancelación de entrenamiento de último momento) sin necesidad del Prompt 1.

## Tiempo estimado

| Paso | Tiempo |
|------|--------|
| Rellenar Prompt 1 | 5 min |
| Generar registro (Prompt 2) | 2 min |
| Generar mensajes (Prompt 3) | 2 min |
| Revisión y envío | 3–5 min |
| **Total por categoría** | **~10 min** |