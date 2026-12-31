# Resumen — Tema 13: TOC — Teoría de las limitaciones

*Fuente: Patxi Ruiz de Arbulo López (2009), **Fundamentos de Diseño de Sistemas Productivos y Planificación de la Producción** (UPV/EHU).*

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
