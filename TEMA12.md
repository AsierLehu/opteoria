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

La cantidad a enviar es la menor de estas tres (hay que ver que no sobrepase ninguno de estos límites):

- **A. La Sobrecarga de la máquina sobrecargada (M1):** 4 h en M1, que en M2 serían 4 × 2,5 / 2 = **5 h**.
- **B. Carga total de P1:** 2 h en M1, que en M2 son 2 × 2,5 / 2 = 2,5 h.
- **C. Lo que admite M2:** 4 h ociosas en M2, que en M1 equivalen a 4 × 2 / 2,5 = 3,2 h.

El tope más restrictivo es **B**: P1 cabe entero en M2. Se traslada todo P1.

| | M1 | M2 |
| --- | ---: | ---: |
| P1 | 0 | 2,5 |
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
| Carga asignada | 9 | 8 |
| Capacidad disponible | 8 | 8 |
| Desviación | −1 | 0 |

M2 queda justa y M1 sigue 1 h por encima de 8 h. Sin **hora extra** en M1 no se puede terminar la jornada.

## 12.4. Secuenciación

Orden de los trabajos en cada centro (ligado al **atasco**). Enumerar n! (1 máquina) o (n!)^m (job shop) es inviable. Óptimos: pocos problemas y tamaños pequeños; el resto, **heurísticos**.

Objetivos (a menudo contrapuestos): minimizar **flujo / Cmax** vs cumplir **fechas de entrega**.

*(12.4.1 terminología y 12.4.2 reglas de prioridad: no entran.)*

### 12.4.3. Taller de flujo

**Johnson (n piezas, 2 máquinas, n/2/F/Cmax).** Óptimo para minimizar el fin del último trabajo en M2.

1. Coger el **menor** tiempo de la tabla (M1 o M2; empate: cualquiera).
2. Si es de **M1**, al **principio** de lo que queda; si es de **M2**, al **final**.
3. Quitar el pedido y repetir.

Ejemplo: M1 = (5, 1, 9, 3, 10), M2 = (2, 6, 7, 8, 4) → **P2 – P4 – P3 – P5 – P1**.

**CDS** (Campbell–Dudeck–Smith, 1970): Johnson extendido a M > 2. Para cada k = 1…M−1:

$$
T(1,i,k) = \sum_{j=1}^{k} P_{ij}
$$

$$
T(2,i,k) = \sum_{j=M-k+1}^{M} P_{ij}
$$

Johnson sobre esos dos “máquinas”; se elige el k de **menor Cmax**.

**Palmer (1965):** prioridad a quien el tiempo **crece** de una máquina a la siguiente.

$$
SI_i = \sum_{j=1}^{M} (M - 2j + 1)\, P_{ij}
$$

### 12.4.4. Taller general, dos máquinas (n/2/J/Cmax)

Único job shop con procedimiento **óptimo**. Partir en:

- {A}: solo M1  
- {B}: solo M2  
- {AB}: M1 luego M2  
- {BA}: M2 luego M1  

{AB} y {BA} se ordenan con **Johnson**. {A} y {B}: orden irrelevante para Cmax.

- M1: {AB} → {A} → {BA}  
- M2: {BA} → {B} → {AB}  
