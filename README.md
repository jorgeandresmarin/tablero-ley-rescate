# tablero-ley-rescate

Busca datos de la Ley de rescate, compara con recursos de Actualícese y actualiza dashboard.

Este repositorio es la fuente de datos del **Tablero Ley de Rescate Económico** de Actualícese: el bloque HTML incrustado en actualicese.com lee `data.json` desde aquí.

## Cómo funciona

- `data.json` tiene el estado del trámite del Proyecto de Ley 477 de 2026, el aviso principal, los recursos de Actualícese sobre el proyecto y la bitácora de verificaciones. El campo `_leeme` describe cada campo.
- Una tarea programada en Claude revisa cada día (4:59 a. m., hora de Colombia) el avance del proyecto y los recursos nuevos del portal, actualiza `data.json` y hace commit aquí.
- El bloque del portal lee el archivo publicado en:
  `https://raw.githubusercontent.com/jorgeandresmarin/tablero-ley-rescate/main/data.json`
- Si el archivo no carga, el bloque muestra la copia de datos que lleva embebida.

## Reglas

- No cambies ni borres los `id` existentes: la Ruta de Actualización del tablero usa `r1`, `n4`, `g1`, `c1`, `s1`, `t1`, `q1`, `ia1`, `x1`, `k2` y `ru`.
- Si editas el archivo a mano, valida que siga siendo JSON válido antes de hacer commit: un error deja al bloque con la copia embebida.
- Este repositorio es público: no guardes aquí contraseñas, datos de suscriptores ni nada confidencial.
