![Marketing Engineering · repo base para equipos in-house](.github/banner.png)

# Marketing Engineering · repo base para equipos in-house

**Tu equipo de marketing ya usa Claude. El problema es que cada conversación empieza de cero.** Le vuelves a explicar qué vendes, a quién, contra quién compites y cómo habláis. Y aun así, la landing dice una cosa, el post de LinkedIn otra y la secuencia de outbound una tercera.

Este repo lo arregla. Es la estructura que le da a Claude el contexto de tu empresa **antes** de que escriba nada: lo rellenas una vez, lo mantienes vivo y, a partir de ahí, todo lo que sale suena a la misma empresa y dice lo mismo.

En español, pensado para SaaS B2B de España y Latinoamérica. Funciona con **Claude Code, Codex, Cursor y Grok Build**. No hace falta saber programar.

**[→ Usar esta plantilla](https://github.com/new?template_name=marketing-engineering&template_owner=gerardocolindresx)** &nbsp;·&nbsp; **[Hablar conmigo (30 min)](https://calendly.com/gerardocolindres/product-marketing)**

---

## Qué consigues

- **Contexto que no se pierde.** Cliente ideal, competencia, posicionamiento, mensajes y voz en seis páginas que Claude lee siempre primero.
- **Nada inventado.** Una regla de la casa obliga a poner la fuente de cada dato y a marcar lo supuesto como `[INFERIDO]`. Se acabaron las cifras que nadie sabe de dónde salen.
- **Criterio, no solo carpetas.** Cada apartado dice qué va dentro y cuándo está listo. Por ejemplo: el cliente ideal compara lo que cree el equipo con lo que dicen tus datos, y la competencia incluye siempre "no hacer nada".
- **Once skills listas.** Una para ponerlo en marcha, seis para el cerebro y cuatro para trabajar con él. Escribe «instala el kit» y te guía.
- **Agentes con el mismo contexto.** Cuatro agentes que leen el mismo cerebro que tu equipo y se paran para que decidas tú.

---

## Instálalo en un minuto

**Opción A · Con GitHub (recomendada).** Pulsa **[Usar esta plantilla](https://github.com/new?template_name=marketing-engineering&template_owner=gerardocolindresx)**, créalo como repositorio **privado** y ábrelo en Claude Code, Codex, Cursor o Grok Build. O desde la terminal:

```bash
gh repo create mi-marketing --template gerardocolindresx/marketing-engineering --private --clone
cd mi-marketing && claude
```

**Opción B · Sin GitHub.** Descarga el ZIP (botón verde *Code → Download ZIP*), descomprímelo y ábrelo en Claude Code o en la app de escritorio de Claude.

**Opción C · En un Proyecto de claude.ai.** Crea un Proyecto, sube `CLAUDE.md`, `reglas/` y `cerebro/` como conocimiento del proyecto, y pega los prompts de `prompts/` cuando los necesites.

Después, escribe **«instala el kit»** en Claude Code, Codex, Cursor o Grok Build. Te pregunta qué puede mirar, te enseña un mapa de lo que ya sabe de tu empresa y hace una primera tarea. Luego sigue con `/empezar`.

---

## Qué hay dentro

```
marketing-engineering/
├── cerebro/       lo que Claude lee primero: empresa, cliente ideal, competencia,
│                  posicionamiento, mensajes y voz
├── trabajo/       lo que produces, una carpeta por canal: contenido, web, linkedin,
│                  outbound, ventas y lanzamientos
├── reglas/        las tres reglas de la casa
├── agentes/       un archivo por agente: qué lee, qué hace y dónde se para
├── prompts/       las mismas skills, para pegar en cualquier chat
├── CLAUDE.md      instrucciones para Claude Code
├── AGENTS.md      las mismas, para Codex, Cursor y Grok Build
├── .claude/       skills y agentes, donde los busca Claude Code (Cursor lee las skills)
└── .agents/       las mismas skills, donde las busca Codex
```

**La idea:** `cerebro/` se escribe una vez y se mantiene al día. `trabajo/` es donde se produce. Como Claude lee el cerebro antes de escribir, todo sale con el mismo criterio.

Cada apartado de `cerebro/` trae ya su página vacía, con la forma que debe tener y `Estado: pendiente`. Se rellena en su sitio.

### Tutorial paso a paso

La guía completa, rellenando el cerebro de una empresa real como ejemplo, sale pronto en mi Substack, con vídeo en YouTube. Enlazaré los dos aquí.

### Las skills

| Skill | Qué hace | Dónde lo guarda |
| --- | --- | --- |
| `/instalar` | Revisa lo que tu IA y tus documentos ya saben, te enseña un mapa y hace una primera tarea | `trabajo/mapa-de-partida.md` |
| `/empezar` | Te enseña la carpeta y completa contigo la página de empresa | `cerebro/empresa` |
| `/cliente-ideal` | Compara lo que cree el equipo con lo que dicen tus datos | `cerebro/cliente-ideal` |
| `/competencia` | Propone la lista de competidores, incluido no hacer nada, y estudia los principales | `cerebro/competencia` |
| `/posicionamiento` | Decide en qué ganas frente a cada alternativa y con qué prueba | `cerebro/posicionamiento` |
| `/mensajes` | Escribe la promesa, los pilares y las respuestas a las objeciones | `cerebro/mensajes` |
| `/voz` | Saca cómo suenas de tus propios textos | `cerebro/voz` |
| `/montar-flujo` | Prepara el plan de tu primer flujo con tus datos y espera tu visto bueno | `trabajo/mi-flujo.md` |
| `/medir` | Comprueba con tus datos si el flujo ahorra trabajo y apunta lo que decidas | `trabajo/medidas.md` |
| `/rutina` | Lo convierte en una rutina semanal y propone la siguiente tarea | `trabajo/rutina.md` |
| `/revisar-cerebro` | Una vez al mes: qué está caducado, qué se contradice y qué dato es dudoso | todo el cerebro |

### Los agentes

Analítica, captación, contenido y anuncios. Empieza por uno: [`agentes/LEEME.md`](agentes/LEEME.md) explica cómo.

---

## Las tres reglas de la casa

Lo que convierte una carpeta de documentos en un cerebro fiable:

1. **Todo dato lleva fuente.** Lo que no la tiene se marca `[INFERIDO]`. Nunca se inventan cifras, clientes ni citas.
2. **Aprobado no es validado.** Que una persona dé algo por bueno para trabajar no es lo mismo que lo confirmen los datos. Cada página dice en cuál de los dos está.
3. **Nadie aprueba lo suyo.** Claude propone; una persona del equipo aprueba, y queda escrito quién y cuándo.

Completas en [`reglas/reglas-de-la-casa.md`](reglas/reglas-de-la-casa.md).

---

## La plantilla es gratis. Montarlo con tus datos reales es lo que hago yo.

Este repo es la estructura y el método. Rellenarlo con lo que de verdad pasa en tu empresa (CRM, facturación, llamadas, reseñas) y ponerlo a trabajar en un lanzamiento real es otra cosa. Eso es lo que hago con equipos de SaaS B2B:

| | Esta plantilla | Conmigo |
| --- | :---: | :---: |
| Los seis apartados con su plantilla, las reglas, las skills y los agentes de partida | ✓ | ✓ |
| Cerebro completo: producto, precios, canales, objetivos, ganado y perdido | | ✓ |
| Cliente ideal sacado de tu CRM y tu facturación, no solo de lo que cree el equipo | | ✓ |
| Agentes conectados a tus herramientas que preparan outbound, contenido y lanzamientos | | ✓ |
| Revisión mensual: qué cambió y qué dato está en duda | | ✓ |
| Un primer lanzamiento hecho con tu cerebro, de principio a fin | | ✓ |

**[Reserva 30 minutos conmigo →](https://calendly.com/gerardocolindres/product-marketing)** Miramos tu caso y te digo si tiene sentido montarlo juntos.

---

## Mantenerlo vivo

- Cada apartado tiene un dueño en el equipo.
- Se actualiza cuando cambia algo real: un competidor nuevo, un cambio de precio, un segmento nuevo, una venta perdida que se repite.
- Cada página lleva su fecha de revisión. Una vez al mes, `/revisar-cerebro`.

---

Hecho por **Gerardo Colindres**, growth y product marketing para SaaS B2B. **[Agenda una llamada](https://calendly.com/gerardocolindres/product-marketing)**.

Licencia MIT: cópialo, cámbialo y úsalo con tus clientes.
