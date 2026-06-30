# Bitacora de practica - Semana 10

## Nombre del estudiante
[Escribe tu nombre]

## Objetivo del sistema evaluado
El sistema valida registros de produccion rural y muestra mensajes claros de error, advertencia y exito para comparar el resultado esperado con el resultado obtenido.

## Registro de acciones

| Nro | Accion realizada | Dato ingresado | Resultado esperado | Resultado obtenido | Interpretacion |
|---|---|---|---|---|---|
| 1 | Abrir el proyecto en VS Code | No aplica | Ver archivos organizados | Proyecto abierto correctamente | Se confirmo que la estructura del proyecto estaba disponible para trabajar. |
| 2 | Ejecutar index.html | No aplica | Pagina cargada correctamente | Interfaz visible en el navegador | La pagina cargo sin bloquearse y permitio continuar con las pruebas. |
| 3 | Revisar consola | No aplica | Sin errores en rojo | No aparecieron errores tecnicos | El sistema puede ejecutarse con normalidad en el navegador. |
| 4 | Probar dato valido | Leche, 12 litros, Ana | Mensaje de exito | Registro valido | La salida coincide con un caso aprobado y el objetivo se cumple. |
| 5 | Probar campo vacio | Producto vacio | Error por campo obligatorio | Debes completar todos los campos del formulario. | El sistema detecta la ausencia de datos y evita continuar. |
| 6 | Probar texto en cantidad | abc | Error por dato no numerico | La cantidad debe ser un numero valido. | El sistema identifica una cantidad invalida y la rechaza. |
| 7 | Probar cantidad negativa | -5 | Error por cantidad negativa | La cantidad no puede ser negativa. | El sistema bloquea valores que no representan produccion real. |
| 8 | Probar cantidad cero | 0 | Advertencia | La cantidad registrada es cero. Revisa el valor antes de continuar. | El dato se acepta como observacion, pero debe revisarse. |
| 9 | Probar cantidad muy alta | 99999 | Advertencia | La cantidad es inusualmente alta y debe revisarse. | El sistema alerta sobre un posible error de captura. |
| 10 | Ejecutar casos guiados despues de mejorar | Varios casos | Mayor numero de casos cumplidos | 8 de 8 casos cumplen | Las salidas ahora coinciden con lo esperado en todos los escenarios. |

## Mensajes interpretados

1. Mensaje observado: `Debes completar todos los campos del formulario.`
   - Interpretacion: hay un dato obligatorio vacio y el registro no puede continuar.

2. Mensaje observado: `La cantidad registrada es cero. Revisa el valor antes de continuar.`
   - Interpretacion: el sistema acepta el dato como advertencia, pero indica que el valor debe revisarse.

## Validacion del objetivo

- ¿El sistema cumple su objetivo funcional? Si, porque ahora diferencia con claridad entre error, advertencia y exito.
- ¿Que salida fue mas clara? La salida de exito, porque indica directamente que el registro es valido.
- ¿Que salida necesitaba mejora? La salida de error por campos vacios, porque antes era muy general y ahora es mas precisa.

## Conclusion breve
Durante esta practica observe como cambia la interpretacion de una aplicacion cuando sus mensajes son mas especificos.
Tambien valide que la comparacion entre resultado esperado y resultado obtenido ayuda a detectar fallos de logica.
Despues de ajustar el codigo, los casos guiados coincidieron con las salidas esperadas.
Esto demuestra que el sistema cumple mejor su objetivo funcional al informar errores, advertencias y exitos de manera clara.
La bitacora y las capturas permiten documentar el proceso completo y facilitan la revision final.
