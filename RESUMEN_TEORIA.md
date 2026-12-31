# Resumen de teoría

*Fundamentos de Diseño de Sistemas Productivos y Planificación de la Producción* (Patxi Ruiz de Arbulo López, UPV/EHU, 2009).

No entran: 8.5 análisis-ejemplo; 11.2 factores globales; 11.3 listas de capacidad; 11.4.3 ejemplo 2; 12.4.1 terminología; 12.4.2 reglas de prioridad.


# Resumen — Tema 1: Los procesos productivos

## 1.1. ¿Qué es un proceso?

Un **proceso** es un conjunto de actividades enlazadas entre sí que transforman uno o más *inputs* (entradas) para generar un *output* (resultado). En el ámbito industrial, un **proceso productivo** organiza **personas, método, máquinas y materiales** para convertir materias primas o semielaborados en un producto acabado de mayor valor.

Dentro del proceso se distinguen dos tipos de actividades: las de **valor añadido** (hacen avanzar al producto hacia su función final) y las que **no añaden valor**, consideradas **derroches o despilfarros** que deben eliminarse o minimizarse. Según Fujio Cho (Toyota), despilfarro es todo lo que excede la cantidad mínima esencial de equipo, materiales, piezas, espacio y tiempo del operario para añadir valor al producto.

Taiichi Ohno identificó **siete tipos de despilfarros**:

- **Sobreproducción:** producir antes o más de lo solicitado por el mercado, generando costes de personal, energía, *stocks* y espacio innecesario (considerado por Toyota uno de los peores y más frecuentes).
- **Tiempos de espera:** paros o inactividad de operarios y materiales causados por descoordinación o asincronía entre operaciones.
- **Transporte:** distancias excesivas e innecesarias y manipulaciones extra derivadas de una mala distribución en planta.
- **Proceso:** uso de métodos ineficientes, consumo innecesario de recursos, mal aprovechamiento de economías de escala o falta de normalización.
- **Existencias (*stock*):** uno de los despilfarros más importantes y fuente indirecta del resto; genera costes de capital, espacio, transporte y manipulación.
- **Movimientos:** desplazamientos innecesarios de los operarios entre puestos o en busca de materiales, herramientas, pedidos o papeles.
- **Defectos en los productos:** implican desechar o reprocesar piezas, además de provocar paros, esperas y tareas de detección de fallos.

## 1.2. La ingeniería y los procesos

La **ingeniería de procesos** es la especialidad de la ingeniería industrial encargada del diseño, gestión, puesta en marcha y mejora de los procesos productivos que materializan un producto. El manual distingue dos funciones tradicionales:

- **Ingeniería de producto:** define la funcionalidad final, el diseño detallado y la tecnología necesaria para producirlo (área de I+D).
- **Ingeniería de proceso:** determina cómo se fabricará el producto ya diseñado, qué secuencia seguirá y qué herramientas o tecnologías requiere (área de Industrialización y Producción).

Actualmente se aplica la **ingeniería concurrente**, donde ingenieros de producto y de proceso trabajan juntos y en paralelo desde las fases iniciales de definición. Esto acorta el ciclo de desarrollo, reduce los costes de fabricación y eleva la calidad al prevenir problemas productivos desde el diseño.

## 1.3. Representación gráfica de los procesos

Para describir los procesos de forma estandarizada existen gráficos que solo recogen la secuencia de los hechos y otros que además incorporan escala temporal, junto con un grupo específico de diagramas de movimiento:

| Categoría | Gráficos y diagramas incluidos |
| --- | --- |
| **Solo sucesión de los hechos** | Cursograma sinóptico o diagrama de proceso; cursograma analítico del operario, del material y del equipo |
| **Con escala de tiempo** | Diagrama de actividades múltiples; simograma |
| **Indican movimiento** | Diagrama de recorrido; diagrama de hilos; ciclograma; cronociclograma; gráfico de trayectoria |

### 1.3.1. Símbolos utilizados en los cursogramas

Todas las actividades de un proceso se representan con **cinco símbolos** propuestos por Taylor (*Shop Management*), estandarizados por la ASME y homologados por la OIT:

| Actividad | Significado | Símbolo estándar |
| --- | --- | --- |
| **Transporte** | Desplazamiento del producto de un lugar a otro | Flecha (→) |
| **Almacenaje (*stock*)** | Depósito del producto en un lugar fijo durante un periodo | Triángulo invertido (▽) |
| **Espera** | Parada breve entre una operación y otra | Letra **D** |
| **Control** | Inspección de cualquier tipo (habitualmente calidad) | Cuadrado / rectángulo (□) |
| **Valor añadido** | Transformación que aporta valor al producto | Círculo (○) |

### 1.3.2. Cursograma sinóptico o diagrama de proceso

Ofrece una **visión general** de cómo se suceden las principales operaciones e inspecciones del proceso (ilustrado en el tema mediante el montaje de una caja metálica a partir de sus subprocesos de base y tapa).

### 1.3.3. Tipos de diagramas de procesos

Según el estándar japonés **JIS Z 8206** (Ishiwata, 2000), existen cuatro configuraciones:

- **Lineal:** toda la secuencia de pasos sigue una única línea (ej.: determinación de materia particulada en aire mediante pesada y muestreo de filtros).
- **Convergente:** varios componentes se fabrican en paralelo y convergen en una línea principal (ej.: montaje de una caja fuerte uniendo base pintada y tapa con bisagras).
- **Ramificado:** inverso al convergente; la línea principal se divide en varias ramas (ej.: separación de impurezas del agua por flotación hacia tanques distintos).
- **Compuesto:** una línea se bifurca y vuelve a converger en otro punto. Admite dos variantes:
  - *Retorno al mismo punto de salida:* bucle de reproceso o corrección (ej.: fabricación de resina, donde se añade reactivo A y se reacciona de nuevo si la viscosidad no cumple especificación).
  - *Retorno aguas abajo:* desvío opcional hacia operaciones adicionales (ej.: elaboración de codos de acero con eliminación de rebabas solo si se detectan en la inspección visual).

### 1.3.4. Cursograma analítico

Definido por la OIT como el diagrama que muestra la trayectoria detallada de un producto señalando **todos** los hechos sujetos a examen mediante su símbolo correspondiente. Sirve para profundizar tras trazar el diagrama de proceso; el texto lo ejemplifica con la fabricación de microturbinas de gas, combinando un esquema en planta con una tabla que registra paso, operación, máquina, distancia (m), tiempo (min), número de operarios y símbolo.

## 1.4. Modelos básicos de distribución en planta

La **distribución en planta** (*layout*) es la disposición física de los procesos en la fábrica. Existen dos modelos básicos:

- **Funcional o por talleres** (orientada al proceso; *nota: el texto original contiene una errata y escribe "producto" en la primera mención*): agrupa los puestos según el tipo de operación que realizan (prensas, taladros, soldadura, etc.).
- **Lineal** (orientada al producto): coloca los puestos en la misma secuencia operativa que sigue el producto.

### 1.4.1. Características comparativas

| Característica | Distribución funcional (talleres) | Distribución lineal |
| --- | --- | --- |
| **Flujo e itinerario** | Recorridos complejos y distintos según cada producto; mucha manipulación interna | Flujo continuo siguiendo la secuencia de operaciones (habitualmente con cintas transportadoras) |
| **Maquinaria e inversión** | Equipos de propósito general, muy flexibles | Equipos y herramientas muy especializados; requiere grandes inversiones |
| **Operarios** | Alta cualificación y especialización | Baja cualificación; tareas repetitivas y estandarizadas |
| **Gestión y ritmo** | Planificación y control difíciles; cambios de utillaje, desequilibrios y cuellos de botella (ritmo lento) | Pocas esperas si está equilibrada; una avería detiene toda la cadena |
| **Ventajas** | Gran variedad y flexibilidad; permite lotes pequeños | Tiempo de proceso bajo y despilfarros mínimos |
| **Inconvenientes** | Tiempo de proceso largo y elevada cantidad de despilfarros | Producción muy homogénea (baja variedad) y necesidad de altos volúmenes |

## 1.5. La matriz producto-proceso

Para alinear el tipo de producto y su mercado con el proceso productivo adecuado se utiliza la **matriz producto-proceso** de Hayes y Wheelwright (adaptada junto con Cuatrecasas y Womack). En la diagonal principal se sitúan las combinaciones coherentes entre producto y flujo:

| Patrón de flujo (proceso) | Producto (variedad / volumen) | Tipo de proceso | Enfoque |
| --- | --- | --- | --- |
| **Flujo muy variado** | Muy elevada / muy bajo | Proyectos | Artesanal / *Craft* |
| **Flujo variado en unidades diferenciadas** | Bastante elevada / bajo | Taller | *Craft* |
| **Flujo variado en lotes** | Elevada / medio | Por lotes | *Craft* |
| **Flujo en línea unidad a unidad** | Media / elevado | Línea de montaje | En masa |
| **Flujo continuo** | Baja o muy baja / muy elevado | Procesos continuos | En masa |

Salirse de la diagonal resulta desaconsejable: la esquina superior derecha es **factible pero no económica**, y la inferior izquierda **no es factible a coste razonable**. Al descender por la diagonal de izquierda a derecha aumentan la **automatización y la estandarización**, mientras disminuyen tanto la **flexibilidad, versatilidad e innovación** como el **coste unitario y el plazo de entrega**.

## 1.6. Tipos de procesos según la forma en que se satisface la demanda

Según el origen de la orden de fabricación se distinguen dos modalidades:

- **Producción contra almacén:** la empresa decide por sí misma qué, cuánto y cuándo fabricar en función de sus expectativas de ventas y conocimiento del mercado.
- **Producción bajo pedido:** se fabrica a partir de pedidos firmes y conforme a las especificaciones del cliente (cantidad, calidad y plazo).

## 1.7. El tiempo en los procesos

El diseño y análisis de un sistema productivo se apoya en tres parámetros temporales fundamentales (Suñé et al., 2004):

### 1.7.1. Tiempo de ciclo (Tc)

Hay que distinguir entre el **tiempo de ciclo de un puesto** (lo que permanece el producto en ese puesto) y el **tiempo de ciclo del proceso** (tiempo transcurrido entre la salida de dos unidades consecutivas). Este parámetro determina la **capacidad (C)**, que es su inversa:

$$
C = \frac{1}{T_c}
$$

Por ejemplo, una línea con un ciclo de 30 s tiene una capacidad de 120 piezas/hora. En procesos continuos (como un laminado de acero) no se usa tiempo de ciclo, sino directamente la capacidad (p. ej., 15 m/hora).

### 1.7.2. Tiempo de proceso

Es el tiempo total que necesita **una persona** para fabricar **una única unidad**, sumando los tiempos de todas las operaciones sin contar las esperas. Se divide en:

- **Tiempo manual:** operaciones exclusivamente manuales; determina el número de personas necesarias para alcanzar una cadencia dada.
- **Tiempo máquina:** operaciones automáticas; suele incluir las esperas propias del producto (secados, pruebas, estabilizaciones).

### 1.7.3. Tiempo de flujo (*lead time*)

Es el tiempo total necesario para producir **n unidades** de producto.

### 1.7.4. Ejemplo y gráfico Operaciones-Tiempo (OT)

Para una línea de tres operaciones en serie —Prensa (t₁ = 20 s), Cizalla (t₂ = 35 s) y Punzonadora (t₃ = 25 s)— con transferencia unidad a unidad:

- La **1.ª pieza** tarda 20 + 35 + 25 = **80 s**.
- El **ciclo del proceso** lo marca la operación más lenta (Cizalla): **35 s**.
- El *lead time* para producir **10 unidades** es:

$$
LT_{10} = 80 + 9 \times 35 = 395\text{ s}
$$

El **gráfico OT** (Operaciones frente a Tiempo) permite visualizar este comportamiento y detectar dónde se acumula **stock** (entre una operación rápida y otra más lenta) y dónde aparecen **esperas** (cuando una operación posterior es más rápida que la anterior).

## 1.8. Lote de proceso y lote de transferencia

El **lote de proceso** es la cantidad total de producto que se elabora en el proceso, mientras que el **lote de transferencia** es la cantidad que se mueve de una operación a la siguiente. Retomando el ejemplo anterior (10 unidades en total):

- Si el **lote de transferencia es de 2 unidades** (5 pares): el 1.er par sale en **160 s** y el ciclo del proceso pasa a **70 s** por par, por lo que:

$$
LT = 160 + 4 \times 70 = 440\text{ s}
$$

- Si el **lote de transferencia coincide con el lote de proceso** (10 unidades): cada etapa completa las 10 piezas antes de pasar a la siguiente, elevando el tiempo de flujo a:

$$
LT = 200 + 350 + 250 = 800\text{ s}
$$

A medida que aumenta el lote de transferencia, crece el *lead time*.


---


# Resumen — Tema 2: Diseño de procesos orientados al producto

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


---


# Resumen — Tema 3: Diseño de procesos por talleres

## 3.1. Introducción

El capítulo trata la **distribución por talleres o funcional** y cómo se dimensiona una planta de este tipo.

En la distribución funcional se **agrupan los equipos por afinidad**: tornos juntos, prensas en otra sección, etc. Las máquinas de un taller se disponen por secciones **sin relación con la secuencia** que sigue el producto. El producto recorre un itinerario más o menos complejo según las operaciones que necesite.

### Características principales

- Producto **variado, flexible y personalizado**, en **lotes pequeños**; cada producto puede seguir una secuencia distinta.
- Operarios **cualificados**, fáciles de formar y supervisar porque las máquinas de la misma función están concentradas → **especialistas**.
- **Baja rotación** de materias primas, bajo ritmo de producción por unidad de espacio y **tiempo de proceso alto**.
- Maquinaria de **alta capacidad y versatilidad**: menos máquinas, se evitan duplicaciones. Ante una avería se sustituye con facilidad y **la línea no se para**.
- Al concentrar máquinas, el mantenimiento se familiariza antes, se **comparten herramientas** y se sustituye maquinaria con facilidad.

### Inconvenientes

- Recorridos **largos** entre operaciones; tiempos elevados, agravados por el trabajo **por lotes** y la **acumulación de existencias** (una pieza espera mucho a la operación siguiente).
- **Costes de manipulación y transporte** altos por la complejidad y las distancias.
- La especialización hace a los operarios más efectivos, pero **restringe la adaptación** a otros puestos y la flexibilidad del sistema.
- Las **mejoras de proceso** se dificultan: el flujo y el trabajo son difíciles de estandarizar.
- **Comunicación y visibilidad** entre departamentos consecutivos, a menudo alejados.
- Suelen generarse **grandes stocks** porque cada área se centra en su eficiencia funcional (sobreproducción). El exceso de existencias es un despilfarro grave y puede **enmascarar problemas**.

## 3.3. Evaluación de la superficie necesaria de los talleres: método de Guerchet

Para calcular la superficie de cada taller se usa el **método de Guerchet** (Cuatrecasas, 2000). La superficie total es la suma de **tres superficies parciales**:

### a) Superficie estática (Ses)

Superficie **productiva**: la que ocupan físicamente la maquinaria y el resto de instalaciones.

### b) Superficie de gravitación (Sg)

Superficie que ocupan los **operarios** que trabajan en las máquinas y los **materiales** que se procesan. Se obtiene multiplicando la superficie estática por el **número de lados (n)** utilizados de la máquina:

$$
S_g = S_{es} \times n
$$

### c) Superficie de evolución (Sev)

Superficie a reservar **entre puestos** para el movimiento de personal, material y medios de transporte. Es la suma de gravitación y estática, multiplicada por un coeficiente **K**:

$$
S_{ev} = (S_g + S_{es}) \times K
$$

K depende de la proporción de material y personal que se mueve entre puestos y del tamaño de las máquinas.

| Casos particulares | K |
| --- | --- |
| Gran industria, alimentación y evacuación con grúa puente | 0,05 a 0,15 |
| Trabajo en cadena, con transportador aéreo | 0,1 a 0,25 |
| Textil, hilados | 0,05 a 0,25 |
| Textil, tejidos | 0,5 a 1 |
| Relojería y joyería | 0,75 a 1 |
| Pequeña mecánica | 1,5 a 2 |
| Industria mecánica | 2 a 3 |

Si el volumen de materiales junto a las máquinas es pequeño, no altera el cálculo. Si hay **lotes voluminosos**, esa superficie de *stock* se calcula **aparte** y se suma al total.

### Superficie total del taller

$$
ST = S_{es} + S_g + S_{ev} = S_{es} + (S_{es} \times n) + [S_{es} + (S_{es} \times n)] \times K = S_{es} \times [1 + n + K + (n \times K)]
$$


---


# Resumen — Tema 4: Lean manufacturing (célula U)

## 4.9. Diseño de una célula U

Criterios de diseño según Suñé (2004).

### Layout

- El **interior de la U** debe quedar **libre de obstáculos** (material, cajas, mesas, etc.): es un espacio **solo para personas**.
- Distancia **entre puestos** reducida: **80–100 cm**.
- Anchura de la U: **100–150 cm**. Así los operarios pueden desplazarse entre puestos.

### Proceso

- Flujo **unidad a unidad**.
- Los *stocks* intermedios **están prohibidos**.

### Aprovisionamiento

- Hay que poder **aprovisionar cada puesto** y **evacuar el producto acabado** **sin entrar en el interior** de la U.
- El material en cada puesto se dispone de forma que **acabar un contenedor no pare el puesto**.

### Medidas estándar

| Elemento | Medida |
| --- | --- |
| Mesas | 60 × 90 cm |
| Distancia interior de la línea | 1,2 m |
| Distancia entre personas | 0,9 m |


---


# Resumen — Tema 5: Diseño de almacenes

## 5.1. Introducción

Tras el diseño de la planta industrial, este capítulo trata el **diseño de un almacén**. Como en cualquier proceso, hay que dimensionar y gestionar recursos para:

- Desarrollar un *layout* adecuado.
- Tratar con eficacia los flujos de entrada y salida.

Áreas de un almacen: recepción y control; almacenamiento; zonas de *picking*; preparación de pedidos; expedición y carga de vehículos.

## 5.2. Tipos de almacenes

Desde un punto de vista funcional:

- **Industriales:** materias primas, componentes o semiterminados para fabricación.
- **Comerciales:** productos terminados.

Comerciales: **terminados** (fábrica), **centrales** (consolidan y redistribuyen), **regionales** (servicio rápido), **recogida** (devoluciones) y ***cross-docking*** (tránsito al punto de venta).

## 5.3. Características de los productos

Antes de los requisitos técnicos se analizan las características del producto (Anaya, 1998):

- **Físicas:** volumen y peso; estándar de empaquetado; fragilidad y resistencia a apilación; identificación; peligrosidad; condiciones ambientales.
- **Caducidad y obsolescencia:** larga duración; perecederos; caducidad fija; riesgo de obsolescencia.
- **Operatividad:** seguridad (robos, manipulaciones); codificación (código de barras); unidad de manipulación (paquete, palet); unidad mínima de venta; seguimiento FIFO, LIFO, etc.
- **Demanda:** alta o baja rotación; estacionales; alto o bajo coste; prioridades de servicio.

## 5.4. Principios de organización de los almacenes

- Maximizar el **espacio** disponible.
- Minimizar **manipulación y transporte interno**.

### 5.4.1. Regla 20/80

Una pequeña parte de los artículos (**20 %**) genera un volumen importante de manipulación (**80 %**). Clasificación:

- **A:** actividad alta.
- **B:** actividad media.
- **C:** actividad lenta.

Los **A** deben situarse **cerca de expedición** y a **nivel bajo**, para *picking* directo **sin elevadoras** (lentitud y coste extra).

### 5.4.2. Sistemas de posicionamiento y localización

- **Posición fija:** relación **biunívoca** hueco ↔ producto.
- **Posición aleatoria o caótica:** cualquier hueco vacío del área asignada.

| | Posición fija | Posición aleatoria |
| --- | --- | --- |
| **Ventajas** | En sistemas manuales, fácil localización e identificación; se puede asignar un número de ubicación | Menos espacio; alto rendimiento si está automatizado; más flexibilidad y mantenimiento más fácil |
| **Inconvenientes** | Más espacio; difícil de mantener y poco flexible | Requiere sistemas automatizados |

## 5.5. El *layout* de los almacenes

Áreas que debe contener:

- **Almacenaje** (la más cara): depende de estanterías, altura y pasillos.
- **Manipulación:** preparar y clasificar (empaquetado, etiquetado…).
- **Carga/Descarga:**; suelen limitar la capacidad.
- **Servicios:** oficinas, etc.; mejor en planta superior.

### 5.5.1. Distribución en planta del flujo de materiales

Tres formas básicas (Anaya, 1998):

**Flujo en U**

Un solo frente de muelles; recorrido **semicircular**: recepción → almacenaje → preparación de pedidos → expedición.

- Ventajas: unificación de muelles; más fácil ampliar o adaptar instalaciones.

**Flujo en línea recta (en I)**

Dos muelles opuestos: uno de recepción y otro de expedición. Permite recibir en tráilers de gran tonelaje y expedir en furgonetas.

**Flujo en T**

Variante de la U cuando la nave está **entre dos viales**: muelles independientes a ambos lados.

## 5.6. Cálculo de la capacidad requerida

La capacidad se mide en **unidades físicas** que el almacén puede albergar (p. ej. 10 000 palets y 3 000 contenedores).

- Posición **fija** → se dimensiona con *stocks* **máximos**.
- Posición **aleatoria** → con *stocks* **promedio**.

**Ejemplo:** ventas anuales 25 000 ud; aprovisionamiento mensual; *stock* de seguridad de 15 días.

- Tamaño de pedido = 25 000 / 12 = **2 084 ud**.
- *Stock* de seguridad = (25 000 / 365) × 15 = **1 028 ud**.
- Posición **fija:** 2 084 + 1 028 = **3 112 ud** (Q + SS: el hueco debe caber el **pico**, al entrar el pedido).
- Posición **aleatoria:** 2 084 / 2 + 1 028 = **2 070 ud** (Q/2 + SS: los huecos se **comparten**, se dimensiona el **promedio**).

El *stock* del producto no cambia; cambia el **espacio reservado**. Con 50 ud/palet: **63 palets** (fija) o **42** (aleatoria).

Q/2 + SS solo vale si hay **varios productos** que comparten huecos (cuando uno está alto, otro está bajo). Con **un solo artículo** hace falta el pico (Q + SS): no hay con quién compensar. El ejemplo calcula la **cuota** de ese producto en un almacén mixto.

La capacidad necesaria **no debe superar el 85–90 %** de la capacidad disponible del área de almacenaje.

## 5.7. Sistemas de almacenaje

Palet europeo estándar (mm): **800 × 1 000** y **1 000 × 1 200**.

### Almacenamiento en bloque (almacén compacto)

Apilado unos sobre otros, a mano o con carretillas elevadoras.

Inconvenientes: deterioro; mala rotación FIFO; recuento y control físico difíciles.

### Estanterías convencionales de palets

Esquema clásico pasillo–estantería–pasillo; en general **1 palet de fondo**. Hay sistemas de manutención que aumentan la profundidad (Mauleon, 2003).

- Ventajas: acceso a cada palet y FIFO; bueno con muchas referencias y poco *stock* por referencia; flexible ante campañas.
- Inconveniente: mal aprovechamiento del suelo (p. ej. 1 250 + 3 500 + 1 250 = 6 000 mm de módulo).

### Compactas o *drive-in*

Estanterías en **calles**; la carretilla entra a manipular. Adecuado con **pocas referencias**.

### Estanterías dinámicas

Como el compacto, pero los palets **se deslizan** (gravedad o motor) sobre rodillos. La carretilla deja el palet en un extremo y avanza hacia el otro (o hasta topar con otro palet).

Desventajas: paletas especiales; instalación cara; menos huecos para *picking*.

### Estanterías móviles

Un **único pasillo móvil**: el operario (o el sistema) abre el pasillo donde hace falta, desplazando las estanterías, para entrar la carretilla. Maximiza capacidad.

## 5.8. Equipos de manutención

Hay relación estrecha entre **equipo, anchura de pasillo y altura máxima**.

- Elevadora convencional (mástil fijo o contrapesado): pasillo **3–3,5 m** (radio de acción); altura típica **5–6 m** a la base del palet.
- Carretillas **retráctiles:** pasillo **2–2,5 m**; horquillas que se extienden y contraen, sin mover la máquina.

**Transporte horizontal** (sin elevar) vs **vertical** (varios metros de altura).

Horizontal (Anaya, 2008): transpaletas (manuales; eléctricas a pie; autopropulsadas con operario a bordo); rodillos (manuales, gravedad o motorizados); cintas o cadenas; carretillas autodirigidas (sin conductor).

Vertical: elevadoras convencionales (*toros*); retráctiles; **máquinas trilaterales** (nivel superior: recogen en retráctil desde laterales o frente). También **puentes grúa** y **polipastos** para gran peso y volumen.

## 5.9. Diseño de un almacén (ejemplo)

Ejemplo de Suñé (2004) y Mauleon (2008): almacén de producto acabado adosado a fábrica, **3 000 palets** máximos; palet europeo 0,8 × 1,2 m; bulto de 1 500 mm de alto; estantería **convencional**, carretilla **retráctil**, **5 niveles**.

Pasos:

1. **Reparto de superficie:** pasillos; estanterías; muelles, oficinas y servicios.
2. **Superficie necesaria**
   - 1 palet: 0,9 m (con holgura) × 1,4 = **1,26 m²/palet**.
   - Huecos/planta = 3 000 / 5 = **600 palets/altura**.
   - Superficie de almacenaje = 1,26 × 600 = **756 m²**.
   - Superficie total = 756 / 0,35 = **2 160 m²** (proporción superficie palets).
3. **Orientación** de estanterías: longitudinal o transversal.
4. **Layout:** nave 34 × 65 = 2 210 m²; zona de pasillos y estanterías 34 × 45 = 1 530 m². Pasillo 2,8 m; módulo (estantería + pasillo + estantería) = 1,4 + 2,8 + 1,4 = **5,6 m**.

Con 34 m de ancho caben **6 módulos** (12 estanterías y 6 pasillos). En cada estantería: 45 / 0,9 = 50 palets → 12 × 50 = **600 palets/nivel**, que cubre el requisito.

![Esquema general del almacén (Figura 5.4)](img/tema5.png)


---


# Resumen — Tema 6: Gestión de stocks de demanda independiente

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


---


# Resumen — Tema 7: Introducción a la planificación de la producción

## 7.1. Introducción

El objetivo de la planificación en la empresa es **organizar los recursos en el tiempo**: usarlos bien, **satisfacer la demanda al menor coste** y con el **máximo beneficio**.

No se resuelve de forma totalmente sistemática: hay muchas variables y eso dificulta automatizar las decisiones.

## 7.2. Niveles de planificación

Según el **horizonte** de las decisiones:

| Nivel | Horizonte | Qué decide |
| --- | --- | --- |
| **Planificación de ventas y operaciones (S&OP / agregada)** | 3 meses a ~1,5 años (suele ser 1 año) | Con una previsión de ventas, cómo atender la demanda al mínimo coste, **por familias** de productos |
| **Planificación maestra (PMP / MPS)** | Hasta ~12 semanas | Decisión **operativa**: qué **artículos finales** fabricar, en qué cantidades y cuándo |
| **Necesidades de materiales (MRP)** | El mismo que el PMP | A partir del PMP: cuándo lanzar **órdenes de fabricación y de compra**, y en qué cantidad |
| **Muy corto plazo / detallada** | Cada **semana** | Programa de fabricación: qué hace cada **máquina** y cada **operario**. Es el nivel **más complejo** |

El plan de ventas y operaciones trabaja con **familias**; el PMP, con **productos concretos**.

## 7.3. Tipos de planificación

### Contra stock (MTS)

Se fabrica de forma **continua** una cantidad prevista, se **almacena** y se entrega cuando el cliente pide.

Flujo: el cliente pide al **almacén** (entrega inmediata); la empresa produce para reponer el almacén; la producción pide al **proveedor**.

### Contra pedido (MTO)

**No** se produce en continuo. Se fabrica **cuando el cliente pide**, en la cantidad y con las características que quiere.

Flujo: el pedido del cliente llega a **producción** (no hay almacén de producto acabado que “corte” el flujo); producción pide al proveedor y luego entrega al cliente. El plazo al cliente es más largo.


---


# Resumen — Tema 8: Planificación de ventas y operaciones

## 8.1. Objetivo

Con un **pronóstico de ventas** (horizonte típico de **3 meses a 1 año**) se planifican y coordinan **recursos** (tipo y cantidad) para atender la demanda al **menor coste** y usando bien lo que tiene la empresa.

Sirve para fijar:

- Niveles de **inventario**.
- **Recursos humanos:** número de personas y tiempo.
- Niveles de **producción**.
- Necesidades de **capital**.

Decisiones de **volumen de ventas, ritmo de producción, inventario y personal** a largo plazo (suele ser un año). Evita imprevistos y retrasos.

En **servicios**, si es fácil cambiar y formar personal, a veces no está formalizada y solo se usa cuando hace falta.

## 8.2. Planificación agregada

Se trabaja con **familias de productos** (no referencias sueltas): mismos **recursos** (gente, máquinas), aunque Marketing las vea distintas.

Ejemplo: mesas de distinto color, madera o acabado → misma familia si se fabrican con los mismos recursos.

Otra razón: el pronóstico **agregado** suele ser **más preciso** que el de cada producto.

También se **agrega el tiempo**: semanas, meses o trimestres, no días, para que el plan de recursos sea útil.

## 8.3. Estrategias

### a) Nivelación

Recursos **constantes** → se produce **lo mismo cada día**. La demanda oscila alrededor de esa capacidad.

Útil si **cambiar recursos es caro o difícil**. Ejemplo: **hoteles** (habitaciones fijas) → se intenta mover la demanda con **precio** (rebajas, tarifas).

En el gráfico: producción plana; si demanda < producción se **crea inventario**; si demanda > producción se **usa inventario**.

| Mes | Demanda | Prod. | Stock | Rotura stock | Coste prod. | Coste stock | Coste rotura |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ene | 250 | 450 | 200 | 10 | 135000 | 1200 | 0 |
| Feb | 300 | 450 | 350 | 0 | 135000 | 2100 | 0 |
| Mar | 420 | 450 | 380 | 0 | 135000 | 2280 | 0 |
| Abr | 560 | 450 | 270 | 5 | 135000 | 1620 | 0 |
| May | 610 | 450 | 110 | 0 | 135000 | 660 | 0 |
| Jun | 580 | 450 | 0 | 10 | 135000 | 0 | 2400 |
| **Total** | | | | | **810000** | **7860** | **2400** |

### b) Persecución

Cada periodo (semana, mes, trimestre) se produce **la previsión de ventas**. Los recursos **suben y bajan** con la demanda.

Útil si **cambiar la demanda es difícil** y **cambiar recursos es barato**. Ejemplo típico: **servicios**.

En el gráfico: la producción **sigue** la curva de demanda.

| Mes | Demanda | Nº trab. | Prod. TN | Prod. TE | C/D | Coste C/D | Coste prod. TN | Coste prod. TE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ene | 250 | 16 | 240 | 10 | +6 | 2400 | 75000 | 600 |
| Feb | 300 | 20 | 300 | 0 | +4 | 1600 | 90000 | 0 |
| Mar | 420 | 28 | 420 | 0 | +8 | 3200 | 126000 | 0 |
| Abr | 560 | 37 | 555 | 5 | +9 | 3600 | 168000 | 300 |
| May | 610 | 40 | 600 | 10 | +3 | 1200 | 183000 | 600 |
| Jun | 580 | 38 | 570 | 10 | −2 | 2000 | 174000 | 600 |
| **Total** | | | | | | **14000** | **816000** | **2100** |

### c) Mixta

La más usada: se mueven **demanda y recursos** según un criterio (minimizar stock, cubrir toda la demanda, etc.).

Hay que **subir la producción antes de que se agote el inventario**; si no, no se atiende la demanda.

En el gráfico: producción en **escalones** que cubren la onda de demanda.

| Mes | Demanda | Prod. TN | Inv. | Prod. TE | Trab. | C/D | Coste prod. TN | Coste C/D | Coste stock | Coste prod. TE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ene | 250 | 375 | 125 | 0 | 25 | +15 | 112500 | 6000 | 750 | 0 |
| Feb | 300 | 375 | 200 | 0 | 25 | | 112500 | | 1200 | 0 |
| Mar | 420 | 375 | 155 | 0 | 25 | | 112500 | | 930 | 0 |
| Abr | 560 | 375 | 0 | 30 | 25 | | 121500 | | 0 | 1800 |
| May | 610 | 510 | 0 | 100 | 34 | +9 | 183000 | 3600 | 0 | 6000 |
| Jun | 580 | 495 | 0 | 85 | 33 | −1 | 174000 | 1000 | 0 | 5100 |
| **Total** | | | | | | | **816000** | **10600** | **2880** | **12900** |

## 8.4. Balance de recursos

### Estrategias internas (ofrecer más o menos producción)

- Contratar / despedir.
- Temporales.
- **Subcontratación.**
- **Inventario:** fabricar de más en valle y usar en pico.
- **Cartera de pedidos:** aceptar ahora y entregar cuando haya capacidad.
- **No atender** la demanda (rechazar el pedido).

### Estrategias externas (mover la demanda)

- **Precio** (bajar → más demanda; subir → menos).
- **Promociones** (rebajas, incentivos).
- **Publicidad.**


---


# Resumen — Tema 9: Programación maestra de la producción

## 9.1. Objetivo

El **PMP (MPS)** decide **qué artículos finales** fabricar, **cuántos** y **en qué periodos**.

Operaciones lanza un PMP **provisional** y comprueba si cabe con los **recursos**. Si no, se **revisa** hasta que cumpla la capacidad.

## 9.2. Horizonte temporal

Como máximo **12 semanas**. Debe ser **≥ tiempo de espera** del producto (si no, casi no se puede prometer entrega).

El horizonte se saca de la **lista de materiales (BOM)**: componentes, relaciones, cantidades y **tiempo** de fabricación o compra de cada uno.

### Ejemplo (árbol)

A (final, nivel 0) → B y C (nivel 1) → D, E y F, G (nivel 2) → H bajo G (nivel 3).

| Nivel | Tiempo |
| --- | --- |
| 0 | 2 semanas |
| 1 | 4 semanas |
| 2 | 5 semanas |
| 3 | 7 semanas |

Tiempo total de A: **18 semanas** (2+4+5+7). Si el horizonte es menor, las entregas prometidas serán muy cortas.

Cliente pide A para la **semana 14**. Sin PMP, alguien podría pensar que A tarda solo 2 semanas. Sin stock en niveles inferiores:

- Montaje de A: 2 sem → empezar en **12**.
- C tarda 4 sem y hace falta en 12 → empezar C en **8**.
- G tarda 5 sem y hace falta para C en 8 → empezar G en **3**.
- H tarda 7 sem y hace falta para G en 3 → pedirlo **7 sem antes de la 3** (semana **−4**).

Hay que planificar con horizonte suficiente y con la BOM.

## 9.3. Metodología del programa maestro

Con demanda de **pronóstico** y de **pedidos reales**, se hace un PMP preliminar alineado con prioridades (stock, mano de obra…). Luego se **actualiza** con datos reales y nuevos pronósticos.

### Ejemplo

Stock mínimo 5; lote ≥ 30; stock inicial 20.

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 5 | 5 | 5 | 5 | 5 | 5 | 15 | 15 | 15 | 15 | 15 | 15 |
| Stock (20) | 15 | 10 | 5 | 30 | 25 | 20 | 5 | 20 | 5 | 20 | 5 | 20 |
| PMP | 0 | 0 | 0 | 30 | 0 | 0 | 0 | 30 | 0 | 30 | 0 | 30 |

Ventas reales semana 1 = 10. Comercial pide pronóstico semanas 2–6 = 10 (y semana 13 igual).

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 10 | 10 | 10 | 10 | 10 | 10 | 15 | 15 | 15 | 15 | 15 | 15 | 15 |
| Stock (20) | 10 | 0 | −10 | 10 | 0 | −10 | −25 | −10 | −25 | −10 | −25 | −10 | −25 |
| PMP | 0 | 0 | 0 | 30 | 0 | 0 | 0 | 30 | 0 | 30 | 0 | 30 | 0 |
| Stock actualizado | 10 | 30 | 20 | 10 | 30 | 20 | 5 | 20 | 5 | 20 | 5 | 20 | 5 |
| PMP actualizado | 0 | 30 | 0 | 0 | 30 | 0 | 0 | 30 | 0 | 30 | 0 | 30 | 0 |

Sin el PMP nuevo, en la **semana 3** hay **rotura**. Hay que ver si hay **capacidad** para 5 lotes de 30 en 12 semanas, y si se puede entregar un lote de 30 en la **semana 2** (antes era la 4).

## 9.4. PMP según el tipo de empresa

El PMP se puede orientar a:

- **Fabricación sobre pedido (MTO):** programar **órdenes** (pocos artículos terminados, muchos inputs). Ej.: taller gráfico, restaurante de alta cocina.
- **Módulos / montaje sobre pedido:** programar **módulos**. Ej.: motocicletas, autos, TVs, comida rápida.
- **Fabricación para stock (MTS):** programar el **producto acabado** (muchos terminados, pocos inputs). Ej.: pan, embotelladoras.

![Tipos de empresas de fabricación (Figura 9.1)](img/tema9.png)

## 9.5. Lista de materiales (BOM)

Estructura del producto: componentes y **cantidades**.

Ejemplo: A = 1 B + 1 D; D = 4 B + 1 C; B = 1 C + 2 E.

Los códigos van por **nivel**. El terminado A es nivel 0. Si un componente sale en varios sitios, se pone en el **nivel más bajo**. B aparece bajo A y bajo D → nivel **2** (D está en 1).

### 9.5.1. Listas modulares

Los módulos **no** se venden: son **semielaborados**. Facilita el PMP: 15.000 productos finales hechos con 25 módulos → se lanza PMP **por módulo**, no por cada referencia de venta.

## 9.6. Disponible para pedidos (DPP / ATP)

Permite **comprometer** entregas de forma rápida y realista.

Ejemplo: lote 60; stock inicial 56; **no rotura**. En cada semana se usa el **máximo** de pronóstico y pedidos.

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 22 | 25 | 20 | 20 | 18 | 18 | 32 | 30 | 28 | 28 | 29 | 21 |
| Pedidos | 24 | 23 | 17 | 22 | 15 | 14 | 17 | 16 | 12 | 16 | 13 | 11 |
| Stock (56) | 32 | 7 | 47 | 25 | 7 | 49 | 17 | 47 | 19 | 51 | 22 | 1 |
| PMP | 0 | 0 | 60 | 0 | 0 | 60 | 0 | 60 | 0 | 60 | 0 | 0 |
| DPP | 9 | | 6 | | | 29 | | 32 | | 20 | | |
| DPP acum. | 9 | 9 | 15 | 15 | 15 | 44 | 44 | 76 | 76 | 96 | 96 | 96 |

El **DPP se calcula solo con pedidos** (no con el pronóstico):

- Semana 1: 56 − pedidos hasta el PMP de la 3 (24+23=47) → **9** comprometibles.
- PMP de 60 en la 3 hasta el de la 6: pedidos 17+22+15=54 → **6**.
- PMP de la 6 hasta el de la 8: pedidos 14+17=31 → **29**.
- Igual en el resto.

Pedidos que entran en semanas intermedias:

- 5 ud para semana 1 → sí (DPP 1 pasa de 9 a 4).
- 3 ud para semana 2 → sí (DPP 1 pasa a 1).
- 25 ud para semana 6 → sí (DPP 6 pasa de 29 a 4).

Usar **stock y DPP**: no se promete al cliente lo que **no se puede cumplir**.


---


# Resumen — Tema 10: MRP (Material Requirements Planning)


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


---


# Resumen — Tema 11: Planificación de la capacidad


## 11.1. Introducción

El PMP hay que **comprobarlo** con los recursos. Cuatro métodos:

- Factores globales.
- Listas de capacidad.
- Perfiles de recursos.
- **CRP** (Capacity Requirements Planning) = **MRP II**.

El mejor es el **CRP**. *(Factores globales y listas de capacidad: no entran.)*

## 11.4. CRP – MRP II

Usa **toda** la información del MRP: lotes, stocks, lead times.

Los métodos anteriores, para 3 ud de A, pedirían 33 de C y 33 de D aunque hubiera 40 de C en stock; y fabrican componente y final **en el mismo periodo**. El CRP no.

Entradas:

- Tabla de **lanzamiento de OF (TLO)**.
- Tiempos de cada componente/producto en cada **centro**.

### 11.4.1. Ejemplo 1

TLO (cantidades por día) × tiempos hombre por estación → **carga** (matriz 4×5).

Donde la carga supera la capacidad: problemas de CRP. Acciones típicas:

- Replantear el MRP: pasar carga de periodos fuertes a flojos.
- Más **turnos** puntuales.
- Mejorar tiempos de proceso (medio plazo).


---


# Resumen — Tema 12: Programación de la producción (operations scheduling)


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


---


# Resumen — Tema 13: TOC — Teoría de las limitaciones


## 13.1. Introducción

Finales de los 70: Goldratt, **OPT** (Optimized Production Technology), centrado en **cuellos de botella**. De ahí la **TOC**.

Meta de una empresa con ánimo de lucro: **ganar dinero**. Indicadores financieros (poca utilidad en planta): beneficio neto, rentabilidad, liquidez.

Parámetros para dirigir la planta:

- **Throughput (ingreso neto):** ud vendidas × precio.
- **Inventario:** dinero invertido en lo que se pretende vender.
- **Gastos de operación:** dinero para convertir inventario en ingresos.

Una decisión es buena si **sube** facturación, **baja** inventario y **baja** gastos de operación.

## 13.2. Teoría de las limitaciones

Dos ideas: (1) la **pirámide** empuja a óptimos **locales** que no son el de la empresa; (2) la organización es una **cadena**: el rendimiento lo marca el **eslabón más débil** → **cuello de botella / limitación**.

## 13.3. Reglas de la TOC

1. No equilibrar la **capacidad** de la planta, sino el **flujo**. Subir capacidad del cuello hasta la demanda.
2. Un no-cuello **no** lo limita su capacidad, sino **otra** limitación. Si CTA (no-cuello) alimenta a CTB (cuello) a tope, se llena de stock intermedio.
3. **Utilizar** (hacia una meta) ≠ **activar** (poner en marcha sin más).
4. Una hora **perdida en el cuello** es una hora perdida en **todo** el sistema.
5. Una hora ganada en un no-cuello es un **espejismo**.
6. Los cuellos rigen **inventario y facturación**.
7. El **lote de transferencia** no tiene por qué coincidir con el **lote de proceso**.

## 13.4. Analogía: marcha de boy-scouts

La fila se alarga por diferencias de ritmo (**dependientes**) y por azar (paradas). Quien va detrás no adelanta; recuperar es difícil si varios fallan a la vez.

Planta: cada scout = un CT; el primero = entrada de MP; el último = producto acabado; longitud de fila = **WIP**; camino ya andado = **vendido**.

Planta **equilibrada al 100 %**: una avería acumula stock delante, baja facturación (el último solo ve lo que llega) y no hay capacidad extra para recuperar; los gastos pueden **subir** (WIP).

Mejor: (1) ordenar por capacidad **inversa** (el más lento **marca** el ritmo al frente); (2) **aumentar** la capacidad del más lento.

## 13.5. DBR (drum, buffer, rope)

No se puede reordenar las máquinas como a los scouts. Ritmo único = capacidad del **cuello** (**tambor**). “Sargentos” para que nadie vaya más rápido. Como no basta, **cuerda** entre el cuello y el **primer** CT: la entrada de MP sigue al cuello → no se infla el WIP.

Si un no-cuello **detrás** del cuello se retrasa: hay capacidad extra, se vacía el stock intermedio.

Si un no-cuello **delante** se retrasa: se queda el cuello **sin material** (minuto perdido = sistema). Solución: **buffer** de piezas **antes del cuello** (y tras el no-cuello que lo alimenta).


---
