# agentes/ · quién hace cada tarea

Un archivo por agente: qué lee, qué hace y dónde se para. Todos leen el mismo `cerebro/`, igual que las personas del equipo.

| Agente | Qué hace | Dónde se para |
| --- | --- | --- |
| [`analitica.md`](analitica.md) | Mira tus números y trae solo lo que ha cambiado, con una posible causa | No toca campañas ni presupuestos |
| [`captacion.md`](captacion.md) | Mira si una empresa encaja contigo y prepara el primer mensaje | No envía mensajes, y antes de un correo en frío pregunta si tienes permiso para escribir |
| [`contenido.md`](contenido.md) | Convierte las preguntas de tus clientes en borradores con tu voz | No publica nada |
| [`anuncios.md`](anuncios.md) | Apunta qué prueba cada anuncio y propone pararlo, cambiarlo o subirlo | No cambia presupuestos ni apaga anuncios |

Empieza por uno. Rellena primero `cerebro/`, prepara la tarea con `/montar-flujo` y completa «Trabaja con» en el archivo del agente. Hasta que conectes tus herramientas, trabaja con lo que le pegues.

- **En Claude Code** están listos en `.claude/agents/`. Pide: "Usa el agente contenido".
- **En Codex, Cursor o Grok Build**, pide: "Lee `agentes/contenido.md` y síguelo".

Para crear otro, copia uno de estos archivos y cambia la tarea, lo que necesita y dónde se para. Está listo cuando una persona ha revisado su primera prueba.
