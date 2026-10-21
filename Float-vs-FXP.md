# Punto flotante vs punto fijo

## Objetivo

Evaluar el comportamiento de la implementación en punto flotante (referencia) frente a la de punto fijo, usando distintos conjuntos de datos. El detalle del filtro en frecuencia está en [Filtro en la frecuencia](Filtro-Frecuencia).

## Criterios

| Comparación | Criterio |
| --- | --- |
| Modelo FXP vs RTL | **Bit-exact**: las salidas coinciden muestra a muestra |
| Modelo FXP vs float | SQNR y error máximo en LSB de salida |
| Tiempo vs frecuencia (FXP) | Diferencia máxima entre salidas, en LSB |

El punto flotante es la referencia ideal; el punto fijo es el que se sintetiza.

## Métricas

| Métrica | Descripción |
|---|---|
| Error máximo | `max |y_float − y_fxp|`, en LSB de salida |
| SQNR | Relación señal a ruido de cuantización (dB) |
| Desbordamientos | Cantidad de saturaciones detectadas |

## Formatos de punto fijo

Notación S(NB, NBF): NB bits totales con signo, NBF bits fraccionarios.

| Señal | Filtro en frecuencia | Filtro en el tiempo |
| --- | --- | --- |
| Entrada | S(8,6) | S(8,6) |
| Coeficientes | Twiddles y H[k]: S(10,8) | h[n]: S(8,7) |
| Intermedios | FFT: S(11,8) → S(14,8); producto e IFFT: S(14,8) | Acumulador: S(19,13) |
| Salida | S(10,8) | S(10,8) |
| Redondeo | Half-up en cada etapa | Half-up solo a la salida |

Justificación de cada formato en [Filtro en la frecuencia](Filtro-Frecuencia#formatos-de-punto-fijo) y [Filtro en el tiempo](Filtro-Tiempo#formatos).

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

### Filtro en el tiempo

Con 2048 símbolos por dataset:

| Dataset | SQNR [dB] | Error máx. [LSB] | Overflows |
| --- | --- | --- | --- |
| random_a | 64.8 | 0.14 | 0 |
| random_b | 64.7 | 0.14 | 0 |
| impulse | 64.8 | 0.05 | 0 |
| constant | 68.2 | 0.09 | 0 |
| alternating | 68.2 | 0.06 | 0 |
| worst_case | 64.8 | 0.14 | 0 |

![Golden de tiempo en punto fijo](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ft_pf_resultados.png)

### Tiempo vs frecuencia

Con las mismas entradas (`x_in.hex` idénticos), las salidas en punto fijo de los dos filtros difieren en **1 LSB como máximo** en los 6 datasets.

## Conclusiones

- **Filtro en frecuencia:** el punto fijo reproduce al float con error de cuantización puro (≤ ~2 LSB de salida), sin overflow en ningún dataset, incluido el de amplitud máxima. El SQNR (≈ 49 dB con QPSK aleatoria) está limitado por los 10 bits de los coeficientes. Análisis completo en [Filtro en la frecuencia](Filtro-Frecuencia#conclusiones).
- **Filtro en el tiempo:** con coeficientes de 8 bits alcanza ≈ 65 dB y un error ≤ 0.14 LSB, porque hay un único redondeo a la salida. En la cadena de la FFT, en cambio, el error de cuantización se acumula en las 4 etapas de la FFT, el producto espectral y las 4 de la IFFT.
- **Correspondencia:** las dos versiones dan la misma salida con una diferencia máxima de 1 LSB, del orden del error de cuantización del filtro en frecuencia.
