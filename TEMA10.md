# Resumen — Tema 10: MRP (Material Requirements Planning)

*Fuente: Patxi Ruiz de Arbulo López (2009), **Fundamentos de Diseño de Sistemas Productivos y Planificación de la Producción** (UPV/EHU).*

## 10.1. Introducción

El **MRP** planifica las necesidades de **componentes** del producto terminado a partir del **PMP**. Texto clásico: Orlicky, 1975.

Calcula **cuánto** hace falta de cada componente y **cuándo** empezar a fabricar o comprar.

**Entradas:** estructura del producto (BOM); PMP del final; y, para cada material: stock inicial, lead time y tamaño de lote.

**Salidas:**

- Primaria: plan de materiales (lanzamientos con cantidad y fecha).
- Secundarias (según software): excepciones (errores, atrasos, etc.).

Magnitudes:

- **NB:** necesidades brutas (cantidad a disponer).
- **SP:** stock previsto (inicial = periodo 0; al final de cada periodo).
- **NN:** necesidades netas.

$$
NN(p) = NB(p) - SP(p-1)
$$

(si sale negativo, NN = 0)

- **EP:** entradas previstas según el lote L.

$$
EP(p) = NN(p) \quad \text{si } NN(p)/L \text{ es entero}
$$

$$
EP(p) = (Q+1)\,L \quad \text{con } Q = \lfloor NN(p)/L \rfloor
$$

- **LO:** lanzamiento de órdenes. Si LT es el lead time, se lanza EP(p) en el periodo **p − LT**.

## Cómo se rellena la tabla

Se empieza por el producto final y se baja de nivel. Cada fila se calcula en este orden.

1. **Necesidades brutas.** En el producto final se copian del plan de entregas. En un componente se suman, para cada padre, los lanzamientos de ese padre multiplicados por la cantidad de la estructura.
2. **Necesidades netas.** Se restan las necesidades brutas menos el stock final del periodo anterior. Si el resultado es cero o negativo, se pone 0.
3. **Entradas previstas.** Son las unidades de un pedido nuevo que llegan en ese periodo. Si la necesidad neta es 0, la entrada es 0. Si es mayor, se pide el menor múltiplo del tamaño de lote que cubra esa necesidad.
4. **Stock final.** En la columna Inicial se escribe el stock inicial. En cada periodo, el stock final es el stock anterior más las entradas previstas menos las necesidades brutas.
5. **Lanzamiento de órdenes.** Son los mismos valores de las entradas previstas, desplazados hacia la izquierda tantos periodos como indique el lead time.

Los lanzamientos del producto final pasan a ser las necesidades brutas de sus hijos, y el proceso se repite hasta el último nivel.

## 10.2. Ejemplo

Producto A (nivel 0) se descompone en intermedios (M11, M12, …) y básicos (M31…). Otra vista: **matriz** “hijo × padre” con cantidades.

Plan de entregas de A: 80, 100, 75, 60, 40 (periodos 1–5).

Lógica (producto A: stock inicial 100, lote 1, LT 1):

| Periodo | Inicial | 1 | 2 | 3 | 4 | 5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| NB | | 80 | 100 | 75 | 60 | 40 |
| Entradas previstas | | 0 | 80 | 75 | 60 | 40 |
| Stock final | 100 | 20 | 0 | 0 | 0 | 0 |
| NN | | 0 | 80 | 75 | 60 | 40 |
| Lanzamiento | | 80 | 75 | 60 | 40 | 0 |

Los **lanzamientos de A** son las **NB** de M11 (×1) y M12 (×2), y así hacia abajo. El lote redondea hacia arriba (p. ej. M11 lote 10).

## 10.3. Dimensionamiento del lote

Se busca equilibrar **preparación/pedido** y **mantenimiento**. Técnicas habituales: **lote a lote** (la del ejemplo), **EOQ**, **mínimo coste total** y **mínimo coste unitario**.
