# Cómo trabajar en este repositorio

> Este archivo es para Codex, Cursor, Grok Build y otros asistentes que leen `AGENTS.md`. Dice lo mismo que `CLAUDE.md`: si cambias uno, cambia el otro.

Es el espacio de marketing y growth de una sola empresa. Lee este archivo primero.

Si te piden «instala el kit», sigue los pasos de `.claude/skills/instalar/SKILL.md`.

Si piden una skill que no sale en la lista de comandos, lee su archivo en `.claude/skills/` y sigue sus pasos en la misma conversación. No pidas abrir otra sesión.

## Antes de escribir nada

1. Lee lo que toque de `cerebro/`: como mínimo `empresa/`, `cliente-ideal/`, `posicionamiento/` y `mensajes/`, y además `voz/` para todo lo que se publique.
2. Si un apartado que necesitas está vacío o dice `Estado: pendiente`, dilo y ofrece ayudar a rellenarlo siguiendo la forma de la plantilla que ya hay en esa carpeta. No inventes lo que falta.
3. Si dos páginas del cerebro se contradicen, avisa antes de seguir. No elijas tú cuál vale.
4. Guarda el trabajo en `trabajo/<canal>/` con el nombre `AAAA-MM-tema.md`, por ejemplo `2027-01-plan-lanzamiento.md`.

## Reglas

- Cumple siempre `reglas/reglas-de-la-casa.md`: todo dato con fuente, lo supuesto marcado `[INFERIDO]`, aprobado no es validado y nadie aprueba lo suyo.
- Lo que escribas en `cerebro/` es una propuesta (`Estado: propuesto`) hasta que una persona lo apruebe.
- Escribe con la voz de `cerebro/voz/`. Si no hay voz, escribe claro y dilo.
- No guardes datos personales de clientes ni contactos: el cerebro guarda perfiles y recuentos, no listas.
- Cada nota `LEEME.md` cabe en una página. Son mapas, no documentos.

## Mapa

- `cerebro/`: lo que es verdad sobre la empresa
- `trabajo/`: lo que se produce
- `reglas/`: las reglas de la casa
- `agentes/`: un archivo por agente, con qué lee, qué hace y dónde se para
- `skills`: los pasos de cada tarea del cerebro y de los flujos: /instalar, /empezar, /cliente-ideal, /competencia, /posicionamiento, /mensajes, /voz, /montar-flujo, /medir, /rutina y /revisar-cerebro. Están en `.claude/skills/` y, para Codex, en `.agents/skills/`
- `prompts/`: los mismos textos, para pegar en cualquier chat
