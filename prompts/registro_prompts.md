# Registro de prompts usados con Codex CLI

Agente: **OpenAI Codex CLI v0.169.0** (modelo GPT-6-Luna), ejecutado en la carpeta del proyecto.
Cada etapa quedó guardada como un commit en el historial de git (`git log --oneline`).

---

## 1. Prompt inicial (commit `v1`)

```
Actúa como desarrollador web. En esta carpeta hay una subcarpeta datos/ con cotizaciones.csv y ordenes.csv (datos ficticios de una empresa textil).

Necesito una aplicación web llamada "MargenCheck – Control de margen OC/OS" para un ejecutivo comercial que necesita verificar si cada proyecto se mantiene dentro del margen cotizado.

Antes de escribir código, propónme un plan breve (máximo 8 puntos) y espera mi confirmación.

Requisitos:
1. Solo HTML, CSS y JavaScript puro en un archivo index.html (sin frameworks, sin backend, sin build), porque se publicará en GitHub Pages.
2. El usuario carga dos CSV: cotizaciones (proyecto_id, cliente, producto, cantidad, precio_venta, costo_telas, costo_corte, costo_confeccion, costo_aplicaciones, costo_avios, costo_acabado) y órdenes (nro_orden, tipo [OC/OS], fecha, proyecto_id, proveedor, partida, monto). Incluye además un botón "Cargar datos de ejemplo" que lea los archivos de datos/.
3. Botón "Analizar": por proyecto, sumar las órdenes por partida y calcular el margen cotizado = (venta − costo cotizado)/venta, el margen real = (venta − costo real)/venta y la diferencia en puntos. Una partida sin órdenes se marca como "pendiente" y se proyecta con su costo cotizado.
4. Semáforo: ROJO si la diferencia es menor a −5 pp o si alguna partida supera su costo cotizado en más del 10 %; ÁMBAR si la diferencia está entre −2 y −5 pp; VERDE en otro caso. Los umbrales deben ser editables en pantalla.
5. Resultado: una tabla resumen por proyecto con el semáforo, más una vista de detalle por partida (cotizado, real, variación en soles y en %).
6. Validación: si falta un archivo, si falta una columna o si el archivo está vacío, mostrar un mensaje claro en pantalla (nunca solo en la consola) y no calcular nada.
7. Interfaz en español, limpia y legible, con montos en soles (S/) y dos decimales.
```

Codex propuso un plan de 7 puntos. Se confirmó con precisiones:

```
Confirmo el plan, impleméntalo con estas precisiones:
- Semáforo: ROJO si la diferencia de margen es menor que −5 pp O si cualquier partida con órdenes supera su costo cotizado en más del 10 %; ÁMBAR si la diferencia está entre −2 y −5 pp; VERDE en otro caso. En el detalle, resalta la partida que causó el rojo.
- Si "Cargar datos de ejemplo" falla porque la página se abrió como archivo local (file://), muestra en pantalla un mensaje que indique que debe abrirse con un servidor local o desde GitHub Pages.
- Al terminar, dime cómo probarla localmente.
```

## 2. Corrección detectada en la prueba 1 (commit `v1.1`)

Al probar la v1 con los umbrales por defecto apareció "Revisa los umbrales…" y no se calculaba nada.

```
Al probar con los datos de ejemplo y los umbrales por defecto, al pulsar Analizar aparece "Revisa los umbrales: deben ser números, rojo menor que ámbar y exceso no negativo" y no se calcula nada: la validación exige rojo < ámbar, pero ambos valen −5. Además, con tres campos puede quedar un hueco (con rojo −6 y ámbar desde −5, una diferencia de −5,5 sale VERDE).
Simplifica a dos umbrales de margen: "Rojo si la diferencia es menor a" (−5) y "Ámbar si la diferencia es menor o igual a" (−2), más el % de exceso por partida (10).
Regla: ROJO si diferencia < rojo o si alguna partida supera el exceso; ÁMBAR si diferencia <= ámbar; VERDE en otro caso. Valida que rojo sea menor que ámbar.
```

## 3. Instrucción de mejora (commit `v2`)

Al probar con `ordenes_invalidas.csv`, la app se detenía en la primera fila con error y no calculaba nada.

```
Al probar con datos/ordenes_invalidas.csv observé que la app se detiene en la primera fila con error ("El valor «abc» de monto (OC-2026-101) no es un número válido") y no calcula nada, aunque el archivo contiene una fila válida. Además, revisando el código: un monto vacío se cuenta como S/ 0, el tipo "OX" no se valida y las órdenes de un proyecto que no existe en cotizaciones se descartan sin avisar.

Mejora la validación de órdenes para que sea fila por fila:
1. Cada orden es válida solo si: el tipo es OC u OS; el monto no está vacío, es numérico y mayor que 0; la partida es una de las seis conocidas; y el proyecto_id existe en cotizaciones.
2. No detengas el análisis: calcula solo con las filas válidas.
3. Muestra una sección "Filas rechazadas" con el número de fila del archivo (el encabezado es la fila 1), el nro_orden y el motivo. Si una fila tiene varios errores, muestra todos.
4. Muestra un aviso resumen: "X órdenes válidas, Y rechazadas".
5. Si ninguna fila es válida, muestra la tabla de rechazos y un mensaje, sin calcular resultados.
6. Mantén las validaciones actuales de archivo vacío y columnas faltantes.
```

**Qué cambió:** antes, un solo error detenía todo el análisis y algunos errores pasaban sin aviso (el monto vacío se contaba como S/ 0, el tipo "OX" y un proyecto inexistente). Ahora cada fila se valida por separado, se calcula con las filas válidas y se lista cada fila rechazada con su motivo.
