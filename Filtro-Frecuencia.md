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
| Período de símbolo (Ts) | 2 muestras | Muestras por símbolo (OS = 2 en el golden de punto fijo) |
| Normalización de h[n] | max\|H[k]\| = 1 | El filtro no amplifica ninguna frecuencia; H[k] entra en el mismo formato que los twiddles |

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

| Versión | Responsable | Ubicación |
| --- | --- | --- |
| Golden model float | Luka | `Golden_model/frec_float/frec_float.py` |
| Golden model FXP | Ian | `Golden_model/frec_pf/` |
| RTL | Luka e Ian | `RTL/frec/` |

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

Modelo bit-exact en aritmética de enteros con la librería [fxpmath](https://github.com/francof2a/fxpmath). Replica la estructura del modelo float (overlap-save, FFT/IFFT radix-2 de 16 puntos) con redondeo y saturación en cada etapa, y es la referencia **bit a bit** del RTL. Código y documentación en `Golden_model/frec_pf/`.

Usa la misma normalización (max\|H[k]\| = 1) y la misma escala de entrada (símbolos ±1 con ceros intercalados) que el modelo float, por lo que coeficientes y salidas son directamente comparables.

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

| Punto | Política |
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

El barrido de `NBF_D` se hizo con twiddles y H[k] de 16 bits; los barridos de `NB_TW` y `NB_H`, con `NBF_D = 14`. Por eso la fila `NBF_D = 8` da 53.3 dB, mientras que el diseño final, con coeficientes de 10 bits, da 48.9 dB.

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

Los resultados por dataset (SQNR, error en LSB, overflows) están en la sección Punto fijo. El resumen de ambos filtros está en [Float vs FXP](Float-vs-FXP).

| Aspecto | Punto flotante | Punto fijo |
| --- | --- | --- |
| Precisión | Doble precisión (error ~1e-16 vs convolución lineal) | SQNR 40 – 68 dB, error ≤ ~2 LSB de salida |
| Overflow | No aplica | 0 en todos los datasets (anchos por cotas de peor caso) |
| Uso | Referencia ideal | Referencia bit-exact del RTL |

### Conclusiones

1. **El punto fijo reproduce al float con error de cuantización puro.** El overlap-save float coincide con el filtro en el tiempo a ~1e-16, así que toda la diferencia que mide el punto fijo (≈ 1 a 2 LSB de salida, es decir ≈ 0.004 a 0.008 con LSB = 2⁻⁸) viene de la cuantización y no del algoritmo.
2. **El error absoluto es parecido en todos los datasets; lo que cambia es el SQNR.** El error máximo va de 1.03 a 2.08 LSB, pero el SQNR va de 39.7 dB (impulso) a 68 dB (alternado). El impulso es el peor porque su señal tiene muy poca energía (pico 0.48) frente al mismo piso de ruido de cuantización. No indica un problema del diseño.
3. **No hay overflow en ningún caso, incluido el peor caso de amplitud.** El dataset `worst_case` llega a 0.648, que coincide con el máximo teórico por componente (0.6479, la suma de |h| de una fase polifásica). Los formatos son seguros.
4. **Los formatos tienen margen.** Las cotas de diseño (\|X\| ≤ 16·√2 = 22.6 y \|y\| ≤ 1.83) no consideran que la mitad de las muestras de cada bloque son ceros por el upsampling. Teniéndolo en cuenta, \|X\| ≤ 8·√2 = 11.3 y \|y\| ≤ 0.648 por componente: la etapa 4 de la FFT, el producto, la IFFT y la salida tienen un bit entero de margen.
5. **El SQNR está limitado por la cuantización de los coeficientes.** Con twiddles y H de 16 bits el SQNR es 53.3 dB; con los 10 bits del diseño es 48.9 dB.
6. **El redondeo mejora el SQNR frente al truncado.** Con `NBF_D = 8` el redondeo da 53.3 dB contra 43.8 dB del truncado (≈ 9.5 dB más), a un costo de un sumador de ½ LSB por nodo.
7. **Cada bit fraccionario interno aporta ≈ 6 dB de SQNR.** Con `NBF_D = 7` el barrido da 47.4 dB y con `NBF_D = 8`, 53.3 dB (coeficientes de 16 bits).

---

## RTL

Implementación en SystemVerilog (compatible con Yosys 0.9), verificada bit a bit contra los vectores del golden en punto fijo. Simulación con Icarus Verilog (`iverilog -g2012`, `vvp`) y GTKWave.

```
RTL/frec/
├── src/    módulos sintetizables
├── tb/     testbenches
└── sim/    run.sh (simulación de todos los módulos) y synth.sh (esquemáticos y estadísticas con Yosys)
```

### Interfaz entre módulos

Todos los módulos comparten la misma convención, de modo que la salida de uno se conecta directamente a la entrada del siguiente:

| Señal | Descripción |
| --- | --- |
| `clk`, `rst_n` | Reloj y reset asincrónico activo en bajo |
| `in_valid` / `out_valid` | Indica que el bus de datos tiene un valor válido en ese ciclo |
| Bus de datos | Palabras complejas `{im, re}`, mismo formato que los `.hex`. En los buses de bloque, el elemento k ocupa `[k*W +: W]` |

El control queda distribuido en las señales `valid`: cada etapa entrega su `out_valid` como `in_valid` de la siguiente.

### Módulos

| Módulo | Función |
| --- | --- |
| `ols_buffer` | Armado de bloque: 8 muestras anteriores + 8 nuevas |
| FFT 16 | 4 etapas radix-2 |
| `spec_mult` | Multiplicación espectral Y[k] = X[k]·H[k] |
| IFFT 16 | 4 etapas radix-2, ÷2 por etapa |
| Selección | Últimas 8 de 16 y salida en serie |

### `ols_buffer`: armado de bloque

Recibe una muestra por ciclo (`s_valid`, `s_data` en S(8,6)) y cada 8 muestras nuevas entrega un bloque de 16 (`blk_valid`, `blk`):

```
bloque b = [ x[8b−8] … x[8b−1] | x[8b] … x[8b+7] ]      (muestras previas iniciales en cero)
```

| Elemento | Implementación |
| --- | --- |
| Almacenamiento | Dos bancos de 8 registros: `nuevo` (bloque en curso) y `viejo` (bloque anterior) |
| Escritura | Cada muestra se escribe en `nuevo[cnt]`: un solo registro conmuta por muestra, en lugar de los 16 de un registro de desplazamiento |
| Fin de bloque | Con la octava muestra (`cnt = 7`) se arma el bloque y `nuevo` pasa a `viejo`. La octava muestra se toma directamente de la entrada, porque se escribe en `nuevo[7]` en ese mismo flanco |
| Latencia | 1 ciclo desde la octava muestra hasta `blk_valid` |
| Tasa | Un bloque cada 8 muestras válidas; los ciclos sin muestra (`s_valid = 0`) no avanzan el armado |

### `spec_mult`: multiplicación espectral

Procesa los 16 bins de un bloque en un ciclo con 16 multiplicadores complejos en paralelo:

| Etapa | Implementación |
| --- | --- |
| Entrada | X[k] en S(14,8) |
| Coeficientes | ROM de 16 valores H[k] en S(10,8), cargada desde `rom/H.hex` |
| Producto | A ancho completo (25 bits, 16 fraccionarios): `re = x_re·h_re − x_im·h_im`, `im = x_re·h_im + x_im·h_re` |
| Redondeo | Half-up, una sola vez: `(p + 2⁷) >>> 8` |
| Saturación | A S(14,8) |
| Salida | Registrada, con enable `in_valid` (1 ciclo de latencia) |

Ejemplo (bloque 0, bin 1, `random_a`): X = (−874, −362), H = (50, −250) → p_re = −134 200, p_im = 200 400 → Y = (−524, 783), igual al golden.

### Verificación

| Módulo | Entrada | Salida esperada | Pruebas | Resultado |
| --- | --- | --- | --- | --- |
| `ols_buffer` | `x_in.hex` | `blk_in.hex` | 6 datasets continuos, 2 con ciclos sin muestra, rampa continua y con huecos | 10/10 PASS, 64/64 bloques en cada una |
| `spec_mult` | `fft_st4.hex` | `spec_mult.hex` | 6 datasets | 6/6 PASS, 6144 bins sin error |

La prueba con rampa (todas las muestras distintas y no nulas) complementa los datasets del golden: con upsampling por 2, todas las muestras impares de los datasets QPSK valen cero, por lo que un error que afecte solo a esas posiciones no se detecta con ellos.

También se simularon con los mismos testbenches los circuitos generados por Yosys 0.9 (`prep`), con el mismo resultado.

### Síntesis (Xilinx 7-series, `synth_xilinx`)

| Módulo | Yosys | Flip-flops | DSP48 | LUTs | Camino más largo |
| --- | --- | --- | --- | --- | --- |
| `ols_buffer` | 0.44 | 372 | 0 | 8 | 13 |
| `ols_buffer` | 0.9 | 500 | 0 | 1001 | 17 |
| `spec_mult` | 0.44 | 449 | 64 | 1472 | 15 |
| `spec_mult` | 0.9 | 449 | 0 | 6938 | 35 |

Las diferencias entre versiones se deben a la herramienta: Yosys 0.9 no infiere bloques DSP48 (implementa los 64 multiplicadores con LUTs y cadenas de acarreo), no fusiona los registros duplicados de `ols_buffer` (`blk[8..15]` y `viejo[0..7]` cargan siempre el mismo valor) e implementa los enables y la polaridad del reset con LUTs.
