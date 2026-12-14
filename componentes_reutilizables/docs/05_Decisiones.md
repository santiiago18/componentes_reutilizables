# 05 — Decisiones

## Registro de decisiones

Cada fila corresponde a una decisión, no a una tarea de implementación. Las tareas conservan sus identificadores T en `06_Tareas.md`. Los datos no registrados quedan pendientes de completar con Alejandro. Alejandro es el responsable de las decisiones actuales y de las nuevas entradas.

### Decisiones iniciales — D01 a D09

| ID | Problema | Alternativas y consecuencias | Opción seleccionada y justificada | Impacto en RFTP | Estado | Responsable | Fecha |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D01 | Organizar los diseños de la ventana y del componente. | No registradas. | **A:** dos archivos `.ui` independientes. Justificación original pendiente de registrar. | R10; T02, T04; P12. | Confirmada; implementación pendiente. | Alejandro | No registrada. |
| D02 | Convertir los diseños de Designer en clases utilizables. | No registradas. | **A:** conversión con `pyside6-uic`. Justificación original pendiente de registrar. | R10; T05; P12. | Confirmada; implementación pendiente. | Alejandro | No registrada. |
| D03 | Separar datos, lógica y representación. | No registradas. | **C:** MVVM simplificado, con sincronización explícita desde la vista, sin binding automático ni capas avanzadas. | R09; T01, T07, T11–T13; P13. | Confirmada; implementación de capas pendiente. | Alejandro | No registrada. |
| D04 | Organizar un catálogo vertical desplazable. | No registradas. | **B:** `QVBoxLayout` dentro del contenido de `QScrollArea`, para distribuir los componentes y acceder a todos. | R04, R07; F05; T03, T15; P09–P11. | Confirmada; implementación pendiente. | Alejandro | No registrada. |
| D05 | Dirigir el desarrollo y comprobar la comprensión del alumno. | No registradas. | **C:** desarrollo incremental guiado con retos autónomos; validar cada avance antes de continuar. | Transversal a tareas y PC01–PC12. | Confirmada; aplicación continua. | Alejandro | No registrada. |
| D06 | Ordenar el desarrollo funcional y el tratamiento de errores. | No registradas. | **B:** tratamiento básico de errores al final; primera iteración con datos válidos y segunda con robustez. | R11–R13; F07–F08; T19–T24; P14–P18. | Confirmada; segunda iteración pendiente. | Alejandro | No registrada. |
| D07 | Organizar la documentación del proyecto. | No registradas. | **B:** documentación modular. Justificación original pendiente de registrar. | Organización de requisitos, funcionalidades, tareas y pruebas en documentos separados. | Confirmada; documentación base disponible. | Alejandro | No registrada. |
| D08 | Completar el análisis y las evidencias durante el desarrollo. | No registradas. | **C:** base RFTP y plantillas completadas progresivamente, según se toman decisiones y se comprueban resultados. | Trazabilidad y revisión progresiva del RFTP. | Confirmada; aplicación continua. | Alejandro | No registrada. |
| D09 | Conservar decisiones, incidencias y aprendizajes relevantes. | No registradas. | **B:** registro breve; anotar lo relevante y reservar los resultados detallados para el documento de pruebas. | Seguimiento de tareas y evidencias en `07_Pruebas.md` y `08_Seguimiento.md`. | Confirmada; aplicación continua. | Alejandro | No registrada. |

### Decisiones de esta conversación — D10 a D14

| ID | Problema | Alternativas y consecuencias | Opción seleccionada y justificada | Impacto en RFTP | Estado | Responsable | Fecha |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D10 | Organizar tareas, integración, validación y producción. | Solo `main`: gestión sencilla, pero concentra desarrollo y versiones estables. Varias ramas: separan etapas y requieren controlar integraciones. | **Flujo de ramas:** `feature/<tarea>` → `develop` → `test` → `main`. Distingue el trabajo de cada tarea, su integración, pruebas y versiones aprobadas. | Organiza ejecución y revisión; no cambia requisitos ni criterios de aceptación. Una rama no demuestra pruebas superadas. | Organización aprobada; commit inicial autorizado por Alejandro; creación de ramas pendiente de autorización. | Alejandro | 2026-12-11. |
| D11 | Preparar la estructura respetando las capas y el alcance de T01. | Solo directorios: permite revisar la estructura. Agregar módulos, interfaces o datos: adelantaría otras tareas. | **Solo directorios:** crear las nueve carpetas indicadas abajo, sin archivos ni código y sin avanzar a otras tareas. | R09; T01. No implementa funcionalidades ni demuestra todavía P13. | Aprobada y ejecutada; se verificaron los nueve directorios sin archivos al crearlos. T01 aceptada por Alejandro el 2026-12-11. | Alejandro | 2026-12-11. |
| D12 | Evitar archivos locales o reproducibles en el repositorio. | Versionar entornos, cachés y clases generadas: agrega archivos locales o derivados. Excluir las clases generadas: exige regenerarlas antes de usarlas. | **`.gitignore`:** excluir entornos, cachés, cobertura, configuración local, archivos del sistema, comprimidos `*.zip` y `*.rar` y `/ui_generated/`. Versionar fuentes propios, diseños de `ui/`, datos e imágenes; documentar la regeneración provisional en README. | Apoya la conservación de diseños y recursos; afecta al procedimiento de T05 y P12, sin cambiar sus criterios de aceptación. | Exclusiones implementadas y comprobadas con `git check-ignore`; regeneración documentada provisionalmente, sin ejecutar. No son pruebas funcionales. | Alejandro | 2026-12-11. |
| D13 | Distinguir preparación, creación de historial y publicación. | `git add`: prepara cambios. Commit: crea una versión. Envío al remoto: publica cambios. Son operaciones con autorizaciones independientes. | **Staging:** ejecutar `git add .gitignore` y `git add -A`. Mantener la regla de no crear commits ni enviar cambios sin indicación explícita. | Procedimiento de trabajo; no modifica requisitos, funcionalidades ni aceptación de tareas. | Comandos ejecutados; entonces quedaron doce archivos en staging. No se creó un commit ni se envió contenido al remoto en esas operaciones. | Alejandro | 2026-12-11. |
| D14 | Evitar que la nube sincronice las dependencias del proyecto. | Entorno dentro del proyecto: puede quedar en la carpeta sincronizada aunque Git lo ignore. Entorno externo: separa las dependencias, pero compartirlo puede afectar a varios proyectos al actualizarlas. | Usar el entorno existente `C:\PYSIDE6\.venv` y activarlo desde cualquier directorio mediante la ruta absoluta de `Activate.ps1`. Documentar el uso en README. | Preparación del entorno para T02 y T05; no cambia requisitos ni demuestra P01 o P12. | Aprobada por Alejandro. Activación desde `C:\`, intérprete y PySide6 comprobados; generación de interfaces pendiente por bloqueo de Control de aplicaciones. | Alejandro | 2026-12-11. |

## Detalle de D10 — Ramas

| Rama | Responsabilidad |
| --- | --- |
| `main` | Mantener versiones estables y aprobadas para producción. |
| `test` | Validar los cambios integrados antes de pasarlos a `main`. |
| `develop` | Integrar el desarrollo aceptado de las ramas de tareas. |
| `feature/<tarea>` | Trabajar temporalmente en una tarea o funcionalidad; nace de `develop` y se integra en ella tras revisión y aceptación. |

Las ramas `feature/` representan unidades de trabajo, no carpetas ni capas. Para T01 se propuso `feature/t01-estructura-proyecto`. Las ramas de otras tareas se crearán cuando se autorice su trabajo. D10 no autoriza commits ni envíos a remotos.

## Detalle de D11 — Directorios

| Directorio | Responsabilidad prevista |
| --- | --- |
| `models/` | Representar los datos de recursos. |
| `viewmodels/` | Alojar la lógica independiente de PySide6. |
| `views/` | Gestionar widgets, eventos y diálogos. |
| `ui/` | Contener diseños editables de Qt Designer. |
| `ui_generated/` | Recibir código generado con `pyside6-uic`. |
| `data/` | Contener el catálogo JSON. |
| `assets/` | Agrupar recursos gráficos. |
| `assets/images/` | Contener las imágenes. |
| `tests/` | Alojar pruebas futuras. |

Git no registra directorios vacíos. No se autorizaron archivos auxiliares para conservarlos en el repositorio.

## Detalle de D12 — Exclusiones y comprobaciones

| Categoría | Reglas de exclusión |
| --- | --- |
| Entornos virtuales | `.venv/`, `venv/`, `env/`, `ENV/` |
| Cachés y compilados de Python | `__pycache__/`, `*.py[cod]` |
| Pruebas y cobertura | `.pytest_cache/`, `.coverage`, `.coverage.*`, `htmlcov/` |
| Configuración local de editores | `.idea/`, `.vscode/` |
| Archivos del sistema | `.DS_Store`, `Thumbs.db`, `Desktop.ini` |
| Archivos comprimidos | `*.zip`, `*.rar` |
| Clases de interfaz generadas | `/ui_generated/` |

Las reglas `*.zip` y `*.rar` sustituyen a `*.zip*` y se aplican también en subdirectorios.

| Ejemplo comprobado con `git check-ignore` | Resultado observado |
| --- | --- |
| `archivo.zip` | Ignorado. |
| `data/copia.rar` | Ignorado. |
| `copia.zip.bak` | No ignorado. |
| `archivo.zip.001` | No ignorado. |
| `ui_generated/ui_main_window.py` | Ignorado. |
| `ui/main_window.ui` | No ignorado. |

En la revisión inicial también se comprobaron exclusiones locales representativas y ejemplos versionables de código, interfaces, JSON e imágenes. Se mantienen versionables los fuentes propios, diseños `.ui` de `ui/`, `data/` y `assets/`, salvo coincidencia con alguna exclusión.

Por indicación de Alejandro, se sustituye el criterio inicial de versionar `ui_generated/`: ahora se excluye por contener código generado. Las instrucciones provisionales para recrear la carpeta y generar ambas interfaces están en README. La regeneración aún no se ha ejecutado ni comprobado, porque faltan los diseños y la validación del entorno. Los archivos generados no se editan manualmente.

## Detalle de D13 — Alcance del staging

El resultado de doce archivos preparados corresponde al momento en que se ejecutaron los comandos. No implica que las ediciones posteriores de este documento estén en staging.

## Autorizaciones y propuestas pendientes

| Propuesta | Estado |
| --- | --- |
| Commit inicial con el mensaje `chore: agregar documentación inicial y gitignore`. | Commit inicial autorizado por Alejandro el 2026-12-11 con el mensaje propuesto. |
| Crear `test`, `develop` y `feature/t01-estructura-proyecto` desde una base con commit y dejar activa la rama de T01. | Ejecución, nombre concreto de la rama de T01 y activación pendientes de autorización. La organización general está acordada en D10. |
| Posponer `__init__.py` hasta definir los primeros módulos e importaciones. | Propuesta sin decisión definitiva sobre su necesidad; no se han creado. |

## Detalles pendientes de validación técnica

| Aspecto | Estado |
| --- | --- |
| Nombres de objetos y contratos de clases. | Pendiente. |
| Conexión del botón con su mensaje. | Pendiente. |
| Resolución de rutas de imágenes y diseño del recurso alternativo. | Pendiente. |
| Versiones concretas de herramientas. | Python 3.14.4, PySide6 6.12.0 y Qt 6.12.0 comprobados en `C:\PYSIDE6\.venv`. Apertura de Designer y generación con `pyside6-uic` pendientes. |

## Plantilla para nuevas decisiones

| ID | Problema | Alternativas y consecuencias | Opción seleccionada y justificada | Impacto en RFTP | Estado | Responsable | Fecha |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D15 (o siguiente disponible) | Por completar. | Por completar. | Por completar. | Por completar. | Propuesta / aprobada / descartada. | Alejandro | Por completar. |
