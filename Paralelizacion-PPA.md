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

## Estrategias de bajo consumo

## Estrategias de bajo consumo y síntesis

Responsable: Luka (tarea 3.4). Base teórica: Módulo 10 (Diseño Low Power).

`P_dinámica = α · C · V² · f`. Desde el RTL la palanca más barata es reducir la actividad de conmutación α, y para eso hace falta una señal de habilitación (`sample_valid`) que acompañe a los datos en todo el diseño.

### Técnicas evaluadas

| Técnica | Qué hace | Dónde aplica | Estado |
| --- | --- | --- | --- |
| Clock gating (ICG) | Corta el reloj a los registros sin dato válido. Celda latch + AND (`sky130_fd_sc_hd__dlclkp_1`), inferida con `if (en)` en el RTL. | Registros de ambos filtros, buffers de bloque, pipeline de la FFT | Principal |
| Operand isolation | Fuerza a 0 las entradas de un multiplicador cuando `en = 0`. | Multiplicadores complejos de FFT, producto espectral e IFFT | A evaluar |
| Multiplicador complejo de Gauss | 3 mult. + 5 sumas en lugar de 4 + 2 (−25 % de multiplicaciones). | FFT, IFFT, producto espectral | A evaluar |
| Simetría de coeficientes | Se suman las muestras simétricas antes de multiplicar (mitad de multiplicadores). | Filtro en el tiempo | A evaluar |
| Simetría de H[k] | `H[16−k] = conj(H[k])`, `H[8] = 0`: solo 9 valores en ROM. | Filtro en frecuencia | Aplicada |
| Wordlength mínimo | Menos bits, menos lógica y conmutación (≈ 6 dB de SQNR por bit). | Todo el datapath | Depende del análisis de rango dinámico |
| Multi-Vt (HVT) | Celdas de menor leakage donde sobra slack. | Rutas no críticas | Ver nota |
| Power gating, DVFS, UPF | Cortan o escalan la alimentación de un dominio. | Fuera de alcance | Solo se documenta |

**Nota sobre Multi-Vt.** En el Ejercicio B del curso, pasar a celdas `sky130_fd_sc_lp` bajó el leakage (hasta −86 %) pero subió la potencia dinámica en todos los casos, porque esas celdas no son una variante de umbral pura. Como el leakage de este diseño es muy chico frente a la potencia dinámica, no se espera que convenga; se documenta como decisión justificada.

### Flujo de síntesis y medición de potencia

| Paso | Herramienta | Salida |
| --- | --- | --- |
| Simulación RTL con volcado de actividad | Icarus Verilog (`$dumpvars`) | `.vcd` |
| Síntesis lógica | Yosys + SKY130 HD | Netlist, `stat` (área, celdas, ICG) |
| Simulación a nivel de compuertas | Icarus Verilog | VCD con actividad real |
| Conversión | `vcd2saif` | `.saif` |
| STA y potencia | OpenSTA / OpenROAD (`read_saif`, `report_power -hierarchy`) | Slack, P_dyn, P_leak, P_total |

Los estímulos son los vectores del golden model (`Golden_model/vectors/x_in.csv`), así que la potencia se mide con la misma señal con la que se verifica la función.

| Parámetro | Valor | Estado |
| --- | --- | --- |
| Frecuencia objetivo | A definir (el curso usa 40 y 100 MHz) | Pendiente |
| Corner de análisis | A definir (el curso usa SS @ 100 °C @ 1.60 V) | Pendiente |
| Duty de `sample_valid` | A definir (el curso mide con 15 %) | Pendiente |
| Librería | SKY130 HD | Propuesta |

### Requisito para el RTL

Todo bloque debe tener un `sample_valid` (o `en`) propagado junto con los datos. Debe definirse en el RTL desde el comienzo (tarea 2.2), no al final.

### Entregables

RTL de cada variante, Makefile reproducible, logs `sta_*.log` y `stat`, tabla PPA comparativa y discusión del compromiso área / potencia / desempeño.

### Checklist (Módulo 10)

- [ ] Clock gating en todo bloque con inactividad > 20 %, ICGs verificadas en `stat` (`dlclkp`).
- [ ] Operand isolation en multiplicadores no críticos.
- [ ] Actividad anotada con SAIF de vectores representativos.
- [ ] Desglose interno / switching / leakage documentado.
- [ ] Timing cerrado a la frecuencia objetivo.

### Pendientes

- Definir frecuencia objetivo, corner y duty.
- Acordar con Ian la señal `sample_valid`.
- Confirmar el flujo Yosys + OpenSTA en el entorno del equipo.
- Completar la tabla de resultados (potencia dinámica, leakage y total por versión).

## Resultados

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
