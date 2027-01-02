# Tipos de ejercicios resueltos

Cada apartado es un tipo de ejercicio. Debajo va un ejemplo breve resuelto con números.

## Tema 1. Procesos productivos

### 1.1. Leer el cursograma sinóptico de la caja fuerte

![Cursograma sinóptico de la caja fuerte](img/tema1.png)

El tiempo de proceso es el tiempo total que necesita una persona para fabricar **una** unidad. Se suman los tiempos de todas las operaciones y no se cuentan las esperas.

$$
T_p = \sum_{i=1}^{n} t_i
$$


Tareas como el secado no se suman al tiempo de proceso, porque son esperas del producto y no operaciones que haga la persona.

## Tema 2. Líneas de montaje y equilibrado

### Tiempos, balanceo y productividad

$$
T_c = \frac{1}{C}
$$

$$
\text{Takt Time} = \frac{t.\ \text{disp.}}{\text{unidades}}
$$

$$
E(\%) = \frac{\sum T_i}{N \times T_c} \times 100
$$

$$
\text{Productividad humana} = \frac{\text{cap. / turno}}{\text{turno} \times \text{persona}}
$$

$$
NME = \frac{\sum T_i}{TT}
$$


### 🧩 Problema: equilibrado de líneas de producción

Equilibrar una línea es repartir las tareas entre estaciones respetando las precedencias y el tiempo de ciclo. El objetivo es usar el menor número de estaciones y dejar el menor tiempo muerto posible.

### Helgeson y Birnie

Primero se calcula el **peso** de cada tarea: su duración más la de todas las tareas que le siguen. Luego se ordenan de mayor a menor peso. En cada estación se asigna la tarea disponible de mayor peso que quepa en el tiempo que queda y que tenga las precedentes ya hechas.


### Hoffman

En cada estación se miran solo las tareas que ya se pueden hacer, porque sus precedentes están asignadas. Entre ellas se elige la de **mayor duración** que quepa en el tiempo restante. Si hay empate, gana la que tenga más sucesoras inmediatas.

## Tema 3. Distribución funcional y superficie

### Método de Guerchet

La superficie de un taller se calcula sumando tres partes.

**Superficie estática, Ses:** suelo que ocupan la máquina y las instalaciones.

$$
S_{es}
$$

**Superficie de gravitación, Sg:** espacio de los operarios y de los materiales. **n** es el número de lados utilizados de la máquina.

$$
S_g = S_{es} \times n
$$

**Superficie de evolución, Sev:** espacio para moverse entre puestos. **K** es el coeficiente de evolución.

$$
S_{ev} = (S_g + S_{es}) \times K
$$

**Superficie total, ST:** suma de las tres superficies.

$$
S_T = S_{es} + S_g + S_{ev} = S_{es} \times (1 + n + K(1 + n))
$$


### 🧩 Problema: superficie de un taller funcional

Estos problemas piden cuánta superficie necesita una máquina o un taller en una distribución por secciones. El dato de partida es el suelo que ocupa el equipo. A esa superficie hay que añadir el espacio del operario y del material, y el espacio para circular entre puestos. El resultado es la superficie total que se reserva para ese puesto.

## Tema 4. Lean manufacturing

### 🧩 Problema: diseño de una célula en U

El problema de este tema es pasar una línea de montaje a una **célula en U**. El flujo es unidad a unidad y no se admiten stocks intermedios. El interior de la U queda libre y solo lo usan las personas. El material se deja y se retira desde fuera, sin entrar en la célula.

NO ME LO HE MIRADO

## Tema 5. Almacenes

### 🧩 Problema: diseño de almacenes

El problema de este tema es el **diseño de almacenes**. Hay que dimensionar el espacio para guardar la mercancía y organizar el flujo de entrada, almacenamiento, preparación de pedidos y salida, de modo que se aproveche la superficie y se reduzca la manipulación.

## Tema 6. Stocks de demanda independiente

### 🧩 Problema: gestión de stocks

El problema es decidir **cuánto pedir** y **cuándo pedir** un artículo cuya demanda la marca el mercado. 

### Lote económico de pedido (modelo de Wilson)

**q** es el tamaño del lote. **D** es la demanda anual. **C2** es el coste de lanzar un pedido. **C1** es el coste de mantenimiento **anual por unidad**.

$$
q = \sqrt{\frac{2\, C_2\, D}{C_1}}
$$

El número de pedidos al año es D / q

### Cuándo pedir

**d** es la demanda media por unidad de tiempo. **L** es el plazo de entrega, en las mismas unidades. **σ** es la desviación típica de la demanda en un periodo. **z** es el valor de la normal según el nivel de servicio.

En **revisión continua** se pide cuando el stock baja al punto de pedido Pp. El lote q es fijo y el tiempo entre pedidos varía.

$$
\sigma_L = \sigma \sqrt{L}
$$

$$
P_p = d\, L + z\, \sigma_L
$$

En **revisión periódica** se mira el inventario cada P y se pide hasta el nivel objetivo T. Ese nivel debe cubrir el periodo de revisión más el plazo de entrega.

$$
\sigma_{P+L} = \sigma \sqrt{P+L}
$$

$$
T = d\, (P+L) + z\, \sigma_{P+L}
$$

El tiempo medio entre pedidos, cuando el lote es el económico, es:

$$
t = \frac{q}{d}
$$

### Periodo de pedido

**P** es el tiempo entre dos revisiones o entre dos pedidos. Si el año tiene S semanas laborables y se hacen n pedidos, el intervalo en semanas es:

$$
P = \frac{S}{n}
$$

## Tema 7. Introducción a la planificación de la producción

Este tema **no tiene ejercicios** en el libro.

## Tema 8. Planificación de ventas y operaciones

### 🧩 Problema: planificación agregada

El problema es, con un pronóstico de ventas de varios meses, decidir cuánto producir, cuánto personal usar y qué inventario mantener para atender la demanda al menor coste. Se trabaja con familias de productos y con periodos de semanas, meses o trimestres.

En general depende sobretodo de lo que te diga el enunciado.

### Nivelación

Se fija un nivel de recursos y se produce lo mismo cada periodo. La demanda sube y baja alrededor de esa producción. Cuando se produce de más, se crea inventario. Cuando se produce de menos, se usa el inventario. Sirve cuando cambiar los recursos es caro o difícil, como en un hotel.

| Mes | Demanda | Prod. | Stock | Rotura stock | Coste prod. | Coste stock | Coste rotura |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ene | 250 | 450 | 200 | 10 | 135000 | 1200 | 0 |
...
| **Total** | | | | | **810000** | **7860** | **2400** |

### Persecución

Cada periodo se produce la previsión de ventas. Los recursos suben y bajan con la demanda, contratando, despidiendo u usando horas extra. **No se crea stock**. Sirve cuando cambiar la demanda es difícil y cambiar los recursos es barato, como en muchos servicios.

| Mes | Demanda | Nº trab. | Prod. TN | Prod. TE | C/D | Coste C/D | Coste prod. TN | Coste prod. TE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ene | 250 | 16 | 240 | 10 | +6 | 2400 | 75000 | 600 |
...
| **Total** | | | | | | **14000** | **816000** | **2100** |

### Mixta

Es la más usada. Se cambian la demanda y los recursos según un criterio, por ejemplo minimizar el inventario o cubrir toda la demanda. La producción va en escalones. Hay que subir la producción antes de que se agote el inventario.

| Mes | Demanda | Prod. TN | Inv. | Prod. TE | Trab. | C/D | Coste prod. TN | Coste C/D | Coste stock | Coste prod. TE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ene | 250 | 375 | 125 | 0 | 25 | +15 | 112500 | 6000 | 750 | 0 |
...
| **Total** | | | | | | | **816000** | **10600** | **2880** | **12900** |

## Tema 9. Programación maestra de la producción

### 🧩 Problema: actualización del plan maestro

Se hace un PMP con el pronóstico, el stock mínimo y el lote. Cada semana el stock es el stock anterior menos el pronóstico, más el lote si esa semana hay PMP. Si el stock fuera a bajar del mínimo, se lanza un lote.
**IMPORTANTE**: Es extraño por que en los ejercicios del siguiente tema en el PMP se pone el stock anterior menos la prevision por lo que puede quedar negativo, y se pone otra fila que es la de lanzamiento de órdenes.

**El PMP y el stock se calculan con el máximo entre pronóstico y pedidos, para no entrar en rotura.**

Ejemplo: stock inicial 20, stock mínimo 5 y lote de 30. 

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 5 | 5 | 5 | 5 | 5 | 5 | 15 | 15 | 15 | 15 | 15 | 15 |
| Stock (20) | 15 | 10 | 5 | 30 | 25 | 20 | 5 | 20 | 5 | 20 | 5 | 20 |
| PMP | 0 | 0 | 0 | 30 | 0 | 0 | 0 | 30 | 0 | 30 | 0 | 30 |

Te dicen que en la semana 1 se venden 10 y el pronóstico de las semanas 2 a 6 pasa a 10. Con el PMP antiguo, en la semana 3 el stock sería −10. Se realiza este nuevo plan

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 10 | 10 | 10 | 10 | 10 | 10 | 15 | 15 | 15 | 15 | 15 | 15 | 15 |
| Stock (20) | 10 | 0 | −10 | 10 | 0 | −10 | −25 | −10 | −25 | −10 | −25 | −10 | −25 |
| PMP | 0 | 0 | 0 | 30 | 0 | 0 | 0 | 30 | 0 | 30 | 0 | 30 | 0 |
| Stock actualizado | 10 | 30 | 20 | 10 | 30 | 20 | 5 | 20 | 5 | 20 | 5 | 20 | 5 |
| PMP actualizado | 0 | 30 | 0 | 0 | 30 | 0 | 0 | 30 | 0 | 30 | 0 | 30 | 0 |

### 🧩 Problema: disponible para pedidos

El PMP y el stock se calculan con el máximo entre pronóstico y pedidos, para no entrar en rotura. El DPP, en cambio, solo resta pedidos reales. **Se calcula en el stock inicial o en la semana en que llega un lote: a esas unidades se les restan los pedidos hasta justo antes del siguiente lote**. 

Ejemplo: stock inicial 56 y lote de 60.

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 22 | 25 | 20 | 20 | 18 | 18 | 32 | 30 | 28 | 28 | 29 | 21 |
| Pedidos | 24 | 23 | 17 | 22 | 15 | 14 | 17 | 16 | 12 | 16 | 13 | 11 |
| Stock (56) | 32 | 7 | 47 | 25 | 7 | 49 | 17 | 47 | 19 | 51 | 22 | 1 |
| PMP | 0 | 0 | 60 | 0 | 0 | 60 | 0 | 60 | 0 | 60 | 0 | 0 |
| DPP | 9 |  | 6 |  |  | 29 |  | 32 |  | 20 |  |  |
| DPP acumulado | 9 | 9 | 15 | 15 | 15 | 44 | 44 | 76 | 76 | 96 | 96 | 96 |

El DPP de la semana 1 es 56 − 24 − 23 = 9: esas 9 unidades pueden comprometerse antes del lote de la semana 3. El DPP de la semana 3 es 60 − 17 − 22 − 15 = 6.

## Tema 10. MRP: Material Requirements Planning

### 🧩 Problema: MRP

Una empresa recibe un pedido de 70 sierras para entregarlas en la semana 9. No hay inventarios. Hay que dibujar la lista de materiales y decir cuándo y en qué cantidad se lanzan las órdenes de fabricación y de compra.

| Artículo | Lead time (semanas) | Componentes |
| --- | ---: | --- |
| Sierra | 2 | A(2), B, C(3) |
| A | 1 | E(3), D |
| B | 2 | D(2), F(3) |
| C | 2 | E(2), D(2) |
| D | 1 | |
| E | 1 | |
| F | 3 | |

La estructura queda así. El número entre paréntesis es cuántas unidades hacen falta de ese hijo para una unidad del padre.

![Estructura de la sierra](img/tema10.png)

Se empieza por el producto final y se baja de nivel. Cada tabla se rellena en este orden.

**Necesidades brutas.** Es el total que se requiere esa semana, a veces será el plan de ventas, otras veces la LO de un componente.

**Necesidades netas.** Se restan las **necesidades brutas menos el stock final del periodo anterior**. Si el resultado es cero o negativo, la necesidad neta es 0.

**Entradas previstas.** Son las unidades de un pedido nuevo que llegan en ese periodo. 

**Stock final.** En la columna Inicial se escribe el stock inicial. En cada periodo:

$$
\text{Stock final} = \text{stock final anterior} + \text{entradas previstas} - \text{necesidades brutas}
$$

**Lanzamiento de órdenes.** Son los mismos valores de las entradas previstas, desplazados hacia la izquierda tantos periodos como indique el lead time.


**Sierra**

Se necesitan 70 sierras en la semana 9. El lead time es 2, así que la orden se lanza en la semana 7.

| Periodo | Inicial | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Necesidades brutas | – | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 70 |
| Entradas previstas | – | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 70 |
| Stock final periodo | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Necesidades netas | – | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 70 |
| Lanzamiento de órdenes | – | 0 | 0 | 0 | 0 | 0 | 70 | 0 | 0 |

**Nivel 1: A, B y C**

El lanzamiento de 70 sierras en la semana 7 pide 140 A, 70 B y 210 C en esa misma semana.

A tiene lead time 1, así que se lanza en la semana 6.

| Periodo | Inicial | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Necesidades brutas | – | 0 | 0 | 0 | 0 | 0 | 140 | 0 | 0 |
| Entradas previstas | – | 0 | 0 | 0 | 0 | 0 | 140 | 0 | 0 |
| Stock final periodo | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Necesidades netas | – | 0 | 0 | 0 | 0 | 0 | 140 | 0 | 0 |
| Lanzamiento de órdenes | – | 0 | 0 | 0 | 0 | 140 | 0 | 0 | 0 |

Mismo proceso para el resto de componentes y niveles

**Resultado**

Esta tabla junta el lanzamiento de órdenes de cada artículo. Sierra, A, B y C son órdenes de fabricación. D, E y F son órdenes de compra, ya que se compran al exterior, no se fabrican.

| Artículo | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Sierra | 0 | 0 | 0 | 0 | 0 | 70 | 0 | 0 |
| A | 0 | 0 | 0 | 0 | 140 | 0 | 0 | 0 |
| B | 0 | 0 | 0 | 70 | 0 | 0 | 0 | 0 |
| C | 0 | 0 | 0 | 210 | 0 | 0 | 0 | 0 |
| D | 0 | 0 | 560 | 140 | 0 | 0 | 0 | 0 |
| E | 0 | 0 | 420 | 420 | 0 | 0 | 0 | 0 |
| F | 210 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Tema 11. Planificación de la capacidad

### 🧩 Problema: MRP y cargas de trabajo

EJEMPLO PAGINA 192

Este ejercicio junta el MRP del tema 10 con la carga del CRP. Primero se calculan los lanzamientos de cada artículo. Después, la carga de un puesto en una semana es la suma de cada lanzamiento multiplicado por el tiempo total unitario de ese artículo en ese puesto. El tiempo total unitario es la preparación repartida más el tiempo de ejecución.

(Me he saltado la parte de calcular LO de cada componente)
**Tabla de Lanzamientos de los diferentes componentes**

| Semana | A | B | C | K | M | L |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 200 | 0 | 200 | 100 | 0 | 600 |
| 2 | 400 | 200 | 400 | 800 | 300 | 600 |
| 3 | 200 | 200 | 300 | 800 | 0 | 840 |
| 4 | 400 | 0 | 300 | 0 | 210 | 600 |
| 5 | 400 | 100 | 0 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 | 0 | 0 | 0 |

**Cargas.** Primero se monta la tabla de tiempos totales unitarios (realmente es copiar por que nos las dan en el enunciado, tomamos el total/unidad). 

| Componente | Puesto 101 | Puesto 141 | Puesto 152 |
| --- | ---: | ---: | ---: |
| A | 0 | 0,410 | 0,830 |
| B | 0 | 0,626 | 0 |
| C | 0,105 | 0 | 0,274 |
| K | 0,182 | 0,097 | 0 |
| M | 0 | 0 | 0,521 |
| L | 0 | 0,162 | 0 |

La carga sale de **multiplicar las dos tablas**. 

En la semana 1, el puesto 101 carga 200 × 0,105 + 100 × 0,182 = 39,20, porque solo se lanzan C y K. 

**Resultado**:

| Semana | Puesto 101 | Puesto 141 | Puesto 152 |
| --- | ---: | ---: | ---: |
| 1 | 39,20 | 188,90 | 220,80 |
| 2 | 187,60 | 464,00 | 597,90 |
| 3 | 177,10 | 420,88 | 248,20 |
| 4 | 31,50 | 261,20 | 523,61 |
| 5 | 0,00 | 226,60 | 332,00 |
| 6 | 0,00 | 0,00 | 0,00 |
| Total | 435,40 | 1561,58 | 1922,51 |

La carga más alta cae en la semana 2, en los tres puestos. El puesto 152 es el que más tiempo acumula en total, y el 101 el que menos. 

## Tema 12. Programación de la producción

### 🧩 Problema: asignación por índices con partición de órdenes

Se mecanizan 7 lotes en una jornada de 8 h. Cualquier lote puede hacerse en M1 o en M2, y se permite partir órdenes. Hay que asignar la carga y ver si hace falta un turno extra.

| | Lote | M1 (h/lote) | M2 (h/lote) |
| --- | ---: | ---: | ---: |
| P1 | 10 | 2 | 2,5 |
| P2 | 20 | 4 | 6 |
| P3 | 20 | 2 | 4 |
| P4 | 10 | 3 | 2 |
| P5 | 10 | 2 | 3 |
| P6 | 20 | 4 | 2 |
| P7 | 10 | 2 | 4 |

El índice mide cuánto peor es una máquina respecto a la más rápida para ese lote. En la máquina más rápida el índice es 0.

$$
I_{Mk} = \frac{t_{Mk} - t_{\min}}{t_{\min}}
$$

| | Índice en M1 | Índice en M2 |
| --- | ---: | ---: |
| P1 | 0 | 0,25 |
| P2 | 0 | 0,5 |
| P3 | 0 | 1 |
| P4 | 0,5 | 0 |
| P5 | 0 | 0,5 |
| P6 | 1 | 0 |
| P7 | 0 | 1 |

Cada lote se asigna primero a la máquina de índice 0. M1 queda con 12 h y M2 con 4 h, así que M1 está sobrecargada 4 h.

Para descargar M1 se pasa el lote con menor índice en M2, que es P1. La cantidad que se envía es **la menor de estas tres**:

- La sobrecarga de M1, pasada a horas de M2.
- La carga total del lote que se mueve, pasada a horas de M2.
- El tiempo libre de M2.

En el primer traslado, 2 h de P1 en M1 son 2,5 h en M2. El menor tope es la carga total de P1, así que se mueve entero. M1 baja a 10 h y M2 sube a 6,5 h.

Se va repitiendo este proceso.

### 🧩 Problema: secuenciación

La secuenciación decide el orden de los trabajos para reducir el **Cmax**. Cada método sirve para un tipo distinto de taller.

#### 1. Johnson — flujo con dos máquinas

Para piezas que pasan primero por M1 y luego por M2, busca el menor tiempo restante: si está en M1, coloca la pieza al principio; si está en M2, al final. Repite; es óptimo para minimizar el Cmax.

#### 2. CDS — flujo con más de dos máquinas

Para flujo con más de dos máquinas, crea para cada `k = 1, …, M−1` dos tiempos ficticios (suma de las primeras `k` y de las últimas `k` máquinas), aplica Johnson y calcula el Cmax real. Elige el menor; es una heurística.

#### 3. Palmer — flujo con más de dos máquinas

Para flujo con varias máquinas, calcula el índice de cada pieza y ordénalas de mayor a menor:

$$
SI_i = \sum_{j=1}^{M} (M - 2j + 1)\, P_{ij}
$$

`Pᵢⱼ` es el tiempo de la pieza `i` en la máquina `j`. Es una heurística, no garantiza el óptimo.

#### 4. Jackson — taller general con dos máquinas

Para job shop de dos máquinas, agrupa los trabajos según su ruta: `{A}` solo M1, `{B}` solo M2, `{AB}` M1→M2 y `{BA}` M2→M1. Ordena `{AB}` con Johnson normal y `{BA}` con tiempos invertidos; secuencia M1 como AB–A–BA y M2 como BA–B–AB. Es óptimo para minimizar el Cmax.