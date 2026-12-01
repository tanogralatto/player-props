# Notas para Claude

- App de player props (NBA por ahora). Todo en castellano, cuotas en **decimal**.
- Modelo en `modelo-props-nba.js` (funciones puras, testeadas en `tests/props-nba.test.js`).
  Correr `npm test` después de cualquier cambio.
- Datos: PropLine (`api.prop-line.com/v1`, header `X-API-Key`). La key es el secreto `PROPLINE_KEY`;
  **nunca** escribirla en el repo. En el entorno de Claude la inyecta el proxy: correr
  `NODE_USE_ENV_PROXY=1 node scripts/props-nba.js`.
- Límite PropLine gratis: 1.000 consultas/día. El workflow corre cada 3 h; no aumentar la frecuencia
  sin revisar el consumo.
- `data/props-nba-log.json` es el registro de la prueba sin plata: no borrar entradas.
- API-Sports NBA gratis no da la temporada actual: el historial sale de PropLine (`/players/{id}/games`).
- El usuario está en Argentina (Betano, bet365). Stoiximan es del grupo Betano.
