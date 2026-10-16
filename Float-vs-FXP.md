# Punto flotante vs punto fijo

## Objetivo

Evaluar el comportamiento de la implementación en punto flotante (referencia) frente a la de punto fijo, usando distintos conjuntos de datos. Esta página resume la comparación de los dos filtros; el detalle del filtro en frecuencia está en [Filtro en la frecuencia](Filtro-Frecuencia).

## Criterios

| Comparación | Criterio |
| --- | --- |
| Modelo FXP vs RTL | **Bit-exact**: las salidas coinciden muestra a muestra |
| Modelo FXP vs float | Error acotado: SQNR y error máximo en LSB de salida. Umbral de aceptación **a definir por el equipo** |

El punto flotante es la referencia ideal. El que se sintetiza y se mide es el punto fijo.

## Métricas

| Métrica | Descripción | Frecuencia | Tiempo |
|---|---|---|---|
| Error máximo | `max |y_float − y_fxp|`, en LSB de salida | ✔ | |
| SQNR | Relación señal a ruido de cuantización (dB) | ✔ | |
| Desbordamientos | Cantidad de saturaciones detectadas | ✔ | |
| MSE | Error cuadrático medio | (equivale al SQNR) | |
| EVM | Magnitud del vector de error sobre los símbolos | No medido | |

## Formatos de punto fijo

Notación S(NB, NBF): NB bits totales con signo, NBF bits fraccionarios.

| Señal | Filtro en frecuencia | Filtro en el tiempo |
| --- | --- | --- |
| Entrada | S(8,6) | _pendiente_ |
| Coeficientes | Twiddles y H[k]: S(10,8) | _pendiente_ |
| Acumulador / intermedios | FFT: S(11,8) → S(14,8); producto e IFFT: S(14,8) | _pendiente_ |
| Salida | S(10,8) | _pendiente_ |

Justificación de cada formato (cotas de peor caso) en [Filtro en la frecuencia](Filtro-Frecuencia#formatos-de-punto-fijo).

## Resultados

### Filtro en frecuencia

Con 2048 símbolos por dataset:

| Dataset | SQNR [dB] | Error máx. [LSB] | Overflows |
| --- | --- | --- | --- |
| random_a | 48.9 | 2.08 | 0 |
| random_b | 48.9 | 2.08 | 0 |
| impulse | 39.7 | 1.03 | 0 |
| constant | 67.6 | 1.05 | 0 |
| alternating | 68.0 | 1.05 | 0 |
| worst_case | 51.1 | 1.14 | 0 |

### Filtro en el tiempo

_Pendiente (Brian y Giovanni)._

| Dataset | SQNR [dB] | Error máx. [LSB] | Overflows |
| --- | --- | --- | --- |
| | | | |

## Conclusiones

- **Filtro en frecuencia:** el punto fijo reproduce al float con error de cuantización puro (≤ ~2 LSB de salida), sin overflow, y con formatos que tienen margen (se puede ahorrar un bit entero en las etapas finales). Análisis completo en [Filtro en la frecuencia](Filtro-Frecuencia#conclusiones).
- **Filtro en el tiempo:** pendiente.
- **Comparación entre los dos filtros:** pendiente (ancho de palabra necesario, SQNR y costo de cada uno para la misma calidad).

## Pendientes

- Definir el umbral de aceptación float vs FXP (por ejemplo, SQNR mínimo o error máximo en LSB).
- Completar el filtro en el tiempo (formatos, resultados, conclusiones).
- Agregar el dataset con ruido a ambas comparaciones.
- Usar las mismas señales de prueba y la misma normalización en los dos filtros (max\|H\| = 1) para poder compararlos.
