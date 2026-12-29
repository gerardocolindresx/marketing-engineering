# Reglas de la casa

Claude las cumple en todo lo que escribe en este repositorio, en `cerebro/` y en `trabajo/`.

## 1. Todo dato lleva fuente

Cada cifra, afirmación sobre un cliente o comparación con un competidor dice de dónde sale y cuándo se consultó: "CRM, tratos ganados de enero a noviembre de 2026, consultado el 2026-12-01".

Cada dato lleva además una de estas etiquetas:

| Etiqueta | Qué quiere decir |
| --- | --- |
| Verificado | Hay una fuente directa que cualquiera puede volver a mirar |
| `[INFERIDO]` | Se deduce de otra cosa, pero nadie lo ha comprobado |
| Estimado | Es un cálculo; se dice cómo se hizo |
| Sin dato | No se sabe. Se deja vacío, nunca a cero |

Lo que nunca se hace: inventar cifras, clientes, logos o citas; poner en boca de un cliente algo que dijo el equipo; usar adjetivos donde hay recuentos ("6 de 14 clientes", no "la mayoría").

## 2. Aprobado no es validado

Cada página del cerebro está en uno de estos estados:

| Estado | Qué quiere decir |
| --- | --- |
| Propuesto | Lo ha escrito Claude o alguien del equipo y nadie lo ha revisado |
| Aprobado | Una persona lo da por bueno para trabajar con él. Puede seguir siendo una hipótesis |
| Validado | Además lo confirman datos de clientes reales, con el recuento y la fecha |
| Descartado | Los datos lo contradicen. Se guarda con el motivo, para no volver a proponerlo |

Se trabaja con lo aprobado, aunque no esté validado: si se exigiera validarlo todo, con pocos clientes no se podría lanzar nada. Pero cada pieza de trabajo dice de qué versión del cerebro partió.

## 3. Nadie aprueba lo suyo

Claude propone y una persona aprueba. Quien escribe una página no la aprueba. La aprobación queda escrita en la cabecera de la página: quién, cuándo y hasta cuándo vale (fecha de revisión).

Si trabajas solo, apruebas tú lo que ha escrito la IA. Léelo antes entero y apunta tu nombre y la fecha.

Si alguien cambia el contenido de una página aprobada, vuelve a estar propuesta.

## Cabecera de cada página del cerebro

```
Estado: propuesto | aprobado | validado | descartado
Aprobado por: (nombre y cargo)    Fecha: AAAA-MM-DD
Próxima revisión: AAAA-MM-DD
Fuentes: (lista con fecha de consulta)
```
