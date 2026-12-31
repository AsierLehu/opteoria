## 12.1. Introducción

Programación de operaciones : **¿Dónde? ¿Cuándo? ¿Cómo? ¿Quién?**

Quedan: **asignación/carga** de máquinas y operarios, y **secuencia** en cada puesto.

## 12.2. Sistemas de fabricación intermitente

Los productos pasan por centros en **lotes** (pedidos o agrupaciones). 
Los sistemas de Fabricación intermitente, pueden dividirse en dos tipos de sistemas:

1. **Taller de trabajo / mecánico:** centros por **función**, contra pedido, layout funcional.
2. **Taller de flujo:** centros en **serie**, a menudo contra almacén, layout por producto.

### 12.2.1. Etapas


1. Programación  
2. Lanzamiento  
3. Control  

## 12.3. Carga o asignación

procedimientos de carga o asignación se clasifican en finitos e infinitos:
- **Finita:** respeta la capacidad del Centro de Trabajo (CT).
- **Infinita:** asigna sin mirar capacidad.

Hace falta: orden de operaciones, estándares de tiempo, utillaje y materiales.

### 12.3.1. Métodos

Son formas distintas de repartir órdenes de fabricación entre centros de trabajo.

**CREO QUE ESTO NO LO HEMOS DADO, EN LOS EJERCICIOS AL MENOS NO SE USA NI MENCIONA**

- Asignación biunívoca: **húngaro**. Cada orden va a un solo centro, y cada centro recibe una sola orden.

- Asignación general con capacidad, **sin** partir OF: **índices**. Un centro sí puede recibir varias órdenes
- Igual **con** división de OF: **índices**. Es el mismo problema que el anterior pero una orden sí se puede partir entre varios centros.


**IMPORTANTE** Lo que se ve en el ejemplo de justo abajo es el que vimos en clase y corresponde al "método de los índices con división de órdenes de fabricación (OF)" es decir cuando un centro de trabajo (CT) puede recibir varias OF y estas además se pueden partir.
Es el punto 12.3.3, en el ejemplo está explicado de forma algo liosa pero es lo mismo que en el ejemplo de abajo.

### EJEMPLO QUE VIMOS EN CLASE
![Enunciado ej 1 tema 12, pagina 217](img\tema12.png)


Se van a mecanizar 7 lotes de piezas distintas en una jornada de **8 h**. Hay dos máquinas, M1 y M2, y cualquier lote puede hacerse en cualquiera de ellas. Se permite **partir** órdenes. El objetivo es asignar la carga y, si no cabe en 8 h, ver si hace falta un turno extra. Cada máquina tarda un tiempo distinto en fabricar cada pieza.

Los tiempos por unidad y por lote son estos:

| | Lote | M1 (h/ud) | M2 (h/ud) | M1 (h/lote) | M2 (h/lote) |
| --- | ---: | ---: | ---: | ---: | ---: |
| P1 | 10 | 0,2 | 0,25 | 2 | 2,5 |
| P2 | 20 | 0,2 | 0,3 | 4 | 6 |
| P3 | 20 | 0,1 | 0,2 | 2 | 4 |
| P4 | 10 | 0,3 | 0,2 | 3 | 2 |
| P5 | 10 | 0,2 | 0,3 | 2 | 3 |
| P6 | 20 | 0,2 | 0,1 | 4 | 2 |
| P7 | 10 | 0,2 | 0,4 | 2 | 4 |

#### 1. Índices de tiempo

PARA P1 EN M1:
P1 (el lote de 10 unidades) tarda 2 h en M1 y 2,5 h en M2.

Se toma el tiempo que tarda M1 en P1, se resta el menor entre el tiempo en M1 y M2, y se divide entre el mínimo. 
Siempre quedará 0 en la máquina más rápids y un valor positivo en la máquina más lenta.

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


#### 2. Primera asignación

Cada lote se asigna a la máquina con índice 0 (la más eficiente), sin mirar todavía la capacidad. Y se hace la siguiente tabla, en la que ponemos cuanto tiempo consume fabricar eso en la máquina:

| | M1 | M2 |
| --- | ---: | ---: |
| P1 | 2 | |
| P2 | 4 | |
| P3 | 2 | |
| P4 | | 2 |
| P5 | 2 | |
| P6 | | 2 |
| P7 | 2 | |
| Carga asignada | 12 | 4 |
| Capacidad disponible | 8 | 8 |
| Desviación | −4 | 4 |

M1 está sobrecargada 4 h y M2 tiene 4 h ociosas, así que la asignación **no es factible**.

#### 3. Primer traslado: P1 de M1 a M2

Vamos a la tabla de índices de tiempo.
Entre los lotes que están en M1, el de **menor índice en M2** es P1, con índice 0,25. Se intenta pasar P1 a M2.

Como las dos máquinas no tardan lo mismo, hay que pasar las horas de una a otra con la relación de P1: 2 h en M1 equivalen a 2,5 h en M2.

La cantidad a enviar es la menor de estas tres (hay que ver que no sobrepase ninguno de estos límites,m a la que lo piensas le ves el sentido a estos límites):

- **A. La Sobrecarga de la máquina sobrecargada (M1):** 4 h en M1, que en M2 serían 4 × 2,5 / 2 = **5 h**.
- **B. Carga total de P1, es decir, todo lo que se produce de P1:** 2 h en M1, que en M2 son 2 × 2,5 / 2 = **2,5 h**.
- **C. Lo que admite M2:** 4 h ociosas en M2, que en M1 equivalen a 4 × 2 / 2,5 = **3,2 h**.

El tope más restrictivo es **B**, así que se traspasa, quedando la tabla de la segunda asignación así:

| | M1 | M2 |
| --- | ---: | ---: |
| P1 | 0 | 2,5 |
| ... | ... | ... |
| Carga asignada | 10 | 6,5 |
| Capacidad disponible | 8 | 8 |
| Desviación | −2 | 1,5 |

M1 sigue sobrecargada 2 h y M2 solo tiene 1,5 h libres, así que todavía **no es factible**.

#### 4. Segundo traslado: parte de P5 de M1 a M2

Los menores índices en M2 entre los lotes que siguen en M1 son P2 y P5, ambos con índice 0,5. En clase se elige **P5**.

La relación de P5 es 2 h en M1 por 3 h en M2.

- **A. Sobrecarga de M1:** 2 h en M1, que en M2 serían 2 × 3 / 2 = 3 h.
- **B. Carga total de P5:** 2 h en M1, que en M2 son 3 h.
- **C. Lo que admite M2:** 1,5 h ociosas en M2, que en M1 equivalen a 1,5 × 2 / 3 = 1 h.

El tope más restrictivo es **C**. Se pasan a M2 **1 h** de trabajo de P5 medido en M1, que ocupan 1 × 3 / 2 = 1,5 h en M2. P5 queda partido: 1 h en M1 y 1,5 h en M2.

| | M1 | M2 |
| --- | ---: | ---: |
| P1 | 0 | 2,5 |
| P5 | 1 | 1,5 |
| ... | ... | ... |
| Carga asignada | 9 | 8 |
| Capacidad disponible | 8 | 8 |
| Desviación | −1 | 0 |

M2 queda sin tiempo ocioso y M1 sigue 1 h por encima de 8 h. Sin **hora extra** en M1 no se puede terminar la jornada.
ES DECIR ES IMPOSIBLE FABRICAR TODOS LOS PRODUCTOS SIN AÑADIR HORAS EXTRA O ALGUNA OTRA SOLUCIÓN.

## 12.4. Secuenciación

La secuenciación decide el **orden** en que se hacen los trabajos en cada centro. Importa porque los recursos son limitados: si se elige mal el orden, se forman colas y **atascos**.

Probar todas las secuencias posibles no es práctico. Por eso hay dos caminos. Los métodos **óptimos** dan la mejor secuencia, pero solo existen para pocos problemas y para tamaños pequeños. En el resto se usan métodos **heurísticos**, que dan una buena secuencia aproximada.

Al evaluar una secuencia se miran sobre todo dos objetivos, que a menudo chocan entre sí:

- Minimizar el **tiempo de flujo**, es decir, el tiempo que un trabajo permanece en el taller, y con él el **Cmax**, instante en que termina el último trabajo.
- Cumplir las **fechas de entrega**, evitando que los trabajos acaben tarde.


### 12.4.3. Taller de flujo

En el taller de flujo todas las piezas pasan por las máquinas en el mismo orden.

### Johnson

Johnson resuelve el caso de **n piezas y 2 máquinas** (`n/2/F/Cmax`). Es óptimo para minimizar el instante en que termina el último trabajo en M2.

1. Se coge el **menor** tiempo de toda la tabla, esté en M1 o en M2. Si hay empate, vale cualquiera.
2. Si ese tiempo es de **M1**, la pieza se coloca antes de todas las que faltan por añadir. Si es de **M2**, se coloca después de todas las que faltan por añadir. Es decir, la primera pieza que tomemos de M1 irá siempre la primera.
3. Se quita esa pieza y se repite hasta ordenarlas todas.

**Ejemplo.** Tiempos: M1 = (5, 1, 9, 3, 10) y M2 = (2, 6, 7, 8, 4) para P1 a P5.

- El menor tiempo es 1, de P2 en M1, así que P2 va la primera.
- El siguiente menor es 2, de P1 en M2, así que P1 va la última.
- Luego 3, de P4 en M1, así que P4 va detrás de P2.
- Luego 4, de P5 en M2, así que P5 va delante de P1.
- Queda P3 en el hueco central.

La secuencia es **P2 – P4 – P3 – P5 – P1**.

### CDS

CDS (Campbell, Dudeck y Smith, 1970) extiende Johnson a un taller de flujo con **más de 2 máquinas**. Para cada valor `k = 1, …, M−1` se inventan dos máquinas ficticias:

$$
T(1,i,k) = \sum_{j=1}^{k} P_{ij}
$$

$$
T(2,i,k) = \sum_{j=M-k+1}^{M} P_{ij}
$$

`T(1,i,k)` suma los tiempos de la pieza i en las k primeras máquinas. `T(2,i,k)` suma los tiempos en las k últimas. 

Sobre esas dos columnas se aplica Johnson y se calcula el Cmax real de esa secuencia. Se elige el k que dé el **menor Cmax**.
Es decir tomamos las 2 columnas de k=1 y lo tomamos como si fueran los tiempos y aplicamos el algoritmo Jhonson. Luego lo mismo para k=2 y demás.

**Ejemplo.** Tres piezas y tres máquinas:

| | M1 | M2 | M3 |
| --- | ---: | ---: | ---: |
| P1 | 3 | 2 | 1 |
| P2 | 1 | 4 | 2 |
| P3 | 2 | 1 | 3 |

Para `k = 1`, las máquinas ficticias son M1 y M3. Johnson nos da la secuencia **P2 – P3 – P1**, con Cmax = 11.

Para `k = 2`, la primera ficticia suma M1+M2 y la segunda suma M2+M3: P1 queda (5, 3), P2 queda (5, 6) y P3 queda (3, 4). Johnson da la secuencia **P3 – P2 – P1**, con Cmax = 10.

Se elige la secuencia de `k = 2`, porque 10 es menor que 11.

### Palmer

Palmer sirve para **n piezas y más de 2 máquinas**. Da más prioridad a las piezas cuyo tiempo **baja** al avanzar de máquina, y menos prioridad a las piezas cuyo tiempo **sube**. El índice de cada pieza es:

$$
SI_i = \sum_{j=1}^{M} (M - 2j + 1)\, P_{ij}
$$

Se ordenan las piezas de **mayor a menor** índice `SI`.

**Ejemplo.** 

| | M1 | M2 | M3 | SI |
| --- | ---: | ---: | ---: | ---: |
| P1 | 4 | 2 | 1 | 6 |
| P2 | 1 | 3 | 5 | −8 |
| P3 | 2 | 2 | 2 | 0 |

El orden de Palmer es **P1 – P3 – P2**: primero la pieza que empieza lenta y acaba rápida, y al final la que empieza rápida y acaba lenta.

### 12.4.4. Taller general, dos máquinas

### Jackson para taller general de dos máquinas

En el taller general, o job shop, cada trabajo puede tener su propia ruta. El caso de **dos máquinas** (`n/2/J/Cmax`) es el único taller general con procedimiento **óptimo**. Los trabajos se parten en cuatro grupos:

- **{A}:** solo pasan por M1.
- **{B}:** solo pasan por M2.
- **{AB}:** primero M1 y después M2.
- **{BA}:** primero M2 y después M1.

{AB} se ordena con Johnson usando los tiempos (M1, M2). {BA} se ordena con Johnson usando los tiempos al revés, (M2, M1), porque esos trabajos empiezan en M2. El orden interno de {A} y de {B} no cambia el Cmax.

Después se monta una secuencia distinta en cada máquina, sin alterar el orden ya fijado dentro de cada grupo:

- En **M1:** primero {AB}, después {A} y por último {BA}.
- En **M2:** primero {BA}, después {B} y por último {AB}.

**Ejemplo.**

| Trabajo | Ruta | Tiempo en M1 | Tiempo en M2 |
| --- | --- | ---: | ---: |
| A1 | solo M1 | 3 | — |
| B1 | solo M2 | — | 2 |
| AB1 | M1 → M2 | 2 | 4 |
| AB2 | M1 → M2 | 5 | 1 |
| BA1 | M2 → M1 | 2 | 3 |
| BA2 | M2 → M1 | 4 | 1 |

Johnson en {AB} deja **AB1 – AB2**, porque AB2 tarda solo 1 en M2 y debe ir al final. Johnson en {BA}, mirando primero M2, deja **BA2 – BA1**, porque BA2 tarda solo 1 en M2 y debe ir al principio.

Las secuencias quedan así:

- **M1:** AB1 – AB2 – A1 – BA2 – BA1
- **M2:** BA2 – BA1 – B1 – AB1 – AB2


### Cmax

El **Cmax** es el instante en que termina el **último** trabajo de la secuencia. También se llama tiempo total de fabricación o *makespan*. No es la suma de todos los tiempos: hay esperas, porque una máquina puede estar ocupada y un trabajo puede tener que esperar a que acabe su operación anterior.

Se usa cuando el objetivo es **acabar todo el lote lo antes posible**. En la notación, la última letra lo indica:

**Ejemplo.** Tres piezas, dos máquinas y la secuencia **P3 – P2 – P1**. Los tiempos de proceso son:

| | M1 | M2 |
| --- | ---: | ---: |
| P1 | 3 | 2 |
| P2 | 2 | 4 |
| P3 | 1 | 3 |

El calendario se monta con las máquinas a la izquierda y las órdenes arriba, en el orden de la secuencia. Cada celda indica solo el instante de **fin**:

| | P3 | P2 | P1 |
| --- | ---: | ---: | ---: |
| M1 | 1 | 3 | 6 |
| M2 | 4 | 8 | 10 |

En M1 las piezas se encadenan sin espera. En M2, P3 puede empezar en 1, justo al salir de M1. P2 sale de M1 en 3, pero M2 sigue ocupada hasta 4, así que espera y termina en 8. P1 sale de M1 en 6, pero M2 sigue ocupada hasta 8, así que termina en 10.

El último trabajo acaba en el instante 10, así que **Cmax = 10**.