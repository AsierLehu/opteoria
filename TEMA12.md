# Resumen — Tema 12: Programación de la producción (operations scheduling)

*Fuente: Patxi Ruiz de Arbulo López (2009), **Fundamentos de Diseño de Sistemas Productivos y Planificación de la Producción** (UPV/EHU).*

## 12.1. Introducción

Programación de operaciones (Delfosse): **¿Dónde? ¿Cuándo? ¿Cómo? ¿Quién?**

- Dónde: Ingeniería / **hoja de ruta**.
- Cómo: métodos / **hoja de operaciones**.
- Quién: asignación de personas a puestos.
- Cuándo: el **MRP** da cantidades por periodo (días/semanas), pero **no** el instante de cada operación.

Quedan: **asignación/carga** de máquinas y operarios, y **secuencia** en cada puesto.

## 12.2. Sistemas de fabricación intermitente

Los productos pasan por centros en **lotes** (pedidos o agrupaciones). Diversidad, flexibilidad, cambios caros, mucho **WIP**, mano de obra cualificada, programación compleja.

1. **Taller de trabajo / mecánico:** centros por **función**, contra pedido, layout funcional (mecanizado).
2. **Taller de flujo:** centros en **serie**, a menudo contra almacén, layout por producto (pintura).

### 12.2.1. Etapas

Planificar y controlar medios y trabajos a **muy corto plazo**: fechas del MRP, no saturar centros, WIP bajo.

1. Programación  
2. Lanzamiento  
3. Control  

### 12.2.2. Programación

Asignar trabajo a un medio y fijar **orden y momento**. Criterios: **nivel de servicio** (fechas) y **costes**.

Fases: OF del MRP → CRP a capacidad infinita → programación más detallada (el CRP es aproximado) → mano de obra y máquina vs capacidad → reasignar / extras / retrasar lo menos prioritario → **secuenciar** en cada máquina → programa a **capacidad finita** (inicio/fin de cada operación).

### 12.2.3. Lanzamiento

Ordenar al operario ejecutar la OF (planos, utillaje, instante del programa).

### 12.2.4. Control

El sistema físico informa del **avance**.

## 12.3. Carga o asignación

- **Finita:** respeta la capacidad del CT.
- **Infinita:** asigna sin mirar capacidad.

Hace falta: orden de operaciones, estándares de tiempo, utillaje y materiales.

### 12.3.1. Métodos

- Asignación biunívoca: **húngaro**.
- Asignación general con capacidad, **sin** partir OF: **índices**.
- Igual **con** división de OF: **índices**.

### 12.3.2. Índices sin división

Heurístico. Primero solución “óptima” **sin** capacidad; si no es factible, se quitan sobrecargas.

Índice de tiempo de la OF i en el centro k:

$$
I_{tik} = \frac{T_{ik} - T_{i\min}}{T_{i\min}}
$$

Índice de coste:

$$
I_{cik} = \frac{C_{ik} - C_{i\min}}{C_{i\min}}
$$

(T y C incluyen preparación si la hay.)

Asignación inicial: cada OF al CT con índice **0**. Si hay sobrecarga: mover el trabajo de menor índice a un CT **ocioso** que quede factible. Repetir.

### 12.3.3. Índices con división

Misma idea, pero se puede **partir** una OF. Al CT ocioso se manda el mínimo de: lo que hace falta para quitar sobrecarga; toda la OF; lo que cabe en el ocioso.

Dividir suele bajar el coste de proceso, pero **no cuenta preparaciones** extra: en la práctica puede ser infactible.

### 12.3.4. Índice de coste vs tiempo

Con índice de **coste** puede no quedar CT ocioso y sí sobrecarga (capacidad muy justa). Entonces conviene índice de **tiempo** (más chance de factible, a veces más caro). Hay que fijar el objetivo: coste directo vs capacidad.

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
