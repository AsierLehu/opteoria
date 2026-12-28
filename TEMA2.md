
## 2.1. Introducción

En este capítulo se estudian las cadenas de montaje (líneas de producción) y su equilibrado.

La **cadena de montaje** es una distribución en planta en la que las máquinas se colocan **en el mismo orden** en que se fabrica el producto o familia de productos. Al estar próximas, el recorrido interno es corto, se minimiza el transporte y se puede trabajar en **flujo de lotes unitarios**.

Históricamente, Eli Whitney introdujo en 1799 el sistema americano de manufactura con partes intercambiables. La idea de línea no era nueva: el Arsenal de Venecia producía un barco al día con partes premanufacturadas. En 1913 Henry Ford instaló la primera línea de montaje móvil para bajar costes y permitir la producción masiva (Capacho y Pastor, 2004).

## 2.2. Conceptos

### Takt time

Es el **tiempo de ciclo al que se debe producir para satisfacer la demanda del cliente**. Es el parámetro de diseño de una línea o cadena de montaje.

- Si el ciclo de la línea es **inferior** al takt time → sobra capacidad y hay que parar parte de la jornada para no producir de más.
- Si el ciclo es **superior** al takt time → no se cubre la demanda.

$$
\text{Takt time} = \frac{\text{Tiempo disponible diario}}{\text{Unidades a producir diarias}}
$$

**Ejemplo:** demanda 200 ud/día; un turno de 8 h con 20 min de descanso → tiempo disponible **27 600 s/día**.

$$
\text{Takt time} = \frac{27\,600}{200} = 138\text{ s/ud} = 2{,}3\text{ min/ud}
$$

### Capacidad

Es el inverso del tiempo de ciclo del proceso (tc): cantidad máxima que el proceso puede producir en un periodo.

Con tc = 138 s: capacidad horaria = 3600/138 ≈ **26 ud**; capacidad por turno (8 h) = **208 ud**.

### Productividad

Cantidad producida en relación con los recursos utilizados (unidades por unidad de tiempo y por recurso). En el ejemplo, con 3 trabajadores:

$$
\text{Productividad humana} = \frac{208}{3} \approx 69\text{ ud / (turno} \times \text{persona)}
$$

### Ejercicios de concepto del texto

1. Tiempo de proceso 40 s y 1 persona: calcular capacidad y productividad.
2. Igual, pero 2 personas con 20 s asignados a cada una.
3. Línea de 4 puestos (tiempos 30, 12, 18 y 40) y rediseño para subir la productividad.

## 2.3. Tipo de líneas de montaje

Clasificación según Capacho y Pastor (2004).

### Según el producto que fabrican

| Tipo | Descripción | Ejemplos |
| --- | --- | --- |
| **Monomodelo** | Un solo producto; las estaciones repiten las mismas tareas | Carrocerías especializadas; montaje de vagones |
| **Multimodelo** | Varios modelos en la misma línea, **por lotes** (hay preparación entre lotes) | Envasado de detergentes; fabricación de bastidores |
| **Mixtas** | Varios modelos en la misma línea, **unidad a unidad** | Montaje de vehículos |

### Según la arquitectura de la línea

- **Serial:** estaciones simples en serie; el producto pasa de una a otra (p. ej. cinta transportadora).
- **Con estaciones en paralelo:** dos o más puestos realizan las mismas operaciones en paralelo.
- **Líneas paralelas:** varias líneas en paralelo; útil con múltiples modelos (un modelo o familia por línea).
- **De dos lados:** dos líneas seriales en paralelo para trabajar ambos lados de un producto grande (puertas, ruedas o espejos en automoción).
- **En U:** típicas del *Just in Time*.

### 2.3.1. Ejemplo: línea de montaje de bastidores

Línea de 9 zonas, paso 5,7 m, longitud total 51,3 m, ciclo actual 163,8 s, 10 operarios. Capacidad a 2 turnos: 292 ud/día y 65 700 ud/año. Incluye troquelado, montaje de amortiguador, frenos, eje, barras de torsión y tubos de freno, más *checkman*.

## 2.4. Equilibrado de líneas de producción

Consiste en **distribuir las tareas** de ensamblaje entre las estaciones de la línea.

En los problemas clásicos se busca el **mínimo número de estaciones** o el **ciclo mínimo** para un conjunto de tareas, respetando precedencias y maximizando una medida de eficiencia.

Una línea está **equilibrada** si, usando los recursos al máximo, la suma de tiempos libres es lo más pequeña posible. Si todas las estaciones tienen **exactamente el mismo tiempo**, hay **equilibrio perfecto** (casi nunca se consigue). Si no, la producción efectiva la marca la estación más lenta (**cuello de botella**).

La producción en línea sincroniza los ritmos asignando a cada puesto el mismo tiempo de ciclo (**Tc**). Ese Tc determina cuántos recursos (puestos, personas, máquinas) hacen falta para la capacidad deseada (inversa de Tc).

### 2.4.1. La cuestión del equilibrado

El **equilibrado** asigna tareas a estaciones a lo largo de la línea, cumpliendo restricciones, igualando lo más posible las cargas una vez fijado **Tc** y **minimizando el número de puestos**.

Pasos:

1. Identificar tareas, tiempos, recursos y orden lógico (precedencias).
2. Calcular el **número mínimo de estaciones (NME)** a partir del takt time (tiempo máximo permitido por estación para cubrir la demanda):

$$
\text{NME} = \frac{\sum T_i}{TT}
$$

Si no es entero (lo habitual), se **redondea al entero superior**.

Eficiencia:

$$
E(\%) = \frac{\sum T_i}{N \times T_c} \times 100
$$

donde Ti es el tiempo de la tarea i, TT el takt time, N el número de estaciones y Tc el tiempo de ciclo.

### 2.4.2. Métodos de equilibrado: algoritmos heurísticos y equilibrado intuitivo

#### 2.4.2.1. Algoritmo de Helgeson y Birnie

Prioriza las tareas por un **peso**: duración propia más la de todas las que le siguen. Se asignan primero las más alejadas del final, es decir, las de mayor peso, siempre que estén disponibles las precedentes (Suñé, 2004).

**Preproceso**

- Calcular el peso de cada tarea (duración propia + duraciones de las sucesoras).
- Ordenar las tareas de mayor a menor peso.

**Proceso**

1. **Inicialización:** abrir estación 1 con tiempo disponible TD = Tc.
2. **Candidatas:** para la estación j abierta, listar tareas no asignadas, con precedentes ya asignadas y duración ≤ TD.
3. **Test de cierre:** si no hay candidatas, ir al paso 6.
4. **Asignación:** si hay una sola candidata, asignarla; si hay varias, asignar la de **mayor peso**.
5. **Actualización:** restar a TD la duración asignada. Si TD = 0, ir al paso 6; si no, volver al paso 2.
6. **Cierre:** cerrar la estación j. El TD restante es el **tiempo muerto**.
7. **Bucle:** si quedan tareas, abrir estación j+1 con TD = Tc y volver al paso 2.

#### 2.4.2.2. Método de Hoffman

1. De las **tareas asignables** (sin precedentes pendientes), elegir la de **mayor duración**. Si no “entra” en el puesto, tomar la siguiente que entre, sin incumplir precedencias.
2. Empates: gana la que tenga **más sucesoras inmediatas**.
3. Si una operación dura más que el ciclo, hay que **duplicar** (o triplicar) el puesto que la integra.

## 2.5. Equilibrado y sincronización de procesos

Cuando intervienen varios subprocesos, hay que equilibrarlos y sincronizarlos para un flujo tipo producción ajustada (Suñé et al., 2004).

### Equilibrado de capacidad: necesario pero no suficiente

Los procesos se enlazan como **cliente–proveedor**. El flujo es una cadena que **tira** desde el cliente final (*flujo tirado*): cada instalación debe abastecer exactamente la demanda de su cliente.

Si todas las capacidades coinciden y están ajustadas a la demanda, el proceso está **perfectamente equilibrado** (análogo al equilibrado de una línea).

- **Necesario:** si las capacidades no coinciden aparecen *stocks* intermedios o producto acabado de más, o se infrautilizan instalaciones.
- **No suficiente:** el diseño y el tipo de procesos enlazados pueden generar *stock* en curso aunque las capacidades coincidan.

### Procesos y *stock* en curso

Causas habituales del *stock* en curso: tecnología, diferencia de capacidades, sincronización entre procesos de distinta naturaleza, tiempos de preparación elevados y diseño del proceso.
