# Resumen: de qué van y tipos de ejercicios — Temas 7, 8, 9 y 10

Estos cuatro temas forman la cadena de planificación de la producción:

1. **Tema 7:** mapa general (niveles y tipos de planificación).
2. **Tema 8:** plan agregado por familias, a medio plazo.
3. **Tema 9:** programa maestro del producto final, a corto plazo.
4. **Tema 10:** MRP, que baja ese programa a componentes.

---

## Tema 7. Introducción a la planificación de la producción

### De qué va

Organizar los **recursos en el tiempo** para cubrir la demanda al menor coste y con el máximo beneficio.

Clasifica la planificación según el **horizonte**:

| Nivel | Horizonte | Qué decide |
| --- | --- | --- |
| Ventas y operaciones (S&OP / agregada) | 3 meses a ~1,5 años (suele ser 1 año) | Cómo cubrir la demanda **por familias** |
| PMP / MPS | Hasta ~12 semanas | Qué **artículos finales** fabricar, cuántos y cuándo |
| MRP | El mismo que el PMP | Cuándo lanzar órdenes de fabricación y de compra, y en qué cantidad |
| Programación detallada | Cada semana | Qué hace cada máquina y cada operario |

También distingue dos formas de producir:

- **Contra stock (MTS):** se fabrica, se almacena y se entrega cuando el cliente pide.
- **Contra pedido (MTO):** se fabrica cuando llega el pedido; el plazo al cliente es más largo.

### Tipos de ejercicios

Casi siempre son de **concepto y clasificación**:

1. **Ubicar una decisión en su nivel.** Dado un ejemplo (contratar 10 personas para el año, lanzar 30 unidades de un producto en la semana 4, pedir tornillos para el martes), decir si es S&OP, PMP, MRP o programación detallada.
2. **Asignar horizonte, unidad y responsable.** Familia vs referencia concreta; meses vs semanas vs días.
3. **Clasificar un flujo como MTS o MTO.** Indicar si hay almacén de producto acabado, cuándo empieza la fabricación y qué plazo ve el cliente.
4. **Ordenar la cadena de planes.** Explicar que el plan agregado alimenta al PMP, el PMP alimenta al MRP y el MRP alimenta la programación de taller.
5. **Preguntas cortas de definición.** Objetivo de la planificación, por qué es difícil automatizarla, diferencia entre familia y producto.

---

## Tema 8. Planificación de ventas y operaciones (planificación agregada)

### De qué va

Con un **pronóstico de ventas** (3 meses a 1 año) se fijan inventario, plantilla, ritmo de producción y capital, trabajando con **familias de productos** y periodos agregados (semanas, meses o trimestres).

Tres estrategias de equilibrio:

- **Nivelación:** producción constante; el inventario absorbe los picos y valles. Útil si cambiar recursos es caro (ejemplo: hotel).
- **Persecución:** se produce cada periodo lo que se prevé vender; la plantilla sube y baja. Útil si cambiar recursos es barato (ejemplo: muchos servicios).
- **Mixta:** se combinan inventario, contratación/despido, horas extra y, a veces, movimiento de demanda. Es la más usada.

Palancas de equilibrio:

- **Internas:** contratar/despedir, temporales, subcontratar, inventario, cartera de pedidos, rechazar demanda.
- **Externas:** precio, promociones, publicidad.

### Tipos de ejercicios

Casi siempre son **tablas mes a mes** con demanda prevista y costes:

1. **Plan de nivelación.** Elegir una producción constante, calcular stock, rotura, coste de producción, coste de inventario y coste de rotura, y sumar el coste total.
2. **Plan de persecución.** Calcular trabajadores necesarios cada mes, contrataciones y despidos, producción en turno normal y en horas extra, y el coste total.
3. **Plan mixto.** Combinar plantilla estable, inventario y horas extra; comprobar que se sube la producción **antes** de agotar el stock.
4. **Comparar estrategias.** Resolver dos o tres planes con los mismos datos y elegir el de menor coste, o el que mejor cumple un criterio (cubrir toda la demanda, minimizar stock, etc.).
5. **Rellenar la tabla de balance.** Dada la demanda y las restricciones de plantilla, completar producción, inventario, C/D, horas extra y costes.
6. **Clasificar una palanca.** Decir si una acción es interna o externa (bajar el precio vs subcontratar vs fabricar de más en valle).
7. **Agrupar productos en familias.** Justificar que varios artículos pertenecen a la misma familia porque usan los mismos recursos.

En estos problemas hay que llevar bien: stock del mes anterior, demanda atendida, rotura, y que el stock nunca sea negativo si el plan promete cubrir la demanda.

---

## Tema 9. Programación maestra de la producción (PMP / MPS)

### De qué va

El **PMP** decide **qué artículos finales** (o módulos) fabricar, **cuántos** y **en qué semanas**. Horizonte máximo de unas **12 semanas**, y nunca más corto que el **tiempo de espera** del producto.

Pasos típicos:

1. Lanzar un PMP provisional con pronóstico y pedidos.
2. Comprobar stock, lote mínimo, stock de seguridad y capacidad.
3. Recalcular el PMP si llegan ventas reales distintas del pronóstico.
4. Usar el **DPP / ATP** para aceptar o rechazar pedidos concretos.

Según la empresa, el PMP se orienta a:

- **órdenes** (MTO),
- **módulos** (montaje sobre pedido),
- **producto acabado** (MTS).

La **BOM** describe componentes, cantidades y niveles. Si un componente aparece en varios sitios, se coloca en el **nivel más bajo**.

### Tipos de ejercicios

1. **Calcular el horizonte y el lead time acumulado.** Sumar semanas nivel a nivel y retrasar fechas hacia atrás: si el cliente pide A en la semana 14, cuándo hay que empezar cada componente.
2. **Construir el PMP a partir del pronóstico.** Con stock inicial, stock mínimo y lote, completar la tabla semanal de stock y de lotes del PMP.
3. **Actualizar el PMP.** Cambian las ventas reales o el pronóstico; hay que detectar rotura y adelantar o añadir lotes, y luego comprobar capacidad.
4. **Leer o construir una BOM.** Asignar niveles, cantidades acumuladas y el código de nivel más bajo cuando un componente se repite.
5. **Elegir el tipo de PMP según la empresa.** Órdenes, módulos o producto acabado.
6. **Tabla de stock con máximo entre pronóstico y pedidos.** Semana a semana:

   \[
   \text{stock}_t = \text{stock}_{t-1} - \max(\text{pronóstico}_t,\ \text{pedidos}_t) + \text{PMP}_t
   \]

   Si sale negativo, hay rotura.
7. **Calcular el DPP / ATP.** Solo en las semanas con stock inicial o lote del PMP:

   \[
   \text{DPP} = \text{stock o lote del intervalo} - \text{suma de pedidos reales de ese intervalo}
   \]

   El pronóstico **no** se resta del DPP. Luego se calcula el DPP acumulado.
8. **Aceptar o rechazar un pedido nuevo.** Restar el pedido del DPP de su intervalo. Si no cabe, no se promete la entrega sin revisar stock, capacidad o adelanto de producción.

El tramo más típico de examen es el **6 + 7 + 8**: completar stock, PMP, DPP y DPP acumulado, y después decidir si entra un pedido concreto.

---

## Tema 10. MRP (Material Requirements Planning)

### De qué va

A partir del **PMP**, la **BOM**, el stock, el lead time y el tamaño de lote, el MRP calcula **cuánto** hace falta de cada componente y **cuándo** fabricarlo o comprarlo.

Magnitudes de la tabla MRP:

- **NB:** necesidades brutas.
- **SP:** stock previsto al final del periodo.
- **NN:** necesidades netas, \(\max(0,\ NB(p) - SP(p-1))\).
- **EP:** entradas previstas, redondeadas al lote.
- **LO:** lanzamiento de órdenes, adelantado el lead time: se lanza en \(p - LT\).

Los **lanzamientos del padre** se convierten en **necesidades brutas de los hijos**, multiplicando por la cantidad de la BOM. Luego se baja de nivel hasta las materias primas.

Técnicas de lote: **lote a lote**, **EOQ**, **mínimo coste total** y **mínimo coste unitario**.

### Tipos de ejercicios

1. **Tabla MRP de un solo artículo.** Dados PMP o entregas, stock inicial, lote y lead time, completar NB, entradas, stock, NN y lanzamientos.
2. **Explosión de la BOM.** Resolver el MRP del producto final y usar sus lanzamientos como NB de los componentes, nivel por nivel.
3. **Redondeo de lote.** Si NN = 23 y el lote es 10, la entrada prevista es 30.
4. **Desfase temporal.** Colocar el lanzamiento \(LT\) periodos antes de la entrada prevista.
5. **Leer la estructura del producto** en árbol o en matriz hijo × padre, y sacar cantidades acumuladas.
6. **Elegir o aplicar una regla de lote.** Lote a lote cubre exactamente la NN; EOQ y mínimo coste buscan equilibrar coste de pedido/preparación y coste de mantenimiento.
7. **Detectar inviabilidades.** Lead time demasiado largo, stock insuficiente al inicio, o lanzamientos que caerían en periodos anteriores al horizonte.

El ejercicio estándar es: **resolver el MRP del final y de 2 o 3 componentes**, con lotes y lead times distintos.

---

## Cómo se relacionan en un ejercicio largo

Un problema completo suele encadenarse así:

1. Del tema 8 sale un ritmo agregado (cuánto producir al mes, de la familia).
2. El tema 9 concreta ese ritmo en el **PMP** semanal del producto final y comprueba si se puede comprometer con el **DPP**.
3. El tema 10 convierte ese PMP en órdenes de componentes (**MRP**).
4. Si capacidad o materiales no caben, se vuelve al PMP y se revisa.

### Qué practicar primero

| Tema | Ejercicio que más conviene dominar |
| --- | --- |
| 7 | Clasificar nivel, horizonte y MTS/MTO |
| 8 | Tabla de costes de nivelación, persecución y mixta |
| 9 | PMP + stock con máximo(pronóstico, pedidos) + DPP |
| 10 | Tabla MRP + explosión BOM + lote + lead time |
