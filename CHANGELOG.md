# QUACKTRACK Changelog

Fecha: 13 de junio de 2026

## Resumen

Se agrego un panel de operador para controlar el marcador QUACKTRACK sin cambiar el diseno visual del scorebug. El marcador conserva su estructura, estilos, animaciones, posicion en pantalla y apariencia original. Los cambios se enfocan en la entrada de datos y en una nueva pantalla separada para operar el estado del juego.

Archivos principales:

- `quacktrack-scorebug.html`: marcador visual que se muestra en OBS o en el navegador.
- `operator-panel.html`: panel nuevo para controlar el estado del partido.
- `game-state.json`: archivo JSON que mantiene un estado inicial o externo del juego.

## Como funciona el marcador

El scorebug se basa en un objeto de estado llamado `gameState`. Ese estado contiene los datos que se ven en pantalla:

```json
{
  "teamA": "DUCKS",
  "teamB": "WOLVES",
  "scoreA": 21,
  "scoreB": 12,
  "clock": "12:00 Q1",
  "down": "1ST & 10",
  "possession": "B",
  "highlight": false,
  "redZone": false,
  "criticalDown": false,
  "gameStatus": "LIVE"
}
```

Cada campo tiene una funcion especifica:

- `teamA`: nombre del equipo local.
- `teamB`: nombre del equipo visitante.
- `scoreA`: puntos del equipo local.
- `scoreB`: puntos del equipo visitante.
- `clock`: reloj y periodo en un solo texto, por ejemplo `12:00 Q1`, `HALFTIME` o `FINAL`.
- `down`: down y distancia, por ejemplo `1ST & 10` o `3RD & 2`.
- `possession`: equipo con posesion. Acepta `A`, `B` o `null`.
- `highlight`: activa el subrayado/realce manual del scorebug.
- `redZone`: mantiene el realce cuando el juego esta en zona roja.
- `criticalDown`: mantiene el realce cuando el down es critico.
- `gameStatus`: estado general del partido, por ejemplo `LIVE`, `HALFTIME` o `FINAL`.

## Flujo interno del scorebug

El scorebug no redibuja toda la interfaz cada vez. Primero recibe datos, despues valida los campos permitidos, normaliza los valores y finalmente actualiza solo las partes que cambiaron.

El flujo general es:

1. El marcador inicia con un estado por defecto.
2. `DataConnector.start()` arranca la fuente de datos configurada.
3. Si el modo es JSON, el scorebug consulta `game-state.json` cada segundo.
4. Si hay datos en `localStorage`, tambien los revisa de forma frecuente.
5. Cuando entra un nuevo estado, `DataConnector.ingest()` decide si es un estado directo o un evento.
6. `updateGameState()` mezcla los cambios en `gameState`.
7. El DOM se actualiza solo donde hubo cambios.
8. Las animaciones se disparan solamente cuando aplica, por ejemplo al cambiar un puntaje o el down.

## Actualizacion visual y animaciones

El diseno visual del marcador no fue modificado. Se mantuvieron:

- Layout horizontal del scorebug.
- Colores principales.
- Tipografias configuradas.
- Posicion inferior centrada.
- Animacion de entrada.
- Animacion de incremento de marcador.
- Animacion de cambio de down.
- Indicador de posesion.
- Realce del scorebug con subrayado amarillo.

El marcador detecta cambios puntuales:

- Si cambia `scoreA` o `scoreB`, se actualiza el numero y se ejecuta la animacion de golpe de marcador.
- Si cambia `clock`, se separa el tiempo del periodo mediante `parseClock()`.
- Si cambia `down`, se ejecuta una transicion suave antes de mostrar el nuevo texto.
- Si cambia `possession`, se mueve el punto de posesion.
- Si cambia `highlight`, `redZone` o `criticalDown`, se recalcula si el scorebug debe mostrar el realce visual.

## Fuentes de datos soportadas

El scorebug mantiene el soporte existente para:

- `game-state.json`
- WebSocket, si se cambia la configuracion a `DATA_MODE: 'websocket'`
- Modo demo interno, si se activa `DEMO_MODE`

Ademas, ahora soporta:

- `localStorage` con la llave `quacktrack.gameState`

Esto permite que `operator-panel.html` controle el marcador desde el mismo navegador sin necesitar un servidor especial. Es util para pruebas locales y para una operacion simple desde navegador.

## Prioridad entre JSON y localStorage

El scorebug ahora puede leer dos fuentes al mismo tiempo cuando esta en modo JSON:

1. `game-state.json`
2. `localStorage`

Para evitar que el JSON viejo pise un cambio hecho desde el panel, el panel agrega el campo tecnico `__updatedAt`. Ese campo no se muestra en el marcador; solo ayuda a saber que estado es mas reciente.

Cuando el scorebug detecta que `localStorage` tiene un estado mas nuevo, evita sobrescribirlo con un JSON anterior. Esto hace que el panel pueda operar en vivo aunque `game-state.json` no cambie inmediatamente.

## Panel de operador agregado

Se agrego `operator-panel.html` como una pantalla separada. Este archivo no forma parte visual del scorebug; es una herramienta de control.

El panel permite cambiar:

- Nombre del equipo local.
- Nombre del equipo visitante.
- Puntaje de ambos equipos.
- Reloj.
- Periodo.
- Estado del partido.
- Down.
- Distancia.
- Posesion.
- Highlight.
- Red Zone.
- Critical Down.

Tambien incluye acciones rapidas:

- Sumar o restar 1 punto.
- Sumar 3 puntos.
- Sumar 6 puntos.
- Sumar 7 puntos.
- Dar posesion a un equipo.
- Limpiar banderas visuales.
- Reiniciar el partido.
- Copiar el JSON actual.
- Descargar `game-state.json`.
- Conectar directamente `game-state.json`, si el navegador permite escritura directa de archivos.

## Como guarda cambios el panel

El panel usa un estado interno similar al del scorebug. Cada vez que el operador cambia un control:

1. El panel lee todos los campos visibles.
2. Normaliza nombres de equipos a mayusculas.
3. Convierte los puntajes a numeros enteros no negativos.
4. Compone el campo `clock`.
5. Compone el campo `down`.
6. Actualiza la vista previa del panel.
7. Escribe el JSON en `localStorage`.
8. Si se conecto un archivo, intenta escribir tambien en `game-state.json`.

La escritura al cambiar un control usa una pequena espera de 120 ms para evitar guardar demasiadas veces durante escritura rapida.

## Vista previa del panel

El panel incluye una vista previa compacta del marcador. Esta vista no reemplaza al scorebug real. Su objetivo es que el operador confirme rapidamente el estado actual antes de verlo reflejado en el overlay.

La vista previa muestra:

- Equipo local.
- Puntaje local.
- Reloj.
- Periodo.
- Down y distancia.
- Puntaje visitante.
- Equipo visitante.

## Cambios realizados en quacktrack-scorebug.html

Se hicieron cambios de logica, no de diseno visual:

- Se agrego la constante `LOCAL_STORAGE_KEY` con el valor `quacktrack.gameState`.
- Se agrego un temporizador para revisar `localStorage`.
- Se agrego escucha del evento `storage` para reaccionar cuando otra pestana cambia el estado.
- Se agrego lectura y parseo seguro del JSON guardado en `localStorage`.
- Se agrego deteccion de fecha de actualizacion mediante `__updatedAt` o `updatedAt`.
- Se ajusto el flujo de `startJson()` para iniciar tambien el puente de `localStorage`.
- Se agrego limpieza del temporizador y del listener de `storage` dentro de `stop()`.
- Se mantuvo intacto el HTML visual del scorebug.
- Se mantuvo intacto el CSS del scorebug.

## Cambios realizados en operator-panel.html

Se creo un archivo nuevo con:

- Interfaz completa para operador.
- Controles de equipos y puntaje.
- Controles de reloj, periodo y estado.
- Controles de down y distancia.
- Botones de posesion.
- Botones de banderas visuales.
- Vista previa compacta.
- Salida del JSON actual.
- Guardado automatico a `localStorage`.
- Conexion opcional a `game-state.json`.
- Descarga manual del JSON.
- Copia manual del JSON al portapapeles.
- Reinicio rapido al estado inicial.

## Como usarlo

Uso recomendado para control por `localStorage`:

1. Abrir `operator-panel.html` en el navegador.
2. Abrir `quacktrack-scorebug.html` en otra pestana o como fuente de navegador en OBS.
3. Cambiar valores desde el panel.
4. El scorebug lee los cambios desde `localStorage` y actualiza el marcador.

Uso recomendado con `game-state.json`:

1. Abrir `operator-panel.html`.
2. Presionar `Connect game-state.json`.
3. Seleccionar el archivo `game-state.json`.
4. Operar el partido desde el panel.
5. El panel guarda el estado en el archivo y tambien en `localStorage`.

Nota: la escritura directa de archivos depende del navegador. Si no esta disponible, se puede usar `Download JSON` o `Copy JSON`.

## Ejemplo de JSON generado por el panel

```json
{
  "teamA": "DUCKS",
  "teamB": "WOLVES",
  "scoreA": 34,
  "scoreB": 0,
  "clock": "12:00 Q1",
  "down": "1ST & 10",
  "possession": "A",
  "highlight": false,
  "redZone": false,
  "criticalDown": false,
  "gameStatus": "LIVE",
  "__updatedAt": "2026-06-13T22:38:19.131Z"
}
```

El campo `__updatedAt` es interno. Sirve para ordenar actualizaciones y evitar que un estado antiguo reemplace uno reciente.

## Compatibilidad con OBS

El scorebug sigue siendo compatible con OBS como Browser Source. Para usarlo:

- Usar `quacktrack-scorebug.html` como fuente visual.
- Mantener el panel de operador abierto en el mismo contexto de navegador cuando se controle por `localStorage`.
- Si se opera por `game-state.json`, asegurarse de que el archivo se actualice y que el scorebug pueda cargarlo desde una ruta servida por HTTP.

En pruebas locales, es preferible abrir los archivos desde un servidor local para que `fetch('./game-state.json')` funcione de forma consistente.

## Notas tecnicas

- El panel usa `localStorage` porque permite compartir estado entre paginas del mismo origen.
- El scorebug revisa `localStorage` cada 250 ms para responder rapido incluso si el evento `storage` no se dispara en el mismo contexto.
- El scorebug sigue consultando `game-state.json` cada 1000 ms.
- La validacion del scorebug ignora campos no reconocidos, por lo que `__updatedAt` no afecta la visualizacion.
- El panel no modifica directamente la estructura visual del overlay.

## Resultado final

El proyecto ahora tiene dos piezas separadas:

- El scorebug sigue siendo el overlay limpio y visual para transmision.
- El panel de operador es la consola de control para editar el estado del juego.

Esta separacion permite operar el marcador de forma mas comoda sin arriesgar cambios accidentales en el diseno del scorebug.
