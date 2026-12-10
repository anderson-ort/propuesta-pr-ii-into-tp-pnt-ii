# Programación 2 (PR2) - Analista de Sistemas - ORT

Versión 20261104 v03

## Datos generales

- 72 hs cátedra, 16 semanas, clases de 4,5 hs
- 58,5 hs de desarrollo y práctica: 54 en 6 unidades + 4,5 de taller integrador (clase 8)
- 4,5 hs de examen mixto (clase 16)
- 9 hs de reserva e integración (clases 14 y 15)
- Modalidad: virtual sincrónico
- Recuperatorios y final: según calendario institucional, fuera de clase
- Balance: 18 hs conceptuales + 36 prácticas + 4,5 taller

## Hoja de ruta de clases

| Clase | Bloque / Unidad | Contenido temático | Hito / Foco práctico | Herramientas |
|---|---|---|---|---|
| 1 | Unidad 1 | Adapter, Decorator y Facade | Integrar y extender; diagnóstico inicial del caso. Autoevaluación U1 | UML / modelos / código |
| 2 | Unidad 2 | Strategy, Observer, antipatrones y refactorización | Criticar diseño y verificar mejora. Autoevaluación U2 | IA / diagramas / pruebas |
| 3 | Unidad 3 | Dominio, puertos y adaptadores | Delimitar núcleo y contratos. Hito grupal: modelo | UML / C4 / repositorio |
| 4 | Unidad 3 | Adaptadores y verificación de fronteras | Sustituir infraestructura. Autoevaluación U3 | Código / dobles / pruebas |
| 5 | Unidad 4 | Casos de uso y regla de dependencias | Organizar fronteras y revisar dirección | Modelado / análisis estático |
| 6 | Unidad 4 | Refactorización incremental del monolito | Comparar estrategias y preservar comportamiento | Versionado / IA / regresión |
| 7 | Unidad 4 | Evaluación y evolución arquitectónica | Verificar reglas y justificar decisiones. Autoevaluación U4 | Reglas / modelos / pruebas |
| 8 | Taller integrador | Crítica y refactorización del diseño acumulado | Devolución formativa; revisión del avance grupal | IA / diferencias / pruebas |
| 9 | Unidad 5 | Eventos, Pub/Sub y consumidores competidores | Definir contratos y topologías. Hito grupal: mensajes | Modelos / broker o simulador |
| 10 | Unidad 5 | Reentrega, idempotencia y rechazo | Verificar efectos de negocio. Autoevaluación U5 | Trazas / pruebas |
| 11 | Unidad 6 | Circuit Breaker, Retry y Bulkhead | Resolver errores conservando invariantes, sin medir latencia | Dobles / reloj controlado |
| 12 | Unidad 6 | Evaluación y evolución de diseños con IA | Comparar alternativas y verificar refactorización | IA / análisis / regresión |
| 13 | Unidad 6 | Panorama introductorio de aplicaciones con IA | Reconocer fronteras. Autoevaluación U6; revisión grupal final | Modelos / demostración provista |
| 14 | Reserva / integración | Compensación; si está disponible, revisión del caso | Devolución individual y grupal sobre evidencias | Material trabajado |
| 15 | Reserva / síntesis | Compensación; si está disponible, práctica integradora | Consolidar aprendizajes y preparar examen | Banco / modelos / pruebas |
| 16 | EXAMEN MIXTO | Único examen de cursada: opción múltiple y resolución práctica | Evaluación individual escrita y electrónica | Aula virtual / editor / modelado |

Notas:
- Clases 1 a 13: desarrollo y práctica (incluye taller de clase 8)
- Clases 14 y 15: reserva reubicable
- Hitos grupales: solo si la cátedra implementa el integrador

## Detalle por unidad

### Unidad 1 - Patrones para integrar y extender componentes (4,5 hs) - Clase 1
- Adapter, Decorator y Facade: 1,5 hs cada uno
- Adapter: traducir un contrato externo a la interfaz requerida
- Decorator: capacidades por composición, considerando el orden
- Facade: simplificar acceso a un subsistema sin concentrar reglas del dominio
- Reconocimiento inicial de God Object y Golden Hammer
- Práctica: adaptar un proveedor de notificaciones; componer validación y registro; contrastar con propuesta de IA
- Evidencia: contrato estable, fragmento ejecutable, elección fundamentada
- 1,5 hs conceptuales + 3 hs prácticas

### Unidad 2 - Políticas, notificaciones y mejora del diseño (4,5 hs) - Clase 2
- Strategy: 1,5 hs (políticas intercambiables)
- Observer: 1,5 hs (notificación local, suscripción y desuscripción)
- Antipatrones y refactorización: 1,5 hs (God Object, Big Ball of Mud, Golden Hammer, sobreingeniería)
- Diferencia entre antipatrones, olores de diseño y errores funcionales
- Estrategias de mejora: simplificar, redistribuir responsabilidades, extraer componentes, proteger variaciones con contratos
- Command: solo consulta contextual
- Práctica: ejercicio de refactorización; contrastar revisión con IA; comparar dos estrategias
- Evidencia: política sustituible, notificación correcta, diagnóstico confirmado, cambios pequeños con regresión
- 1,5 hs conceptuales + 3 hs prácticas

### Unidad 3 - Arquitectura hexagonal y aislamiento del dominio (9 hs) - Clases 3 y 4
- Clase 3 - Puertos y adaptadores (4,5 hs): núcleo de negocio, puertos de entrada/salida, adaptadores conductores y conducidos, propiedad del contrato, inversión del control, inyección por constructor, raíz de composición
- Clase 4 - Sustitución de infraestructura (4,5 hs): caso de uso ejecutable sin interfaz ni base real, adaptadores de memoria/persistencia/proveedor externo, pruebas de contrato con dobles provistos
- Práctica: extraer el núcleo del sistema de solicitudes, diseñar dos puertos, ejecutar el mismo caso con adaptadores alternativos
- Evidencia: mapa de dependencias, dos ejecuciones equivalentes; el dominio no importa bibliotecas de infraestructura
- 3 hs conceptuales + 6 hs prácticas

### Unidad 4 - Clean Architecture y evolución de un monolito modular (13,5 hs) - Clases 5, 6 y 7
- Clase 5 - Casos de uso y dependencias: entidades, interfaces de frontera, flujo de control vs dependencia de código, correspondencia con hexagonal, DTO, puertos de persistencia
- Clase 6 - Refactorización arquitectónica incremental: separar casos de uso, aislar proveedores, módulos por capacidad del negocio, Repository, coordinación transaccional, dependencias circulares
- Clase 7 - Evaluación y evolución: reglas ejecutables de dependencia, compatibilidad, registro de decisiones, IA para comparar diseños (confirmar con herramientas deterministas); monolito modular sin exigir microservicios
- Práctica: comparar dos estrategias, aplicar secuencia incremental, incorporar una regla de atención, cambiar persistencia
- Evidencia: repositorio con cambios trazables, diagrama de módulos, regla de dependencia, regresión conservada
- 4,5 hs conceptuales + 9 hs prácticas
- Resultados de la autoevaluación alimentan el taller integrador

### Taller integrador (4,5 hs) - Clase 8
- Crítica del diseño acumulado, revisión de antipatrones, refactorización justificada con IA
- Actividad formativa con devolución; no es un segundo examen

### Unidad 5 - Arquitectura orientada a eventos y procesamiento asíncrono (9 hs) - Clases 9 y 10
- Clase 9 - Contratos y topologías: evento vs mensaje de comando vs solicitud, Pub/Sub, Message Broker, Competing Consumers, versiones compatibles, correlación, Observer local vs eventos entre procesos
- Clase 10 - Procesamiento correcto: workers, concurrencia acotada, confirmación, reentrega, deduplicación, idempotencia, orden por entidad, cola de mensajes fallidos, consistencia eventual
- Práctica: productor, suscriptores y consumidores competidores en broker local o simulador; reentregar un mensaje y rechazar uno inválido con un único efecto de negocio
- Evidencia: contratos versionados, secuencias, pruebas de confirmación, rechazo y deduplicación
- 3 hs conceptuales + 6 hs prácticas
- Sin ensayos de rendimiento

### Unidad 6 - Resiliencia y fundamentos para la evolución del software con IA (13,5 hs) - Clases 11, 12 y 13
- Clase 11 - Resiliencia: errores transitorios, definitivos y de negocio; Circuit Breaker, Retry acotado con backoff, Bulkhead; reloj controlado; no se mide latencia (corresponde a TP2)
- Clase 12 - Evaluación y evolución asistidas por IA: contexto suficiente, falsos positivos, sobrediseño, inconsistencias código/modelo, verificación con análisis estático y regresión, trazabilidad de sugerencias aceptadas y rechazadas
- Clase 13 - Panorama de aplicaciones con IA: componente predictivo/generativo vs flujo predeterminado vs agente; responsabilidades y fronteras; RAG, Tool Calling y Orchestrator/Worker solo por su finalidad, sin implementar
- Práctica: resolver con dobles un rechazo transitorio o definitivo; mejorar un diseño con IA; analizar un esquema de aplicación con IA
- Evidencia: tabla error-decisión-efecto, diagnóstico contrastado, alternativa descartada, refactorización verificada, esquema de fronteras
- 4,5 hs conceptuales + 9 hs de práctica y demostración guiada

## Objetivos de aprendizaje (fundamentales)

1. Aplicar Adapter, Decorator, Facade, Strategy y Observer
2. Identificar antipatrones y olores de diseño; comparar estrategias de mejora
3. Evaluar diseños críticamente usando IA como generadora de hipótesis
4. Diseñar puertos, adaptadores y raíz de composición
5. Organizar entidades, casos de uso y fronteras según Clean Architecture
6. Refactorizar incrementalmente y documentar decisiones
7. Implementar comunicación por eventos (concurrencia acotada, confirmación, reentrega, idempotencia)
8. Diseñar respuestas ante errores de proveedores; reconocer límites de un componente de IA

## Priorización de patrones

- Núcleo de práctica: Adapter, Decorator, Facade, Strategy, Observer
- Apoyos: Repository, DTO, inyección de dependencias
- Consulta contextual (sin horas ni evaluación): Command, State, Proxy, Composite, Builder
- Catálogo GoF completo: solo referencia, sin memorización ni evaluación exhaustiva

## Prácticas formativas

- Caso evolutivo común: sistema de gestión de solicitudes (clasificación, persistencia, notificaciones)
- Evaluación y crítica de diseños con IA: diagnóstico propio primero; la IA aporta hipótesis a confirmar
- Ejercicio de refactorización: comparar al menos dos estrategias; evidencias de diseño inicial/final, alternativa descartada y verificación
- Laboratorios de arquitectura: puertos, adaptadores, casos de uso, reglas de dependencia
- Contratos y procesamiento seguro: doble de proveedor con errores; consumidor con duplicados e inválidos
- Integrador grupal (opcional, a discreción de la cátedra) - hitos orientativos:
  1. Diagnóstico y mejora inicial
  2. Puertos y adaptadores
  3. Casos de uso y refactorización
  4. Eventos e idempotencia
  5. Revisión final y reflexión sobre IA
- Cuestionarios autoevaluativos por unidad: formativos, sin nota, banco de preguntas con intentos múltiples
- Cuestionarios breves por clase: opcionales, pueden aportar nota de concepto

## Itinerarios asincrónicos (optativos, 90 a 150 min en total, elegir dos)

| Itinerario | Duración | Unidades |
|---|---|---|
| Detectives de patrones y antipatrones | 45-60 min | 1 y 2 |
| Dos caminos para mejorar un diseño | 60-75 min | 2 y 4 |
| ¿Cuándo conviene dividir un monolito? | 60-75 min | 3 y 4 |
| El mensaje que llegó dos veces | 45-60 min | 5 |
| Una IA convincente que propone un mal diseño | 45-60 min | 2, 4 y 6 |
| Cómo reconocer una aplicación con IA | 60-75 min | 6 |

## Evaluación y aprobación

- Examen mixto único (clase 16): individual, escrito y electrónico
  - Bloque teórico: opción múltiple (conceptos, diagramas, antipatrones, patrones, reglas arquitectónicas, mensajes, resiliencia)
  - Bloque práctico: modelos, crítica de diseño, refactorización, código/contratos/trazas
- Criterios: corrección, pertinencia, dirección de dependencias, contratos e invariantes, duplicados y errores, evidencia, claridad
- Asistencia mínima: 75% (a ratificar)
- Regularidad: aprobar examen o recuperatorio, mínimo 4 puntos (referencia, sujeto a normativa)
- Recuperatorios y final: escritos y electrónicos, fuera de las 72 hs
- Final obligatorio para todos los regulares; sin promoción directa
- IA: permitida en prácticas e integrador declarando su uso; no permitida en examen, recuperatorios ni final salvo autorización expresa
- Antifraude: evaluaciones individuales, variantes de consignas, posibles evidencias de proceso; sin reválida oral

## Herramientas

- Modelado: UML, C4, PlantUML, Mermaid, Structurizr DSL
- Análisis estático: SonarQube o equivalentes
- Verificación arquitectónica: ArchUnit (Java), ArchUnitNET (.NET) o equivalentes
- Broker local o simulador, dobles deterministas, control de versiones
- Sin servicios de nube ni cuentas pagas

## Bibliografía

- Obligatoria: guías de la cátedra; Cockburn, Hexagonal Architecture (2005); Fowler, Refactoring 2ª ed. (2018); Richards y Ford, Fundamentals of Software Architecture 2ª ed. (2025)
- Complementaria: Ford et al., Building Evolutionary Architectures; Khononov, Balancing Coupling in Software Design; Farley, Modern Software Engineering; GoF, Design Patterns; Martin, Clean Architecture; Hohpe y Woolf, Enterprise Integration Patterns; Sousa et al. (2020)

## Fuera de alcance de PR2

- POO, UML básico, Singleton, fábricas, MVC, pruebas unitarias iniciales: solo contexto previo
- No se construyen agentes, orquestadores, pipelines RAG ni reparación autónoma
- Medición de latencia, rendimiento e infraestructura: corresponde a TP2
- Futuras materias relacionadas: IADS3, IADS6, MC2
