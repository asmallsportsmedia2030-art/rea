# Correo en la oficina virtual

## Principios
- **Nunca se envía nada** sin orden explícita del usuario activo en ese turno. El resultado normal es un borrador en Gmail (`BORRADOR / LISTO PARA APROBAR`) o una clasificación interna.
- **Solo lo nuevo:** cada pasada procesa correos no leídos y sin la etiqueta `Oficina/Triado`, como máximo 25 por pasada. Primero se leen remitente, asunto y fragmento; el correo completo solo se abre si hay que responder.
- Nunca se borran ni archivan correos automáticamente.

## Etiquetas propuestas (pendientes de confirmar)
| Etiqueta | Skill responsable |
|---|---|
| `ASM/INDES` | Gestor INDES El Salvador |
| `ASM/Ecuador` | Gestor Ecuador Level Up |
| `APF/Academico` | Gestor Académico APF |
| `APF/Membresia` | Creador Formativo APF |
| `APF/RRSS` · `APF/Video` | Creador RRSS APF · Editor Vídeo APF |
| `FIFA/SriLanka` | Gestor FIFA Sri Lanka |
| `Direccion` | Rudy/Kiko; escalado a Javier si es estratégico |
| `Oficina/Triado` · `Oficina/Borrador-listo` | Marcas de control del sistema |

## Triaje (lo hace `@Secretario`)
Salida: una tabla, nada más.

| Remitente | Asunto | Proyecto | Urgencia (alta/media/baja) | Responsable | Skill | Acción | Fecha límite |
|---|---|---|---|---|---|---|---|

Urgencia alta: plazo en menos de 48 h, cliente o institución esperando respuesta, o riesgo económico o de reputación.

## Disparadores de la oficina
| Evento | Efecto |
|---|---|
| Correo con encargo para una Skill | Misión asignada: la Skill pasa a 🟢 y se enciende su monitor |
| Correo que necesita a 2 o más Skills | Reunión en sala A/B (🟡) con el tema del correo |
| Borrador creado | Etiqueta `Oficina/Borrador-listo` y línea en el Registro |
| Borrador aprobado por Rudy/Kiko | Entregable validado: suma XP según `TABLERO.md` |
| Correo estratégico (contratos, dinero, crisis) | Entra en el próximo `@Resumen CEO` como alerta para Javier |

## Cómo se ejecuta
1. **Bajo demanda** (por defecto): `@Secretario: triaje de correo`.
2. **Programado** (opcional, requiere aprobación): una pasada en días laborables por la mañana que deje la tabla de triaje y los borradores.
3. **Por etiqueta**: `@Gestor INDES El Salvador: revisa ASM/INDES` procesa solo esa etiqueta.

Herramientas: conector de Gmail (buscar, leer, crear borrador y etiquetar; **enviar está prohibido** por estas reglas). En la web multiusuario, un webhook o una tarea programada actualizará el mapa en directo.
