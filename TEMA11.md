## 11.1. Introducción

El PMP hay que **comprobarlo** con los recursos. Cuatro métodos:

- Factores globales.
- Listas de capacidad.
- Perfiles de recursos.
- **CRP** (Capacity Requirements Planning) = **MRP II**. **ESTE ES EL QUE ENTRA**

El mejor es el **CRP**. *(Factores globales y listas de capacidad: no entran.)*

## 11.4. CRP o MRP II

Usa **toda** la información del MRP: lotes, stocks, lead times.


Entradas:

- Tabla de **lanzamiento de OF (TLO)**.
- Tiempos de cada componente/producto en cada **centro**.

### 11.4.1. Ejemplo 1

**TM, UT, PC, SA, AM y TD** son códigos de artículos. La **TLO** indica cuántas unidades de cada uno se lanzan cada día. La tabla de **tiempos hombre** indica cuánto tiempo de operario consume **una** unidad en cada estación (0 = no pasa por esa estación).

Tabla de lanzamiento de órdenes de producción (TLO):

| | TM | UT | PC | SA | AM | TD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Lunes | 50 | 40 | 40 | 0 | 120 | 70 |
| Martes | 90 | 130 | 160 | 160 | 160 | 160 |
| Miércoles | 125 | 160 | 0 | 0 | 0 | 0 |
| Jueves | 160 | 0 | 0 | 0 | 0 | 0 |

Tabla de tiempos hombre:

| | Estación 1 | Estación 2 | Estación 3 | Estación 4 | Estación 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| TM | 0 | 0 | 0 | 0 | 1 |
| UT | 0 | 0 | 0 | 10 | 2 |
| PC | 8 | 0 | 0 | 0 | 0 |
| SA | 0 | 5 | 0 | 0 | 0 |
| AM | 0 | 2 | 0 | 0 | 0 |
| TD | 0 | 0 | 18 | 0 | 0 |

Se multiplican las dos matrices (4×6 × 6×5) y sale la **carga** 4×5: tiempo requerido en cada estación y cada día.

| | Estación 1 | Estación 2 | Estación 3 | Estación 4 | Estación 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Lunes | 320 | 240 | 1260 | 400 | 130 |
| Martes | 1280 | 1120 | 2880 | 1300 | 350 |
| Miércoles | 0 | 0 | 0 | 0 | 445 |
| Jueves | 0 | 0 | 0 | 0 | 160 |

De aquí sacamos de conclusión que hay un desequilibrio fuerte y que podríamos llegar a superar la capacidad. Acciones típicas para solventar esto:

- Replantear el MRP: pasar carga de periodos fuertes a flojos.
- Más **turnos** puntuales.
- Mejorar tiempos de proceso (medio plazo).
