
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
