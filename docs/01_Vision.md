# 01 — Visión

## Escenario
Una ventana principal contiene un catálogo vertical desplazable. Cada recurso se representa mediante un componente reutilizable con una imagen, una etiqueta y un botón. Al pulsarlo se muestra un diálogo con el mensaje del registro correspondiente. El número y orden de componentes dependen del JSON al iniciar la aplicación.

## Analogía
En PHP se puede recorrer el resultado de una consulta y generar un `article` por registro. Aquí se recorre una colección de objetos y se instancia un QWidget por recurso. El layout organiza las instancias; no se duplican diseños en Qt Designer.

## Alcance
- Iteración 1: datos válidos, generación dinámica y eventos independientes.
- Iteración 2: errores básicos de lectura/decodificación del JSON e imágenes.
- Fuera de alcance: base de datos, edición de registros, recarga en caliente, ejecución de procesos, validación exhaustiva del esquema y MVVM avanzado.

## Comprensión (completar por el alumno)
- Problema explicado con mis palabras:
- Ejemplo de uso y resultado esperado:
- Qué cambia si el JSON contiene cero, uno o veinte registros:
- Qué parte podría reutilizarse en DAMDeck y qué habría que adaptar:
