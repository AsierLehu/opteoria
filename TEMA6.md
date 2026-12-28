## 6.1. Naturaleza de los stocks

Los almacenes nacen para casar **demanda** y **producción** cuando no coinciden:

- Demanda casi constante y producción **estacional** (o al revés: producción estable y demanda estacional, p. ej. juguetes, botas de esquí).
- Ambas estables, pero conviene comprar **por lotes** por costes de transporte o de pedido.
- **Especulación:** se espera que el precio suba.
- **Producción:** una misma máquina cubre varios productos similares → hay que fabricar por lotes.

## 6.2. Costes de los stocks

- Inmovilización de capital.
- Mantenimiento del almacén.
- Manutención.
- Deterioro.
- Caducidad.

## 6.3. Demanda independiente y dependiente

- **Independiente:** la marca el **mercado** (el producto final).
- **Dependiente:** va ligada a la fabricación de otro producto (componentes).

## 6.4. Cálculo del lote económico (EOQ / Harris–Wilson)

Harris (1915); también fórmula de Wilson. Hay que elegir **cuánto pedir** cada vez.

Ejemplo: 5 000 ud/año. Un solo pedido de 5 000 → mucha inversión en almacén. Diez pedidos de 500 → menos stock, más pedidos. Dos costes contrapuestos: **pedidos** vs **mantenimiento**.

| Símbolo | Significado |
| --- | --- |
| D | Demanda anual |
| C₁ | Coste de mantenimiento anual por unidad |
| C₂ | Coste de lanzar un pedido |
| q | Tamaño del lote |

$$
C_m = C_1 \frac{q}{2} \qquad C_p = C_2 \frac{D}{q} \qquad C_T = C_1 \frac{q}{2} + C_2 \frac{D}{q}
$$

El mínimo es donde:

$$
q^* = \sqrt{\frac{2 C_2 D}{C_1}}
$$

**Hipótesis:** demanda conocida y constante; plazo de entrega constante (se pide cuando queda justo la demanda del lead time); **sin rupturas** de stock.


## 6.5. Sistemas de control de inventarios

Dos familias: **revisión continua (Q)** y **revisión periódica (P)**.

### 6.5.1. Revisión continua (sistema Q / ROP)

Se vigila el stock **en todo momento** y se pide cuando baja de un umbral (**punto de pedido**, *reorder point*).

- **q constante** (siempre el mismo lote).
- Periodo entre pedidos **variable** (depende de cómo baje la demanda).

La demanda en el lead time se modela como **normal**. Hay que cubrirse solo durante **L** (el pedido puede lanzarse en cuanto se toca **Pp**).

$$
\sigma_L = \sigma \sqrt{L} \qquad SS = z\,\sigma_L \qquad P_p = \bar{d}\,L + z\,\sigma_L
$$

**d̄** y **σ**: media y desviación de la demanda **por unidad de tiempo**; **L** en las mismas unidades; **z** según el nivel de servicio (tabla de la normal).

### 6.5.2. Revisión periódica (sistema P)

*(En el índice del libro aparece como “revisión continua”; el texto describe revisión periódica.)*

Se mira el inventario **cada intervalo fijo P**. Se pide hasta un **nivel objetivo T**, que debe cubrir el periodo **P** más el lead time **L** (hasta la siguiente revisión y que llegue ese pedido).

- **q variable** (se pide T menos existencias y pedidos en camino).
- **P constante**.

$$
\sigma_{P+L} = \sigma \sqrt{P+L} \qquad SS = z\,\sigma_{P+L} \qquad T = \bar{d}\,(P+L) + z\,\sigma_{P+L}
$$

El **SS** es **mayor que en Q** (misma z y σ) porque la incertidumbre dura **P+L**, no solo **L**.
