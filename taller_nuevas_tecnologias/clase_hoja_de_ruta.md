# Programación en Nuevas Tecnologías - Hoja de ruta clase a clase

Proyecto: PWA de la Mesa de Ayuda (front en TypeScript, React, Vite y Bun).
Materia central: Programación 2 (PR2), según `programa_programacion.md` (v03).
Backend: se construye en el Taller de Programación (`taller_de_programacion/clase_hoja_de_ruta.md`).

## Regla de desfase

- PR2 va siempre **una clase adelante**: la clase N de este taller solo aplica conceptos que PR2 ya dio hasta la clase N-1.
- Los artefactos del backend que se consumen deben existir en el Taller de Programación hasta su clase N-1.
- Si el backend todavía no existe o se atrasa, se usa el **servidor mínimo provisto** por la cátedra (Bun, repositorio en memoria, mismo contrato). El front nunca queda bloqueado.
- La cátedra entrega desde la clase 1 una semilla de `packages/contracts` (esquemas Zod de la solicitud). Ambas materias la evolucionan.
- Supuesto: 16 encuentros semanales en paralelo con PR2. Si la carga horaria es distinta, se agrupan encuentros sin romper el desfase.

## Criterios contra la sobreingeniería

- El front empieza como una aplicación React común. La arquitectura aparece cuando el código la pide.
- Sin librerías de estado global, ni formularios, ni enrutadores complejos mientras el problema no las justifique.
- El cliente valida formato; las reglas de negocio las decide el servidor.
- Cada clase declara qué **no** se hace todavía.
- Etiqueta por clase en el repositorio (`pnt-01` ... `pnt-16`).

## Ritmo de cada clase

1. Recuperar el concepto visto en PR2 la clase anterior y el avance del backend.
2. Mostrar el problema en el front actual.
3. Cambio incremental en commits pequeños.
4. Verificación con `bun test` (y reglas de dependencia cuando existan).
5. Registro breve: decisión, alternativa descartada y uso de IA declarado.

## Tabla general

| Clase PNT | Aplica PR2 clase | Usa del backend (Taller) | Incremento del front |
|---|---|---|---|
| 1 | (previo) | Nada (datos locales) | Proyecto base, lista y formulario |
| 2 | 1 | Servidor mínimo provisto | `ApiClient` como Adapter y Facade |
| 3 | 2 | Servidor mínimo provisto | Store observable, orden por Strategy, refactor |
| 4 | 3 | Servidor mínimo provisto | Puertos del front y errores traducidos |
| 5 | 4 | Servidor mínimo provisto | Dos adaptadores y raíz de composición |
| 6 | 5 | Servidor mínimo provisto | Casos de uso del front y contratos compartidos |
| 7 | 6 | HTTP real (Taller 6) | Features por capacidad y reglas de dependencia |
| 8 | 7 | HTTP real | PWA instalable |
| 9 | 8 | HTTP real | Crítica y consolidación |
| 10 | 9 | Contratos de eventos (doble) | Modelo de lectura alimentado por eventos |
| 11 | 10 | Servidor mínimo con idempotencia | Cola de salida offline |
| 12 | 11 | SSE e `Idempotency-Key` reales (Taller 11) | Reintentos, reconexión y reconciliación |
| 13 | 12 | Backend completo | Revisión asistida por IA y accesibilidad |
| 14 | 13 | MCP por Streamable HTTP (Taller 8) | Consola cliente MCP |
| 15 | 14 | Backend completo | Integración y opcionales |
| 16 | 15 | Backend completo | Demo final y retrospectiva |

## Clase a clase

### Clase 1 - Proyecto base (sin contenido nuevo de PR2)

- **Objetivo:** tener un front mínimo funcionando, con lo que ya se sabe de PNT1 (separación de presentación y datos).
- **Se construye:** workspace de Bun con `apps/pwa` (Vite y React); lista de solicitudes y formulario de alta con datos locales en memoria.
- **Dominio:** textos y nombres de componentes con el glosario inicial provisto (Solicitud, Área, Prioridad).
- **Verificación:** primer test de componente con `bun test` y DOM simulado.
- **No se hace todavía:** llamadas de red, service worker ni capas. Un componente por pantalla alcanza.
- **Evidencia:** front ejecutable y anotación de lo que ya incomoda.

### Clase 2 - Integrar con el servidor (aplica PR2 clase 1)

- **Problema:** los componentes llaman a `fetch` directamente y conocen URLs y formatos.
- **Se construye:** `ApiClient` como Adapter sobre `fetch`, contra el servidor mínimo provisto; Facade `mesaDeAyuda` que simplifica el acceso para las vistas; un Decorator de registro de llamadas para mostrar composición.
- **Verificación:** test del Adapter con `fetch` simulado; test del orden del decorador.
- **No se hace todavía:** puertos formales ni raíz de composición.
- **Evidencia:** las vistas ya no importan `fetch`.

### Clase 3 - Estado observable y primer refactor (aplica PR2 clase 2)

- **Problema:** un componente grande (God Component) carga datos, filtra, ordena y renderiza.
- **Se construye:** store propio con suscripción y desuscripción (Observer) conectado a React con `useSyncExternalStore`; criterios de orden de la lista (por prioridad, por vencimiento) como Strategy. Son criterios de presentación, no reglas de negocio.
- **Refactor:** diagnóstico propio, revisión de IA como hipótesis, comparación de dos estrategias y pasos pequeños.
- **Verificación:** una prueba por estrategia de orden; prueba de desuscripción.
- **No se hace todavía:** librerías de estado global.
- **Evidencia:** primer ADR del front y registro de uso de IA.

### Clase 4 - Puertos del front (aplica PR2 clase 3)

- **Problema:** el front empieza a tomar decisiones que le corresponden al servidor.
- **Se construye:** puertos `ApiClient` y `Reloj`; modelo local con tipos de la solicitud; mapeo de códigos de error de dominio (`TransicionInvalida`, `AreaRequerida`) a mensajes legibles.
- **Criterio:** sin reglas de negocio en el cliente. La interfaz puede deshabilitar una acción como cortesía, pero decide la respuesta del servidor.
- **Verificación:** pruebas de componentes con dobles de los puertos; pruebas del mapeo de errores.
- **No se hace todavía:** features por capacidad ni casos de uso.
- **Evidencia:** diagrama de dependencias del front.

### Clase 5 - Sustituir adaptadores (aplica PR2 clase 4)

- **Problema:** desarrollar y probar sin depender del servidor.
- **Se construye:** dos adaptadores de `ApiClient` (en memoria y `fetch`); raíz de composición del front que elige por variable de entorno.
- **Verificación:** la misma suite de contrato corre contra ambos adaptadores.
- **No se hace todavía:** IndexedDB ni service worker.
- **Evidencia:** la aplicación funciona igual con cualquiera de los dos adaptadores.

### Clase 6 - Casos de uso y contratos compartidos (aplica PR2 clase 5)

- **Problema:** las vistas orquestan llamadas y conocen detalles de los datos.
- **Se construye:** casos de uso del front (`crearSolicitud`, `asignarSolicitud`, `consultarSolicitudes`); separación entre comandos con intención de negocio y consultas; tipos derivados de los esquemas Zod de `packages/contracts`.
- **Verificación:** un cambio de contrato rompe la compilación en el front; casos de uso probados con dobles.
- **No se hace todavía:** reglas de dependencia automáticas.
- **Evidencia:** las vistas dependen solo de casos de uso.

### Clase 7 - Features por capacidad y backend real (aplica PR2 clase 6)

- **Problema:** el front crece y las carpetas por tipo técnico mezclan capacidades.
- **Se construye:** `features/solicitudes`, `features/asignacion` y `features/notificaciones`, cada una con contrato público; reglas de dependency-cruiser del front; cambio del servidor mínimo al HTTP real del Taller (clase 6).
- **Decisión:** comparar migrar por feature o por capa; documentar la elegida y la descartada.
- **Verificación:** regresión en verde contra el backend real; reglas de dependencia en CI.
- **No se hace todavía:** soporte offline.
- **Evidencia:** ADR y diagrama de features.

### Clase 8 - PWA instalable (aplica PR2 clase 7)

- **Problema:** evolucionar la aplicación sin tocar su núcleo: el service worker es infraestructura.
- **Se construye:** manifiesto e íconos; service worker con `vite-plugin-pwa`; estrategias de caché por tipo de recurso (shell con caché primero, consultas con red primero, comandos nunca cacheados).
- **Verificación:** instalación y arranque offline del shell en las herramientas del navegador.
- **No se hace todavía:** comandos sin conexión. Si no hay red, la acción se informa como no disponible.
- **Evidencia:** ADR de estrategias de caché.

### Clase 9 - Crítica del front acumulado (aplica PR2 clase 8)

- **Actividad:** comparar `pnt-01` con el estado actual; buscar reglas de negocio filtradas al cliente, abstracciones sin uso y componentes que crecieron de más.
- **IA:** contrastar alternativas; cada sugerencia se confirma con pruebas y reglas.
- **Se construye:** solo mejoras justificadas. También sirve para nivelar grupos atrasados.
- **No se hace todavía:** funcionalidades nuevas.
- **Evidencia:** lista de cambios con fundamento y sugerencias rechazadas.

### Clase 10 - Modelo de lectura por eventos (aplica PR2 clase 9)

- **Problema:** la lista se actualiza solo al recargar.
- **Se construye:** puerto `EventosEnVivo` con un doble que emite eventos fijos (`SolicitudCreada.v1`, `SolicitudAsignada.v1`); reductor que aplica eventos al modelo de lectura local.
- **Concepto aplicado:** evento frente a comando; Observer local (clase 3) frente a eventos que cruzan la red.
- **Verificación:** pruebas del reductor con secuencias de eventos.
- **No se hace todavía:** conexión SSE real ni deduplicación.
- **Evidencia:** traza de eventos aplicados.

### Clase 11 - Trabajo sin conexión (aplica PR2 clase 10)

- **Problema:** un comando hecho sin red se pierde o se ejecuta dos veces.
- **Se construye:** cola de salida en IndexedDB (puerto `OutboxStore`); clave de idempotencia generada en el cliente; estados visibles pendiente, sincronizado y rechazado; deduplicación de eventos por `eventId` en el reductor.
- **Verificación:** contra el servidor mínimo con idempotencia: comando duplicado produce un único efecto; evento repetido no cambia el resultado.
- **No se hace todavía:** reintentos con backoff ni reconexión automática.
- **Evidencia:** prueba automatizada y secuencia de sincronización.

### Clase 12 - Reintentos y reconexión (aplica PR2 clase 11)

- **Problema:** la red falla de forma transitoria y el servidor puede rechazar de forma definitiva.
- **Se construye:** reintentos acotados con backoff y reloj inyectable; un rechazo de negocio no se reintenta y se informa; respaldo a Background Sync (reintentar al abrir y al reconectar); conexión SSE real del Taller (clase 11) con reconexión y reconciliación por cursor; uso real del header `Idempotency-Key`.
- **Verificación:** pruebas con reloj controlado, sin esperas reales; flujo crear, desconectar, reconectar y sincronizar.
- **No se hace todavía:** medición de latencia (TP2).
- **Evidencia:** tabla error, decisión y efecto del cliente.

### Clase 13 - Revisión asistida y accesibilidad (aplica PR2 clase 12)

- **Actividad:** revisión del front con un asistente: preparar contexto, buscar falsos positivos y sobrediseño; verificar con dependency-cruiser, análisis estático y regresión.
- **Accesibilidad básica:** navegación por teclado, etiquetas y contraste.
- **No se hace todavía:** cambios grandes. Solo se aceptan sugerencias verificadas.
- **Evidencia:** registro de sugerencias aceptadas y rechazadas.

### Clase 14 - Consola cliente MCP (aplica PR2 clase 13)

- **Problema:** reconocer las fronteras entre flujo predeterminado, componente de IA y agente desde la presentación.
- **Se construye:** pantalla que se conecta al servidor MCP del Taller por Streamable HTTP; descubrimiento de tools; formularios generados desde el esquema de cada tool; traza de solicitud y respuesta; confirmación humana obligatoria en tools de escritura según sus annotations.
- **Seguridad:** origen permitido configurado en el servidor; el resultado de una tool es entrada no confiable.
- **No se hace todavía (ni se hará):** agentes ni Tool Calling propio.
- **Evidencia:** demostración con una tool de lectura y una de escritura.

### Clase 15 - Integración (aplica PR2 clase 14, reserva)

- Compensa clases perdidas.
- Si está disponible: prueba de punta a punta con el backend completo.
- Opcionales para grupos avanzados: notificaciones push como adaptador de `PushService` (pedir permiso en contexto; en iOS requiere PWA instalada), análisis de MCP Apps, compositor visual de arquitectura.

### Clase 16 - Demo final (aplica PR2 clase 15, reserva)

- Demostración en dispositivo o emulador: instalación, trabajo offline, eventos en vivo y consola MCP.
- Retrospectiva por etiquetas `pnt-01` a `pnt-15`: qué se agregó, qué se postergó y por qué.
- Reflexión sobre el uso de IA durante la cursada.

## Evidencias acumuladas

| Evidencia | Clases |
|---|---|
| Diagramas y ADR del front | 3, 4, 7, 8 |
| Suite de contrato contra dos adaptadores | 5 |
| Reglas de dependencia en verde | 7 en adelante |
| Idempotencia y deduplicación probadas | 11, 12 |
| Consola MCP con confirmación humana | 14 |
| Registro de uso de IA | 3, 9, 13 |
