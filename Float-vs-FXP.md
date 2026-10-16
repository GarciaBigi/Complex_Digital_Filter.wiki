# Punto flotante vs punto fijo

## Objetivo

Evaluar el comportamiento de la implementación en punto flotante (referencia) frente a la de punto fijo, usando distintos conjuntos de datos. El detalle del filtro en frecuencia está en [Filtro en la frecuencia](Filtro-Frecuencia).

## Criterios

| Comparación | Criterio |
| --- | --- |
| Modelo FXP vs RTL | **Bit-exact**: las salidas coinciden muestra a muestra |
| Modelo FXP vs float | SQNR y error máximo en LSB de salida |

El punto flotante es la referencia ideal; el punto fijo es el que se sintetiza.

## Métricas

| Métrica | Descripción |
|---|---|
| Error máximo | `max |y_float − y_fxp|`, en LSB de salida |
| SQNR | Relación señal a ruido de cuantización (dB) |
| Desbordamientos | Cantidad de saturaciones detectadas |

## Formatos de punto fijo

Notación S(NB, NBF): NB bits totales con signo, NBF bits fraccionarios.

| Señal | Filtro en frecuencia |
| --- | --- |
| Entrada | S(8,6) |
| Coeficientes | Twiddles y H[k]: S(10,8) |
| Intermedios | FFT: S(11,8) → S(14,8); producto e IFFT: S(14,8) |
| Salida | S(10,8) |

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

![Float vs punto fijo](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_pf_float_vs_fijo.png)

## Conclusiones

El punto fijo del filtro en frecuencia reproduce al float con error de cuantización puro (≤ ~2 LSB de salida), sin overflow en ningún dataset, incluido el de amplitud máxima. El SQNR (≈ 49 dB con QPSK aleatoria) está limitado por los 10 bits de los coeficientes. Análisis completo en [Filtro en la frecuencia](Filtro-Frecuencia#conclusiones).
