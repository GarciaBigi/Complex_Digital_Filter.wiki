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
| Período de símbolo (Ts) | 2 muestras | Coincide en ambos modelos (en el golden FXP se llama OS = 2); **confirmar con el equipo** |
| Normalización de h[n] | max\|H[k]\| = 1 | Acordada: es la del golden de punto fijo; el filtro no amplifica ninguna frecuencia |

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
símbolos QPSK (±1) → upsampling por Ts (ceros intercalados) → filtro RRC de 8 taps
```

La referencia es la convolución lineal directa (filtro en el tiempo). El filtro en frecuencia se valida contra ella.

## Implementación

| Versión | Responsable | Archivo | Estado |
| --- | --- | --- | --- |
| Golden model float | Luka | `Golden_model/frec_float/frec_float.py` | ✔ Terminado |
| Golden model FXP | Ian | `Golden_model/frec_pf/` | ✔ Terminado |
| RTL | Grupo Frecuencia (Luka e Ian) | A definir | Pendiente |

---

## Punto flotante

Modelo de referencia en doble precisión (numpy). Es el punto de partida contra el que se mide el modelo en punto fijo.

### Coeficientes y respuesta en frecuencia

![Coeficientes h[n]](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_coeficientes.png)

h[n] = [0.007687, −0.077948, 0.077948, 0.484309, 0.484309, 0.077948, −0.077948, 0.007687]

Es simétrico, con fase lineal y un retardo de 3.5 muestras. Normalizado para que el máximo de |H[k]| sea 1.

![Respuesta en frecuencia](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_respuesta_frecuencia.png)

| Frecuencia (ciclos/muestra) | Ganancia | dB |
| --- | --- | --- |
| 0 | 0.984 | −0.14 |
| 0.125 | 1.000 | 0.00 |
| 0.1875 | 0.919 | −0.73 |
| 0.25 | 0.696 | −3.15 |
| 0.375 | 0.077 | −22.3 |
| 0.5 | 0 | cero exacto |

El eje horizontal va de −0.5 a 0.5 ciclos/muestra. El gráfico de punto fijo del golden de Ian usa la misma curva con el eje en f/(1/T), que vale el doble (0.25 ciclos/muestra = 0.5 en su eje; el cero exacto en 0.5 ciclos/muestra es ±1 en el suyo).

El filtro deja pasar las bajas frecuencias con ganancia ≈ 1 (el máximo, 1.000, está en 0.125 ciclos/muestra) y elimina la réplica espectral que genera el upsampling.

### Cómo correr el golden model

```bash
pip install numpy matplotlib
python3 Golden_model/frec_float/frec_float.py
```

El script verifica el modelo contra la convolución lineal, exporta los vectores de referencia a `Golden_model/frec_float/vectors/` y abre los gráficos.

Funciones principales:

| Función | Qué hace |
| --- | --- |
| `root_raised_cosine()` | Calcula los 8 coeficientes del RRC |
| `bloque_overlap_save(nuevas, previas, H)` | Procesa un bloque; devuelve las 8 salidas y el nuevo estado |
| `filter_overlap_save(x, h)` | Filtra una señal completa, bloque a bloque |
| `verify(h)` | Compara contra la convolución lineal en 6 datasets |
| `export_vectors(h)` | Genera los CSV de referencia |

### Verificación contra la convolución lineal

Error máximo (valor absoluto) entre overlap-save y la referencia (filtro en el tiempo y convolución lineal completa dan el mismo error):

| Dataset | Error máximo |
| --- | --- |
| QPSK aleatorio, 256 símbolos | 3.14e-16 |
| QPSK aleatorio, 4096 símbolos | 3.38e-16 |
| Todo +1+1j (continua) | 1.57e-16 |
| Alternado (máxima frecuencia de símbolo) | 1.11e-16 |
| Impulso | 5.56e-17 |
| Largo 203 (no múltiplo de 8) | 2.48e-16 |

**Error máximo global: 3.38e-16**, del orden del ruido de redondeo de doble precisión. El filtro por bloques es equivalente al filtro directo.

![Salida I](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_salida_I.png)

Los puntos rojos (overlap-save) coinciden con la línea negra (filtro en el tiempo) en todas las muestras. La salida se retrasa 3.5 muestras respecto de la entrada, y el pico de la salida es ≈ 0.65 (la entrada vale 0 o ±1).

![Error](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_error.png)

El error se mantiene en el orden de 1e-16 y no crece con el índice de muestra.

### Vectores de referencia

Se guardan en `Golden_model/frec_float/vectors/`:

| Archivo | Contenido |
| --- | --- |
| `h_float.csv` | 8 coeficientes h[n] |
| `H_k_float.csv` | 16 filas: parte real e imaginaria de H[k] |
| `x_in.csv` | 512 filas (I, Q): 256 símbolos QPSK con upsampling ×2 (valores 0 y ±1, sin escalar por Ts) |
| `y_ref_float.csv` | 519 filas (I, Q): salida de referencia (`len(x) + P − 1` muestras) |

Son la referencia en punto flotante. Los vectores para el testbench del RTL (en hexadecimal, por etapa) los genera el modelo de punto fijo; ver más abajo.

---

## Punto fijo

Modelo bit-exact en aritmética de enteros con la librería [fxpmath](https://github.com/francof2a/fxpmath) (responsable: Ian). Replica la estructura del modelo float (overlap-save, FFT/IFFT radix-2 de 16 puntos) con redondeo y saturación en cada etapa, y es la referencia **bit a bit** del RTL. Código y documentación en `Golden_model/frec_pf/`.

### Alineación con el modelo float

Los dos modelos usan la **misma normalización** (max\|H[k]\| = 1) y la **misma escala de entrada** (símbolos ±1 con ceros intercalados, sin ×Ts), así que sus coeficientes y salidas son directamente comparables. El float se alineó con el punto fijo porque los anchos de este último se calcularon con esa cota. El pico de salida de ambos para QPSK aleatoria es ≈ 0.65.

Con esa normalización h[3] = h[4] = 0.4843. Antes el float usaba Σh = 1 y ×Ts, lo que daba 0.4922 y un pico de ≈ 1.3.

### Formatos de punto fijo

Notación S(NB, NBF): NB bits totales con signo, NBF bits fraccionarios.

| Nodo | Formato | Justificación |
| --- | --- | --- |
| Entrada x[n] | S(8,6) | ±1 exacto, 1 bit entero |
| Twiddles W y H[k] | S(10,8) | Representan +1 exacto |
| FFT, etapas 1 → 4 | S(11,8) → S(14,8) | Sin escalado; crece 1 bit entero por etapa (cota \|X\| ≤ 2^s·√2) |
| Y[k] = X[k]·H[k] | S(14,8) | \|Y\| ≤ 16·√2 = 22.6 → 5 bits enteros |
| IFFT, etapas 1 → 4 | S(14,8) | ÷2 por etapa (implementa el 1/16), así el ancho no crece |
| Salida y[n] | S(10,8) | \|y\| ≤ √2·Σ\|h\| = 1.83 → 1 bit entero |

Los anchos salen de `make_cfg()` en `config.py` a partir de tres parámetros (`NBF_D`, `NB_TW`, `NB_H`) con cotas de peor caso, así que no puede haber overflow para entradas QPSK. Se exportan al RTL en `vectors/rom/golden_params.svh`.

### Políticas de cuantización

| Punto | Decisión |
| --- | --- |
| Redondeo | Half-up (`(v + 2^(s−1)) >>> s`), una sola vez por salida de cada mariposa y multiplicador, que operan a ancho completo |
| Overflow | Saturación (de protección; el contador de overflow da 0 en todos los datasets) |
| Escalado | FFT sin escalar; IFFT con ÷2 por etapa |
| Multiplicación compleja | 4 mult. + 2 sumas (forma directa) |
| H[k] | Se cuantiza la H ideal, no la FFT de h cuantizado |

Dos detalles de fxpmath que el RTL debe respetar, ya cubiertos en `test_math.py`: `rounding="trunc"` redondea hacia cero (el truncado de hardware es `floor`), y `rounding="around"` lleva los empates al par (el RTL usa half-up). El ÷2 de la IFFT se hace multiplicando por 0.5, que es exacto.

### Arquitectura del bloque

![Diagrama de bloques](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_pf_diagrama_bloques.png)

- **FFT radix-2 DIT**, 4 etapas × 8 mariposas, con entrada en orden bit-reverso (solo cableado).
- Para máxima paralelización se instancian las 32 mariposas, con un registro de pipeline entre etapas: **1 bloque (8 muestras de salida) por ciclo**.
- Latencia: 1 bloque más 4 (FFT) + 1 (multiplicación) + 4 (IFFT) etapas de pipeline.
- **Twiddles triviales:** en las etapas 1 y 2 valen 1 y −j y se resuelven sin multiplicadores. Es una optimización del RTL; el modelo calcula todo genéricamente y da el mismo resultado bit a bit.
- Las ROM de H[k] y de twiddles son constantes precalculadas.

### Resultados: float vs punto fijo

2048 símbolos por dataset, formatos de la tabla anterior:

| Dataset | SQNR fijo vs float [dB] | Error máx. [LSB de salida] | Pico de salida | Overflows |
| --- | --- | --- | --- | --- |
| random_a | 48.9 | 2.08 | 0.648 | 0 |
| random_b | 48.9 | 2.08 | 0.648 | 0 |
| impulse | 39.7 | 1.03 | 0.484 | 0 |
| constant | 67.6 | 1.05 | 0.570 | 0 |
| alternating | 68.0 | 1.05 | 0.562 | 0 |
| worst_case | 51.1 | 1.14 | 0.648 | 0 |

La equivalencia entre el overlap-save float y el FIR en el tiempo se mantiene en ~1e-16 en todos los casos (columna `max|FIR tiempo − OLS float|` de `docs/resultados.md`). En punto fijo, el error máximo es de ≈ 2 LSB de salida.

Los datasets son los de `signals.py`: dos aleatorios, impulso, constante, alternado y un `worst_case` de máxima suma constructiva a la salida.

![Float vs punto fijo](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_pf_float_vs_fijo.png)

### Barrido de anchos

El SQNR sube unos 6 dB por bit fraccionario interno (`NBF_D`) y el redondeo rinde unos 5–10 dB más que el truncado. Con los formatos elegidos (`NBF_D = 8`), el SQNR queda limitado por los 10 bits de los twiddles (≈ 61 dB solos) y de H[k] (≈ 54 dB solos), que lo bajan de 53.3 dB (coeficientes de 16 bits) a los 48.9 dB medidos.

| NBF_D | SQNR redondeo [dB] | SQNR truncado [dB] |
| --- | --- | --- |
| 4 | 24.7 | 19.6 |
| 6 | 36.0 | 31.9 |
| 8 | 53.3 | 43.8 |
| 10 | 61.0 | 55.7 |
| 12 | 72.9 | 67.5 |
| 14 | 84.4 | 77.3 |

![SQNR vs bits](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ff_pf_sqnr_vs_bits.png)

> Nota: el barrido de `NBF_D` se hizo con twiddles y H[k] de 16 bits (coeficientes casi ideales), por eso da 53.3 dB para `NBF_D = 8`. El diseño final usa 10 bits en ambos y queda en 48.9 dB: la diferencia es el costo de cuantizar los coeficientes. Los barridos de `NB_TW` y `NB_H` se hicieron con `NBF_D = 14`.

### Cómo correr el golden model FXP

```bash
cd Golden_model/frec_pf/python_math
pip install -r requirements.txt     # numpy, matplotlib, fxpmath==0.4.10
python3 test_math.py                # 6 tests (incluye comparación bit a bit contra ../vectors)
python3 run_math.py                 # métricas, gráficos, vectores y reporte en out/
```

`run_math.py` compara los vectores que genera contra `vectors/`: informa **74/74 archivos idénticos** (verificado, junto con los 6 tests).

### Vectores de referencia para el RTL

Están en `Golden_model/frec_pf/vectors/`, uno por dataset (`random_a`, `random_b`, `impulse`, `constant`, `alternating`, `worst_case`) más `rom/`.

| Archivo | Contenido |
| --- | --- |
| `x_in.hex` / `x_in.txt` | Entrada: 512 muestras complejas, enteros S(8,6) (el valor 1.0 es 64) |
| `blk_in.hex` | Bloques de 16 muestras ya armados (8 viejas + 8 nuevas) |
| `fft_st1.hex` … `fft_st4.hex` | Salida de cada etapa de la FFT |
| `spec_mult.hex` | Producto espectral Y[k] |
| `ifft_st1.hex` … `ifft_st4.hex` | Salida de cada etapa de la IFFT |
| `y_out.hex` / `y_out.txt` | Salida final esperada |
| `rom/H.hex`, `rom/twiddle.hex` | ROM de H[k] (16 valores) y de twiddles W_16^k (k = 0 … 7) |
| `rom/golden_params.svh` | Anchos de cada nodo para el RTL (`localparam`) |

Las palabras complejas están empaquetadas como `{im, re}`. Con vectores por etapa se puede depurar el RTL nodo a nodo, no solo la salida final.

---

## Comparación punto flotante vs punto fijo

Los resultados por dataset (SQNR, error en LSB, overflows) están en la sección Punto fijo. El análisis completo y los umbrales de aceptación van en [Float vs FXP](Float-vs-FXP).

| Aspecto | Punto flotante | Punto fijo |
| --- | --- | --- |
| Precisión | Doble precisión (error ~1e-16 vs convolución lineal) | SQNR 40 – 68 dB, error ≤ ~2 LSB de salida |
| Overflow | No aplica | 0 en todos los datasets (anchos por cotas de peor caso) |
| Uso | Referencia ideal | Referencia bit-exact del RTL |

### Conclusiones

1. **El punto fijo reproduce al float con error de cuantización puro.** El overlap-save float coincide con el filtro en el tiempo a ~1e-16, así que toda la diferencia que mide el punto fijo (≈ 1 a 2 LSB de salida, es decir ≈ 0.004 a 0.008 con LSB = 2⁻⁸) viene de la cuantización y no del algoritmo.
2. **El error absoluto es parecido en todos los datasets; lo que cambia es el SQNR.** El error máximo va de 1.03 a 2.08 LSB, pero el SQNR va de 39.7 dB (impulso) a 68 dB (alternado). El impulso es el peor porque su señal tiene muy poca energía (pico 0.48) frente al mismo piso de ruido de cuantización. No indica un problema del diseño.
3. **No hay overflow en ningún caso, incluido el peor caso de amplitud.** El dataset `worst_case` llega a 0.648, que coincide con el máximo teórico por componente (0.6479, la suma de |h| de una fase polifásica). Los formatos son seguros.
4. **Los formatos tienen margen de sobra, y se puede ahorrar bits.** Las cotas de diseño (|X| ≤ 16·√2 = 22.6 y |y| ≤ 1.83) no consideran que la mitad de las muestras del bloque son ceros por el upsampling. Con esa información las cotas reales son |X| ≤ 8·√2 = 11.3 (verificado: el máximo medido sobre 40 000 bloques aleatorios es 11.31) y |y| ≤ 0.648 por componente. Eso permite, en principio, **un bit entero menos** en la etapa 4 de la FFT, en el producto, en la IFFT y en la salida (S(9,8) alcanza para ±1). Hay que verificarlo con el golden y con los datasets, y solo vale si la entrada siempre es QPSK con OS = 2. Menos bits significan menos área y menos consumo.
5. **El SQNR está limitado por la cuantización de los coeficientes, no por el camino de datos.** Con twiddles y H de 16 bits el SQNR sería 53.3 dB; con los 10 bits reales baja a 48.9 dB. Subir `NBF_D` por encima de 8 no ayudaría sin ensanchar también los coeficientes.
6. **Redondeo en vez de truncado se justifica.** Con `NBF_D = 8` el redondeo da 53.3 dB contra 43.8 dB del truncado (≈ 9.5 dB más), a un costo de un sumador de ½ LSB por nodo.
7. **Con ~49 dB el filtro no es el límite del sistema.** La cuantización agrega un ruido muy por debajo del que tendría un canal real (decenas de dB de SNR), así que el punto fijo es suficiente para esta aplicación. Cada bit fraccionario menos cuesta unos 6 dB: bajar `NBF_D` de 8 a 7 daría ≈ 47 dB (con coeficientes ideales) y ahorraría área y consumo. Si ese ahorro vale la pena depende del umbral de aceptación, que el equipo todavía no definió.

**Decisión del diseño:** se adopta el formato actual como referencia del RTL. Quedan como optimizaciones a evaluar contra los umbrales y el PPA: (a) un bit entero menos en las etapas finales y la salida, (b) `NBF_D` menor. Ambas se prueban en el golden, comparando contra los mismos vectores.

**Limitaciones de la comparación:** se probó con 6 datasets de QPSK, sin el dataset con ruido; y no hay umbral formal de pasa/no pasa.

## Paralelización

El enunciado pide el **mayor grado de paralelización posible** en FFT, multiplicación espectral e IFFT. Opciones a evaluar:

| Bloque | Opciones |
| --- | --- |
| FFT / IFFT | Totalmente paralela (combinacional o pipeline por etapas), radix-2 / radix-4, arquitecturas SDF / MDC |
| Multiplicación espectral | 16 multiplicadores complejos en paralelo (o menos, usando la simetría conjugada de H[k]) |
| Datapath completo | Pipeline entre FFT → producto → IFFT para sostener un bloque de 8 muestras por iteración |

Estado: el golden FXP ya toma la opción más paralela como referencia de arquitectura (32 mariposas instanciadas, 16 multiplicadores complejos en el producto, pipeline por etapa, un bloque de 8 muestras por ciclo). Falta confirmarla en el RTL y medir su costo.

Resultados y comparación en [Paralelización y PPA](Paralelizacion-PPA).



## Pendientes

- Confirmar Ts = 2 con el equipo (coincide en ambos modelos y en el golden de tiempo; falta acordarlo formalmente).
- Comparar directamente las salidas float y FXP con las mismas señales (hoy cada modelo tiene sus propios datasets, con la misma normalización).
- Evaluar con Ian las optimizaciones de bits de la conclusión 4 (un bit entero menos en las etapas finales y la salida) y de `NBF_D`.
- Definir los umbrales de aceptación float vs FXP (hoy se reporta SQNR y error máximo en LSB, sin criterio de pasa/no pasa).
- Agregar el dataset con ruido a la comparación (hoy hay 6 datasets).
- Decidir si el RTL usa los twiddles triviales de las etapas 1 y 2 y la forma de Gauss en el producto (impacto en área y consumo).
- Arquitectura del RTL y análisis PPA.
