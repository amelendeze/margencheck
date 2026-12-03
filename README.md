# MargenCheck – Control de margen OC/OS

MargenCheck ayuda a verificar si el costo y el margen de cada proyecto textil se mantienen dentro de lo cotizado. Está pensada para ejecutivos comerciales que necesitan revisar las órdenes de compra (OC) y de servicio (OS), detectar desviaciones y dar seguimiento a partidas pendientes.

La aplicación está construida en un único `index.html` con HTML, CSS y JavaScript puro. No requiere frameworks, backend ni proceso de compilación.

## Aplicación publicada

**GitHub Pages:** [https://amelendeze.github.io/margencheck/](https://amelendeze.github.io/margencheck/)

## Uso en GitHub Pages

1. Abre el enlace de GitHub Pages.
2. Carga los archivos CSV de cotizaciones y órdenes, o pulsa **Cargar datos de ejemplo**.
3. Ajusta los umbrales del semáforo si lo necesitas.
4. Pulsa **Analizar** para ver el resumen por proyecto y el detalle por partida.

Para que el botón de ejemplos funcione, GitHub Pages debe publicar tanto `index.html` como la carpeta `datos/`. También puedes abrir la página y cargar tus propios archivos CSV desde tu equipo.

## Ejecución local

Desde la carpeta raíz del repositorio, ejecuta:

```bash
python -m http.server 8000
```

Abre [http://localhost:8000](http://localhost:8000) en el navegador. El servidor local permite que la aplicación lea los CSV de ejemplo; abrir `index.html` directamente como archivo (`file://`) no permite esa carga.

## Archivos de datos

Los CSV de ejemplo están en `datos/` y usan datos ficticios de una empresa textil.

- `cotizaciones.csv`: datos comerciales y costos cotizados por proyecto. Incluye `proyecto_id`, cliente, producto, cantidad, precio de venta y costos cotizados de telas, corte, confección, aplicaciones, avíos y acabado.
- `ordenes.csv`: órdenes OC y OS de ejemplo. Cada fila registra número, tipo, fecha, proyecto, proveedor, partida y monto. Sus montos se suman por proyecto y partida.
- `ordenes_invalidas.csv`: datos para revisar la validación fila por fila. Contiene casos con monto no numérico, monto negativo, proyecto inexistente y otros errores, además de filas válidas.
- `ordenes_vacio.csv`: contiene el encabezado de órdenes, pero no filas de datos; sirve para comprobar el mensaje de archivo sin registros.

## Cálculos y semáforo

Para cada proyecto, la aplicación suma los costos cotizados de las seis partidas y los compara con la venta:

- **Margen cotizado (%)** = `(venta − costo cotizado total) / venta × 100`
- **Costo real por partida** = suma de los montos de las órdenes válidas para esa partida.
- **Margen real (%)** = `(venta − costo real total) / venta × 100`
- **Diferencia (pp)** = `margen real − margen cotizado`, expresada en puntos porcentuales.

Si una partida no tiene órdenes, queda como **pendiente** y se proyecta con su costo cotizado. Así, el margen real incluye el costo esperado de esa partida.

Los umbrales se pueden editar en pantalla. La clasificación se aplica en este orden:

1. **ROJO** si la diferencia de margen es menor que el umbral rojo, o si alguna partida con órdenes supera el costo cotizado en más del porcentaje de exceso configurado.
2. **ÁMBAR** si no es rojo y la diferencia es menor o igual al umbral ámbar.
3. **VERDE** en los demás casos.

Con los valores iniciales, el umbral rojo es `−5 pp`, el ámbar es `−2 pp` y el exceso por partida es `10 %`. El umbral rojo debe ser menor que el umbral ámbar. Una partida que causa rojo por exceso queda resaltada en el detalle.

## Validación de órdenes

Las órdenes se revisan individualmente. Una fila se acepta únicamente si su tipo es `OC` o `OS`, el monto está presente, es numérico y mayor que cero, la partida corresponde a una de las seis conocidas y el `proyecto_id` existe en las cotizaciones.

Las filas no válidas se muestran en **Filas rechazadas** con el número de fila del archivo (el encabezado es la fila 1), el número de orden y todos los motivos encontrados en esa fila. La aplicación calcula con las filas válidas y muestra el conteo de órdenes válidas y rechazadas. Si no hay ninguna orden válida, muestra los rechazos y un mensaje sin calcular resultados.

También se valida que ambos archivos estén cargados, no estén vacíos y contengan las columnas requeridas; ante esos errores, la aplicación muestra un mensaje en pantalla.

## Registro de construcción

MargenCheck se construyó con **Codex CLI**. El registro de prompts y las etapas de trabajo está en [`prompts/registro_prompts.md`](prompts/registro_prompts.md).
