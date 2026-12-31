# Resumen — Tema 11: Planificación de la capacidad

*Fuente: Patxi Ruiz de Arbulo López (2009), **Fundamentos de Diseño de Sistemas Productivos y Planificación de la Producción** (UPV/EHU).*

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
