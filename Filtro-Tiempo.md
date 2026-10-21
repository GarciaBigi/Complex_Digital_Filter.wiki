# Filtro en el dominio del tiempo (FIR RRC de 8 taps)

## Descripción

Filtro FIR de 8 coeficientes con respuesta al impulso de **coseno realzado en raíz (RRC)** y **roll-off 0.5**:

```
y[n] = Σ_{k=0}^{7} h[k] · x[n−k]
```

Como `h[k]` es real, el filtrado se aplica por separado a las componentes I y Q de los símbolos QPSK.

## Diseño de los coeficientes

| Ítem | Valor |
|---|---|
| Taps | 8 |
| Roll-off (β) | 0.5 |
| Muestras por símbolo (Ts) | 2 |
| Normalización | max\|H[k]\| = 1 |

Con Ts = 2, los 8 taps abarcan 4 símbolos. Con cantidad par de taps el filtro es simétrico (h[k] = h[7−k]), con fase lineal y un retardo de 3.5 muestras.

Coeficientes (los mismos que usa el filtro en frecuencia, `Golden_model/frec_float/vectors/h_float.csv`). En punto fijo se cuantizan a S(8,7):

| k | h[k] float | h[k] FXP (entero) | h[k] FXP (valor) |
|---|---|---|---|
| 0 | 0.007687 | 1 | 0.0078125 |
| 1 | −0.077948 | −10 | −0.078125 |
| 2 | 0.077948 | 10 | 0.078125 |
| 3 | 0.484309 | 62 | 0.484375 |
| 4 | 0.484309 | 62 | 0.484375 |
| 5 | 0.077948 | 10 | 0.078125 |
| 6 | −0.077948 | −10 | −0.078125 |
| 7 | 0.007687 | 1 | 0.0078125 |

Con la misma normalización en los dos filtros, sus salidas son directamente comparables.

## Implementación

| Versión | Responsable | Ubicación |
|---|---|---|
| Referencia float | Giovanni | Convolución lineal (`np.convolve`) con los taps de `Golden_model/frec_float/` |
| Golden model FXP | Brian | `Golden_model/tiempo_pf/tiempo_pf.py` |
| RTL | Brian y Giovanni | — |

### Etapas de la arquitectura
1. Registro de desplazamiento de 8 muestras.
2. Multiplicación muestra × coeficiente (versión plegada: se suma x[n−k] + x[n−7+k] antes de multiplicar, 4 multiplicadores por componente).
3. Árbol de suma.
4. Ajuste de formato a la salida (redondeo half-up y saturación a S(10,8)).

## Versiones de desempeño

Ver [Paralelización y PPA](Paralelizacion-PPA): versión secuencial (referencia), pipeline y forma transpuesta/sistólica.

## Punto fijo

Modelo **bit-true** del FIR directo: el RTL tiene que producir exactamente los mismos enteros. Usa los taps de `frec_float` y los datasets de `frec_pf`, por lo que sus `x_in.hex` son idénticos a los del filtro en frecuencia y los dos RTL se prueban con los mismos vectores.

### Formatos

Notación S(NB, NBF): NB bits totales con signo, NBF bits fraccionarios.

| Nodo | Formato | Justificación |
|---|---|---|
| Entrada x[n] | S(8,6) | Igual que el filtro en frecuencia; ±1 exacto |
| Coeficientes h[n] | S(8,7) | \|h\| < 0.5 |
| Acumulador | S(19,13) | Producto (8 + 8 bits) más log2(8) = 3 bits de crecimiento: sin overflow posible |
| Salida y[n] | S(10,8) | Igual que el filtro en frecuencia; \|y\| ≤ 0.65 por componente |

### Políticas de cuantización

| Punto | Política |
|---|---|
| Productos y suma | A precisión completa, sin redondeos intermedios |
| Redondeo | Half-up, una sola vez a la salida: `(acc + 2^(s−1)) >>> s` |
| Overflow | Saturación a la salida |

Como productos y suma son exactos, el orden de la suma no cambia el resultado: los mismos vectores sirven para una implementación serie, paralela, plegada o transpuesta.

## Resultados

### Punto fijo vs punto flotante

2048 símbolos por dataset:

| Dataset | SNR [dB] | Error máx. [LSB de salida] | Pico de salida |
|---|---|---|---|
| random_a | 64.8 | 0.14 | 0.6484 |
| random_b | 64.7 | 0.14 | 0.6484 |
| impulse | 64.8 | 0.05 | 0.4844 |
| constant | 68.2 | 0.09 | 0.5703 |
| alternating | 68.2 | 0.06 | 0.5625 |
| worst_case | 64.8 | 0.14 | 0.6484 |

La respuesta al impulso coincide bit a bit con los coeficientes cuantizados, y el dataset de peor caso no satura.

![Resultados del golden de tiempo en punto fijo](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ft_pf_resultados.png)

### Barrido de anchos

| NC (bits de coeficientes) | SNR [dB] | FY (bits fraccionarios de salida) | SNR [dB] |
|---|---|---|---|
| 4 | 17.3 | 2 | 17.3 |
| 6 | 25.0 | 4 | 29.0 |
| 7 | 36.2 | 6 | 36.1 |
| 8 | 64.8 | 7 | 64.8 |
| 10 | 64.8 | 8 | 64.8 |
| 12 | 64.8 | 10 | 64.8 |
| 13 | 69.6 | 12 | 64.8 |
| 15 | 93.3 | 14 | 64.8 |

El barrido de coeficientes se hace con la salida a precisión completa; el de salida, con coeficientes S(8,7).

Las mesetas tienen una explicación aritmética:

- **Coeficientes (NC = 8 a 12):** los taps escalados por 128 quedan muy cerca de enteros (0.98, 9.98, 61.99). Al agregar bits, el valor cuantizado sigue siendo el mismo múltiplo de 1/128, así que el error no baja hasta NC ≈ 13.
- **Salida (FY ≥ 7):** la entrada vale exactamente 0 o ±1, por lo que la salida es una suma de coeficientes cuantizados y siempre es múltiplo de 1/128. Con 7 o más bits fraccionarios no se pierde nada al redondear, y el único error que queda es el de los coeficientes.

### Correspondencia con el filtro en frecuencia

Con los mismos `x_in.hex`, la diferencia entre la salida del golden de tiempo y la del golden de frecuencia es de **1 LSB como máximo** en los 6 datasets.

| Dataset | \|y_tiempo − y_frecuencia\| máx. [LSB] |
|---|---|
| random_a | 1 |
| random_b | 1 |
| impulse | 1 |
| constant | 1 |
| alternating | 1 |
| worst_case | 1 |

### Vectores para el RTL

| Archivo | Contenido |
|---|---|
| `vectors/rom/h.hex` | Taps h[0..7] en S(8,7) |
| `vectors/rom/tiempo_params.svh` | Anchos de cada nodo (`localparam`) |
| `vectors/<dataset>/x_in.hex` | Entrada, palabras `{im, re}` (idéntica a la de frecuencia) |
| `vectors/<dataset>/y_out.hex` | Salida esperada, causal, `len(x)` muestras, palabras `{im, re}` |
