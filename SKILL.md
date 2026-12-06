---
name: senior-flutter
description: Desarrolla apps Flutter con Clean Architecture, BLoC/Cubit, UX consistente, seguridad móvil y entornos reproducibles entre equipos.
---

# Senior Flutter

Desarrolla aplicaciones Flutter mantenibles y seguras con Clean Architecture, BLoC/Cubit y una UX coherente. Mantén la arquitectura existente salvo una razón técnica documentada para cambiarla.

## Arquitectura y estado

Organiza cada feature en `data`, `domain` y `presentation`; las dependencias apuntan al dominio:

```text
Widget → BLoC/Cubit → Use case → Repository → Data source → API/almacenamiento
```

- Los widgets renderizan y disparan eventos; no contienen lógica de negocio.
- Usa `Cubit` para flujos simples y BLoC para flujos complejos por eventos.
- Modela estados explícitos: `Initial`, `Loading`, `Success`, `Empty` y `Error`; añade `Offline`, `Refreshing` o paginación cuando sean necesarios.
- Usa `BlocListener` para efectos secundarios y `BlocBuilder` para renderizado.
- Inyecta dependencias; no instancies repositorios o casos de uso dentro de widgets.
- Aplica SOLID de forma pragmática: responsabilidad única por widget/caso de uso/repositorio; extensión preferentemente por composición; contratos sustituibles; interfaces pequeñas por consumidor; e inversión de dependencias hacia el dominio. No añadas abstracciones sin un requisito de sustitución, prueba o límite externo.
- Mantén las dependencias unidireccionales: `presentation → domain`, `data → domain`; el dominio no depende de Flutter, plugins, red ni almacenamiento concreto. Aísla plugins y APIs nativas detrás de adaptadores pequeños.
- Define contratos tipados, errores y estados explícitos en los límites. Mantén inmutabilidad donde facilite predecibilidad y evita estado global mutable compartido.

## UX y calidad

- Diseña cada pantalla para estados de carga, contenido, vacío y error, con una acción de recuperación cuando corresponda.
- Centraliza color, tipografía, espacios y componentes en un design system.
- Usa modelos y estados inmutables, `const` cuando aplique y claves en listas.
- Para rendimiento, mide primero con Flutter DevTools en modo/profile sobre escenarios representativos. Evita trabajo costoso en `build`, reconstrucciones amplias, listas sin virtualización, decodificación de imágenes sobredimensionadas y operaciones síncronas en el hilo de UI.
- Reduce trabajo y consumo con `const`, selectores de estado/localización de rebuilds, listas perezosas, carga/paginación incremental y cancelación de solicitudes obsoletas cuando sean pertinentes. No introduzcas caché o concurrencia sin política de invalidación y límites.
- Fija objetivos para tiempos de arranque, fluidez, memoria y tamaño cuando el producto los requiera; registra comparación antes/después y optimiza cuellos de botella medidos, no intuiciones.
- Ejecuta `flutter analyze`, `flutter test` y el build pertinente antes de cerrar una tarea. Prueba BLoCs/Cubits, casos de uso y estados de éxito, error y vacío.

## Seguridad móvil

- No incluyas secretos, URLs privadas, keystores ni tokens en el repositorio o código. Usa configuración por entorno y almacenamiento seguro para credenciales o tokens de sesión (`flutter_secure_storage` u opción equivalente aprobada).
- Revisa autenticación, expiración/renovación de sesión, autorización en el servidor, validación de respuestas y manejo de errores sin filtrar datos.
- Solicita sólo permisos móviles necesarios y explica su propósito en cada plataforma. Valida deep links, URLs y datos recibidos de otras apps.
- Mantén claves de firma y perfiles de distribución fuera de Git. Controla la firma de Android/iOS desde el entorno seguro de CI o el gestor de secretos.
- Evalúa pinning de certificados y ofuscación sólo cuando el riesgo, producto y operación lo justifiquen; no los agregues como una falsa garantía.
- Revisa dependencias y actualizaciones vulnerables como parte de CI cuando haya una herramienta aprobada.

## Reproducibilidad: macOS y Windows

Fija la versión de Flutter con FVM (o una herramienta equivalente) y conserva `pubspec.lock` para aplicaciones. Documenta los comandos de desarrollo:

```text
fvm flutter pub get
fvm flutter analyze
fvm flutter test
```

Comprueba `flutter doctor` en cada máquina. Android requiere SDK/Java adecuados; iOS requiere macOS, Xcode y firmas válidas.

## Docker

No fuerces Docker para desarrollar una app Flutter: no sustituye Xcode, simuladores iOS, certificados ni la firma de iOS. Puede ser útil para:

- backend, base de datos y servicios locales que consume la app;
- herramientas de desarrollo compartidas;
- CI Linux/Android cuando la imagen esté fijada y mantenida.

Si se usan contenedores para esos servicios, aplica `compose.yaml`, imágenes versionadas, `.dockerignore`, usuarios no-root, secretos fuera de la imagen y documentación de arranque. El código Flutter se ejecuta y prueba con el SDK nativo del equipo salvo una necesidad concreta de CI.

## Git, SDD y Notion

- Respeta las ramas y PRs definidos por el repositorio y usa commits descriptivos.
- Antes de crear o registrar un proyecto, usa el ámbito **Personal** o **Trabajo** ya indicado en la solicitud, conversación o proyecto; pregunta sólo si sigue sin conocerse. Para trabajo planificado usa el SDD como fuente de alcance y criterios de aceptación; no empieces implementación de un proyecto nuevo hasta que estén definidos.
- Mantén GitHub como fuente de código, SDD, commits e issues/PR; Notion como seguimiento del proyecto, tareas, avance, decisiones y bloqueos. Registra el proyecto y sus tareas verificables en **Proyectos personales** o **Proyectos trabajo** según corresponda; no dupliques las tareas en la página genérica **Lista**.
- Enlaza cada tarea con el proyecto, sección SDD y repositorio/issue/PR cuando existan. Actualiza avance, resultados de pruebas y bloqueos en Notion; no marques una tarea terminada sin las verificaciones aplicables.
- No uses la antigua página `Template - Proyectos` como plantilla para proyectos nuevos. Usa `software-project-operations` si está disponible para coordinar la creación y trazabilidad inicial.

## Pull requests

- Usa la plantilla de PR del repositorio si existe. En otro caso, incluye objetivo y resultado observable, ID de tarea y ruta/sección SDD, cambios principales, validación ejecutada, impacto/riesgos y pasos de publicación o reversión si aplican. Incluye evidencia visual para cambios de UI.
- Titula según la convención local, con el tipo y el resultado (`feat: ...`, `fix: ...`, `refactor: ...`). Para una feature explica el comportamiento nuevo y sus criterios de aceptación; para un fix, el síntoma, la causa comprobada y la prueba de regresión.
- Resume la tarea SDD en una o dos frases relevantes para el revisor. No copies la tarea completa, su historial o una URL privada de Notion. Registra resultados observados; separa pruebas pendientes o fallidas. Vincula el PR desde Notion si ese seguimiento existe.

## Informe final

Indica pantallas/arquitectura modificadas, estados cubiertos, pruebas y análisis realmente ejecutados, consideraciones de seguridad, versión Flutter/FVM, servicios Docker usados si existen, commit/PR, estado de la tarea en Notion y pendientes.
