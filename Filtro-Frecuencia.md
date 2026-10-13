# Filtro en el dominio de la frecuencia (procesamiento por bloques)

## Descripción

El filtrado se realiza por convolución rápida con FFT, procesando la señal en bloques con **50 % de superposición** (método **overlap-save**):

```
Entrada → Armado de bloque (8 previas + 8 nuevas) → FFT(16) → × H[k] → IFFT(16) → Selección (últimas 8) → Salida
```

El diagrama de bloques completo está en [Arquitectura](Arquitectura).

## Parámetros

| Parámetro | Valor | Observación |
| --- | --- | --- |
| Taps del FIR (P) | 8 | Fijado por el enunciado |
| Roll-off (β) | 0.5 | Fijado por el enunciado |
| Tamaño de FFT / bloque (NFFT) | 16 | Potencia de 2, cumple la condición de overlap-save |
| Avance por bloque (HOP) | 8 | 50 % de superposición |
| Muestras que se guardan (OVERLAP) | 8 | Debe cumplirse `OVERLAP ≥ P − 1 = 7` |
| Período de símbolo (Ts) | 2 muestras | **A confirmar con el equipo** (equivale a muestras por símbolo) |
| Normalización de h[n] | Σh = 1 | **A confirmar con el equipo** (ganancia unitaria en continua) |

## Etapas

| Etapa | Descripción |
| --- | --- |
| Armado de bloque | Se concatenan las 8 muestras previas (estado) con las 8 nuevas, formando 16 muestras. El estado inicial es cero. |
| FFT | Transformada de 16 puntos del bloque (entrada compleja I + jQ). |
| Multiplicación espectral | Producto punto a punto con `H[k]`, la FFT de 16 puntos de h[n] con relleno de ceros. Es constante y se precalcula. |
| IFFT | Transformada inversa de 16 puntos del producto. |
| Selección | Se descartan las primeras 8 muestras (contaminadas por la convolución circular) y se conservan las últimas 8. |

## Decisiones de diseño

Estas decisiones valen para las dos implementaciones (punto flotante y punto fijo).

### Método de recomposición: overlap-save

Con un bloque de 16 muestras y un filtro de 8 taps, las primeras `P − 1 = 7` muestras de cada IFFT son erróneas por la convolución circular. Como se conservan 8 muestras del bloque anterior, esas muestras malas caen siempre dentro de la parte que se descarta (`8 ≥ 7`). Las últimas 8 muestras de cada IFFT coinciden con la convolución lineal.

Cada bloque produce 9 muestras válidas (`NFFT − P + 1`), pero con avance de 8 se usan 8. Se pierde una muestra útil por bloque a cambio de una estructura más simple (avance N/2, como pide el enunciado).

### Respuesta en frecuencia H[k]

`H[k] = FFT_16(h[n])` con relleno de ceros hasta 16 puntos. Como h[n] es real, se cumple `H[16−k] = conj(H[k])` y `H[8] = 0`, por lo que alcanza con almacenar 9 valores (k = 0 … 8).

### Cadena de prueba

```
símbolos QPSK (±1) → upsampling por Ts (ceros intercalados, ×Ts) → filtro RRC de 8 taps
```

La referencia es la convolución lineal directa (filtro en el tiempo). El filtro en frecuencia se valida contra ella.

## Implementación

| Versión | Responsable | Archivo | Estado |
| --- | --- | --- | --- |
| Golden model float | Luka | `Golden_model/frec_float.py` | ✔ Terminado |
| Golden model FXP | Ian | A definir | Pendiente |
| RTL | Grupo Frecuencia (Luka e Ian) | A definir | Pendiente |

---

## Punto flotante

Modelo de referencia en doble precisión (numpy). Es el punto de partida contra el que se mide el modelo en punto fijo.

### Coeficientes y respuesta en frecuencia

![Coeficientes h[n]](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_coeficientes.png)

h[n] = [0.007813, −0.079216, 0.079216, 0.492187, 0.492187, 0.079216, −0.079216, 0.007813]

Es simétrico, con fase lineal y un retardo de 3.5 muestras.

![Respuesta en frecuencia](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_respuesta_frecuencia.png)

| Frecuencia (ciclos/muestra) | Ganancia | dB |
| --- | --- | --- |
| 0 | 1.000 | 0.00 |
| 0.125 | 1.016 | +0.14 |
| 0.1875 | 0.934 | −0.59 |
| 0.25 | 0.707 | −3.01 |
| 0.375 | 0.078 | −22.2 |
| 0.5 | 0 | cero exacto |

El filtro deja pasar las bajas frecuencias con ganancia ≈ 1 y elimina la réplica espectral que genera el upsampling.

### Cómo correr el golden model

```bash
pip install numpy matplotlib
python3 Golden_model/frec_float.py
```

El script verifica el modelo contra la convolución lineal, exporta los vectores de referencia a `Golden_model/vectors/` y abre los gráficos.

Funciones principales:

| Función | Qué hace |
| --- | --- |
| `root_raised_cosine()` | Calcula los 8 coeficientes del RRC |
| `bloque_overlap_save(nuevas, previas, H)` | Procesa un bloque; devuelve las 8 salidas y el nuevo estado |
| `filter_overlap_save(x, h)` | Filtra una señal completa, bloque a bloque |
| `verify(h)` | Compara contra la convolución lineal en 6 datasets |
| `export_vectors(h)` | Genera los CSV de referencia |

### Verificación contra la convolución lineal

Error máximo (valor absoluto) entre overlap-save y la referencia:

| Dataset | Error vs filtro en el tiempo | Error vs convolución completa |
| --- | --- | --- |
| QPSK aleatorio, 256 símbolos | 6.28e-16 | 6.28e-16 |
| QPSK aleatorio, 4096 símbolos | 7.11e-16 | 7.11e-16 |
| Todo +1+1j (continua) | 2.22e-16 | 2.22e-16 |
| Alternado (máxima frecuencia de símbolo) | 1.57e-16 | 2.22e-16 |
| Impulso | 1.13e-16 | 1.13e-16 |
| Largo 203 (no múltiplo de 8) | 6.28e-16 | 6.28e-16 |

**Error máximo global: 7.11e-16**, del orden del ruido de redondeo de doble precisión. El filtro por bloques es equivalente al filtro directo.

![Salida I](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_salida_I.png)

Los puntos rojos (overlap-save) coinciden con la línea negra (filtro en el tiempo) en todas las muestras. La salida se retrasa 3.5 muestras respecto de la entrada, y se queda en ±1 cuando varios símbolos consecutivos tienen el mismo signo.

![Error](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_error.png)

El error se mantiene entre 1e-16 y 5e-16 y no crece con el índice de muestra.

### Vectores de referencia

Se guardan en `Golden_model/vectors/`:

| Archivo | Contenido |
| --- | --- |
| `h_float.csv` | 8 coeficientes h[n] |
| `H_k_float.csv` | 16 filas: parte real e imaginaria de H[k] |
| `x_in.csv` | 512 filas (I, Q): 256 símbolos QPSK con upsampling ×2 (valores 0 y ±2) |
| `y_ref_float.csv` | 519 filas (I, Q): salida de referencia (`len(x) + P − 1` muestras) |

Estos vectores sirven de entrada y de salida esperada para el modelo en punto fijo y para el testbench del RTL.

---

## Punto fijo

Modelo en aritmética de enteros con palabra finita (responsable: Ian). Replica la misma estructura de bloques que el modelo float, cuantizando cada etapa, y es la referencia **bit-exact** del RTL.

**Estado: pendiente.** Esta sección se completa a medida que se defina cada punto.

### Datos de partida (del modelo float)

| Señal | Valores | Consecuencia para el formato |
| --- | --- | --- |
| Entrada `x` (con ×Ts) | 0 y ±2 | `+2` no entra en un Q1.n con signo (rango `[−2, 2)`); hace falta un bit entero más, o no aplicar el ×Ts |
| Coeficientes `h[n]` | \|h\| ≤ 0.49 | Se resuelven con pocos bits enteros |
| `H[k]` | \|H\| ≤ 1.02 | Pasa apenas de 1: no cabe en un formato con rango `[−1, 1)` |
| Salida `y` | Picos de ≈ ±1.3 | Al menos 1 bit entero con signo |
| FFT de 16 puntos sin escalar | Crece hasta 16× (4 bits) | Se debe elegir entre ampliar la palabra o escalar por etapa |

### Formatos Qm.n

A definir con un análisis de rango dinámico por etapa (entrada, salida de la FFT, producto espectral, salida de la IFFT, salida final).

| Señal | Formato propuesto | Bits | Justificación |
| --- | --- | --- | --- |
| Entrada `x` (I, Q) | _pendiente_ | | |
| Coeficientes `h[n]` | _pendiente_ | | |
| `H[k]` (re, im) | _pendiente_ | | |
| Salida de la FFT | _pendiente_ | | |
| Salida del producto | _pendiente_ | | |
| Salida de la IFFT | _pendiente_ | | |
| Salida final `y` | _pendiente_ | | |
| Twiddles `W_16^k` | _pendiente_ | | |

### Políticas de cuantización

| Punto | Opciones | Decisión |
| --- | --- | --- |
| Truncado / redondeo | Redondeo evita el sesgo acumulativo | _pendiente_ |
| Overflow | Saturación o wrap-around | _pendiente_ |
| Escalado de la FFT / IFFT | Sin escalar, o 1/2 por etapa (compensado en la IFFT) | _pendiente_ |
| Multiplicación compleja | 4 mult. + 2 sumas, o forma de Gauss (3 + 5) | _pendiente_ |

La decisión sobre el ancho de palabra tiene efecto directo en el consumo (cada bit menos reduce lógica y conmutación); ver [Paralelización y PPA](Paralelizacion-PPA).

### Verificación

Dos comparaciones distintas:

| Comparación | Criterio |
| --- | --- |
| Modelo FXP vs RTL | **Bit-exact**: las salidas deben coincidir muestra a muestra |
| Modelo FXP vs golden model float | Error acotado por un umbral (en LSB o dB de SQNR), a definir |

Se usan los mismos datasets que en punto flotante (los 6 de la tabla de arriba), más los casos de amplitud máxima y con ruido.

| Dataset | Error máx. vs float | SQNR [dB] | ¿Bit-exact vs RTL? |
| --- | --- | --- | --- |
| QPSK aleatorio, 256 símbolos | | | |
| QPSK aleatorio, 4096 símbolos | | | |
| Todo +1+1j (continua) | | | |
| Alternado | | | |
| Impulso | | | |
| Largo 203 (no múltiplo de 8) | | | |
| Amplitud máxima | | | |
| Con ruido | | | |

### Vectores de referencia

Los vectores FXP se generan a partir de los float, cuantizados a complemento a dos y exportados en hexadecimal para `$readmemh`:

| Archivo | Contenido |
| --- | --- |
| `x_in_fxp.hex` | Entrada cuantizada |
| `H_k_fxp.hex` | `H[k]` cuantizada |
| `y_ref_fxp.hex` | Salida esperada del modelo FXP (referencia del RTL) |

_(Nombres tentativos.)_

---

## Comparación punto flotante vs punto fijo

Resultados y análisis en [Float vs FXP](Float-vs-FXP).

## Paralelización

El enunciado pide el **mayor grado de paralelización posible** en FFT, multiplicación espectral e IFFT. Opciones a evaluar:

| Bloque | Opciones |
| --- | --- |
| FFT / IFFT | Totalmente paralela (combinacional o pipeline por etapas), radix-2 / radix-4, arquitecturas SDF / MDC |
| Multiplicación espectral | 16 multiplicadores complejos en paralelo (o menos, usando la simetría conjugada de H[k]) |
| Datapath completo | Pipeline entre FFT → producto → IFFT para sostener un bloque de 8 muestras por iteración |

Resultados y comparación en [Paralelización y PPA](Paralelizacion-PPA).

## Pendientes

- Confirmar Ts y la normalización de h[n] con el equipo (afecta también el rango de la entrada en punto fijo).
- Análisis de rango dinámico y definición de los formatos Qm.n.
- Políticas de redondeo, saturación y escalado de la FFT.
- Modelo en punto fijo (Ian) y comparación float vs FXP con umbrales de aceptación.
- Arquitectura del RTL y análisis PPA.
