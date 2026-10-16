# Paralelización y optimización PPA

Una vez validadas las versiones base, se implementan variantes paralelas y se mide el impacto en **Performance, Power y Area (PPA)**.

## Estrategias por integrante

| Integrante | Estrategia | Objetivo principal |
|---|---|---|
| Brian | Rápida en Tiempo | Performance |
| Giovanni | Lenta en Tiempo | Área / Power |
| Ian | Paralelización en Frecuencia | Performance |
| Luka | Síntesis y Low Power | Power / Área |

## Opciones de arquitectura

| Arquitectura | Idea | Efecto esperado |
|---|---|---|
| Pipeline | Registros entre etapas para acortar el camino crítico | Mayor frecuencia máxima |
| Sistólica | Celdas idénticas con flujo regular de datos | Alta frecuencia y regularidad |
| Folded | Reutiliza recursos en el tiempo | Menor área |
| Paralelo | Replica unidades de cálculo | Mayor throughput |

## Estrategias de bajo consumo y síntesis

Base teórica: Módulo 10 (Diseño Low Power).

`P_dinámica = α · C · V² · f`. Desde el RTL, la forma más directa de bajar el consumo es reducir la actividad de conmutación α, con una señal de habilitación (`sample_valid`) que acompaña a los datos en todo el diseño.

### Técnicas

| Técnica | Qué hace | Dónde aplica |
| --- | --- | --- |
| Clock gating (ICG) | Corta el reloj a los registros sin dato válido. Celda latch + AND (`sky130_fd_sc_hd__dlclkp_1`), inferida con `if (en)` en el RTL. | Registros de ambos filtros, buffers de bloque, pipeline de la FFT |
| Operand isolation | Fuerza a 0 las entradas de un multiplicador cuando `en = 0`. | Multiplicadores complejos de FFT, producto espectral e IFFT |
| Multiplicador complejo de Gauss | 3 mult. + 5 sumas en lugar de 4 + 2 (−25 % de multiplicaciones). | FFT, IFFT, producto espectral |
| Simetría de coeficientes | Se suman las muestras simétricas antes de multiplicar (mitad de multiplicadores). | Filtro en el tiempo |
| Simetría de H[k] | `H[16−k] = conj(H[k])`, `H[8] = 0`: solo 9 valores en ROM. | Filtro en frecuencia |
| Twiddles triviales | En las etapas 1 y 2 de la FFT los twiddles valen 1 y −j y no requieren multiplicadores. | FFT e IFFT |
| Wordlength mínimo | Menos bits, menos lógica y conmutación (≈ 6 dB de SQNR por bit). | Todo el datapath |

Las celdas de bajo leakage (`sky130_fd_sc_lp`) no se usan: en SKY130 tienen mayor capacitancia que las HD, por lo que bajan el leakage pero suben la potencia dinámica (Ejercicio B del Módulo 10), y en este diseño la potencia dinámica es la dominante.

### Flujo de síntesis y medición de potencia

| Paso | Herramienta | Salida |
| --- | --- | --- |
| Simulación RTL con volcado de actividad | Icarus Verilog (`$dumpvars`) | `.vcd` |
| Síntesis lógica | Yosys + SKY130 HD | Netlist, `stat` (área, celdas, ICG) |
| Simulación a nivel de compuertas | Icarus Verilog | VCD con actividad real |
| Conversión | `vcd2saif` | `.saif` |
| STA y potencia | OpenSTA / OpenROAD (`read_saif`, `report_power -hierarchy`) | Slack, P_dyn, P_leak, P_total |

Los estímulos son los vectores del golden en punto fijo (`Golden_model/frec_pf/vectors/<dataset>/x_in.hex`), así que la potencia se mide con la misma señal con la que se verifica la función.

## Resultados

La versión paralela del filtro en frecuencia procesa 1 bloque (8 muestras de salida) por ciclo, con una latencia de 1 bloque más 9 etapas de pipeline (4 FFT + 1 producto + 4 IFFT).

| Versión | Fmax (MHz) | Throughput | Latencia (ciclos) | Área | Potencia |
|---|---|---|---|---|---|
| Tiempo — base | | | | | |
| Tiempo — rápida | | | | | |
| Tiempo — lenta | | | | | |
| Frecuencia — base | | | | | |
| Frecuencia — paralela | | | | | |
| Frecuencia — síntesis low power | | | | | |

## Análisis

> Completar: mejora porcentual respecto de la versión base y compromiso entre performance, área y potencia.
