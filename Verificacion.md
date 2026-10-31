# Verificación y pruebas

## Entorno

| Etapa | Herramienta |
|---|---|
| Golden models | Python 3 con numpy y matplotlib; punto fijo con fxpmath 0.4.10 |
| Tests del golden FXP | `Golden_model/frec_pf/python_math/test_math.py` (6 tests) |
| Simulación RTL | Icarus Verilog (`iverilog -g2012`, `vvp`), GTKWave |
| Síntesis | Yosys: `synth_xilinx` (estadísticas FPGA) y SKY130 HD (ASIC) |
| Timing y potencia | OpenSTA, con la actividad de la simulación del netlist |

## Flujo de verificación

```
Golden model float ──► Golden model FXP ──► RTL ──► Comparación
```

- **Float:** se valida contra la convolución lineal directa (filtro en el tiempo).
- **FXP:** se compara contra el float (SQNR, error en LSB) y genera los vectores del RTL.
- **RTL:** se compara bit a bit contra los vectores del FXP, en la salida y en cada etapa.

## Vectores de prueba

| Origen | Ubicación | Formato |
|---|---|---|
| Float (frecuencia) | `Golden_model/frec_float/vectors/` | CSV en float: h, H[k], x_in, y_ref |
| FXP (frecuencia) | `Golden_model/frec_pf/vectors/<dataset>/` | Hex para `$readmemh`, palabras complejas `{im, re}`: x_in, bloques, cada etapa de FFT e IFFT, producto espectral, y_out |
| FXP (ROM) | `Golden_model/frec_pf/vectors/rom/` | `H.hex`, `twiddle.hex`, `golden_params.svh` (anchos de cada nodo) |
| FXP (tiempo) | `Golden_model/tiempo_pf/vectors/<dataset>/` | Hex `{im, re}`: x_in (idéntico al de frecuencia) e y_out |
| FXP (tiempo, ROM) | `Golden_model/tiempo_pf/vectors/rom/` | `h.hex`, `tiempo_params.svh` |

## Conjuntos de datos

| Conjunto | Descripción | Propósito | Golden float | Golden FXP (tiempo y frecuencia) |
|---|---|---|---|---|
| Aleatorio | Símbolos QPSK pseudoaleatorios | Caso típico | 256 y 4096 símbolos | `random_a`, `random_b` |
| Constante | Todos los símbolos iguales | Respuesta en continua | ✔ | `constant` |
| Alternante | Secuencia +1 / −1 | Máxima frecuencia de símbolo | ✔ | `alternating` |
| Impulso | Un símbolo seguido de ceros | Verificar los coeficientes | ✔ | `impulse` |
| Amplitud máxima | Signos alineados con los de h (suma constructiva máxima) | Desbordamiento y saturación | — | `worst_case` |
| Estrés | 512 muestras aleatorias sin sobremuestreo (no QPSK) | Redondeo en todas las mariposas de la FFT | — | `stress` (filtro en frecuencia) |
| Largo no múltiplo de 8 | 203 símbolos | Relleno del último bloque | ✔ | — |

## Criterios de aceptación

| Comparación | Criterio |
|---|---|
| Float vs convolución lineal | Error ≤ 1e-12 (`assert` en `frec_float.py`) |
| Float vs FXP | SQNR y error máximo en LSB de salida, sin overflows |
| FXP vs RTL | Coincidencia bit a bit, en la salida y en cada etapa |
| Tiempo vs frecuencia (float) | Igualdad a nivel de redondeo de doble precisión |
| Tiempo vs frecuencia (FXP) | Diferencia máxima entre salidas, en LSB |

## Resultados

| Prueba | Conjunto | Resultado |
|---|---|---|
| Frecuencia float vs convolución lineal | 6 datasets | Error máximo 3.38e-16 |
| Frecuencia FXP vs float | 6 datasets | SQNR 39.7 – 68.0 dB, error ≤ 2.08 LSB, 0 overflows |
| Tests del golden FXP | — | 6/6 |
| Vectores FXP regenerados vs repositorio | 6 datasets + ROM | 74/74 archivos idénticos |
| Tiempo float vs `np.convolve` | 7 señales | Error máximo 1.6e-16; impulso igual a h[k]; peor caso alcanza la cota 0.6479 |
| Tiempo FXP vs float | 6 datasets | SNR 64.7 – 68.2 dB, error ≤ 0.14 LSB, sin saturación |
| Tiempo FXP: respuesta al impulso | impulse | Bit a bit igual a los coeficientes cuantizados |
| Tiempo FXP vs frecuencia FXP | 6 datasets | Diferencia ≤ 1 LSB |
| RTL `ols_buffer` vs golden FXP (`blk_in.hex`) | 6 datasets + 2 con huecos + rampa | 10/10 PASS, bit a bit |
| RTL `fft16` (FFT) vs golden FXP (`fft_st1..4.hex`) | 6 datasets + `stress` | 7/7 PASS, bit a bit en cada etapa |
| RTL `spec_mult` vs golden FXP (`spec_mult.hex`) | 6 datasets | 6/6 PASS, 6144 bins, bit a bit |
| RTL `fft16` (IFFT) vs golden FXP (`ifft_st1..4.hex`) | 6 datasets + `stress` | 7/7 PASS, bit a bit en cada etapa |
| RTL `freq_filter` (filtro completo) vs golden FXP (`y_out.hex`) | 6 datasets + `stress` + 2 con huecos | 9/9 PASS, bit a bit |
| Netlist SKY130 de `freq_filter` (simulación gate level) vs golden FXP | `random_a`, con 100, 50, 25 y 10 % de ciclos con muestra | 512/512 muestras bit a bit en cada caso |
| RTL `fir_serial` (filtro en el tiempo) vs golden FXP (`y_out.hex`) | 6 datasets, continuos y con huecos | 12/12 PASS, bit a bit |

Detalle en [Filtro en el tiempo](Filtro-Tiempo), [Filtro en la frecuencia](Filtro-Frecuencia) y [Float vs FXP](Float-vs-FXP).
