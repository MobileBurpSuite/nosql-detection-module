# Actualización de los CU — entrega por WebSocket en lotes de 10

## Motivo
El proxy del proyecto no puede habilitarse de forma directa por una restricción a nivel de
sistema operativo. El equipo acordó que el proxy **devuelva el tráfico capturado al módulo
vía WebSocket, en lotes de 10 requests**. Como la metodología es dirigida por casos de uso,
el cambio se refleja **primero en las especificaciones de los CU** y de ahí a los diagramas.

## Qué cambió en los CU (archivos incluidos)
- **UC-01 (Configurar Entorno):** se incorpora el **Proxy** como actor secundario; el "proxy
  de conexión" pasa a ser un **canal WebSocket de ingreso**; se reciben las peticiones
  capturadas **en lotes de 10** y se construye un contexto por cada una. Nuevos flujos
  alternativos: proxy inalcanzable / canal caído, y lote incompleto o malformado.
- **UC-04 (Mutar y Ejecutar):** la campaña ya no opera sobre una lista fija, sino **por cada
  lote recibido** del proxy; se añade el Proxy como actor secundario y un flujo alternativo
  por interrupción del canal. Se aclara que el "lote de 10" es el **ingreso** de peticiones
  capturadas, no el envío de las mutadas (que sigue siendo HTTP secuencial).

## Impacto en el resto (revisar, aunque el cambio mayor es en UC-01 y UC-04)
- **UC-03 (Seleccionar Parámetros):** sin cambio de lógica, pero ahora su entrada es cada
  petición capturada del lote (antes, del contexto único).
- **UC-02, UC-05, UC-06, UC-07:** sin cambios en su definición; operan igual por cada
  petición/resultado.
- **Diagramas a actualizar después de los CU:**
  - Casos de uso: añadir el actor **Proxy** asociado a UC-01 (y UC-04).
  - Robustez / comunicación: la frontera **F2 (Cliente HTTP / Proxy)** incorpora el canal
    WebSocket de ingreso; mensaje "recibir lote (≤10)" del Proxy hacia `C1`.
  - Secuencia: añadir el intercambio WebSocket Proxy → `F2` → `C1` con el bucle por lote.
  - Modelo de dominio: la entidad de la petición capturada que llega del proxy
    (`PeticionCapturada`) como origen de `ContextoEjecucion`.

## Nota
El envío de las solicitudes **mutadas** al servidor objetivo (egreso) sigue siendo HTTP y no
cambia. El "lote de 10" aplica solo al **ingreso** Proxy → módulo.
