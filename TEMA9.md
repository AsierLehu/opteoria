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

![Estructura del producto A](img/tema9%202.png)

### 9.5.1. Listas modulares

Los módulos **no** se venden: son **semielaborados**. Facilita el PMP: 15.000 productos finales hechos con 25 módulos → se lanza PMP **por módulo**, no por cada referencia de venta.

## 9.6. Disponible para pedidos (DPP / ATP)

El **DPP (Disponible para Pedidos)** indica cuántas unidades podemos **comprometer con clientes concretos** en cada periodo sin depender de la demanda prevista. Se utiliza para aceptar o rechazar pedidos reales de forma rápida.

No es lo mismo que el stock disponible para el pronóstico: este último puede contener unidades reservadas solo como previsión, mientras que el DPP muestra las unidades que aún pueden repartirse entre pedidos confirmados.

**Diferencia entre pronóstico y pedidos reales:**

- **Pronóstico:** estimación de la demanda futura. Se usa para calcular el PMP y el stock previsto.
- **Pedidos:** demanda confirmada por clientes. Solo los pedidos se restan del DPP.

Por tanto, el pronóstico sirve para anticipar producción, pero no debe usarse para reservar unidades como si fueran ventas ya comprometidas.

### Ejemplo

Datos:

- Stock inicial: **56 unidades**.
- Lote fijo de producción: **60 unidades**.
- Cuando se decide producir, se usa un PMP de 60.
- Se considera cada semana como un intervalo hasta que llegue el siguiente lote del PMP.

En cada semana se usa el **máximo** entre el pronóstico y los pedidos para calcular la evolución del stock y comprobar que no existe rotura:

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pronóstico | 22 | 25 | 20 | 20 | 18 | 18 | 32 | 30 | 28 | 28 | 29 | 21 |
| Pedidos | 24 | 23 | 17 | 22 | 15 | 14 | 17 | 16 | 12 | 16 | 13 | 11 |
| Stock (56) | 32 | 7 | 47 | 25 | 7 | 49 | 17 | 47 | 19 | 51 | 22 | 1 |
| PMP | 0 | 0 | 60 | 0 | 0 | 60 | 0 | 60 | 0 | 60 | 0 | 0 |
| DPP | 9 | | 6 | | | 29 | | 32 | | 20 | | |
| DPP acum. | 9 | 9 | 15 | 15 | 15 | 44 | 44 | 76 | 76 | 96 | 96 | 96 |

Por ejemplo, en la semana 1:

```text
32 = 56 - máximo(22 pronosticadas, 24 pedidas)
```

En la semana 3 entra un lote de 60. Antes de recibirlo quedan 7 unidades, por lo que:

```text
47 = 7 - máximo(20 pronosticadas, 17 pedidas) + 60
```

El cálculo se repite semana a semana. Si el resultado fuera negativo, habría **rotura** y habría que adelantar o aumentar el PMP.

### Cálculo del DPP

El DPP se calcula tomando como punto de inicio el stock inicial o la llegada de un lote del PMP. En cada intervalo se resta a esas unidades la suma de los pedidos reales hasta antes del siguiente lote:

```text
DPP = stock/lote disponible - pedidos reales acumulados en ese intervalo
```

El pronóstico no entra en esta operación.

- **DPP semana 1:** 56 unidades iniciales menos los pedidos hasta el lote de la semana 3:
  24 + 23 = 47 pedidos → 56 − 47 = **9**.
- **DPP semana 3:** 60 unidades del lote menos los pedidos desde la semana 3 hasta antes del lote de la semana 6:
  17 + 22 + 15 = 54 → 60 − 54 = **6**.
- **DPP semana 6:** 60 − (14 + 17) = **29**.
- **DPP semana 8:** 60 − (16 + 12) = **32**.
- **DPP semana 10:** 60 − (16 + 13 + 11) = **20**.

Los intervalos sin PMP propio no tienen una cifra nueva de DPP, aunque el DPP acumulado sí permite saber cuántas unidades quedan comprometibles en total hasta ese momento.

### Uso al aceptar pedidos

Al recibir un pedido hay que restarlo del DPP del intervalo al que pertenece:

- Pedido de 5 unidades en la semana 1: 9 − 5 = **4** restantes en el DPP de la semana 1.
- Pedido de 3 unidades en la semana 2: también pertenece al primer intervalo, que pasa de 9 a 6 y después a **1** si se aceptan ambos pedidos.
- Pedido de 25 unidades en la semana 6: pertenece al intervalo del lote de la semana 6; 29 − 25 = **4** restantes.

Si un pedido supera el DPP disponible en su intervalo, no se debe comprometer la entrega sin revisar stock, capacidad y posible adelanto de producción.
