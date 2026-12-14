# Catálogo dinámico de recursos

Actividad de Desarrollo de Interfaces — 2.º DAM.

## Objetivo
Construir una aplicación PySide6 que genere un componente gráfico por cada registro de un JSON, utilizando Qt Designer y MVVM simplificado. El alumno dirige el desarrollo asistido por IA y responde de cada decisión y de cada línea incorporada.

## Punto de partida
Este repositorio contiene documentación inicial y la estructura de directorios de T01. No hay código ni interfaces implementadas. Las instrucciones provisionales de regeneración se incluyen más abajo; la instalación y ejecución verificadas siguen pendientes.

## Orden de lectura
1. [Visión](docs/01_Vision.md)
2. [Requisitos](docs/02_Requisitos.md) y [funcionalidades](docs/03_Funcionalidades.md)
3. [Arquitectura](docs/04_Arquitectura.md) y [decisiones](docs/05_Decisiones.md)
4. [Tareas](docs/06_Tareas.md) y [pruebas](docs/07_Pruebas.md)
5. [Protocolo de IA](AGENTS.md) y [seguimiento](docs/08_Seguimiento.md)

## Inicio de la actividad
Lee la documentación, explica el escenario con tus palabras y valida el alcance antes de solicitar código. Trabaja por tareas o pequeños grupos de tareas autorizados. No avances si no comprendes el resultado.

## Instalación y ejecución (por completar)
- Versiones comprobadas en el entorno externo existente: Python 3.14.4, PySide6 6.12.0 y Qt 6.12.0.
- Entorno utilizado en este equipo: `C:\PYSIDE6\.venv`, fuera del proyecto y de su carpeta de OneDrive. No se creó ni se reinstaló para este proyecto.
- Regeneración de interfaces: instrucciones provisionales disponibles; ejecución y comprobación pendientes.
- Comando de ejecución y resultado observado: pendiente.

## Activar el entorno externo desde cualquier directorio

En PowerShell, ejecutar la ruta absoluta del script de activación:

```powershell
& "C:\PYSIDE6\.venv\Scripts\Activate.ps1"
```

Esto selecciona el entorno en la terminal actual sin cambiar el directorio de trabajo. Las dependencias permanecen en `C:\PYSIDE6\.venv`, fuera de la carpeta sincronizada del proyecto. No se necesita copiar el entorno al repositorio ni modificar globalmente el PATH.

Comprobar el intérprete seleccionado y PySide6:

```powershell
python -c "import sys; print(sys.executable)"
python -c "import PySide6; print(PySide6.__version__)"
```

El intérprete esperado es `C:\PYSIDE6\.venv\Scripts\python.exe`. Para salir del entorno:

```powershell
deactivate
```

La activación se repite al abrir otra terminal. En el editor, seleccionar como intérprete `C:\PYSIDE6\.venv\Scripts\python.exe`.

Se comprobó la activación desde `C:\`, seguida de la consulta del intérprete y de PySide6 (6.12.0). La cuenta aislada de Codex bloqueó inicialmente el script; la comprobación con permisos autorizados funcionó sin cambiar políticas de ejecución. Si una terminal bloquea la activación, se puede invocar directamente el intérprete:

```powershell
& "C:\PYSIDE6\.venv\Scripts\python.exe" --version
```

Este entorno es externo y puede compartirse con otros proyectos, por lo que cambiar sus dependencias puede afectar a todos los que lo utilicen. La activación no resuelve el bloqueo de `pyside6-uic.exe` por Control de aplicaciones, que sigue pendiente.

## Regeneración de interfaces (provisional)

Se versionan los diseños originales de `ui/`. Las clases Python de `ui_generated/` se generan localmente con `pyside6-uic` y se excluyen de Git. No deben editarse manualmente: cualquier cambio de diseño se realiza en Qt Designer y después se regenera la clase correspondiente.

### Requisitos previos

- Activar el entorno externo indicado arriba. Las versiones existentes están comprobadas; el procedimiento de instalación desde cero sigue pendiente de documentar y validar.
- Ejecutar los comandos desde la raíz del proyecto en PowerShell.
- Disponer del archivo `.ui` correspondiente. Actualmente no existen; se crearán en T02 y T04. T05 contempla generar las clases en dos momentos, cuando esté disponible cada diseño.

### Comandos previstos

Crear el directorio de salida si falta, por ejemplo después de clonar el repositorio:

```powershell
New-Item -ItemType Directory -Path ui_generated -Force
```

Cuando exista el diseño de la ventana principal:

```powershell
pyside6-uic ui/main_window.ui -o ui_generated/ui_main_window.py
```

Cuando exista el diseño del componente reutilizable:

```powershell
pyside6-uic ui/recurso_widget.ui -o ui_generated/ui_recurso_widget.py
```

Regenerar tras clonar el repositorio, recibir cambios en los `.ui` o modificar un diseño, antes de ejecutar la aplicación que utilice esas clases. Si `pyside6-uic` no está disponible, comprobar la instalación de PySide6 y la activación del entorno.

### Estado de verificación

Los comandos siguen la sintaxis de la [documentación oficial de pyside6-uic](https://doc.qt.io/qtforpython-6/tools/pyside-uic.html). No se han ejecutado en este proyecto: faltan los diseños y la validación del entorno. Quedan pendientes comprobar la generación, los nombres de las clases, las importaciones y la ejecución de la aplicación. Estas instrucciones no implican haber completado T02, T04 ni T05.
