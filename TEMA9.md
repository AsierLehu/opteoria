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
