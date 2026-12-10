# PWA de Mesa de Ayuda: front instalable sobre un dominio DDD en TypeScript, con cliente MCP

## Propuesta

### Idea

Construir el front de la **Mesa de Ayuda Institucional** que se desarrolla en Programación 2, como una **aplicación web progresiva (PWA)**: instalable, utilizable sin conexión y capaz de recibir novedades en vivo. El taller no inventa un dominio nuevo: consume el backend de PR2 mediante contratos compartidos, de modo que ambas materias avanzan acopladas con la misma orientación (DDD, arquitectura hexagonal / Clean, TypeScript).

Un módulo adicional agrega un **cliente MCP** en el navegador (consola de tools del sistema) para trabajar el caso de uso del MCP desde la capa de presentación.

### Objetivos de aprendizaje

Al finalizar, el estudiante podrá:

1. Construir una PWA instalable con manifiesto, service worker y estrategias de caché justificadas.
2. Organizar el front con los mismos criterios que el backend: puertos y adaptadores, capacidades por contexto y dependencias hacia adentro.
3. Consumir contratos compartidos sin duplicar reglas de negocio en el cliente.
4. Garantizar que una acción hecha sin conexión se ejecute una sola vez al sincronizar (clave de idempotencia y reintentos acotados).
5. Reflejar eventos de dominio en vivo con un modelo de lectura local y reconciliación.
6. Integrar notificaciones push como adaptador de un puerto de notificación.
7. Conectar un cliente a un servidor MCP, mostrar sus tools y exigir confirmación humana en las que modifican datos.
8. Verificar el front con pruebas y documentar decisiones y uso de IA.

### Alcance y límites

| Dentro del alcance | Fuera del alcance |
|---|---|
| PWA de la Mesa de Ayuda sobre el backend de PR2 | Reescribir reglas de negocio en el cliente |
| Cola offline con idempotencia, eventos en vivo, push | Medición de rendimiento y latencia (TP2) |
| Consola cliente MCP con confirmación humana | Construir agentes u orquestadores (IADS3, IADS6, MC2) |
| Pruebas de componentes y de contrato | Aplicaciones nativas, tiendas de aplicaciones |
| Autenticación simulada con token de desarrollo | Gestión real de identidad y permisos |

### Supuestos a confirmar

- No se dispone del programa vigente del taller; se asume que parte de MVC y de la separación presentación, negocio y persistencia de PNT1, y que esta propuesta lo reemplaza o lo reordena según lo que decida la cátedra.
- Se asume una cursada en paralelo con PR2 y se organiza en **etapas** ligadas a los hitos de PR2; la cantidad de encuentros por etapa debe ajustarse a la carga horaria real del taller.
- Framework de interfaz propuesto: **React** (mayor cantidad de material y soporte para el editor de grafos opcional). Es sustituible por otro si los estudiantes ya dominan una alternativa; las decisiones de arquitectura no dependen de él.

### Relación con Programación 2

- **Comparten:** el paquete `packages/contracts` (esquemas Zod de DTOs, errores y eventos versionados) y el lenguaje ubicuo del glosario.
- **El backend (Taller de Programación) provee:** adaptador HTTP (clase 6), servidor MCP con Streamable HTTP (clase 8) y adaptador de eventos por SSE (clase 11).
- **El taller provee:** la capa de presentación y la validación de que los contratos son suficientes para un cliente real.
- **Plan B:** si el backend se atrasa, la cátedra entrega un servidor Bun mínimo que implementa el contrato con repositorio en memoria, para que el front no quede bloqueado.

## Contenido

### 1. Fundamentos de PWA

- **Instalabilidad:** manifiesto, íconos, HTTPS (o localhost en desarrollo) y verificación en el panel *Application* de las herramientas del navegador.
- **Service worker:** ciclo de vida (instalar, activar, actualizar), alcance y actualización controlada de versiones.
- **Estrategias de caché**, elegidas por tipo de recurso:

| Recurso | Estrategia | Motivo |
|---|---|---|
| Shell de la aplicación (HTML, JS, CSS) | Caché primero con actualización en segundo plano | Arranque offline |
| Consultas de solicitudes | Red primero con respaldo en caché local | Datos frescos cuando hay red |
| Comandos (crear, asignar) | Nunca se cachean; pasan por la cola de salida | Efectos de negocio |

- **Herramientas:** Vite con `vite-plugin-pwa` (basado en Workbox) para el andamiaje; la cola de salida se escribe a mano porque es la parte formativa. Bun como runtime, gestor de paquetes y servidor de desarrollo.

### 2. Arquitectura del front con la misma orientación que el backend

El front aplica a pequeña escala el mismo criterio: la interfaz depende de abstracciones y los detalles técnicos se enchufan por adaptadores.

```mermaid
flowchart TB
  subgraph UI["Presentación"]
    V[Componentes y vistas]
  end
  subgraph APP["Aplicación del front"]
    CU[Casos de uso: crear, asignar, consultar, sincronizar]
  end
  subgraph MOD["Modelo local"]
    M[Tipos de contracts, estado de sincronización, modelo de lectura]
  end
  subgraph AD["Adaptadores"]
    API[ApiClient: fetch]
    OUT[OutboxStore: IndexedDB]
    EV[EventosEnVivo: SSE]
    PUSH[PushService: Web Push]
    MCPC[ClienteMcp: Streamable HTTP]
  end
  V --> CU
  CU --> M
  API -. implementa puerto .-> CU
  OUT -. implementa puerto .-> CU
  EV -. implementa puerto .-> CU
  PUSH -. implementa puerto .-> CU
  MCPC -. implementa puerto .-> CU
```

Criterios de organización:

- **Una carpeta por capacidad** (`solicitudes`, `asignacion`, `notificaciones`), espejo de los contextos del backend, con su propio contrato público.
- **Puertos del front:** `ApiClient`, `OutboxStore`, `EventosEnVivo`, `PushService`, `Reloj`. En pruebas se reemplazan por dobles.
- **Lenguaje ubicuo en la interfaz:** los textos y los nombres de componentes usan el glosario de PR2 (Solicitud, Área, Prioridad, SLA), no términos técnicos.
- **Comandos y consultas separados:** la interfaz envía comandos con intención de negocio (`AsignarSolicitud`) y lee modelos de lectura; no edita "registros".
- **Sin reglas de negocio en el cliente:** el cliente valida formato con los esquemas de `contracts` (campo obligatorio, longitud); las reglas (por ejemplo, "no se resuelve sin área") las decide el servidor. La interfaz puede deshabilitar una acción como cortesía, pero la fuente de verdad es la respuesta del servidor.
- **Errores de dominio traducidos:** el servidor devuelve códigos estables (`TransicionInvalida`, `AreaRequerida`) y el front los mapea a mensajes legibles.

Estructura del repositorio (se suma a la de PR2):

```
apps/
  api/                  # backend de PR2
  pwa/
    public/             # manifiesto, íconos
    src/
      features/{solicitudes,asignacion,notificaciones}/
      ports/            # ApiClient, OutboxStore, EventosEnVivo, PushService
      adapters/         # fetch, indexeddb, sse, webpush, mcp
      app/              # raíz de composición del front, rutas
      sw.ts             # service worker
    tests/
packages/
  contracts/            # compartido con el backend
```

### 3. Contratos compartidos

- Esquemas Zod para comandos, consultas, errores y eventos versionados (`SolicitudCreada.v1`).
- Los tipos TypeScript se derivan de los esquemas, de modo que un cambio de contrato rompe la compilación en ambos lados.
- **Compatibilidad:** los cambios que agregan campos opcionales son compatibles; quitar o renombrar exige una versión nueva del evento o del DTO.
- Los mismos esquemas generan los formularios de la consola MCP (módulo 7).

### 4. Trabajo sin conexión e idempotencia

Es el mismo problema de PR2 ("el mensaje que llegó dos veces"), visto desde el cliente.

```mermaid
sequenceDiagram
  participant U as Usuario
  participant UI as PWA
  participant O as Cola de salida (IndexedDB)
  participant S as Servidor
  U->>UI: crear solicitud (sin conexión)
  UI->>O: guardar comando con idempotencyKey
  UI-->>U: mostrar estado "pendiente"
  Note over UI,S: vuelve la conexión
  O->>S: enviar comando con idempotencyKey
  S-->>O: respuesta perdida (timeout)
  O->>S: reintento con la misma idempotencyKey
  S-->>O: resultado original, sin crear otra solicitud
  O-->>UI: marcar "sincronizado"
```

- **Clave de idempotencia** generada en el cliente al crear el comando y enviada en un header; el servidor la usa para no repetir el efecto.
- **Estados visibles:** pendiente, sincronizado, rechazado. Un rechazo definitivo (error de negocio) no se reintenta y se informa al usuario.
- **Reintentos acotados con backoff**, con un reloj inyectable para probarlos sin esperar.
- **Sincronización en segundo plano:** la API de Background Sync no está disponible en todos los navegadores; se diseña un respaldo (reintentar al abrir la app y al evento de reconexión).

### 5. Eventos en vivo y modelo de lectura

- El adaptador `EventosEnVivo` se conecta por **SSE** al endpoint de eventos de PR2.
- Cada evento actualiza el **modelo de lectura local** (la lista de solicitudes que ve el usuario).
- **Deduplicación por `eventId`** también en el cliente: reaplicar un evento no debe cambiar el resultado.
- **Reconexión y reconciliación:** al reconectar, el cliente pide el estado a partir de un cursor y descarta lo ya aplicado.
- Se contrasta con el Observer local de PR2: aquí la suscripción cruza una frontera de red y puede perder o repetir mensajes.

### 6. Notificaciones push

- `PushService` es un puerto; el adaptador usa Web Push (suscripción, permisos, claves VAPID). En el backend, un adaptador de `Notificador` envía el push (retoma el patrón Adapter de la clase 1 de PR2).
- **Experiencia de permiso:** pedirlo en contexto, nunca al cargar la página.
- **Limitación a verificar:** en iOS, las notificaciones push requieren que la PWA esté instalada en la pantalla de inicio.

### 7. Cliente MCP (consola de tools)

Una pantalla de la PWA se conecta al servidor MCP del sistema y funciona como un inspector mínimo.

- **Conexión** por Streamable HTTP; un navegador no puede usar stdio.
- **Descubrimiento** de tools y generación de formularios a partir del esquema JSON de cada tool.
- **Invocación y traza** de solicitud y respuesta, con los errores de dominio legibles.
- **Confirmación humana** antes de ejecutar tools que modifican datos, apoyada en las annotations de lectura y escritura.
- **Seguridad:** el servidor valida `Origin` y se enlaza solo a localhost en desarrollo (hay que configurar el origen permitido de la PWA); el resultado de una tool es entrada no confiable y nunca se interpreta como instrucción.
- **Comparación (ejercicio):** contrastar la consola propia con el inspector oficial de MCP y registrar qué decisiones cambiarían.
- **Estado de la especificación (verificar contra el SDK elegido):** la revisión 2026-07-28 elimina las sesiones de protocolo y el endpoint GET, exige el header de versión en cada POST e incorpora `server/discover`; esto simplifica un cliente sin estado.

### 8. Módulos opcionales

- **MCP Apps:** extensión oficial que permite a una tool devolver una interfaz (recurso `ui://`) que el cliente renderiza en un iframe con sandbox. Actividad de análisis: estudiar el modelo de aislamiento y discutir qué datos puede ver el iframe. Implementar un host propio queda fuera del alcance.
- **Compositor visual de arquitectura:** editor de grafos (por ejemplo, React Flow) para armar la composición de puertos y adaptadores y exportarla como configuración que lee la raíz de composición del backend. Es el "drag and drop" con sentido didáctico, porque el orden de los decoradores pasa a ser visible. Es costoso: solo para grupos avanzados.
- **Demostración de herramientas de flujos visuales** existentes conectadas al MCP del sistema, para mostrar Tool Calling sin implementarlo (alineado con la clase 13 de PR2).

### 9. Calidad y verificación

| Nivel | Qué verifica |
|---|---|
| Unitarias | Mapeo de errores, reducción de eventos al modelo de lectura, reglas de la cola de salida |
| Componentes | Vistas con dobles de los puertos (sin red real) |
| Contrato | El cliente contra el servidor real o el servidor mínimo provisto, usando los mismos esquemas |
| De extremo a extremo (opcional) | Flujo crear, desconectar, reconectar, sincronizar |
| Accesibilidad básica | Navegación por teclado, etiquetas y contraste |
| Instalabilidad | Criterios de instalación y service worker en las herramientas del navegador |

Las pruebas unitarias y de componentes corren con `bun test` y un DOM simulado; verificar la compatibilidad de las herramientas de extremo a extremo con Bun antes de adoptarlas. No se mide rendimiento.

## Flujo

### Etapas

PR2 va siempre una clase adelante: la clase N del taller solo aplica conceptos que PR2 ya dio hasta la clase N-1, y consume artefactos que el Taller de Programación ya construyó hasta su clase N-1. Si el backend aún no está listo, se trabaja contra el servidor mínimo provisto. El detalle por clase está en `clase_hoja_de_ruta.md`.

| Etapa | Clases PNT | Aplica PR2 clases | Usa del backend (Taller) | Se construye | Verificación | Entregable |
|---|---|---|---|---|---|---|
| 0. Base | 1-3 | Previo, 1 y 2 | Servidor mínimo provisto | Workspace; lista y formulario; `ApiClient` como Adapter y Facade; store observable y orden por Strategy | Tests de componentes con `bun test` | Front mínimo funcional |
| 1. Arquitectura del front | 4-7 | 3 a 6 | Servidor mínimo; HTTP real desde la clase 7 (Taller 6) | Puertos, dos adaptadores, raíz de composición, casos de uso, `contracts`, features por capacidad | Suite de contrato con dos adaptadores; reglas de dependencia | Diagrama y decisión de arquitectura |
| 2. PWA instalable | 8-9 | 7 y 8 | HTTP real | Manifiesto, service worker, estrategias de caché; crítica del diseño acumulado | Instalación y arranque offline del shell | PWA instalable |
| 3. Eventos y offline | 10-11 | 9 y 10 | Doble de eventos; servidor mínimo con idempotencia | Modelo de lectura por eventos; cola de salida con clave de idempotencia; deduplicación por `eventId` | Comando duplicado produce un único efecto; evento repetido no cambia el resultado | Traza de eventos y de sincronización |
| 4. Resiliencia del cliente | 12 | 11 | SSE e `Idempotency-Key` reales (Taller 11) | Reintentos acotados con backoff; reconexión y reconciliación por cursor | Pruebas con reloj controlado | Tabla error, decisión y efecto |
| 5. Revisión y cliente MCP | 13-14 | 12 y 13 | MCP por Streamable HTTP (Taller 8) | Revisión con IA y accesibilidad; consola MCP con confirmación humana | Confirmación requerida en tools de escritura | Consola funcionando |
| 6. Cierre | 15-16 | 14 y 15 (reserva) | Backend completo | Integración; opcionales (push, MCP Apps, compositor visual) | Prueba de punta a punta | Demo y reflexión sobre IA |

### Ritmo de cada encuentro

1. Revisión del avance del backend y del contrato que se consume.
2. Decisión de diseño del front, con alternativa descartada.
3. Construcción incremental con commits pequeños.
4. Verificación con pruebas y reglas de dependencia.
5. Registro de una decisión breve y declaración del uso de IA.

### Reglas de dependencia del front

- `features/*/domain` y `application` no importan `adapters`, ni librerías de interfaz.
- Las vistas dependen de casos de uso, no de `fetch`, IndexedDB ni del service worker.
- Un feature no importa archivos internos de otro; solo su contrato público.
- Se verifican con dependency-cruiser u otra herramienta equivalente.

### Evaluación

| Criterio | Evidencia |
|---|---|
| Instalabilidad y funcionamiento offline | Demostración en un dispositivo o emulador |
| Idempotencia y reintentos | Prueba automatizada y traza |
| Eventos en vivo y deduplicación | Prueba de reaplicación de eventos |
| Contratos sin reglas duplicadas | Revisión de código y pruebas de contrato |
| Consola MCP con confirmación humana | Demostración con tool de escritura y de lectura |
| Arquitectura del front | Reglas de dependencia y diagrama |
| Decisiones y uso de IA | Registro de sugerencias aceptadas y rechazadas |

- La ponderación y la incidencia en la nota las define la cátedra y se comunican antes de empezar.
- El trabajo es acumulativo: cada etapa retoma la anterior.
- El uso de IA se declara y cada sugerencia se verifica con evidencia independiente.

## Bibliografía

### Propuesta para el taller

- MDN. *Progressive web apps*. https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps
- web.dev. *Learn PWA*. https://web.dev/learn/pwa
- Workbox. https://developer.chrome.com/docs/workbox
- vite-plugin-pwa. https://vite-pwa-org.netlify.app
- Vite. https://vite.dev
- React. https://react.dev
- Zod. https://zod.dev
- Testing Library. https://testing-library.com
- Bun, ejecutor de pruebas y servidor fullstack: https://bun.sh/docs/cli/test y https://bun.sh/docs/bundler/fullstack

### MCP

- Especificación, transporte Streamable HTTP: https://modelcontextprotocol.io/specification/latest/basic/transports/streamable-http
- Registro de cambios de la especificación: https://modelcontextprotocol.io/specification/latest/changelog
- MCP Apps (extensión de interfaces): https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/

### Arquitectura y dominio (compartida con Programación 2)

- Evans, E. *Domain-Driven Design*. Addison-Wesley (2003).
- Vernon, V. *Implementing Domain-Driven Design*. Addison-Wesley (2013).
- Khononov, V. *Learning Domain-Driven Design*. O'Reilly (2021).
- Cockburn, A. *Hexagonal Architecture* (2005). https://alistair.cockburn.us/hexagonal-architecture
- Martin, R. C. *Clean Architecture*. Prentice Hall (2017).
- Hohpe, G. y Woolf, B. *Enterprise Integration Patterns*. Addison-Wesley (2003). https://www.enterpriseintegrationpatterns.com
- Richards, M. y Ford, N. *Fundamentals of Software Architecture*, 2.ª ed. O'Reilly (2025).
- Documentos de la cátedra de Programación 2: formalización v03 y proyecto integrador (archivo `PR2-Proyecto-Integrador-DDD.md`).
