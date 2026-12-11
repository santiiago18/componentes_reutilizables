# 04 — Arquitectura

## MVVM simplificado
No se introduce binding automático, ViewModel por componente, repositorios ni modelos Qt avanzados. Es una separación inspirada en MVVM, con sincronización explícita desde la vista.

| Elemento | Responsabilidad | No debe hacer |
| --- | --- | --- |
| Recurso (Model) | Representar los cuatro campos de un recurso | Crear widgets o diálogos |
| CatalogoViewModel | Leer JSON, construir y proporcionar recursos; facilitar el acceso al mensaje seleccionado | Importar PySide6 o dibujar widgets |
| MainWindow (View) | Obtener la colección, crear widgets, incorporarlos al layout | Leer directamente el JSON |
| RecursoWidget (View) | Representar un recurso y gestionar la interacción gráfica | Leer archivos JSON |

## Flujo previsto
```mermaid
flowchart TD
  J[JSON] --> VM[CatalogoViewModel]
  VM -->|Construye| M[Recurso]
  VM -->|Proporciona colección| V[MainWindow]
  V -->|Una instancia por registro| W[RecursoWidget]
  W -->|Pulsación del botón| Q[QMessageBox]
```

La vista muestra el mensaje; el mecanismo exacto de conexión y acceso a los datos se validará antes de T16. No se presupone binding automático.

## Contrato de datos
Lista JSON de objetos con cuatro campos de tipo cadena: `imagen` (ruta), `texto` (etiqueta), `boton` (texto visible), `mensaje` (contenido del diálogo). Se conserva el orden. Ejemplo documental:

```json
[
  {"imagen": "assets/images/docs.png", "texto": "Documentación", "boton": "Consultar", "mensaje": "Documentación del proyecto."}
]
```

La ruta del ejemplo es ilustrativa; aún no existe el recurso gráfico. Se propone resolver rutas respecto a la raíz del proyecto y no al directorio de trabajo; validar antes de implementar.

## Estructura prevista (todavía no creada)
```text
models/recurso.py
viewmodels/catalogo_viewmodel.py
views/main_window.py
views/recurso_widget.py
ui/main_window.ui
ui/recurso_widget.ui
ui_generated/ui_main_window.py
ui_generated/ui_recurso_widget.py
data/recursos.json
assets/images/
tests/
main.py
```

Dos diseños independientes: QMainWindow con QScrollArea y QVBoxLayout dentro de su widget de contenido; QWidget reutilizable con QHBoxLayout, dos QLabel y QPushButton. Los archivos generados se regeneran, no se editan manualmente.

## Completar antes de implementar
- Diagrama propio de clases y dependencias:
- Nombres de objetos de Qt Designer:
- Contrato de constructores y métodos:
- Estrategia de señales y asociación del mensaje:
- Resolución de rutas y alternativa de imagen:
- Justificación de las decisiones anteriores:
