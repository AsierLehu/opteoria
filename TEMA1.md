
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
