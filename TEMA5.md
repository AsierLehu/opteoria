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
