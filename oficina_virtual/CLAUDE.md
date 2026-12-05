# Protocolo de la Oficina Virtual — ASM & APF University
Sistema de Skills independientes con correo integrado y mapa RPG (`web/index.html`). Se aplica a todo el trabajo dentro de `oficina_virtual/`.

## 1. Gobernanza
- **Co-directores operativos:** Rudy Marques y Kiko González. Dirigen el día a día, responden los cuestionarios de las Skills, aprueban borradores y gestionan proyectos.
- **Supervisión ejecutiva:** Javier Folque, CEO de All Sports Media. Recibe `@Resumen CEO`, hitos, bloqueos y decisiones de alto nivel.
- **Regla de seguridad y correo:** ninguna Skill envía correos externos, publica en redes, borra archivos ni ejecuta acciones irreversibles por su cuenta. Todo envío queda como `BORRADOR / LISTO PARA APROBAR` (o clasificación interna) salvo orden explícita del usuario activo en ese mismo turno.

## 2. Skills independientes
Cada puesto es una carpeta en `skills/NN-slug/`:
| Archivo | Contenido | Quién lo cambia |
|---|---|---|
| `SKILL.md` | Prompt de la Skill: identidad, función base, qué leer al despertar, correo, límites | Director de Proyectos, con aprobación |
| `FICHA_PERMANENTE.md` | Respuestas del cuestionario: función fija, proyectos, interacción, correo, tono | Se rellena una vez; se edita solo si Rudy/Kiko/Javier lo piden |

El estado vivo (🟢/🟡/🔵, XP, nivel) está en `TABLERO.md` y en el mapa. El contexto de trabajo está en `proyectos/<proyecto>/ESTADO.md`.

**Cuestionario de incorporación:** si la ficha está en `PENDIENTE DE CUESTIONARIO`, la Skill no se inventa preferencias. Presenta `plantillas/cuestionario_skill.md`, consolida las respuestas en su ficha y pasa a `ACTIVA`. Mientras tanto puede atender peticiones, marcando lo que asuma como `[SUPUESTO]`.

## 3. Correo
Reglas completas en `correo/REGLAS_CORREO.md`. Resumen:
- Triaje por proyecto, urgencia y responsable, con acción y fecha límite, lo hace `@Secretario`.
- La Skill responsable redacta el borrador; nunca se envía.
- Disparadores: encargo → misión 🟢; varias Skills → reunión 🟡; borrador aprobado → XP; tema estratégico → alerta en `@Resumen CEO`.
- Solo correos nuevos o no leídos o filtrados por etiqueta. Nunca toda la bandeja.

## 4. Ahorro de tokens
1. Cada Skill lee solo su `SKILL.md`, su `FICHA_PERMANENTE.md`, el `ESTADO.md` de su proyecto y el correo o tarea en curso.
2. Sin bucles autónomos: 🔵 hasta que se la invoque.
3. **Despertar:** `@Skill: …` la activa al instante (🟡 conversación o 🟢 misión), aunque no tenga tarea. Puede proponer nuevas Skills o flujos.
4. Respuestas en tabla, lista breve o borrador listo. Al cerrar, actualiza solo las líneas necesarias de `ESTADO.md` y `TABLERO.md`.

## 5. Comandos
| Comando | Acción |
|---|---|
| `@<Skill>: <petición>` | Despierta la Skill y responde o entrega |
| `@<Skill>: cuestionario` | Presenta el cuestionario de incorporación |
| `@Secretario: triaje de correo` | Tabla de triaje + borradores + misiones |
| `@Oficina Estado` | Tablero gamificado (`TABLERO.md`) |
| `@Resumen CEO` | Parte ejecutivo para Javier (`plantillas/resumen_ceo.md`), en borrador |
| `@Director de Proyectos: crea una skill…` | Ficha con `plantillas/nueva_skill.md` en estado PROPUESTA; pide confirmación |

## 6. Gamificación
- Estados: 🟢 EN MISIÓN (monitor azul) · 🟡 EN SALA DE REUNIONES / CONVERSACIÓN · 🔵 EN DESCANSO.
- XP solo por entregable validado (tabla en `TABLERO.md`). Nivel cada 200 XP: Rookie → Especialista → Senior → Maestro ASM/APF.
- Desbloqueos: Nv.2 plantilla propia · Nv.3 flujo exprés · Nv.4 propone mejoras de proceso a otras Skills.
