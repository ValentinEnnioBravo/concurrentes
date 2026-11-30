# Levantar Vuelo — Solución (fuente de verdad)

> Documento vivo. Acá se registra lo decidido para el TP antes de pasarlo al plan de implementación.
> Estado de cada punto: ✅ decidido · 🔄 en revisión · ⏳ pendiente

---

## Checkpoint — 2026-11-30 (3): D1 y D2 implementados

Código en `tp-levantar-vuelo/` (rama `d2-distribucion`). Detalle de uso en su `README.md`.

**Decidido en la implementación**
- **Sin codegraph:** se descarta D0. La herramienta más conocida no soporta Elixir.
- **DD-09 revisada otra vez: `ra` en tmpfs.** En Docker Desktop cada fsync tarda ~85 ms y `ra` persiste el voto de cada elección con sync en un `dets` por nodo. Al reiniciar un nodo con muchos vuelos se armaba una tormenta de elecciones (más de 20 s sin formar grupos). Con tmpfs se cumple además el "todo en memoria" del enunciado, así que se resuelve el pendiente con el tutor.
- **Nodo que se reinicia:** vuelve vacío; al recibir `:nodeup`, los líderes lo reincorporan como miembro nuevo en el mismo nodo (`remove_member` + `add_member`). Si se cae el cluster entero se pierden los vuelos, igual que alertas y bandeja.
- **T = 30 s.** Publicar con menos de 3 nodos vivos → `503 sin_nodos_suficientes`.
- **Mover réplicas:** primero `remove_member`, después `add_member`. Si `ra` responde `cluster_change_not_permitted` (un cambio a la vez), se reintenta.
- **El vuelo entra al log como primer comando** `{:publicar, vuelo}` (`init/1` devuelve `nil`), para que una réplica nueva reconstruya el estado copiando el log.
- **Ubicar un vuelo** (cambio respecto de 5.6): se pregunta a los nodos vivos qué réplica local tienen (`:rpc.multicall`). El catálogo queda para listar y para `GET /cluster`, porque es eventual y un pedido podía llegar a otro nodo antes de que sincronice.
- **Tick de 1 s:** es `tick/2` del líder y no escribe en el log. El deadline se controla en ese tick (cierre con hasta 1 s de demora). Resuelve el pendiente.
- **Load balancer: HAProxy.** Resuelve los nodos por DNS en ejecución, así un nodo apagado no lo rompe.
- **Nodos:** `lv1`, `lv2`, `lv3` y `lv4` de reserva (perfil de Compose). Nombres cortos `lv@lvN`; Observer desde Windows vía el archivo hosts (`lvN` → `127.0.0.(N+1)`).
- **libcluster Epmd con `timeout` de 5 s:** reintenta conectar y así cura particiones.
- **Endpoints nuevos:** `GET /vuelos/:id/reservas`, `DELETE /alertas/:id?usuario=`, `GET /cluster`, `POST /cluster/drenar/:nodo` (drenar ahora también por HTTP).

**Validado** (scripts y Postman contra el cluster)
- Casos de uso y bordes por el balanceador (colección de Postman, 75 verificaciones).
- Notificación que cruza nodos: WebSocket en `lv2`, vuelo liderado en otro nodo.
- Cae el líder → otro líder en ~5 s, sin pérdidas. Vuelve antes de T → se reincorpora. Caído más de T → réplicas movidas a `lv4`. Drenar `lv4` sin errores. Con 2 nodos: `503` al publicar y los vuelos existentes siguen vendiendo.
- 30 compras simultáneas de la última ventana por el balanceador → exactamente 1 confirmada.

**V3 y V5 automatizados** (`tp-levantar-vuelo/pruebas/`, ver README): todos los escenarios de la sección 0 pasan.
- **Polling:** con 300 vuelos abiertos y 300 alertas, reservar sigue en p95 ≈ 17 ms (igual que sin carga). **No hace falta ETS** (DD-26 queda como está).
- **Efectos del líder en un Task:** el matchmaking y `sincronizar` corren fuera del proceso de Raft. Es la contingencia que preveía V3. Si un CRDT tardaba (por ejemplo, mientras caía un nodo), el timeout tiraba el servidor `ra` del vuelo. Costo: un aviso por PubSub puede repetirse (at-least-once; la bandeja no se duplica).
- **Partición:** `net_ticktime` baja a 10 s (por defecto 60) y `ubicar` prueba primero la réplica local. Antes, la mayoría quedaba hasta 60 s esperando al nodo aislado.
- **Partición, semántica:** lo que pide la minoría recibe `503 reintentá`. Si el mensaje llega al líder al curarse, se aplica (DD-21: no es un rechazo). Raft garantiza que la minoría no confirma nada aislada y que al final todas las réplicas coinciden.
- **Codegraph:** se instaló `@colbymchenry/codegraph`, pero no soporta Elixir (indexa 0 símbolos).

**Pendiente**
- Diagramas de flujo restantes (2.5).

---

## Checkpoint — 2026-11-30 (2)

**Decidido**
- Plan por etapas **D0 → D1 → V1…** (sección 0): antes de arrancar el TP se arma un **codegraph** (D0); un nodo dockerizado primero; no se suman nodos hasta que el grupo lo diga.
- **Sin Horde** (ni Registry ni DynamicSupervisor).
- Notificaciones: `LV.Notificaciones` (módulo) → bandeja (CRDT) + PubSub (`"usuario:<id>"`) → proceso WebSocket → navegador (DD-07, DD-13). Los usuarios desconectados leen `GET /notificaciones`.
- **Matchmaking solo por polling** (DD-10): el líder de cada vuelo abierto corre `por_vuelo` **cada 1 s**, empezando apenas asume. Se elimina `por_alerta`. Único emisor: el líder.
- **`ra` en disco, sin tmpfs** (DD-09 revisada, ver 1.1). ⚠️ Se aparta del enunciado: validar con el tutor.
- **Sin ETS ni `LV.Alertas.Indice` al inicio** (DD-26): el matchmaking lee el CRDT directo. Se agrega solo si V3 muestra que el mailbox del CRDT es cuello.
- **Los 3 CRDTs son hijos directos de la raíz**, sin supervisor intermedio (DD-15).
- **`LV.Cluster.Monitor`** (GenServer, D2): reacciona a nodos que entran y salen (DD-23). **Mover réplicas** al caer o drenar un nodo (DD-24, sección 2.6).
- **`LV.Metricas`** (GenServer): expone `/metrics`; el resto se mira con Observer (DD-25).
- **Se prioriza C** (CAP): un vuelo caliente tiene un único líder y agregar nodos no lo acelera. Aceptado (sección 7).
- DD-04: `permanent` para todos los hijos de la raíz.
- DD-14: catálogo de vuelos como CRDT desde el inicio; ahora **solo para listar y ubicar nodos** (sin histórico).
- DD-01: libcluster con `Epmd` y lista fija de **todos los hosts posibles** (Docker Compose).
- DD-02 / DD-03: raíz estática, `one_for_one`.
- DD-08: 3 réplicas por vuelo (1 líder + 2 seguidores) en D2.
- DD-11: `sync_interval` de 100 ms.
- DD-16: el deadline se guarda siempre como instante absoluto de cierre.
- DD-17: los 3 nodos de cada vuelo se eligen **al azar** entre los nodos vivos.
- DD-18 a DD-21: publicar, reservar, elegir asiento y sobrecarga (sección 5).
- **DD-22: el grupo `ra` del vuelo cerrado queda vivo, en solo lectura** (sin histórico en el catálogo, sin purga en la PoC).
- Contrato cerrado: regla `coincide?` (sección 4), una compra por reserva (`409 ya_comprada`), `POST /vuelos` recibe `tiempo_oferta_seg`, la compra se informa en la respuesta HTTP, se saca `GET /vuelos/:id/raft`.
- Se limpió el documento de lo descartado (DD-05, DD-12, antiguas 8.1, 8.2, 8.3, 8.4). Los IDs no se reutilizan.

**Aclaraciones del grupo**
- El proceso WebSocket es **uno por conexión**, no por usuario: dos pestañas = dos procesos, ambos suscriptos al mismo tópico. Lo crea y maneja Bandit; no es hijo de nuestra raíz y no se reinicia (el cliente reconecta).
- **ETS** (contingencia, no está en el diseño inicial): tabla en memoria, a nivel nodo, que cualquier proceso del nodo lee directo; tiene un proceso dueño y si el dueño muere la tabla desaparece. Si V3 lo pide: `LV.Alertas.Indice` (GenServer, dueño de la tabla `protected`, clave `{origen, destino, mes}`, se reconstruye leyendo el CRDT en el `init`) pasaría a ser hijo de la raíz.
- `LV.Matchmaking`, `LV.Notificaciones`, `LV.Vuelos` y `LV.Vuelos.Membresia` son **módulos**: corren en el proceso de quien los llama.

**Pendiente**
- Validar con el tutor `ra` en disco, dado que el enunciado pide evitar persistencia en disco (DD-09).
- Elegir la herramienta del codegraph (que soporte Elixir) — etapa D0.
- Dónde vive el `data_dir` de `ra` en Docker: volumen nombrado o capa del contenedor.
- Valor de `T` para reponer réplicas de un nodo caído (propuesta: 30 s) y qué hacer al publicar con menos de 3 nodos vivos (propuesta: `503`).
- Verificar en la implementación que el tick de 1 s **no escriba en el log de Raft** (sería 1 escritura por segundo por vuelo, replicada y en disco).
- Medir en V3: costo del polling sobre el mailbox de los CRDTs y si el matchmaking bloquea al líder (si pasa, moverlo a un `Task.Supervisor`).
- Diagramas de flujo restantes (sección 2.5).
- Revisar el set de endpoints (5.8).

---

## 0. Plan de trabajo ✅

Hay **dos procesos distintos** que se intercalan:
- **Desarrollo (D):** etapas en las que se escribe código de la aplicación.
- **Validación (V):** etapas en las que **no** se toca la aplicación; se prueba y se observa para entender cómo funciona el sistema. Solo se escriben pruebas (colección de Postman, scripts de carga).

**Orden:** D0 → D1 → V1 → V2 → V3 → D2 → V4 → V5 → D3 (bonus)

**Reglas:**
- **Antes de arrancar el TP se arma el codegraph (D0).** No se empieza D1 sin él.
- No se agregan nodos hasta que el grupo lo indique explícitamente.

| Etapa | Tipo | Qué se hace | Nodos |
|---|---|---|---|
| D0 | Preparación | Armar el **codegraph** del proyecto para trabajar mejor el contexto. | — |
| D1 | Código | Nodo único **dockerizado** con todos los casos de uso. Acá está el grueso del código. | 1 |
| V1 | Validación | Flujos básicos a mano, mirando Observer | 1 |
| V2 | Validación | Suite 1 de Postman: casos de uso normales | 1 |
| V3 | Validación | Suite 2: concurrencia con scripts | 1 |
| D2 | Código | Distribución: varios nodos + load balancer | N |
| V4 | Validación | Casos normales con varios nodos | N |
| V5 | Validación | Casos borde distribuidos: caída de nodos, cambio de líder, mover réplicas | N |
| D3 | Código (bonus) | Interfaz gráfica | N |

---

### D0 — Codegraph (preparación) 🔄

- Armar un codegraph del repositorio antes de escribir código de la aplicación (grafo de módulos, funciones y llamadas) para que el contexto de trabajo sea más preciso.
- Regenerarlo al terminar cada etapa D, para que refleje el código real.
- Herramienta a definir (⏳): tiene que soportar Elixir.

### D1 — Nodo único dockerizado (código)

- Todos los casos de uso de la sección 3 funcionando en un solo nodo.
- Incluye `LV.Metricas` y `/metrics`.
- Dockerizado desde el principio: `Dockerfile` (release de Elixir) y `docker-compose.yml` con un solo servicio.
- Sin load balancer.

Criterio para que D2 no obligue a reescribir:
- Los vuelos ya usan `ra`, con un grupo Raft de **1 miembro** (es mayoría por sí solo), con `data_dir` en disco (ver 1.1).
- Los CRDTs arrancan sin vecinas; funcionan igual como estado local.
- PubSub funciona con un solo nodo sin cambios.
- libcluster y `LV.Cluster.Monitor` quedan fuera (o configurados sin efecto) hasta D2.
- El nodo arranca con nombre y cookie fijos (`--name` / `RELEASE_COOKIE`), para poder conectarle Observer desde afuera (ver V1).

### V1 — Flujos básicos a mano + Observer (validación)

**Qué muestra Observer** (ventana gráfica, en vivo):
- *System / Load Charts*: CPU, memoria y carga de cada scheduler (uno por núcleo).
- *Applications*: el árbol de supervisión de cada aplicación (el nuestro y el de `ra`).
- *Processes*: todos los procesos con el largo de su mailbox, memoria y reducciones.
- Doble clic en un proceso: su estado, mensajes pendientes, links y monitores.
- Permite **matar un proceso a mano**, para ver al supervisor reiniciarlo.

**Cómo se corre:**
- Día a día: local con `iex -S mix` y `:observer.start()`; es lo más ágil.
- Con Docker listo en paralelo: conectar un `iex` local al nodo del contenedor (mismo cookie) y elegirlo en el menú *Nodes* de Observer.

- Ejecutar cada caso de uso a mano y ver en Observer: los dos árboles (raíz y `ra`), los procesos que aparecen por conexión, los mailboxes y el estado de los procesos.
- **Observer con Docker:** Observer es gráfico y el contenedor no tiene pantalla. Se abre un `iex` local con el mismo cookie, se conecta al nodo del contenedor (`Node.connect/1`), se ejecuta `:observer.start()` y en el menú *Nodes* se elige el nodo del contenedor. Alternativa sin gráficos: `observer_cli` en la terminal del contenedor.

### V2 — Suite 1 de Postman: casos de uso normales (validación)

- Una carpeta por caso de uso, en el orden del enunciado: publicar vuelo → crear alerta → recibir notificación → reservar → elegir asientos → cierre.
- Variables de colección (`{{base_url}}`, `{{vuelo_id}}`, `{{usuario}}`) encadenadas con scripts de test, para que cada pedido use lo que devolvió el anterior.
- Una pestaña de **WebSocket** de Postman conectada como usuario, para ver llegar las notificaciones.
- Incluye el escenario del enunciado (A, B y C con 1 ventana y 1 pasillo) en orden secuencial.
- La colección y los scripts van en el repo como clientes de prueba de la entrega.

### V3 — Suite 2: concurrencia (validación)

- Mismos endpoints, disparados en paralelo con un script (opciones: `k6`, `curl` con `xargs -P`, o un script Elixir con `Task.async_stream`). El Collection Runner de Postman es secuencial, así que no alcanza para esto.
- Escenarios a cubrir:
  - N usuarios eligen **a la vez la última ventana** → exactamente uno compra; el resto recibe rechazo.
  - Sobrerreserva: más reservas que asientos → todas se aceptan; las que no llegan a elegir asiento se cancelan al cerrar.
  - Pedido de asiento **al mismo tiempo que vence la oferta** → o compra o queda cancelada; nunca las dos cosas.
  - Muchas alertas iguales + publicación del vuelo → cada usuario recibe **una** notificación.
  - Venta del último asiento → cierre inmediato y notificación a todos los que reservaron.
- En cada escenario se verifica el estado final con un `GET` (asientos libres, reservas por estado), no solo las respuestas.
- **Medir con muchos vuelos abiertos:** costo del polling de 1 s (mailbox del CRDT de alertas y de la bandeja) y si el matchmaking demora los comandos del líder. Si el CRDT es cuello → se agrega ETS (aclaraciones del checkpoint). Si el líder se bloquea → matchmaking fuera del proceso Raft.

### D2 — Distribución (código) ⏳ cuando el grupo lo decida

- `docker-compose.yml` con 3 nodos o más (con 2, Raft no tolera ninguna caída). La lista de `Epmd` incluye **todos** los hosts posibles, aunque estén apagados.
- **Load balancer** delante de los nodos (por ejemplo nginx o HAProxy en el mismo compose), con soporte de WebSocket.
- libcluster con `Epmd` (DD-01).
- `LV.Cluster.Monitor` y mover réplicas (sección 2.6).
- Grupos Raft de 3 réplicas por vuelo.
- Los CRDTs con sus vecinas.

### V4 — Casos normales con varios nodos (validación)

- Repetir las suites V2 y V3 a través del load balancer.
- Verificar en especial lo que en un solo nodo no se ve:
  - Un usuario conectado al nodo 2 recibe la notificación de un vuelo cuyo líder está en el nodo 1.
  - Una alerta creada en un nodo aparece en las réplicas de los demás y el líder del vuelo la encuentra en su próximo tick.

### V5 — Casos borde distribuidos (validación)

- **Tirar abajo un nodo** (`docker stop`) y verificar que no se pierde ninguna reserva ni compra confirmada.
- Ver en Observer **cómo cambia el líder**: qué réplica pasa a líder, y qué pasa cuando el nodo vuelve.
  - Observer muestra los procesos pero no el rol Raft. Para ver el rol: `:ra.members/1` desde `iex` o con `rpc` del release (devuelve también el líder actual).
- **Nodo que vuelve antes de `T`:** retoma su log desde disco y sigue como seguidor.
- **Nodo caído más de `T`:** las réplicas que tenía se reponen en otros nodos (2.6).
- **Drenar un nodo** (`LV.Cluster.drenar/1`): las réplicas y los liderazgos se mueven y no se pierde nada; después se puede apagar.
- Vuelo y alerta coincidentes creados **al mismo tiempo en nodos distintos** → el polling del líder termina notificando.
- Partición de red (desconectar un contenedor de la red de Docker): la minoría no vende; la mayoría sigue.
- Caída del nodo líder **mientras se cierra un vuelo** → el nuevo líder completa el cierre y las notificaciones.

### D3 — Interfaz gráfica (bonus) ⏳

- Una UI simple para publicar, crear alertas, reservar y ver las notificaciones en vivo.

---

## 1. Stack

| Tema | Elección | Estado |
|---|---|---|
| Lenguaje / runtime | Elixir / OTP (BEAM) | ✅ |
| Formación del cluster | libcluster con `Epmd` y lista fija de hosts (DD-01), desde D2 | ✅ |
| Reacción a nodos que entran/salen | `LV.Cluster.Monitor` (GenServer) + `LV.Vuelos.Membresia` (módulo), desde D2 | ✅ |
| Ubicar procesos | Sin registry: vuelos por id de `ra`, notificaciones por tópico de PubSub. **Sin Horde.** | ✅ |
| Estado de vuelos (reservas, asientos, compras) | Raft con `ra` (un grupo Raft por vuelo), log en disco | ✅ |
| Alertas | DeltaCRDT (AWLWWMap), una réplica por nodo | ✅ |
| Catálogo de vuelos | DeltaCRDT, una réplica por nodo | ✅ |
| Bandeja de notificaciones | DeltaCRDT, una réplica por nodo | ✅ |
| Envío de notificaciones | `LV.Notificaciones` (módulo) + Phoenix.PubSub + WebSocket | ✅ |
| API | REST con Plug sobre Bandit | ✅ |
| Monitoreo | `LV.Metricas` (GenServer sobre `:telemetry`) + `GET /metrics` + Observer | ✅ |
| Despliegue | Docker desde D1 (un nodo); compose con N nodos + load balancer en D2 | ✅ |
| Codegraph | Se arma antes de D1 (D0); herramienta a definir | 🔄 |

### 1.1 `ra` en disco (DD-09, revisada) ✅ ⚠️

**Decisión del grupo:** `ra` usa su persistencia normal en archivos (WAL y segmentos) en `data_dir` y `wal_data_dir`, **sin tmpfs**.

Consecuencias:
- Un nodo que se reinicia **conserva su log**: `ra` levanta sus servidores desde `data_dir` y el nodo vuelve como seguidor. No hace falta sacarlo y reincorporarlo como miembro nuevo salvo que se pierda el nodo para siempre (2.6).
- Si se baja y se vuelve a levantar todo el cluster, **los vuelos siguen ahí**. Para empezar de cero hay que borrar el `data_dir`.
- Los CRDTs son solo memoria (alertas, catálogo y bandeja se pierden si cae todo el cluster).

⚠️ **Riesgo frente al enunciado:** el enunciado pide que la operatoria ocurra en memoria, *"evitando en todo momento la persistencia de información en disco"*. Con `ra` en disco hay que justificarlo y validarlo con el tutor antes de D1.

**Cómo volver atrás si el tutor objeta:** es solo configuración. `data_dir` y `wal_data_dir` apuntan a un tmpfs (volumen `tmpfs` en Docker con `size:` limitado), se baja `wal_max_size_bytes` (por defecto 512 MB) y se desactiva swap en el host (o `memswap_limit` igual a `mem_limit`). En ese caso un nodo que se reinicia vuelve con el log vacío y debe reincorporarse como miembro nuevo (`remove_member` + `add_member`).

---

## 2. Árbol de supervisión (por nodo) — versión del grupo

Dos árboles **hermanos** dentro de la misma BEAM. Diagrama: `arbol_supervision.excalidraw` (⏳ actualizar con esta versión).

```
BEAM — Nodo i
│
├── Aplicación :ra                          (dependencia, arranca antes)
│   └── Sistema :default
│       ├── Vuelo M · líder                 (los crea :ra.start_cluster, no la raíz)
│       └── Vuelo N · seguidor
│
└── Aplicación :levantar_vuelo
    └── Supervisor raíz  (one_for_one — DD-03)
        ├── 1. Libcluster                   (etapa D2)
        │      └── worker de la estrategia
        ├── 2. DeltaCRDT Alertas
        ├── 3. DeltaCRDT Catálogo de vuelos
        ├── 4. DeltaCRDT Notificaciones
        ├── 5. LV.Cluster.Monitor           (etapa D2)
        ├── 6. Phoenix.PubSub
        ├── 7. LV.Metricas
        └── 8. Bandit HTTP Server           (último)
               ├── Proceso HTTP (1 por pedido)
               └── Proceso WebSocket (1 por conexión)
```

Reglas:
- Solo se supervisan **procesos**. Router Plug, `LV.Alertas`, `LV.Vuelos`, `LV.Vuelos.Membresia`, `LV.Matchmaking` y `LV.Notificaciones` son **módulos**: corren dentro del proceso que los llama.
- El orden de los hijos es el orden de arranque: libcluster primero, los CRDTs antes que el Monitor (que les configura las vecinas), Bandit último.
- Todos los hijos son `permanent` (DD-04).
- Quitados respecto de versiones anteriores: Horde.Registry, Horde.DynamicSupervisor, el Notificador central, el supervisor intermedio de CRDTs y `LV.Alertas.Indice` (con su tabla ETS).

---

## 2.5 Diagramas

| Archivo | Muestra |
|---|---|
| `arbol_supervision.excalidraw` | Quién arranca a quién (árbol de supervisión) |
| `flujo_notificacion.excalidraw` | Recorrido de una notificación: líder → `LV.Notificaciones` → bandeja + PubSub → WebSocket → navegador |

Convención: un diagrama de árbol y un diagrama por flujo principal. Los de flujo que faltan: publicar vuelo, polling de matchmaking, reservar y elegir asiento, cierre del vuelo, nodo que cae / drenado de nodo.

---

## 2.6 Cluster: nodos que entran y salen (D2) ✅

**`LV.Cluster.Monitor`** (DD-23): GenServer hijo de la raíz. Se suscribe con `:net_kernel.monitor_nodes(true)` y reacciona a `:nodeup` / `:nodedown`.
- En cada evento actualiza las vecinas (`set_neighbours`) de los 3 CRDTs.
- Cada Monitor actúa **solo sobre los vuelos cuyo líder está en su nodo**, para que no haya N nodos haciendo lo mismo. Todo es idempotente.
- Llama a `LV.Vuelos.Membresia` (módulo) para mover réplicas.

**Nodo que cae** (DD-24):
1. `:nodedown` → el Monitor arranca un timer de `T` (propuesta 🔄: 30 s). Si el nodo vuelve antes, no se hace nada: retoma su log y sigue como seguidor.
2. Pasado `T`, por cada vuelo abierto que tenía una réplica en ese nodo: `:ra.add_member` en otro nodo vivo que no tenga réplica, y después `:ra.remove_member` del caído. El vuelo vuelve a tener 3 réplicas.
3. Se actualiza en el catálogo la lista de nodos del vuelo.
4. Si no hay otro nodo vivo disponible, el vuelo sigue con 2 réplicas (sin tolerancia a otra caída) hasta que entre un nodo.

**Bajar un nodo a mano (drenar):** `LV.Cluster.drenar(nodo)`, invocado con `rpc` del release (sin endpoint HTTP). Por cada vuelo con réplica en ese nodo: si es el líder, `:ra.transfer_leadership`; después `add_member` en otro nodo y `remove_member` del que sale. Al terminar, el nodo se puede apagar sin perder réplicas.

**Subir un nodo a mano:** se levanta el contenedor (su nombre ya está en la lista de `Epmd`); libcluster lo conecta, el Monitor le configura las vecinas y los CRDTs se sincronizan. **Los vuelos existentes no se mueven**: el nodo nuevo recibe vuelos nuevos (DD-17).

**Publicar con menos de 3 nodos vivos:** propuesta 🔄: `503`.

---

## 3. Casos de uso del enunciado

| # | Caso de uso | Entrada | Diseño | Estado |
|---|---|---|---|---|
| 1 | Aerolíneas publican vuelos | `POST /vuelos` | `LV.Vuelos` → `:ra.start_cluster`; el líder se registra en el catálogo al asumir y arranca el polling de matchmaking | ✅ |
| 2 | Interesados crean alertas | `POST /alertas` | `LV.Alertas.crear` → CRDT Alertas. No dispara nada: la encuentra el próximo tick de los líderes | ✅ |
| 3 | El sistema notifica según alertas | interno | Polling de 1 s del líder (sección 4) | ✅ |
| 4 | Reservar vuelo (se permite sobrerreservar) | `POST /vuelos/:id/reservas` | Comando al líder Raft; no consume asiento; una reserva por usuario | ✅ |
| 5 | Elegir asientos y comprar | `POST /vuelos/:id/asientos` | Comando al líder Raft; por tipo, todo o nada; una compra por reserva | ✅ |
| 6 | Cierre por fin de oferta | interno | Deadline absoluto + timer del líder (5.7) | ✅ |
| 7 | Cierre por asientos agotados | interno | Al vender el último asiento (5.7) | ✅ |
| 8 | Al cerrar: notificar a todos los que reservaron y cancelar las pendientes | interno | Ver 5.7 | ✅ |

---

## 4. Matchmaking de alertas (DD-10, DD-26) ✅

**Un solo camino: polling del líder.** Sin `por_alerta`.

**Módulo `LV.Matchmaking`** (biblioteca, no es un proceso):
- `por_vuelo(vuelo)`: lee las alertas del CRDT y se queda con las que coinciden con el vuelo.
- `coincide?/2`: la regla de coincidencia, una sola vez.
- `notificar/2`: deduplica, guarda en la bandeja y envía (vía `LV.Notificaciones`).

**Cuándo se ejecuta:** el líder de cada vuelo abierto llama a `por_vuelo` **cada 1 s**. El primer tick es inmediato, al asumir el liderazgo (`state_enter(:leader)`); se deja de repetir al cerrar el vuelo. Si cambia el líder, el nuevo retoma.

**Qué cubre un solo mecanismo:**
- Alertas creadas antes que el vuelo → el primer tick.
- Alertas creadas después del vuelo → la notificación llega con hasta 1 s de demora.
- Alerta y vuelo creados a la vez en nodos distintos (CRDT sin sincronizar) → un tick posterior las encuentra.
- Particiones que se curan → el siguiente tick.

**Regla `coincide?`** (alerta con `origen`, `destino` y `fecha` y/o `mes`):
- `origen` y `destino` iguales.
- Si la alerta trae `fecha` (`YYYY-MM-DD`): el día del vuelo es esa fecha. Si trae solo `mes` (`YYYY-MM`): el vuelo cae en ese mes.
- Si trae ambas, manda `fecha`; si el `mes` no corresponde a la `fecha`, `422`. Sin ninguna de las dos: `422`.

**Deduplicación:** clave determinista `{usuario, :alerta, vuelo_id}`; si ya está en la bandeja, no se repite. Único emisor: el líder del vuelo.

**Entrega:** bandeja (para desconectados) → envío al usuario conectado. Al reconectar: `GET /notificaciones`. Garantía *at-least-once*; el cliente descarta duplicados por id.

**Costo a vigilar (V3):** cada tick por vuelo abierto lee el CRDT de alertas y consulta la bandeja por cada coincidencia. Con muchos vuelos abiertos eso es carga sobre los mailboxes de los CRDTs. Contingencia: ETS (aclaraciones del checkpoint).

---

## 5. Modelo del vuelo: reservas ≠ asientos ✅

El enunciado distingue **reservar** de **elegir asiento**, y al cerrar hay que notificar a **todos los que reservaron**, no solo a los que compraron.

Estado del vuelo (máquina `ra`):

```elixir
%{
  id,                                        # lo genera el servidor
  aerolinea, avion,                          # avion: solo dato informativo
  origen, destino, fecha_hora,
  deadline,                                  # instante absoluto de cierre (DD-16)
  asientos_libres: %{ventana: n, pasillo: n, medio: n},   # por tipo, sin numerar
  reservas: %{usuario => :pendiente | :cancelada | {:confirmada, %{ventana: n, pasillo: n, medio: n}}},
  estado: :abierto | :cerrado
}
```

Reglas (DD-18 a DD-21):
- **Publicar:** el servidor genera el `vuelo_id`. El cuerpo trae `tiempo_oferta_seg`; el servidor calcula `deadline = ahora + tiempo_oferta_seg` con el reloj del nodo que recibe la publicación y lo devuelve. `avion` es solo un dato. El líder, al asumir, se registra en el catálogo (idempotente: se repite en cada elección de líder) y programa el deadline y el polling de 1 s. Validaciones mínimas: al menos un asiento, deadline posterior a ahora y anterior a la salida.
- **Reservar:** agrega `usuario => :pendiente`. No toca los asientos (se puede sobrerreservar, **sin tope**). Una reserva por usuario y vuelo: si repite, se devuelve la existente (idempotente). Sin login: el cliente manda su id. **No se puede cancelar.** Se rechaza si el vuelo está cerrado.
- **Elegir asientos y comprar:**
  - El pedido es por tipo y cantidad: `ventana`, `pasillo`, `medio` o `cualquiera` (ej. 2 ventana + 1 pasillo). No hay asientos numerados.
  - **Todo o nada:** si falta cualquiera de los pedidos, no se compra ninguno y se devuelve lo disponible para reelegir.
  - `cualquiera` toma del tipo con **más disponibilidad** en ese momento.
  - Sin reserva previa → error. Con el vuelo cerrado → error.
  - Si entra: se descuentan los asientos, la reserva pasa a `{:confirmada, ...}` y la compra queda confirmada.
  - **Una compra por reserva:** si la reserva ya está confirmada, `409 ya_comprada`.
  - La compra confirmada se informa en la **respuesta HTTP**; no se manda notificación aparte.
- **Cierre** (por deadline o por asientos en 0): ver 5.7.
- **Sobrecarga (DD-21):** los comandos esperan turno en el líder; timeout de **5 s**; si se pasa, `503` con "reintentá" (no es un rechazo de la compra).

Notificaciones de cierre:

| Destinatario | Mensaje | Clave en bandeja |
|---|---|---|
| Reserva pendiente | Vuelo cerrado, tu reserva se canceló | `{usuario, :cierre, vuelo_id}` |
| Reserva confirmada | Vuelo cerrado (tu compra sigue en pie) | `{usuario, :cierre, vuelo_id}` |

---

## 5.5 Envío de notificaciones (DD-07, DD-13) ✅

**Módulo `LV.Notificaciones`** (separado de `LV.Matchmaking` y del vuelo):
- `enviar(usuarios, mensaje)`: para cada usuario, si la clave no está en la bandeja → la guarda → publica en `"usuario:<id>"`.
- Lo llaman: el líder del vuelo (cierre) y `LV.Matchmaking` (corriendo en el proceso del líder). El vuelo no sabe cómo se envía.

**Qué sabe el vuelo de cada usuario:** solo su id, en `reservas`. No sabe en qué nodo está ni si está conectado. El tópico `"usuario:<id>"` funciona como su dirección.

**Conexiones del cliente:**
- **REST (HTTP común):** pedido → respuesta. El servidor no puede iniciar un mensaje. Bandit crea un proceso que vive lo que dura el pedido.
- **WebSocket:** arranca como un pedido HTTP con `Upgrade` y queda abierto en los dos sentidos. Bandit crea un proceso que **vive mientras el cliente esté conectado**; al iniciar se suscribe a `"usuario:<id>"`. Es el que recibe el broadcast y empuja la notificación.
- Alternativas para el canal en vivo: **SSE** (HTTP que no se cierra, solo servidor → cliente; más simple) o solo `GET /notificaciones` sin tiempo real.

**Deduplicación:** un solo emisor por evento (el líder del vuelo) + clave determinista en la bandeja.

---

## 5.6 Catálogo de vuelos ✅

Listado de los vuelos publicados. Existe porque cada vuelo vive en su propio grupo Raft y nada los junta.

**Qué guarda por vuelo** (no es una copia del vuelo):
- Datos fijos: `vuelo_id`, origen, destino, fecha/horario, deadline.
- Datos que cambian poco: `abierto?`, nodos donde tiene réplicas.
- **Asientos y reservas viven solo en Raft.** El catálogo no guarda histórico.

**Cuándo se escribe:** al publicar el vuelo; al cerrarlo (`abierto? = false`); si cambian sus nodos (D2, sección 2.6). Nunca en cada reserva ni en cada compra.

**Quién lo usa:** `GET /vuelos` (listar y filtrar por `abierto`) y la API (a qué nodos mandar un comando, D2). El matchmaking **no** lo usa.

**Fuente de verdad:** Raft. Si el catálogo está desactualizado, el vuelo responde "cerrado".

**Almacenamiento (DD-14):** CRDT desde el inicio, igual que las alertas. Con un nodo funciona como estado local; al sumar nodos no cambia el código.

---

## 5.7 Cierre del vuelo (DD-22) ✅

Disparadores: el timer del deadline (líder) o el último asiento vendido.

Pasos del líder, en orden:
1. Comando de cierre en el log de Raft: `estado: :cerrado`, las reservas `:pendiente` pasan a `:cancelada`.
2. Notificar a todos los que reservaron (`LV.Notificaciones`, claves deterministas).
3. Marcar `abierto? = false` en el catálogo y dejar de repetir el polling.

**El grupo `ra` no se borra:** queda vivo en solo lectura. Todas las consultas del vuelo (`GET /vuelos/:id`, `GET /vuelos/:id/reservas/:usuario`) salen de `ra`, esté el vuelo abierto o cerrado. Sin purga en la PoC; si la memoria o el disco crecen, se agrega un TTL.

**Recuperación:** sin flags en el estado. Cada vez que un líder asume un vuelo ya cerrado repite los pasos 2 y 3, que son idempotentes (notificaciones por su clave, catálogo por `vuelo_id`). Si el líder se cae a mitad del cierre, el nuevo lo completa. Con muchos vuelos cerrados acumulados cada elección de líder repite esos pasos; es aceptable en una PoC.

---

## 5.8 API REST (set base) 🔄

Usuario siempre como `usuario` (id del cliente, sin login). Cubre los casos de uso del enunciado.

| Método y ruta | Caso de uso | Respuestas |
|---|---|---|
| `POST /vuelos` | 1. Publicar vuelo | `201` con `vuelo_id` y `deadline` · `422` datos inválidos · `503` sin nodos suficientes (D2) |
| `GET /vuelos` | Listar (filtro `abierto`) | `200` (desde el catálogo) |
| `GET /vuelos/:id` | Estado del vuelo | `200` · `404`. Siempre desde `ra` |
| `POST /alertas` | 2. Crear alerta (`origen`, `destino`, `fecha` y/o `mes`) | `201` · `422` |
| `GET /alertas?usuario=` | Listar alertas del usuario (verificación) | `200` |
| `POST /vuelos/:id/reservas` | 4. Reservar | `201` creada · `200` ya existía · `409` vuelo cerrado · `404` · `503` |
| `GET /vuelos/:id/reservas/:usuario` | Estado de la reserva | `200` (`pendiente`/`confirmada`/`cancelada`) · `404` |
| `POST /vuelos/:id/asientos` | 5. Elegir asientos y comprar | `200` compra confirmada · `409` `no_disponible` con lo disponible · `409` `ya_comprada` · `409` vuelo cerrado · `404` sin reserva · `503` |
| `GET /notificaciones?usuario=` | 3 y 8. Bandeja | `200` |
| `GET /ws?usuario=` | Notificaciones en vivo (WebSocket) | Upgrade |
| `GET /health` | Salud (para el load balancer) | `200` |
| `GET /metrics` | Monitoreo (`LV.Metricas`) | `200` |

Ejemplos de cuerpo:
- `POST /vuelos`: `{"aerolinea": "AR", "avion": "Boeing 737", "origen": "EZE", "destino": "MAD", "fecha_hora": "2027-01-15T22:00:00Z", "asientos": {"ventana": 2, "pasillo": 2, "medio": 2}, "tiempo_oferta_seg": 3600}`
- `POST /vuelos/:id/asientos`: `{"usuario": "42", "asientos": {"ventana": 2, "pasillo": 1}}` o `{"usuario": "42", "asientos": {"cualquiera": 3}}`.

---

## 6. Requerimientos no funcionales

| Requerimiento | Cómo se cumple | Estado |
|---|---|---|
| Todo en memoria | CRDTs en RAM; `ra` escribe su log en disco (se aparta del enunciado, ver 1.1) | 🔄 validar con tutor |
| Escalar en nodos (subir y bajar) | D2: libcluster + `LV.Cluster.Monitor` + mover réplicas + drenar (2.6) | ⏳ |
| Monitoreo de picos | `LV.Metricas`: requests/seg, vuelos abiertos, `503` por timeout; Observer para el resto | ✅ (D1) |
| Estado distribuido y tolerancia a fallos | Vuelos: Raft. Alertas/catálogo/bandeja: réplica en cada nodo | ✅ (D2) |
| Docker (opcional) | Desde D1 | ✅ |

---

## 7. Justificación CAP / PACELC

- **Reservas, asientos y compras: PC/EC.** Raft por vuelo; la minoría de una partición no vende. Ninguna compra confirmada se pierde.
- **Alertas, catálogo y notificaciones: PA/EL.** CRDTs con consistencia eventual; una notificación tardía es tolerable.
- Los CRDTs no sirven para asientos: el merge no puede resolver una venta doble.
- **Se prioriza C sobre el throughput de un vuelo:** cada vuelo tiene un único líder que serializa sus comandos. Eso garantiza que no haya ventas dobles, pero agregar nodos **no acelera un vuelo caliente** ni mueve los vuelos ya publicados. Lo que sí escala: el HTTP, los vuelos nuevos (que van a los nodos nuevos) y la lectura de CRDTs. Aceptado por el grupo.

---

## 7.5 Registro de decisiones de diseño

> **Regla del grupo:** toda decisión de configuración de librerías (libcluster, `ra`, supervisores, CRDTs) **se consulta y se charla antes de fijarla**. Nada de esta tabla se da por decidido sin el OK del grupo. Al pasar al plan de implementación, esta regla se mantiene: si aparece una decisión nueva, se frena y se consulta.

| ID | Decisión | Opciones | Propuesta | Estado |
|---|---|---|---|---|
| DD-01 | Descubrimiento de nodos (estrategia de libcluster) | `Epmd` (lista fija) · `LocalEpmd` · `Gossip` · `DNSPoll` · `Kubernetes` | **`Epmd` con lista fija de todos los hosts posibles**, con Docker Compose (etapa D2) | ✅ |
| DD-02 | ¿Supervisor estático o dinámico? | Estático · `DynamicSupervisor` | **Raíz estática**; los vuelos los maneja `ra` | ✅ |
| DD-03 | Estrategia de reinicio de la raíz | `one_for_one` · `one_for_all` · `rest_for_one` | **`one_for_one`** | ✅ |
| DD-04 | Tipo de reinicio de cada hijo | `permanent` · `transient` · `temporary` | `permanent` para todos los hijos de la raíz. El proceso WebSocket no es hijo de nuestra raíz: lo maneja Bandit y no se reinicia (el cliente reconecta). | ✅ |
| DD-06 | Registro y ubicación de procesos | `Registry` local · `:global` · `:pg` · ids de `ra` (`{nombre, nodo}`) | Sin registry: los vuelos se ubican por id de `ra`; las notificaciones por tópico de PubSub. | ✅ |
| DD-07 | Envío de notificaciones | Notificador central · PubSub por usuario | PubSub con tópico por usuario + deduplicación en origen | ✅ |
| DD-08 | Réplicas por vuelo | 1 (D1) · 3 · todos los nodos | **3 réplicas por vuelo** en D2 (1 líder + 2 seguidores; tolera 1 caída). En D1, 1 | ✅ |
| DD-09 | Persistencia de `ra` | tmpfs · disco | **Disco** (`data_dir` y `wal_data_dir` normales, sin tmpfs). ⚠️ Se aparta del enunciado: validar con el tutor. Volver a tmpfs es solo configuración. Ver 1.1 | ✅ (validar tutor) |
| DD-10 | Momento del matchmaking | Evento · polling · evento + reconciliación | **Solo polling:** el líder de cada vuelo abierto corre `por_vuelo` cada 1 s, primer tick inmediato. Sin `por_alerta`. | ✅ |
| DD-11 | Intervalo de sincronización de los CRDTs | `sync_interval` en ms | **100 ms** | ✅ |
| DD-13 | Canal en vivo con el cliente | WebSocket · SSE · solo `GET /notificaciones` | WebSocket (más `GET /notificaciones` para desconectados) | ✅ |
| DD-14 | Catálogo de vuelos | CRDT desde el inicio · tabla local en D1 y CRDT en D2 | **CRDT desde el inicio.** Solo listar y ubicar nodos; sin histórico (5.6) | ✅ |
| DD-15 | Agrupación de los CRDTs | Supervisor propio · hijos directos de la raíz | **Hijos directos de la raíz**, sin supervisor intermedio (tenía la misma estrategia que la raíz) | ✅ |
| DD-16 | Deadline del vuelo | Guardar duración · guardar instante de cierre | **Siempre el instante absoluto de cierre**, calculado al publicar. Un líder nuevo calcula lo que falta | ✅ |
| DD-17 | En qué 3 nodos va cada vuelo (D2) | Hash · menos cargados · aleatorio | **Aleatorio** (`Enum.take_random`) entre los nodos vivos | ✅ |
| DD-18 | Publicar vuelo | — | `vuelo_id` generado por el servidor; avión solo informativo; `tiempo_oferta_seg` → `deadline` con el reloj del nodo que recibe; el líder se registra en el catálogo al asumir (idempotente) | ✅ |
| DD-19 | Reservas | — | Una por usuario y vuelo (idempotente), sin tope, sin cancelación, id de cliente sin login, rechazo si el vuelo está cerrado | ✅ |
| DD-20 | Elección de asientos | Por tipo · numerados | Por tipo y cantidad, sin numerar; todo o nada; `cualquiera` toma el tipo con más disponibilidad; sin reserva previa = error; una compra por reserva | ✅ |
| DD-21 | Sobrecarga | — | Timeout de 5 s y `503` "reintentá" | ✅ |
| DD-22 | Cierre e histórico | Borrar el grupo `ra` y guardar el resultado en el catálogo · dejar el grupo `ra` cerrado vivo | **Dejar el grupo `ra` cerrado vivo, en solo lectura.** Al cerrar: cancelar pendientes, notificar, marcar `abierto? = false` en el catálogo. Sin purga | ✅ |
| DD-23 | Quién reacciona a nodos que entran y salen | Módulo · GenServer | **`LV.Cluster.Monitor`** (GenServer, hijo de la raíz, D2): `monitor_nodes`, `set_neighbours` de los CRDTs y llamada a `Membresia`. Cada Monitor actúa solo sobre los vuelos cuyo líder está en su nodo | ✅ |
| DD-24 | Mover réplicas | — | Caída: tras `T` (propuesta 30 s) se repone la réplica en otro nodo (`add_member` + `remove_member`). Baja a mano: `LV.Cluster.drenar/1` por `rpc` (2.6). Los vuelos existentes no se mueven al sumar nodos | ✅ (`T` 🔄) |
| DD-25 | Monitoreo | — | **`LV.Metricas`**: GenServer que junta eventos de `:telemetry` y expone `GET /metrics`; Observer para el resto | ✅ |
| DD-26 | Lectura de alertas | CRDT directo · ETS con dueño | **CRDT directo.** ETS (`LV.Alertas.Indice`) solo si V3 muestra el cuello | ✅ |

---

## 8. Pendientes

- [ ] Validar con el tutor `ra` en disco (DD-09).
- [ ] D0: elegir la herramienta del codegraph (que soporte Elixir) y armarlo antes de D1.
- [ ] Definir dónde vive el `data_dir` de `ra` en Docker (volumen nombrado o capa del contenedor).
- [ ] Definir `T` (propuesta 30 s) y qué pasa al publicar con menos de 3 nodos (propuesta `503`).
- [ ] Verificar que el tick de 1 s no escriba en el log de Raft.
- [ ] V3: medir costo del polling y si hace falta ETS o sacar el matchmaking del proceso del líder.
- [ ] Diagramas de flujo restantes (2.5) y actualizar `arbol_supervision.excalidraw`.
- [ ] Revisar el set de endpoints (5.8).
- [ ] Clientes de prueba (Postman + scripts, en el repo) y, como bonus, tests automatizados.
- [ ] Documentación con diagrama para la entrega.
