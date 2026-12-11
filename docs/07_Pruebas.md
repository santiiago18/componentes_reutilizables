# 07 — Pruebas

## Aceptación funcional y técnica

| ID | Acción | Resultado esperado |
| --- | --- | --- |
| P01 | Ejecutar aplicación | Ventana visible |
| P02 | JSON con un recurso | Un componente |
| P03 | JSON con cuatro recursos | Cuatro componentes |
| P04 | Imágenes y textos distintos | Cada instancia muestra sus datos, incluido botón |
| P05 | Pulsar primer botón | Mensaje exacto del primer recurso |
| P06 | Pulsar varios botones, también en orden inverso | Cada mensaje corresponde al registro pulsado |
| P07 | Añadir registro y reiniciar | Un componente adicional |
| P08 | Eliminar registro y reiniciar | Desaparece el correspondiente |
| P09 | Reordenar registros y reiniciar | Nuevo orden visible |
| P10 | JSON con lista vacía | Ventana sin componentes ni errores |
| P11 | JSON con veinte recursos y ventana pequeña | Todos accesibles mediante scroll |
| P12 | Cambiar diseño del componente y regenerar UI | Cambio visible en todas las instancias |
| P13 | Revisar código e importaciones de Model y ViewModel | Sin dependencia de PySide6 |
| P14 | Renombrar JSON o impedir lectura | Mensaje de error; ventana permanece abierta |
| P15 | JSON con sintaxis inválida | Mensaje de error; ventana permanece abierta |
| P16 | Ruta de imagen inexistente | Imagen alternativa |
| P17 | Imagen dañada | Imagen alternativa |
| P18 | Pulsar botón de recurso sin imagen válida | Mensaje correcto |

P01–P13 corresponden a la primera iteración; P14–P18 a la segunda. Restaurar los datos válidos tras las pruebas de error y repetir las pruebas afectadas.

## Comprensión técnica

| ID | Actividad |
| --- | --- |
| PC01 | Explicar finalidad sin código |
| PC02 | Dibujar arquitectura MVVM |
| PC03 | Trazar flujo JSON → widgets |
| PC04 | Distinguir clase e instancia |
| PC05 | Justificar .ui, archivos generados y manuales |
| PC06 | Explicar asociación botón–mensaje |
| PC07 | Predecir cambios al editar JSON |
| PC08 | Explicar una instrucción seleccionada |
| PC09 | Detectar y corregir un error deliberado |
| PC10 | Modificar una pequeña funcionalidad sin IA |
| PC11 | Identificar responsabilidades excluidas de cada capa |
| PC12 | Relacionar un fragmento con requisito y funcionalidad |

## Matriz de trazabilidad

| Requisito | Funcionalidad | Tareas | Pruebas |
| --- | --- | --- | --- |
| R01 | F01 | T02,T05,T06 | P01 |
| R02 | F02 | T10,T12,T13 | P02,P03 |
| R03 | F03 | T04,T07,T09,T14 | P02,P03,P12 |
| R04 | F03,F05 | T14,T15 | P02,P03,P09,P10 |
| R05 | F04 | T08,T15 | P04 |
| R06 | F06 | T16,T17 | P05,P06 |
| R07 | F05 | T03,T15 | P11 |
| R08 | F02,F03,F05 | T10,T12–T15 | P07–P09 |
| R09 | Transversal | T01,T07,T11–T13 | P13 |
| R10 | Transversal | T02,T04,T05 | P12 |
| R11 | F07 | T19,T21 | P14 |
| R12 | F07 | T20,T21 | P15 |
| R13 | F08 | T22,T23 | P16–P18 |

T18 y T24 agrupan la ejecución de pruebas de sus respectivas iteraciones. PC01–PC12 son evidencias formativas transversales.

## Registro de ejecución (completar progresivamente)

| Fecha / hito | Prueba | Datos y acción real | Resultado observado | Estado / evidencia |
| --- | --- | --- | --- | --- |
| | | | | Pendiente |

Estados: pendiente, superada, fallida, bloqueada. Registrar el resultado observado, no copiar el esperado. Una prueba no ejecutada no está superada. El profesor puede seleccionar pruebas de comprensión sin aviso y pedir una explicación, predicción o cambio real.
