# Player Props

Modelo de **player props** (por ahora NBA) que busca **errores de cuota y de línea** comparando
20+ casas de apuestas, y una página para verlos: **https://tanogralatto.github.io/player-props/**

## Cómo funciona

1. **Cuota justa.** Para cada jugador y mercado (puntos, rebotes, asistencias, triples, PRA) se toman
   los pares Más/Menos de todas las casas, se les quita el margen y se saca la mediana por línea.
   Con eso se arma una "escalera" de probabilidades (que baja cuando la línea sube) y se puede
   calcular la cuota justa de **cualquier** línea.
2. **Errores de cuota:** una casa paga más que la cuota justa en la misma línea.
3. **Errores de línea:** una casa ofrece una línea distinta a la del mercado a un precio que conviene.
4. **Nivel del pick**
   - **A**: confirmado por otra casa **y** respaldado por los últimos 10 partidos del jugador.
   - **B**: solo una de las dos cosas.
   - C: se descarta.
5. **Filtros:** fuera apps de fantasy (DFS), precios con más de 30 min, exchanges sin liquidez,
   probabilidades extremas y líneas alternativas lejanas.

La columna **Cuota mínima** es la cuota justa: si tu casa (Betano, bet365…) paga **más** que eso en la
misma línea, tiene valor.

## Prueba sin plata

Cada pick A y B queda registrado en `data/props-nba-log.json` como si se jugara 1 unidad:

- **CLV**: cuota tomada contra la cuota justa justo antes del partido. Si es positivo de forma
  sostenida, el valor es real aunque haya rachas malas.
- **Resultado**: se liquida con la estadística real del jugador (si no jugó, se anula).

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página (GitHub Pages) |
| `modelo-props-nba.js` | El modelo (funciones puras, sin red) |
| `scripts/props-nba.js` | Busca los datos en PropLine, corre el modelo y guarda `data/` |
| `tests/props-nba.test.js` | Tests (`npm test`) |
| `.github/workflows/props-nba.yml` | Actualización automática cada 3 horas |

## Fuente de datos

[PropLine](https://prop-line.com): cuotas de 20+ casas e historial de jugadores.
Plan gratis: 1.000 consultas por día (cada corrida usa ~40–100; el script deja 100 de reserva).

## Configuración

1. **Secreto:** Settings → Secrets and variables → Actions → New repository secret →
   `PROPLINE_KEY` = la key de PropLine. **La key nunca va en el código.**
2. **Página:** Settings → Pages → Deploy from a branch → `main` / root.
3. **Correr a mano:** Actions → *Props NBA (PropLine)* → Run workflow.

Local: `PROPLINE_KEY=... node scripts/props-nba.js`

> Esto mide valor contra el mercado; no es una garantía. Las casas comunes pueden limitar cuentas
> que ganan de forma sistemática.
