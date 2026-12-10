# Taller de Programación - Hoja de ruta clase a clase

Proyecto: Mesa de Ayuda Institucional (backend en TypeScript sobre Bun).
Materia central: Programación 2 (PR2), según `programa_programacion.md` (v03).

## Regla de desfase

- PR2 va siempre **una clase adelante**: la clase N del taller solo aplica conceptos que PR2 ya dio hasta la clase N-1.
- La clase 1 del taller no usa contenidos nuevos de PR2: trabaja con lo previo (POO, pruebas unitarias, control de versiones).
- El taller no introduce teoría nueva de diseño: la aplica, la verifica y la discute sobre el código.
- Supuesto: 16 encuentros semanales en paralelo con PR2. Si la carga horaria del taller es distinta, se agrupan encuentros sin romper el desfase.

## Criterios contra la sobreingeniería

- Cada clase agrega **solo** lo que el problema del momento exige. Nada "por si acaso".
- Un patrón entra cuando hay un dolor concreto en el código, nunca antes.
- Cada clase declara qué **no** se hace todavía, para que el alumno vea por qué se posterga.
- Una abstracción con una sola implementación y sin prueba que la justifique se elimina en la revisión.
- Etiqueta por clase en el repositorio (`taller-01` ... `taller-16`) para comparar estados.

## Ritmo de cada clase

1. Recuperar el concepto visto en PR2 la clase anterior (10 minutos, sin repetir la teoría).
2. Mostrar el problema en el código actual.
3. Cambio incremental en commits pequeños.
4. Verificación: `bun test` en verde (y reglas de arquitectura cuando existan).
5. Registro breve: decisión tomada, alternativa descartada y uso de IA declarado.

## Tabla general

| Clase taller | Aplica PR2 clase | Concepto aplicado | Incremento del proyecto |
|---|---|---|---|
| 1 | (previo) | POO, pruebas, versionado | Base legacy funcionando y glosario inicial |
| 2 | 1 | Adapter, Decorator, Facade | Notificador adaptado y decorado |
| 3 | 2 | Strategy, Observer, antipatrones | Política de prioridad y primer refactor |
| 4 | 3 | Dominio, puertos y adaptadores | Agregado `Solicitud` y puertos |
| 5 | 4 | Sustitución de infraestructura | Repositorio en memoria y SQLite |
| 6 | 5 | Casos de uso y regla de dependencias | Casos de uso y entrada HTTP |
| 7 | 6 | Refactorización incremental | Módulos por capacidad |
| 8 | 7 | Evaluación y evolución | Reglas completas y servidor MCP |
| 9 | 8 | Crítica del diseño acumulado | Limpieza y consolidación |
| 10 | 9 | Eventos y topologías | Eventos versionados y broker simulado |
| 11 | 10 | Reentrega e idempotencia | Outbox, consumidor idempotente y SSE |
| 12 | 11 | Resiliencia | Decoradores de resiliencia |
| 13 | 12 | Evaluación con IA | Revisión asistida y verificada |
| 14 | 13 | Panorama de aplicaciones con IA | Clasificador detrás de un puerto |
| 15 | 14 | Reserva / integración | Integración y compensación |
| 16 | 15 | Reserva / síntesis | Entrega final y retrospectiva |

## Clase a clase

### Clase 1 - Punto de partida (sin contenido nuevo de PR2)

- **Objetivo:** conocer el sistema heredado y aprender a trabajar con red de seguridad.
- **Se construye:** clonar la rama `base-legacy`, ejecutar la aplicación y los tests de caracterización provistos. Agregar un test de caracterización propio sobre un comportamiento no cubierto.
- **Dominio:** glosario inicial (`docs/glosario.md`) buscando términos del negocio en el código legacy.
- **Verificación:** `bun test` en verde.
- **No se hace todavía:** ningún refactor ni patrón. Solo se observa y se anotan olores ("esta clase hace demasiado").
- **Evidencia:** lista de olores detectados y glosario versionado.

### Clase 2 - Integrar y extender (aplica PR2 clase 1)

- **Problema:** el SDK de correo tiene un contrato incompatible y está acoplado al servicio.
- **Se construye:** interfaz `Notificador`; Adapter sobre el SDK falso; Decorators de validación y registro; Facade `ServicioDeNotificaciones`.
- **Verificación:** test que demuestra que el orden de los decoradores cambia el resultado; caracterización sigue en verde.
- **No se hace todavía:** puertos formales ni carpetas por capa. `Notificador` es solo una interfaz que resuelve el problema puntual.
- **Evidencia:** contrato estable y elección fundamentada (por qué Adapter y no modificar el SDK).

### Clase 3 - Políticas y primer refactor (aplica PR2 clase 2)

- **Problema:** reglas de prioridad duplicadas con `if/else` entre el alta y la reclasificación; `SolicitudService` es un God Object.
- **Se construye:** `PoliticaDePrioridad` como Strategy (por reglas y por SLA); Observer local para cambios de estado, con suscripción y desuscripción.
- **Refactor:** diagnóstico propio primero, luego revisión de IA tratada como hipótesis. Comparar dos estrategias de mejora y aplicar una en pasos pequeños.
- **Verificación:** una prueba por estrategia; regresión después de cada paso.
- **No se hace todavía:** extraer el dominio completo. Solo se saca lo que duele (la duplicación).
- **Evidencia:** primer ADR con alternativa descartada; registro de sugerencias de IA aceptadas y rechazadas.

### Clase 4 - Extraer el núcleo (aplica PR2 clase 3)

- **Problema:** las reglas de negocio están mezcladas con SQL y envío de correos.
- **Se construye:** agregado `Solicitud` con estados, transiciones e invariantes; objetos de valor imprescindibles (`SolicitudId`, `Prioridad`, `Instante`); errores de dominio tipados; puertos `SolicitudRepository` y `Notificador`; `Reloj` inyectado.
- **Dominio:** decidir qué es entidad, objeto de valor y agregado, y justificarlo con el glosario.
- **Verificación:** pruebas unitarias de dominio puras, sin dobles ni E/S.
- **No se hace todavía:** contextos delimitados, eventos de dominio ni casos de uso separados. Un solo módulo alcanza.
- **Evidencia:** mapa de dependencias; el dominio no importa nada de infraestructura.

### Clase 5 - Sustituir infraestructura (aplica PR2 clase 4)

- **Problema:** demostrar que el núcleo no depende de la base de datos.
- **Se construye:** adaptadores de `SolicitudRepository` en memoria y con `bun:sqlite`; raíz de composición con selección por variable de entorno (`REPO=memory|sqlite`).
- **Verificación:** una suite de contrato que corre contra ambos adaptadores; primera regla de dependency-cruiser (`domain` no importa infraestructura).
- **No se hace todavía:** Postgres, contenedores ni broker. Dos adaptadores alcanzan para probar la sustitución.
- **Evidencia:** dos ejecuciones equivalentes del mismo caso.

### Clase 6 - Casos de uso y entrada HTTP (aplica PR2 clase 5)

- **Problema:** la orquestación todavía vive en un servicio genérico.
- **Se construye:** casos de uso `CrearSolicitud`, `AsignarSolicitud`, `CambiarEstado` y `ConsultarSolicitud`; DTOs con Zod en `packages/contracts`; entrada HTTP mínima con `Bun.serve` como adaptador conductor.
- **Coordinación:** el front de Nuevas Tecnologías empieza a consumir este HTTP real a partir de su clase 7.
- **Verificación:** casos de uso con adaptadores en memoria; chequeo de arquitectura en CI.
- **No se hace todavía:** capas extra entre caso de uso y dominio. Hexagonal y Clean se tratan como el mismo criterio, no como capas sumadas.
- **Evidencia:** diagrama de la correspondencia puerto, caso de uso y adaptador.

### Clase 7 - Módulos por capacidad (aplica PR2 clase 6)

- **Problema:** el código crece y todo se importa con todo.
- **Se construye:** módulos `solicitudes`, `asignacion` y `notificaciones`, cada uno con `index.ts` público; Repository y coordinación transaccional simple solo donde el caso lo exige.
- **Decisión:** comparar extraer por módulo o por capa; documentar la elegida y la descartada.
- **Verificación:** regresión completa; regla de ciclos; regla de importación solo por `index.ts`.
- **No se hace todavía:** comunicación por eventos entre módulos. Por ahora se llaman por su contrato público.
- **Evidencia:** ADR y diagrama de módulos.

### Clase 8 - Evolucionar sin romper (aplica PR2 clase 7)

- **Problema:** agregar capacidades nuevas y comprobar que la arquitectura las absorbe.
- **Se construye:** caso de uso `ListarVencidas`; servidor MCP como adaptador conductor con tools finas (`crear_solicitud`, `consultar_solicitud`, `listar_solicitudes`, `asignar_solicitud`, `listar_vencidas`), annotations de lectura y escritura, y traducción de errores de dominio. Transportes stdio y Streamable HTTP (el segundo lo consume el front desde su clase 14).
- **Contraste:** una tool ingenua con SQL libre y los invariantes que rompe.
- **Verificación:** cliente de prueba MCP; reglas de dependencia completas en CI.
- **Hilo opcional:** cambio de persistencia a Postgres con `Bun.sql`, usando la misma suite de contrato.
- **No se hace todavía:** ningún componente de IA. El MCP solo expone casos de uso existentes.
- **Evidencia:** repositorio con cambios trazables y regresión conservada.

### Clase 9 - Crítica del diseño acumulado (aplica PR2 clase 8)

- **Actividad:** comparar el estado inicial (`taller-01`) con el actual; buscar antipatrones remanentes: modelo anémico, abstracciones sin uso, interfaces con una sola implementación sin motivo.
- **IA:** contrastar alternativas y detectar inconsistencias entre diagramas y código. Cada sugerencia se confirma con tests y reglas.
- **Se construye:** solo las mejoras justificadas. También sirve para nivelar grupos atrasados.
- **No se hace todavía:** funcionalidades nuevas. La clase es de consolidación.
- **Evidencia:** lista de cambios con su fundamento y sugerencias de IA rechazadas.

### Clase 10 - Eventos y topologías (aplica PR2 clase 9)

- **Problema:** notificaciones y asignación reaccionan a cambios de la solicitud con llamadas directas.
- **Se construye:** eventos de dominio en el agregado; eventos de integración versionados (`SolicitudCreada.v1`) en `contracts`; puerto `PublicadorDeEventos` con broker simulado en memoria; suscriptores de Notificaciones y Asignación; consumidores competidores.
- **Concepto aplicado:** evento frente a comando; Observer local (clase 3) frente a eventos entre procesos.
- **Verificación:** pruebas de publicación y suscripción con trazas.
- **No se hace todavía:** reentrega, deduplicación ni broker real.
- **Evidencia:** contratos de mensajes documentados.

### Clase 11 - Reentrega e idempotencia (aplica PR2 clase 10)

- **Problema:** guardar y publicar no es atómico; un mensaje puede llegar dos veces.
- **Se construye:** outbox; consumidor idempotente por `eventId`; cola de mensajes fallidos; orden por solicitud; header `Idempotency-Key` en el alta por HTTP; adaptador de eventos por SSE para clientes.
- **Coordinación:** el front conecta la cola offline y el SSE reales en su clase 12.
- **Escenario guía:** `SolicitudVencida` llega dos veces y la solicitud se escala una sola vez.
- **Verificación:** duplicado produce un único efecto; mensaje inválido va a la cola de fallidos.
- **No se hace todavía:** ensayos de rendimiento ni broker externo.
- **Evidencia:** secuencia del outbox y pruebas de confirmación, rechazo y deduplicación.

### Clase 12 - Resiliencia (aplica PR2 clase 11)

- **Problema:** el proveedor de notificaciones falla de forma transitoria o definitiva.
- **Se construye:** Circuit Breaker, Retry acotado con backoff y Bulkhead como decoradores de `Notificador` (retoma la clase 2).
- **Verificación:** dobles que devuelven error transitorio, definitivo y de negocio; reloj controlado; invariantes conservadas.
- **No se hace todavía:** medición de latencia (corresponde a TP2).
- **Evidencia:** tabla error, decisión y efecto.

### Clase 13 - Revisión asistida por IA (aplica PR2 clase 12)

- **Actividad:** revisión integradora del repositorio con un asistente: preparar contexto suficiente, comparar alternativas, buscar falsos positivos y sobrediseño.
- **Verificación:** dependency-cruiser, análisis estático, diferencias y regresión.
- **No se hace todavía:** cambios grandes. Solo se aceptan sugerencias verificadas.
- **Evidencia:** registro de sugerencias aceptadas y rechazadas con su fundamento.

### Clase 14 - Componente de IA detrás de un puerto (aplica PR2 clase 13)

- **Problema:** la clasificación por reglas no cubre textos libres.
- **Se construye:** puerto `Clasificador` con tres adaptadores: reglas (por defecto), doble determinístico con salidas fijas y proveedor de LLM real (solo demostración). Salida validada con Zod; ante fallo o Circuit Breaker abierto, alternativa por reglas.
- **Demostración:** un cliente MCP externo conectado al servidor, para distinguir flujo predeterminado, componente de IA y agente.
- **No se hace todavía (ni se hará):** agentes, orquestadores ni RAG.
- **Evidencia:** esquema de responsabilidades y fronteras.

### Clase 15 - Integración (aplica PR2 clase 14, reserva)

- Compensa clases perdidas.
- Si está disponible: integración completa con el front, prueba de punta a punta del flujo crear, asignar, notificar y vencer.
- Opcional: empaquetado con `bun build --compile` o compose local con adaptadores distintos.

### Clase 16 - Entrega final (aplica PR2 clase 15, reserva)

- Demostración del sistema y recorrido por las etiquetas `taller-01` a `taller-15`.
- Retrospectiva: qué decisión se tomó en cada clase, qué se postergó y por qué.
- Reflexión sobre el uso de IA durante la cursada.

## Evidencias acumuladas

| Evidencia | Clases |
|---|---|
| Glosario y diagramas versionados | 1, 4, 7, 10 |
| ADR con alternativa descartada | 3, 7, 8, 13 |
| Suites de contrato, arquitectura y MCP en verde | 5, 6, 8 |
| Pruebas de eventos y deduplicación | 10, 11 |
| Tabla error, decisión y efecto | 12 |
| Registro de uso de IA | 3, 9, 13, 14 |
