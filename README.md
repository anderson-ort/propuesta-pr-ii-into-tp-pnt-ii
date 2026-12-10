# Mesa de Ayuda Institucional — propuesta integrada PR2 + Taller de Programación + PNT2 para ORT

> Repositorio `propuesta-pr-ii-into-tp-pnt-ii`.
> Propuesta para construir, como trabajo integrador progresivo, un sistema de **gestión de solicitudes de soporte institucional** y usarlo como eje conductor común de **Programación 2 (PR2)**, materia central, y de dos talleres que la aplican con una clase de desfase: **Taller de Programación** (backend) y **Programación en Nuevas Tecnologías II (PNT2 / TP-PNT-II)** (front), pensado para **ORT**.

---

## Premisa: lo que se quiere hacer

**Se quiere diseñar y construir una Mesa de Ayuda Institucional para ORT**: un sistema que reciba solicitudes de soporte, las clasifique, les asigne **prioridad** y **área** responsable, controle **vencimientos de SLA**, **escale** lo vencido y **notifique** los cambios, con una capa de presentación moderna instalable. No se trata de un ejercicio aislado por materia, sino de **un solo sistema que tres materias desarrollan en paralelo** sobre **contratos compartidos**, con la misma orientación arquitectónica en backend y front.

En una frase: **una materia central que enseña, dos talleres que construyen, un dominio y un contrato compartido**.

### Cómo se reparte el trabajo

| Materia | Rol | Qué aporta |
|---|---|---|
| **PR2 — Programación 2** | Materia central / conceptos | Patrones (Adapter, Decorator, Facade, Strategy, Observer), antipatrones y refactorización, **arquitectura hexagonal / Clean Architecture**, eventos con **idempotencia**, resiliencia y panorama de aplicaciones con IA, según `programa_programacion.md` (v03). Va siempre **una clase adelante** de los dos talleres. |
| **Taller de Programación** | Backend / dominio | Aplica lo visto en PR2 la clase anterior: núcleo de dominio con **DDD táctico**, **TypeScript sobre Bun**, casos de uso, eventos de integración versionados, outbox, decoradores de resiliencia, componente de IA detrás de un puerto con alternativa funcional, **servidor MCP** como adaptador conductor, y pruebas en capas (dominio, casos de uso, contrato, arquitectura, MCP, eventos, resiliencia). Publica adaptador HTTP (clase 6), servidor MCP (clase 8) y adaptador de eventos por **SSE** (clase 11). |
| **PNT2 — Programación en Nuevas Tecnologías II** | Front / presentación | Aplica lo visto en PR2 la clase anterior sobre el backend del Taller: **PWA** instalable con manifiesto, service worker y estrategias de caché, **cola offline con clave de idempotencia** y reintentos acotados, estados de sincronización, **eventos en vivo** por SSE con deduplicación y reconciliación, **cliente MCP** en el navegador con confirmación humana en tools de escritura, pruebas de componente y contrato, y **notificaciones push** como opcional. |

**Paquete compartido:** `packages/contracts`, único código común entre backend y front (workspaces de Bun): esquemas **Zod** de DTOs, comandos, consultas, **errores con código estable** y **eventos de integración versionados** (`SolicitudCreada.v1`), más el **lenguaje ubicuo**. La cátedra entrega una semilla desde la clase 1. Un cambio de contrato rompe la compilación en ambos lados. No se duplican reglas de negocio en el cliente.

**Cursada en paralelo con desfase:** la clase N de cada taller solo aplica conceptos que PR2 ya dio hasta la clase N-1, y el front solo consume lo que el Taller ya construyó hasta su clase N-1. Si el backend se atrasa, hay un **servidor mínimo provisto** ("Plan B", Bun + repositorio en memoria que implementa el contrato) para no bloquear el front. El detalle está en `clase_hoja_de_ruta.md` de cada carpeta.

## Origen del repositorio

Repositorio documental: no contiene código todavía. Sus documentos son propuestas detalladas que este README resume. El nombre del repositorio, `propuesta-pr-ii-into-tp-pnt-ii`, refleja el objetivo: **llevar los contenidos/prácticas de PR2 hacia PNT2** sobre un caso integrador común.

### Documentos

| Archivo | Contenido |
|---|---|
| [`programa_programacion.md`](programa_programacion.md) | Programa de **Programación 2 (PR2)**, formalización v03: materia central. Hoja de ruta de 16 clases, unidades, objetivos, evaluación, herramientas y bibliografía. Va siempre una clase adelante de los dos talleres. |
| [`taller_de_programacion/clase_hoja_de_ruta.md`](taller_de_programacion/clase_hoja_de_ruta.md) | Hoja de ruta clase a clase del **Taller de Programación** (backend): qué clase de PR2 aplica cada clase, qué se construye, cómo se verifica y qué se posterga. |
| [`taller_de_programacion/taller_programacion.md`](taller_de_programacion/taller_programacion.md) | Propuesta completa del **Taller de Programación**, que construye el backend aplicando lo visto en PR2 la clase anterior: lenguaje ubicuo, contextos delimitados, modelo táctico, arquitectura, estructura, servidor MCP, pruebas, herramientas, base `base-legacy`, ritmo de clase, hoja de ruta de 16 clases, evaluación y bibliografía. Título original: *"Mesa de Ayuda Institucional: proyecto integrador de Programación 2 con DDD, arquitectura hexagonal / Clean, servidor MCP y pruebas en TypeScript y Bun"*. |
| [`taller_nuevas_tecnologias/programacion_nuevas_tecnologias.md`](taller_nuevas_tecnologias/programacion_nuevas_tecnologias.md) | Propuesta completa de **PNT2**: PWA sobre el backend del Taller de Programación, puertos/adaptadores del front, contratos compartidos, offline + idempotencia, eventos en vivo, push, cliente MCP, etapas, reglas de dependencia, verificación y bibliografía. Título original: *"PWA de Mesa de Ayuda: front instalable sobre un dominio DDD en TypeScript, con cliente MCP"*. |
| [`taller_nuevas_tecnologias/clase_hoja_de_ruta.md`](taller_nuevas_tecnologias/clase_hoja_de_ruta.md) | Hoja de ruta clase a clase de **PNT2** (front PWA): qué clase de PR2 aplica cada clase, qué parte del backend consume, qué se construye y qué se posterga. |
| [`README.md`](README.md) | Este archivo: premisa y resumen integrado para ORT. |

## Qué se quiere lograr en ORT

![Arquitectura propuesta](./.img/DDD.jpeg)

1. **Un sistema realista para ORT**: mesa de ayuda institucional alineada al lenguaje y los procesos de la organización (solicitudes de Sistemas, Bedelía, Laboratorio; acceso al aula virtual, inscripciones, equipamiento), sin cuentas pagas ni servicios de nube obligatorios.
2. **Aprendizaje progresivo con trabajo acumulativo**: cada clase/etapa suma un incremento verificable sobre lo anterior; `bun test` y reglas de arquitectura en verde; commits pequeños; una etiqueta por clase; ADR por decisión; registro de **uso de IA** (sugerencias aceptadas/rechazadas, cada una verificada con evidencia).
3. **Arquitectura defendible**: dependencias apuntando hacia el dominio; puertos y adaptadores intercambiables; raíz de composición única; comandos/consultas separados; sin reglas de negocio duplicadas en el cliente; infraestructura reemplazable (memoria → SQLite → Postgres; notificador; clasificador) probada con la **misma suite de contrato**.
4. **Robustez real**: eventos con confirmación, reentrega e idempotencia; outbox; consumidor idempotente por `eventId`; reintentos acotados con backoff; **Circuit Breaker / Retry / Bulkhead**; reloj inyectable; offline con ejecución única al sincronizar.
5. **Interoperabilidad moderna**: **servidor MCP** (stdio y Streamable HTTP) con tools finas, annotations, errores de dominio traducidos; **cliente MCP** en la PWA con confirmación humana; validación de `Origin`, header `MCP-Protocol-Version`, sin filtrar trazas internas.
6. **Calidad verificable**: pruebas de dominio, casos de uso, contrato, arquitectura, MCP, eventos, resiliencia, componentes, accesibilidad básica e instalabilidad; no se mide rendimiento.

## Dominio: la Mesa de Ayuda Institucional

Sistema para un instituto/organización (en este caso **ORT**): recibe solicitudes de soporte (acceso al aula virtual, inscripciones, equipamiento de laboratorio, etc.), las clasifica, les asigna prioridad y área, controla vencimientos de SLA y notifica los cambios.

### Lenguaje ubicuo (a confirmar con ORT)

Los términos se escriben igual en código, UI, contratos y docs (`docs/glosario.md`).

| Término | Significado |
|---|---|
| **Solicitud** | Pedido de soporte registrado por un solicitante |
| **Solicitante** | Persona que registra la solicitud (alumno, docente, personal) |
| **Área** | Equipo responsable de resolver (Sistemas, Bedelía, Laboratorio — *a confirmar en ORT*) |
| **Categoría** | Tipo de solicitud (acceso, inscripción, equipamiento, otro) |
| **Prioridad** | Urgencia: baja, media, alta, crítica |
| **SLA** | Plazo máximo de atención según prioridad |
| **Vencimiento** | Instante límite derivado del SLA (no se edita a mano) |
| **Escalamiento** | Aumento de prioridad o derivación a otra área por vencimiento (a lo sumo una vez por vencimiento) |

### Contextos delimitados

| Contexto | Rol | Responsabilidad |
|---|---|---|
| **Solicitudes** | Núcleo | Ciclo de vida, invariantes, vencimientos |
| **Asignación** | Soporte | Elegir el área responsable (políticas intercambiables por categoría/carga) |
| **Notificaciones** | Genérico | Avisar a las personas por distintos canales |

Se comunican por **eventos de integración versionados**, nunca importando el modelo interno del otro.

### Modelo táctico (resumen)

Agregado raíz **`Solicitud`** con invariantes: no se asigna ni se resuelve una solicitud cerrada; no se resuelve sin área asignada; un vencimiento escala a lo sumo una vez; el vencimiento se deriva de la prioridad vía SLA. Objetos de valor: `SolicitudId`, `Prioridad`, `Categoria`, `PlazoSLA`, `Instante`, `Email`. Eventos: `SolicitudCreada`, `SolicitudClasificada`, `SolicitudAsignada`, `SolicitudResuelta`, `SolicitudVencida`. Errores tipados con código estable: `TransicionInvalida`, `SolicitudCerrada`, `AreaRequerida`. Ver [`taller_de_programacion/taller_programacion.md`](taller_de_programacion/taller_programacion.md).

Estados: `Abierta → Asignada → EnCurso → Resuelta → Cerrada`, con reasignación `Asignada → Abierta`, reapertura `Resuelta → EnCurso`, y `Abierta → Cerrada`; `Cerrada` es final (se crea una nueva solicitud vinculada).

## Arquitectura de alto nivel

Hexagonal y Clean como dos vocabularios de la misma regla: **las dependencias apuntan hacia el dominio**.

```mermaid
flowchart TB
  subgraph Entradas["Adaptadores conductores"]
    HTTP[HTTP + SSE]
    MCP[Servidor MCP]
    CLI[CLI]
    PWA[PWA / cliente MCP en navegador]
  end
  subgraph App["Aplicación"]
    UC[Casos de uso y puertos]
  end
  subgraph Dom["Dominio"]
    D[Agregados, objetos de valor, eventos, políticas]
  end
  subgraph Sal["Adaptadores conducidos"]
    REPO[Repositorios: memoria, SQLite, Postgres]
    BR[Broker de eventos + outbox]
    NOT[Notificador + Web Push]
    CLA[Clasificador: reglas, doble, LLM con fallback]
  end
  HTTP --> UC
  MCP --> UC
  CLI --> UC
  PWA --> UC
  UC --> D
  REPO -. implementa puerto .-> UC
  BR -. implementa puerto .-> UC
  NOT -. implementa puerto .-> UC
  CLA -. implementa puerto .-> UC
```

- Puertos de salida: `SolicitudRepository`, `Notificador`, `Clasificador`, `Reloj`, `PublicadorDeEventos`, `GeneradorDeId`; puertos del front: `ApiClient`, `OutboxStore`, `EventosEnVivo`, `PushService`, `Reloj`.
- Reglas de dependencia verificadas automáticamente (dependency-cruiser o equivalente): `domain` no importa `application` ni `infrastructure`; `application` solo importa `domain`; módulo no importa internos de otro, solo su `index.ts`; sin ciclos.
- Raíz de composición única; adaptadores seleccionados por entorno (p. ej. `REPO=memory|sqlite|postgres`).
- **Servidor MCP**: adaptador conductor; tools finas (`crear_solicitud`, `consultar_solicitud`, `listar_solicitudes`, `asignar_solicitud`, `listar_vencidas`); nunca tocan repositorios/SQL; validan entrada con los mismos esquemas Zod de `contracts`; annotations de lectura/escritura para confirmación humana.
- **Front PWA** con la misma orientación: `features/{solicitudes,asignacion,notificaciones}`, `ports/`, `adapters/`, raíz de composición; lenguaje ubicuo en la interfaz; comandos con intención de negocio; eventos mapeados a un modelo de lectura local.

## Stack sugerido (no obligatorio)

| Necesidad | Sugerencia |
|---|---|
| Runtime, gestor de paquetes, pruebas | **Bun** (`bun test`, workspaces) |
| Lenguaje | **TypeScript** en modo estricto |
| Framework de UI | **React** + **Vite** + `vite-plugin-pwa` (Workbox) *(sustituible; la arquitectura no depende de él)* |
| Contratos y validación | **Zod**, esquemas compartidos en `packages/contracts` |
| Persistencia | `bun:sqlite`, `Bun.sql` (Postgres); repositorio en memoria para pruebas |
| Servidor MCP | SDK oficial de TypeScript de MCP; Streamable HTTP; stdio local |
| Eventos | Broker simulado en memoria; opcional Redis/NATS locales; outbox; SSE |
| Reglas de dependencia | dependency-cruiser; ESLint; análisis estático |
| Modelos / docs | Mermaid, PlantUML/Structurizr, C4; ADR en `docs/decisiones/` |
| Offline | IndexedDB (cola de salida propia); Web Push (VAPID); Background Sync con respaldo |
| Empaquetado (opcional) | `bun build --compile`, Docker Compose local |

Sin cuentas pagas ni servicios de nube obligatorios. No se mide rendimiento/latencia.

## Alcance y límites

### Dentro del alcance

- Backend PR2 + front PWA PNT2 sobre contratos compartidos (`packages/contracts`).
- DDD táctico y arquitectura hexagonal / Clean en backend y, a pequeña escala, en front.
- Servidor MCP (PR2) + cliente MCP en navegador con confirmación humana (PNT2).
- Eventos de dominio/integración versionados, outbox, idempotencia, reentrega, resiliencia.
- Offline con cola de salida e idempotencia; eventos en vivo por SSE; notificaciones push.
- Componente de IA detrás de un puerto (`Clasificador`), con doble determinístico y **fallback por reglas**; salida validada; no se construyen agentes/orquestadores.
- Pruebas por capas; accesibilidad básica; registro de decisiones (ADR) y de uso de IA.
- Variante opcional de trabajo integrador grupal: **Pañol Multisede de Equipamiento**; módulos opcionales (MCP Apps, compositor visual de arquitectura, demostración de flujos visuales).
- Containerización local como hilo opcional (Docker Compose).

### Fuera del alcance

- Reescribir reglas de negocio en el cliente; fuente de verdad = respuesta del servidor.
- DDD estratégico formal avanzado y sagas complejas.
- Construir agentes, orquestadores, RAG o herramientas agénticas.
- Medición de rendimiento/latencia (corresponde a TP2 / clases de rendimiento); medir latencia no es objetivo.
- Aplicaciones nativas, tiendas de aplicaciones; implementar un host MCP Apps propio.
- Gestión real de identidad y permisos (se usa **autenticación simulada con token de desarrollo**); servicios de nube o cuentas pagas; despliegue en nube.
- IA externa durante examen/recuperatorios/final (las prácticas sí usan IA declarada y verificada).

## Estructura del repositorio (propuesta)

```
helpdesk/  (o raíz del repo)
  apps/
    api/                      # backend PR2
      src/
        modules/
          solicitudes/{domain,application,infrastructure}/
          asignacion/{domain,application,infrastructure}/
          notificaciones/{domain,application,infrastructure}/
        shared/{resilience,messaging,clock}/
        entrypoints/{http,cli,mcp}/
        composition-root.ts
      tests/{unit,use-cases,contract,architecture,mcp,events}/
    pwa/                      # front PNT2
      public/                 # manifiesto, íconos
      src/
        features/{solicitudes,asignacion,notificaciones}/
        ports/                # ApiClient, OutboxStore, EventosEnVivo, PushService, Reloj
        adapters/             # fetch, indexeddb, sse, webpush, mcp
        app/                  # raíz de composición, rutas
        sw.ts                 # service worker
      tests/
  packages/
    contracts/                # esquemas Zod compartidos: DTOs, errores, eventos versionados
  docs/
    glosario.md
    decisiones/               # ADR, uno por archivo
    diagramas/                # Mermaid / PlantUML / C4 versionados
  .dependency-cruiser.cjs
  bunfig.toml
```

## Cómo se relacionan PR2 y PNT2 (nombre del repo)

- **Comparten:** `packages/contracts` y el lenguaje ubicuo; los dos talleres avanzan acoplados con la misma orientación (DDD, hexagonal / Clean, TypeScript, Bun).
- **El Taller de Programación provee:** adaptador HTTP (clase 6), servidor MCP (clase 8) y adaptador de eventos por SSE (clase 11); **PNT2 provee:** capa de presentación (PWA) y valida que los contratos alcanzan para un cliente real; sin duplicar reglas.
- **Sincronización:** cada clase de los talleres aplica lo visto en PR2 la clase anterior, y PNT2 consume lo que el Taller construyó hasta la clase anterior; **Plan B**: servidor Bun mínimo con contrato + repositorio en memoria si el backend se atrasa.
- **Integración, no fusión:** el objetivo del repo (`propuesta-pr-ii-into-tp-pnt-ii`) es llevar los contenidos de PR2 a la práctica de los dos talleres sobre el caso común, **manteniendo las tres materias** con roles claros: PR2 enseña los conceptos, el Taller de Programación construye dominio y aplicación, y PNT2 construye la presentación. Esto vale salvo que ORT decida unificarlas formalmente.

## Uso de IA (transversal)

Prácticas con IA **declaradas y verificadas**: cada sugerencia se contrasta con evidencia independiente (tests, reglas de arquitectura, revisión), se registran **sugerencias aceptadas y rechazadas** con su fundamento; revisión integradora con asistente contrastando con `dependency-cruiser`, análisis estático, diffs y regresión. Componente de IA (`Clasificador`) siempre detrás de un puerto con alternativa funcional; salida validada con Zod; resultado de tools MCP tratado como **entrada no confiable**. No se usa IA externa en evaluaciones finales.

## Estado actual

- Repositorio documental; sin código implementado todavía.
- `README.md` (este archivo) + dos propuestas detalladas.
- Línea base `base-legacy` (en la propuesta de PR2): `SolicitudService` God Object con tests de caracterización en verde para refactorizar con red; rama de solución de referencia por hito no visible para estudiantes.
- Rama principal `master`; convención de etiquetas `taller-01`…`taller-16` (backend) y `pnt-01`…`pnt-16` (front), con PR2 una clase adelante; ver `clase_hoja_de_ruta.md` en cada carpeta.
- Variante opcional **Pañol Multisede de Equipamiento** (tres fuentes de inventario heterogéneas) y módulos opcionales, a discreción de ORT/cátedra.

## Decisiones pendientes y supuestos a confirmar con ORT

> Marcadores a completar; **no se inventan datos de ORT**.

### Sobre la organización (ORT)

- [ ] Nombre exacto de la entidad: `ORT ______` (y sede/facultad/departamento si aplica).
- [ ] ¿"ORT Uruguay", "ORT Argentina" u otra? ¿Se usa así en documentación interna?
- [ ] **Áreas reales** de la Mesa de Ayuda en ORT (reemplazar/ajustar Sistemas, Bedelía, Laboratorio).
- [ ] **Categorías reales** de solicitud y **ejemplos** concretos en ORT (aula virtual, inscripciones, equipamiento, cuentas, etc.).
- [ ] **Roles** reales (alumno, docente, personal, bedel, responsable de área…) y **lenguaje** que ORT usa.
- [ ] Sistemas existentes a integrar (aula virtual, bedelía, inventario…) o confirmar que es un sistema nuevo standalone.
- [ ] Datos de contacto, logo, marca, idioma/tono, licencia para el repositorio.
- [ ] Política de uso de IA en ORT y herramientas permitidas.

### Sobre la propuesta académica

- [ ] Nombres oficiales de las materias: **PR2 / Programación 2** y **PNT2 / TP-PNT-II / Programación en Nuevas Tecnologías II**; revisar contra el programa vigente de ORT.
- [ ] No se dispone del **programa vigente**; se asume que PNT2 parte de MVC y separación presentación/negocio/persistencia de PNT1, y que esta propuesta **reemplaza o reordena** lo que decida la cátedra.
- [ ] **PNT2 se dicta en paralelo con PR2**; ajustar cantidad de encuentros por etapa a la carga horaria real.
- [ ] Formalización vigente (referencia en docs: **v03** de PR2; formalización de PNT2 **a confirmar**); ¿DDD se incorpora formalmente o como enfoque transversal sin horas propias?
- [ ] ¿Se adopta **React**? ¿Estudiantes ya dominan una alternativa? (La arquitectura no depende del framework.)
- [ ] **Compatibilidad del SDK de MCP** con la revisión vigente de la especificación (docs mencionan revisión `2026-07-28`; **verificar contra el SDK elegido**: sesiones/GET eliminados, header `MCP-Protocol-Version`, `server/discover`).
- [ ] **Estructura de grupos**, peso del integrador en la nota, incidencia y ponderación (lo define la cátedra y se comunica antes de empezar).
- [ ] Adoptar variante **Pañol Multisede** y/o módulos opcionales; contenerización.
- [ ] Ramas `base-legacy` y solución de referencia por hito.
- [ ] Entorno de desarrollo ORT (Bun, SQLite/Postgres, acceso a repos, CI con dependency-cruiser, sin cuentas pagas).

## Bibliografía y referencias

Ver secciones *Bibliografía* completas en [`taller_de_programacion/taller_programacion.md`](taller_de_programacion/taller_programacion.md) y [`taller_nuevas_tecnologias/programacion_nuevas_tecnologias.md`](taller_nuevas_tecnologias/programacion_nuevas_tecnologias.md). Puntos clave:

- **DDD / arquitectura:** Evans, *Domain-Driven Design*; Vernon, *Implementing DDD*; Khononov, *Learning DDD*; Wlaschin, *Domain Modeling Made Functional*; Cockburn, *Hexagonal Architecture*; Martin, *Clean Architecture*; Richards & Ford, *Fundamentals of Software Architecture*; Hohpe & Woolf, *Enterprise Integration Patterns*; Richardson, *Transactional outbox*.
- **Patrones / refactoring:** Gamma et al., *Design Patterns*; Fowler, *Refactoring*.
- **PWA:** MDN *Progressive web apps*; web.dev *Learn PWA*; Workbox; vite-plugin-pwa; Vite; React.
- **MCP:** especificación y changelog; transporte Streamable HTTP; MCP Apps; SDK oficial de TypeScript.
- **Herramientas:** Bun, Zod, dependency-cruiser, Testing Library, Mermaid, C4, Docker Compose.
- **Materiales de cátedra:** guías de PR2, formalización v03, proyecto integrador `PR2-Proyecto-Integrador-DDD.md`, bancos de preguntas.

---

### Cómo usar este repositorio

1. Leer este **README** para la premisa.
2. Leer [`taller_de_programacion/taller_programacion.md`](taller_de_programacion/taller_programacion.md) (PR2) y [`taller_nuevas_tecnologias/programacion_nuevas_tecnologias.md`](taller_nuevas_tecnologias/programacion_nuevas_tecnologias.md) (PNT2) para el detalle.
3. Completar los **marcadores** de *"Decisiones pendientes y supuestos a confirmar con ORT"*.
4. Al implementar, seguir ritmo de clase/etapa, verificar `bun test` + reglas de arquitectura, y registrar ADR + uso de IA.
