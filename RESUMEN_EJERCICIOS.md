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


### **Problema de Equilibrado de lineas de produccion**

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


### **Problema de superficie de un taller funcional**

Estos problemas piden cuánta superficie necesita una máquina o un taller en una distribución por secciones. El dato de partida es el suelo que ocupa el equipo. A esa superficie hay que añadir el espacio del operario y del material, y el espacio para circular entre puestos. El resultado es la superficie total que se reserva para ese puesto.

## Tema 4. Lean manufacturing

### **Problema de diseño de una célula en U**

El problema de este tema es pasar una línea de montaje a una **célula en U**. El flujo es unidad a unidad y no se admiten stocks intermedios. El interior de la U queda libre y solo lo usan las personas. El material se deja y se retira desde fuera, sin entrar en la célula.

NO ME LO HE MIRADO

## Tema 5. Almacenes

### **Problema de diseño de almacenes**

El problema de este tema es el **diseño de almacenes**. Hay que dimensionar el espacio para guardar la mercancía y organizar el flujo de entrada, almacenamiento, preparación de pedidos y salida, de modo que se aproveche la superficie y se reduzca la manipulación.

## Tema 6. Stocks de demanda independiente

### **Problema de gestión de stocks**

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

### **Problema de planificación agregada**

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
