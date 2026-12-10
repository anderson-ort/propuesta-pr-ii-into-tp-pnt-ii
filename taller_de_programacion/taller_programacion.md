# Mesa de Ayuda Institucional: proyecto integrador de Programación 2 con DDD, arquitectura hexagonal / Clean, servidor MCP y pruebas en TypeScript y Bun

## Propuesta

### Idea

Un sistema de gestión de solicitudes de soporte para un instituto (acceso al aula virtual, inscripciones, equipamiento de laboratorio). Recibe solicitudes, las clasifica, les asigna prioridad y área, controla vencimientos de SLA y notifica los cambios.

Es el "caso evolutivo común" que define la formalización de PR2 (v03): una base ejecutable con pruebas que acompaña toda la cursada y a la que cada clase le suma un incremento. La diferencia de esta propuesta es el enfoque: el modelo se construye con **Domain-Driven Design táctico** y se organiza con **arquitectura hexagonal y Clean Architecture**, en **TypeScript sobre Bun**, con un **servidor MCP** como una entrada más del sistema.

Variante para el trabajo integrador grupal (opcional, a discreción de la cátedra): **Pañol Multisede de Equipamiento**, con tres fuentes de inventario heterogéneas (Postgres heredado, SQLite, API de un proveedor). Reutiliza los mismos patrones y refuerza Adapter y la capa anticorrupción.

### Objetivos de aprendizaje

Al finalizar, el estudiante podrá:

1. Modelar un dominio con lenguaje ubicuo, agregados, objetos de valor, eventos de dominio y servicios de dominio, sin depender de infraestructura.
2. Aplicar Adapter, Decorator, Facade, Strategy y Observer ante necesidades concretas (objetivo 1 de la formalización).
3. Diagnosticar antipatrones y refactorizar de forma incremental conservando el comportamiento (objetivos 2 y 6).
4. Diseñar puertos, adaptadores y una raíz de composición que permitan sustituir infraestructura (objetivo 4).
5. Organizar casos de uso y fronteras según Clean Architecture y verificar la regla de dependencias con herramientas (objetivo 5).
6. Implementar eventos con confirmación, reentrega e idempotencia (objetivo 7).
7. Diseñar políticas ante errores de proveedores y ubicar un componente de IA detrás de un puerto con alternativa funcional (objetivo 8).
8. Exponer casos de uso por un servidor MCP sin saltear el dominio, y probarlo.
9. Evaluar críticamente un diseño con asistencia de IA, contrastando cada propuesta con evidencia (objetivo 3).

### Alcance y límites

| Dentro del alcance | Fuera del alcance (según la formalización) |
|---|---|
| DDD táctico como enfoque transversal, sin evaluación autónoma | DDD estratégico formal (context mapping avanzado) y sagas complejas |
| Servidor MCP como adaptador conductor | Construir agentes, orquestadores, RAG o herramientas agénticas |
| Componente de IA detrás de un puerto, con doble determinístico | Medir latencia o rendimiento, ajuste de infraestructura (corresponde a TP2) |
| Broker local o simulador, dobles deterministas | Servicios de nube o cuentas pagas |
| Prácticas con IA declaradas y verificadas | IA externa durante examen, recuperatorios y final |
| Contenerización como hilo transversal opcional (compose local) | Despliegue en nube |

### Relación con otras materias

- Parte de P1, TP1/THP y PNT1: POO, UML básico, pruebas unitarias, control de versiones y MVC se usan solo como contexto previo.
- La parte de front (PWA) se desarrolla en el taller de Programación en Nuevas Tecnologías sobre este mismo backend, mediante un paquete de contratos compartido.
- IADS3, IADS6 y MC2 retoman los componentes de IA sin que PR2 anticipe su implementación.

### Decisiones pendientes

- **DDD en la formalización:** la v03 no lo nombra. Hay dos opciones: mantenerlo como enfoque transversal sin horas ni evaluación propias (opción adoptada en este documento) o incorporarlo formalmente en la sección 5, lo que exige recortar horas de otra unidad.
- **Estructura de grupos** y peso del integrador en la nota de concepto.
- **Compatibilidad del SDK de MCP** con la revisión 2026-07-28 de la especificación (ver Bibliografía) antes de preparar las guías.

## Contenido

### 1. Lenguaje ubicuo

El glosario se construye en la clase 1 y se mantiene en `docs/glosario.md`. Cada término debe aparecer con el mismo nombre en el código.

| Término | Significado |
|---|---|
| Solicitud | Pedido de soporte registrado por un solicitante |
| Solicitante | Persona que registra la solicitud (alumno, docente, personal) |
| Área | Equipo responsable de resolver (Sistemas, Bedelía, Laboratorio) |
| Categoría | Tipo de solicitud (acceso, inscripción, equipamiento, otro) |
| Prioridad | Urgencia: baja, media, alta, crítica |
| SLA | Plazo máximo de atención según prioridad |
| Vencimiento | Instante límite derivado del SLA |
| Escalamiento | Aumento de prioridad o derivación a otra área por vencimiento |

### 2. Contextos delimitados

Los módulos del repositorio reflejan los contextos, con contratos públicos mínimos.

| Contexto | Rol | Responsabilidad |
|---|---|---|
| Solicitudes | Núcleo | Ciclo de vida, invariantes y vencimientos |
| Asignación | Soporte | Elegir el área responsable (políticas intercambiables) |
| Notificaciones | Genérico | Avisar a las personas por distintos canales |

Los contextos se comunican por eventos de integración versionados, nunca importando el modelo interno del otro.

### 3. Modelo táctico

**Agregado `Solicitud`** (raíz). Protege sus invariantes y emite eventos de dominio.

Estados y transiciones permitidas:

| Desde | Hacia |
|---|---|
| Abierta | Asignada, Cerrada |
| Asignada | EnCurso, Abierta (reasignación) |
| EnCurso | Resuelta |
| Resuelta | Cerrada, EnCurso (reapertura dentro de un plazo) |
| Cerrada | (final: no se reabre; se crea una nueva solicitud vinculada) |

Invariantes del agregado:

1. No se asigna ni se resuelve una solicitud cerrada.
2. No se resuelve sin área asignada.
3. Un vencimiento escala la solicitud a lo sumo una vez.
4. El vencimiento se deriva de la prioridad mediante el SLA y no se edita a mano.

**Objetos de valor:** `SolicitudId`, `Prioridad`, `Categoria`, `PlazoSLA`, `Instante`, `Email`.

**Eventos de dominio:** `SolicitudCreada`, `SolicitudClasificada`, `SolicitudAsignada`, `SolicitudResuelta`, `SolicitudVencida`.

**Servicios de dominio / políticas (Strategy):** `PoliticaDePrioridad` (por reglas, por SLA), `PoliticaDeAsignacion` (por categoría, por carga).

**Errores de dominio tipados:** `TransicionInvalida`, `SolicitudCerrada`, `AreaRequerida`. Cada uno con un código estable que los adaptadores traducen a su protocolo.

Boceto ilustrativo del agregado:

```ts
// modules/solicitudes/domain/solicitud.ts  (sin imports de infraestructura)
export class Solicitud {
  private constructor(
    readonly id: SolicitudId,
    private estado: EstadoSolicitud,
    private area: AreaId | null,
    private vencimiento: Instante,
    private readonly eventos: EventoDeDominio[] = [],
  ) {}

  static crear(datos: DatosDeAlta, reloj: Reloj): Solicitud { /* ... */ }

  asignar(area: AreaId): void {
    if (this.estado !== "Abierta") throw new TransicionInvalida(this.estado, "Asignada");
    this.area = area;
    this.estado = "Asignada";
    this.eventos.push(solicitudAsignada(this.id, area));
  }

  resolver(): void {
    if (this.area === null) throw new AreaRequerida(this.id);
    /* ... */
  }

  extraerEventos(): EventoDeDominio[] { /* vacía y devuelve */ }
}
```

### 4. Arquitectura

Hexagonal y Clean se presentan como dos vocabularios de la misma regla: las dependencias del código apuntan hacia el dominio.

```mermaid
flowchart TB
  subgraph Entradas["Adaptadores conductores"]
    HTTP[HTTP + SSE]
    MCP[Servidor MCP]
    CLI[CLI]
  end
  subgraph App["Aplicación"]
    UC[Casos de uso y puertos]
  end
  subgraph Dom["Dominio"]
    D[Agregados, objetos de valor, eventos, políticas]
  end
  subgraph Sal["Adaptadores conducidos"]
    REPO[Repositorios: memoria, SQLite, Postgres]
    BR[Broker de eventos]
    NOT[Notificador]
    CLA[Clasificador]
  end
  HTTP --> UC
  MCP --> UC
  CLI --> UC
  UC --> D
  REPO -. implementa puerto .-> UC
  BR -. implementa puerto .-> UC
  NOT -. implementa puerto .-> UC
  CLA -. implementa puerto .-> UC
```

**Puertos de salida:** `SolicitudRepository`, `Notificador`, `Clasificador`, `Reloj`, `PublicadorDeEventos`, `GeneradorDeId`.

**Reglas de dependencia (verificadas automáticamente):**

- `domain` no importa nada de `application` ni de `infrastructure`.
- `application` solo importa `domain`.
- Un módulo no importa los archivos internos de otro; solo su `index.ts` público.
- Sin dependencias circulares entre módulos.

**Raíz de composición** (`composition-root.ts`): único lugar que conoce las implementaciones concretas. Selecciona adaptadores según variables de entorno (por ejemplo `REPO=memory|sqlite|postgres`).

### 5. Estructura del repositorio

```
helpdesk/
  apps/
    api/
      src/
        modules/
          solicitudes/{domain,application,infrastructure}/
          asignacion/{domain,application,infrastructure}/
          notificaciones/{domain,application,infrastructure}/
        shared/{resilience,messaging,clock}/
        entrypoints/{http,cli,mcp}/
        composition-root.ts
      tests/{unit,use-cases,contract,architecture,mcp,events}/
  packages/
    contracts/            # esquemas Zod: DTOs, errores, eventos versionados
  docs/
    glosario.md
    decisiones/           # registros de decisión (ADR), uno por archivo
    diagramas/            # Mermaid / PlantUML / C4 versionados
  .dependency-cruiser.cjs
  bunfig.toml
```

`packages/contracts` es el único código compartido con el front del taller de Nuevas Tecnologías (workspaces de Bun).

### 6. Servidor MCP

El servidor MCP es un **adaptador conductor**: sus tools invocan casos de uso y nunca tocan repositorios ni SQL.

| Tool | Caso de uso | Tipo |
|---|---|---|
| `crear_solicitud` | `CrearSolicitud` | Escritura |
| `consultar_solicitud` | `ConsultarSolicitud` | Solo lectura |
| `listar_solicitudes` | `ListarSolicitudes` | Solo lectura |
| `asignar_solicitud` | `AsignarSolicitud` | Escritura |
| `listar_vencidas` | `ListarVencidas` | Solo lectura |

Criterios de diseño:

- **Tools finas:** validan entrada con los mismos esquemas Zod de `contracts` y delegan.
- **Annotations** de lectura/escritura en cada tool, para que el cliente pueda pedir confirmación humana en las que modifican datos.
- **Errores de dominio traducidos** a respuestas de error de la tool, con el código estable y un mensaje legible, sin filtrar trazas internas.
- **Contraste didáctico (clase 7):** se muestra una versión ingenua con una tool que ejecuta SQL libre y se discute qué invariantes rompe (por ejemplo, resolver una solicitud sin área).
- **Transportes:** stdio para uso local y Streamable HTTP para clientes remotos o navegadores.

Notas sobre la especificación vigente (verificar contra el SDK elegido): la revisión 2026-07-28 elimina las sesiones a nivel de protocolo y el endpoint GET de Streamable HTTP, exige el header `MCP-Protocol-Version` en cada POST e incorpora `server/discover`. Los servidores deben validar el header `Origin` y, si corren en local, enlazarse solo a localhost.

### 7. Estrategia de pruebas

Todo corre con `bun test`, sin servicios externos obligatorios.

| Nivel | Qué verifica | Ejemplo |
|---|---|---|
| Unitarias de dominio | Invariantes y transiciones, sin dobles ni E/S | No se resuelve sin área |
| Casos de uso | Orquestación con adaptadores en memoria | `AsignarSolicitud` publica el evento |
| Contrato de puertos | La misma suite contra cada adaptador | `SolicitudRepository` en memoria y SQLite |
| Arquitectura | Reglas de dependencia ejecutables | `domain` no importa `infrastructure` |
| MCP | Cliente de prueba contra el servidor | `crear_solicitud` rechaza entrada inválida |
| Eventos | Trazas y secuencias | Duplicado produce un único efecto |
| Resiliencia | Dobles que fallan y reloj controlado | Circuit Breaker abre y cierra |
| Regresión | Tests de caracterización de la base legacy | El refactor conserva el comportamiento |

Patrón central: **una función que define la suite de contrato y se ejecuta por adaptador**, de modo que sustituir infraestructura se demuestra con las mismas pruebas.

```ts
// tests/contract/solicitud-repository.contract.ts
export function contratoSolicitudRepository(
  nombre: string,
  crear: () => Promise<SolicitudRepository>,
) {
  describe(`SolicitudRepository (${nombre})`, () => {
    test("guarda y recupera una solicitud", async () => { /* ... */ });
    test("no pierde eventos pendientes al guardar", async () => { /* ... */ });
  });
}
```

Reglas de la cátedra para las pruebas:

- El **reloj es inyectado**; ninguna prueba depende de la hora real.
- Las pruebas de IA usan **salidas fijas**; nunca un servicio activo.
- No se mide latencia ni rendimiento.

### 8. Herramientas

| Necesidad | Herramienta sugerida |
|---|---|
| Runtime, gestor de paquetes y pruebas | Bun (`bun test`) |
| Persistencia local y relacional | `bun:sqlite`, `Bun.sql` (Postgres) |
| Contratos y validación | Zod |
| Servidor MCP | SDK oficial de TypeScript de MCP |
| Reglas de dependencia | dependency-cruiser (equivalente en el ecosistema JS a ArchUnit) |
| Análisis estático | ESLint, TypeScript en modo estricto, SonarQube o equivalente |
| Modelos | Mermaid, PlantUML o Structurizr DSL; vistas C4 |
| Broker | Simulador en memoria; opcionalmente Redis o NATS locales |
| Empaquetado (opcional) | `bun build --compile`, Docker Compose |

Las herramientas son ejemplos; la cátedra decide según disponibilidad. No se requieren cuentas pagas.

### 9. Base de partida degradada

La rama `base-legacy` entrega un `SolicitudService` con:

- validación, clasificación con `if/else` encadenados, SQL embebido, armado y envío de correos en la misma clase (God Object);
- reglas de prioridad duplicadas entre el alta y la reclasificación;
- dependencia directa de un SDK de correo con contrato incompatible;
- **tests de caracterización que pasan**, para refactorizar con red.

La cátedra mantiene además una rama de **solución de referencia** por hito (no visible para los estudiantes).

## Flujo

### Ritmo de cada clase

1. Diagnóstico o planteo del problema con el código actual.
2. Concepto breve y decisión de diseño (con alternativa descartada).
3. Práctica incremental en commits pequeños.
4. Verificación: `bun test` y reglas de arquitectura en verde.
5. Registro de una decisión (ADR de media página) y declaración del uso de IA.

Convención de repositorio: una etiqueta por clase del taller (`taller-01` ... `taller-16`; el front usa `pnt-01` ... `pnt-16`) para poder comparar estados y volver atrás.

### Clase a clase

PR2 va siempre una clase adelante: la clase N del taller solo aplica conceptos que PR2 ya dio hasta la clase N-1. La clase 1 del taller trabaja con conocimientos previos. El detalle por clase, con lo que se posterga en cada una, está en `clase_hoja_de_ruta.md`.

| Clase taller | Aplica PR2 clase | Foco | Hito del proyecto |
|---|---|---|---|
| 1 | (previo) | Base legacy y caracterización | Base funcionando y glosario inicial |
| 2 | 1 (U1) | Adapter, Decorator, Facade | Notificador adaptado y decorado |
| 3 | 2 (U2) | Strategy, Observer, antipatrones | Políticas intercambiables y refactor inicial |
| 4 | 3 (U3) | Dominio, puertos y adaptadores | Núcleo extraído y modelo del dominio |
| 5 | 4 (U3) | Sustituir infraestructura | Dos adaptadores equivalentes |
| 6 | 5 (U4) | Casos de uso y regla de dependencias | Casos de uso y entrada HTTP |
| 7 | 6 (U4) | Refactorización incremental del monolito | Módulos por contexto |
| 8 | 7 (U4) | Evaluación y evolución | Reglas completas y servidor MCP (Postgres opcional) |
| 9 | 8 (Taller) | Crítica y refactorización | Consolidación y devolución formativa |
| 10 | 9 (U5) | Eventos, Pub/Sub, consumidores competidores | Contratos y broker simulado |
| 11 | 10 (U5) | Reentrega, idempotencia y rechazo | Outbox, consumidor idempotente y SSE |
| 12 | 11 (U6) | Circuit Breaker, Retry, Bulkhead | Resiliencia en el notificador |
| 13 | 12 (U6) | Evaluación de diseños con IA | Revisión asistida y verificada |
| 14 | 13 (U6) | Panorama de aplicaciones con IA | Clasificador con IA detrás de un puerto |
| 15 | 14 (Reserva) | Integración | Compensación e integración con el front |
| 16 | 15 (Reserva) | Síntesis | Entrega final y retrospectiva |

Las secciones siguientes describen el contenido de cada clase de PR2. Con el desfase, el taller aplica cada sección en la clase siguiente.

#### Clase 1. Integrar y extender (U1)

- **Se construye:** el SDK falso de correo se adapta a la interfaz `Notificador` (Adapter); se componen validación y registro (Decorator) y se discute el orden; `ServicioDeNotificaciones` simplifica el acceso al subsistema (Facade).
- **DDD:** se arma el glosario inicial buscando términos del dominio en el código legacy.
- **Pruebas:** tests de caracterización provistos; un test que demuestra que el orden de los decoradores cambia el resultado.
- **Evidencia:** contrato estable, fragmento ejecutable y elección fundamentada. Autoevaluación de U1.

#### Clase 2. Políticas, notificaciones y mejora (U2)

- **Se construye:** `PoliticaDePrioridad` como Strategy (reglas y SLA); un Observer local para cambios de estado, con suscripción y desuscripción.
- **Antipatrones:** diagnóstico propio del God Object y la duplicación, contrastado con una revisión de IA tratada como hipótesis; comparación de dos estrategias de mejora.
- **Pruebas:** una prueba por estrategia y regresión después de cada cambio pequeño.
- **Evidencia:** diagnóstico confirmado, alternativa descartada y resultados de verificación. Autoevaluación de U2.

#### Clase 3. Dominio, puertos y adaptadores (U3)

- **Se construye:** extracción del agregado `Solicitud`, los objetos de valor y las invariantes; puertos `SolicitudRepository` y `Notificador`; errores de dominio tipados.
- **DDD:** modelado con lenguaje ubicuo; se decide qué es entidad, objeto de valor y agregado y por qué.
- **Pruebas:** unitarias de dominio puras, sin dobles.
- **Hito grupal (si se implementa):** modelo del dominio y vista de contenedores C4.

#### Clase 4. Sustituir infraestructura (U3)

- **Se construye:** adaptadores de memoria y `bun:sqlite`; raíz de composición con selección por entorno.
- **Pruebas:** la suite de contrato del repositorio corre contra ambos adaptadores; primera regla de dependency-cruiser (`domain` no importa infraestructura).
- **Hilo opcional:** Dockerfile y compose local para el adaptador relacional.
- **Evidencia:** mapa de dependencias y dos ejecuciones equivalentes. Autoevaluación de U3.

#### Clase 5. Casos de uso y regla de dependencias (U4)

- **Se construye:** `CrearSolicitud`, `ClasificarSolicitud`, `AsignarSolicitud`, `CambiarEstado` y `ConsultarSolicitud`; DTOs en `contracts`; entrada HTTP mínima con `Bun.serve` como adaptador conductor.
- **Concepto:** correspondencia entre puertos y adaptadores (hexagonal) y entidades, casos de uso y fronteras (Clean), sin superponer capas innecesarias.
- **Pruebas:** casos de uso con adaptadores en memoria; chequeo de arquitectura en CI.

#### Clase 6. Refactorización incremental del monolito (U4)

- **Se construye:** módulos `solicitudes`, `asignacion` y `notificaciones` con `index.ts` público; Repository y coordinación transaccional simple donde el caso lo exige.
- **Decisión:** comparar dos estrategias (extraer primero por módulo o por capa), documentar la elegida y la descartada.
- **Pruebas:** regresión existente más casos adicionales; regla de ciclos.

#### Clase 7. Evaluación y evolución arquitectónica (U4)

- **Se construye:** servidor MCP (stdio) con las tools finas de la tabla; traducción de errores; annotations; un caso de uso nuevo (`ListarVencidas`) y el cambio de persistencia a Postgres.
- **Contraste:** la tool ingenua con SQL libre y los invariantes que rompe.
- **Pruebas:** cliente de prueba MCP; reglas de dependencia completas en CI; análisis de impacto del cambio de adaptador.
- **Evidencia:** repositorio con cambios trazables, diagrama de módulos y regresión conservada. Autoevaluación de U4.

#### Clase 8. Taller integrador de crítica y refactorización

- **Actividad:** comparar el diseño inicial con el actual, detectar antipatrones remanentes (por ejemplo, un modelo anémico o abstracciones sin uso) y fundamentar una mejora.
- **IA:** contrastar alternativas y detectar inconsistencias entre diagramas y código; cada sugerencia se confirma con tests y reglas.
- **Naturaleza:** actividad formativa con devolución, no un segundo examen.

#### Clase 9. Eventos y topologías (U5)

- **Se construye:** eventos de dominio y eventos de integración versionados (`SolicitudCreada.v1`) en `contracts`; puerto `PublicadorDeEventos` con broker simulado; suscriptores de Notificaciones y Asignación; consumidores competidores.
- **Concepto:** evento, mensaje de comando y solicitud; Observer local frente a eventos entre procesos.
- **Hito grupal (si se implementa):** contratos de mensajes documentados.

#### Clase 10. Reentrega, idempotencia y rechazo (U5)

- **Se construye:** outbox para el problema de guardar y publicar; consumidor idempotente por `eventId`; cola de mensajes fallidos; orden por solicitud; adaptador de eventos hacia clientes por SSE (lo consume la PWA del taller de Nuevas Tecnologías).
- **Escenario guía:** `SolicitudVencida` llega dos veces y la solicitud se escala una sola vez.

```mermaid
sequenceDiagram
  participant UC as Caso de uso
  participant DB as Repositorio y outbox
  participant P as Publicador
  participant B as Broker
  participant C as Consumidor
  UC->>DB: guardar solicitud y evento (misma transacción)
  P->>DB: leer eventos pendientes
  P->>B: publicar SolicitudVencida.v1
  B->>C: entregar mensaje
  C->>C: registrar eventId (deduplicación)
  C-->>B: confirmar (ack)
  B->>C: reentrega del mismo mensaje
  C-->>B: confirmar sin efecto de negocio
```

- **Pruebas:** duplicado produce un único efecto; mensaje inválido va a la cola de fallidos; sin ensayos de rendimiento. Autoevaluación de U5.

#### Clase 11. Resiliencia (U6)

- **Se construye:** Circuit Breaker, Retry acotado con backoff y Bulkhead como **decoradores** de `Notificador` y `Clasificador` (retoma la Unidad 1).
- **Pruebas:** dobles que devuelven error transitorio, definitivo o de negocio; reloj controlado para los estados e intervalos; invariantes conservadas.
- **Evidencia:** tabla error, decisión y efecto. No se mide latencia.

#### Clase 12. Evaluación y evolución con IA (U6)

- **Actividad:** revisión integradora del repositorio con un asistente: preparar contexto y requisitos, comparar alternativas, buscar falsos positivos y sobrediseño.
- **Verificación:** dependency-cruiser, análisis estático, diferencias y regresión; registro de sugerencias aceptadas y rechazadas con su fundamento.

#### Clase 13. Panorama de aplicaciones con IA (U6)

- **Se construye:** puerto `Clasificador` con tres adaptadores: reglas (por defecto), doble determinístico con salidas fijas y proveedor de LLM real (solo demostración). La salida se valida con Zod y, si falla o el Circuit Breaker está abierto, se usa la alternativa por reglas.
- **Demostración:** conectar un cliente MCP externo al servidor para distinguir flujo predeterminado, componente de IA y agente, sin implementar agentes.
- **Evidencia:** esquema de responsabilidades y fronteras. Autoevaluación de U6 y revisión grupal final.

#### Clases 14 y 15 (reserva)

- Compensan clases perdidas; si están disponibles: devolución individual y grupal, práctica integradora y preparación del examen con el banco de preguntas.
- Opcional: empaquetado y ejecución multientorno del mismo sistema (compose con adaptadores distintos).

#### Clase 16

Examen mixto individual (opción múltiple y resolución aplicada). Sin asistencia externa de IA, salvo consigna expresa.

### Evidencias y evaluación

Las clases indicadas son clases del taller (con el desfase de una clase respecto de PR2).

| Evidencia | Se entrega en |
|---|---|
| Repositorio con commits pequeños y etiquetas | Toda la cursada |
| Glosario y diagramas versionados | Clases 1, 4, 7 y 10 |
| ADR por decisión relevante, con alternativa descartada | Clases 3, 7, 8 y 13 |
| Suites de contrato, de arquitectura y de MCP en verde | Clases 5, 6 y 8 |
| Pruebas de eventos y deduplicación | Clases 10 y 11 |
| Tabla error, decisión y efecto | Clase 12 |
| Registro de uso de IA (aceptado y rechazado) | Clases 3, 9, 13 y 14 |

- Las prácticas y el integrador son **formativos**; el criterio y la incidencia en la nota de concepto los comunica la cátedra antes de empezar.
- No sustituyen el examen mixto de la clase 16, los recuperatorios ni el final.
- Cada grupo documenta aportes individuales en el historial de commits y en los ADR.

## Bibliografía

### Obligatoria (según la formalización v03)

- Guías y materiales de la cátedra: patrones prioritarios, antipatrones, refactorización, hexagonal, Clean, eventos y resiliencia.
- Cockburn, A. *Hexagonal Architecture* (2005). https://alistair.cockburn.us/hexagonal-architecture
- Fowler, M. *Refactoring*, 2.ª ed. Addison-Wesley (2018). Catálogo: https://refactoring.com/catalog
- Richards, M. y Ford, N. *Fundamentals of Software Architecture*, 2.ª ed. O'Reilly (2025). Lecturas seleccionadas.

### Domain-Driven Design (propuesta de esta guía)

- Evans, E. *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley (2003).
- Vernon, V. *Implementing Domain-Driven Design*. Addison-Wesley (2013).
- Khononov, V. *Learning Domain-Driven Design*. O'Reilly (2021).
- Wlaschin, S. *Domain Modeling Made Functional*. Pragmatic Bookshelf (2018). Útil para modelar con tipos en TypeScript.
- Percival, H. y Gregory, B. *Architecture Patterns with Python*. O'Reilly (2020). Misma arquitectura y mismos patrones, en otro lenguaje.

### Complementaria (formalización v03)

- Martin, R. C. *Clean Architecture*. Prentice Hall (2017).
- Ford, N.; Parsons, R.; Kua, P.; Sadalage, P. *Building Evolutionary Architectures*, 2.ª ed. O'Reilly (2022).
- Khononov, V. *Balancing Coupling in Software Design*. Addison-Wesley (2023).
- Farley, D. *Modern Software Engineering*. Addison-Wesley (2021).
- Gamma, E.; Helm, R.; Johnson, R.; Vlissides, J. *Design Patterns*. Addison-Wesley (1994).
- Hohpe, G. y Woolf, B. *Enterprise Integration Patterns*. Addison-Wesley (2003). https://www.enterpriseintegrationpatterns.com
- Richardson, C. Patrón *Transactional outbox*. https://microservices.io/patterns/data/transactional-outbox.html

### Técnica y herramientas

- Especificación de MCP, transporte Streamable HTTP: https://modelcontextprotocol.io/specification/latest/basic/transports/streamable-http
- Registro de cambios de la especificación de MCP: https://modelcontextprotocol.io/specification/latest/changelog
- Bun, ejecutor de pruebas: https://bun.sh/docs/cli/test
- Bun, servidor fullstack: https://bun.sh/docs/bundler/fullstack
- Zod: https://zod.dev
- dependency-cruiser: https://github.com/sverweij/dependency-cruiser
- Modelo C4: https://c4model.com
- Mermaid: https://mermaid.js.org
