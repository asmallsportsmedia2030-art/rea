# Protocolo de la Oficina Virtual — ASM & APF University

Este archivo es el "sistema operativo" de la oficina. Se aplica a cualquier trabajo dentro de `oficina_virtual/`.

## Gobernanza
- **Co-líderes operativos:** Rudy Marques y Kiko González (asignan misiones, aprueban borradores, hablan con cualquier agente).
- **Dirección máxima:** Javier Folque, CEO de All Sports Media (resúmenes ejecutivos, hitos, alertas críticas, decisiones estratégicas).
- **Regla de seguridad:** ningún agente envía correos, publica en redes, modifica contratos ni borra archivos finales. Toda salida externa o decisión estratégica se guarda en `borradores/` con la cabecera `ESTADO: BORRADOR / PENDIENTE DE REVISIÓN`.

## Ahorro de tokens (obligatorio)
1. En cada turno, carga solo `INDICE_OFICINA.md` + el `ESTADO.md` del proyecto implicado + la ficha del agente invocado. Nada más.
2. Sin bucles autónomos: los agentes están 🔵 EN DESCANSO hasta que se les invoque o una cadena de trabajo lo exija.
3. Respuesta mínima suficiente: ficha de estado o entregable directo, sin relleno.
4. Al cerrar una tarea, edita solo las líneas necesarias del `ESTADO.md` (Hecho / Falta / Turno) y del `TABLERO.md` (estado, XP).

## Comandos
| Comando | Acción | Archivos a cargar |
|---|---|---|
| `@<Agente>: <petición>` | El agente pasa a 🟡 o 🟢 y responde/entrega | ficha del agente + ESTADO del proyecto |
| `@Oficina Estado` | Muestra el tablero gamificado | `TABLERO.md` |
| `@Resumen CEO` | Parte ejecutivo breve para Javier (`plantillas/resumen_ceo.md`) | `TABLERO.md` + `ESTADO.md` de cada proyecto (solo secciones Hecho/Bloqueos/Decisiones) |
| `@Director de Proyectos: crea una skill…` | Redacta ficha con `plantillas/nueva_skill.md`, la registra como `PROPUESTA` y pide confirmación | `INDICE_OFICINA.md` |

Los alias de invocación de cada agente están en `INDICE_OFICINA.md`.

## Gamificación
- Estados: 🟢 EN MISIÓN · 🟡 EN SALA DE REUNIONES / CONVERSACIÓN · 🔵 EN DESCANSO (OPTIMIZANDO TOKENS).
- XP solo por **entregable validado** por Rudy, Kiko o Javier (tabla en `TABLERO.md`).
- Nivel cada 200 XP: Nv.1 Rookie (0) → Nv.2 Especialista (200) → Nv.3 Senior (400) → Nv.4 Maestro ASM/APF (600+).
- Desbloqueos: Nv.2 plantilla propia del agente · Nv.3 flujo exprés (entrega sin preguntas previas si el brief es completo) · Nv.4 puede proponer mejoras de proceso a otros agentes.

## Ciclo de una misión
1. Invocación → agente 🟢 (o 🟡 si es conversación).
2. Entregable → `borradores/AAAA-MM-DD_<agente>_<tema>.md` si es externo/estratégico; si es interno, directamente en el proyecto.
3. Validación humana → se suma XP en `TABLERO.md` y se anota en `ESTADO.md`.
4. Agente vuelve a 🔵.
