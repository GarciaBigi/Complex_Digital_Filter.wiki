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

El filtro en frecuencia combina **paralelo** y **pipeline**: la FFT, el producto espectral y la IFFT procesan los 16 valores de un bloque a la vez (8 mariposas por etapa, 16 multiplicadores complejos), con un registro entre cada etapa. El núcleo acepta un bloque nuevo por ciclo.

## Flujo de síntesis y medición

Base teórica: Módulos 9 (performance) y 10 (diseño low power). El flujo completo está en `RTL/frec/sim/ppa.sh`.

```
RTL ──► Yosys + SKY130 HD ──► netlist ──► simulación gate level ──► VCD ──► OpenSTA ──► área, slack, potencia
          (síntesis + ABC)                 (Icarus, celdas SKY130)            (read_vcd, report_power)
```

| Paso | Herramienta | Detalle |
| --- | --- | --- |
| Síntesis lógica | Yosys 0.46 | `synth -flatten`, `dfflibmap` y `abc` contra la librería `sky130_fd_sc_hd`, corner `tt_025C_1v80`. ABC con objetivo de retardo igual al período y redimensionado de celdas (`buffer`, `upsize`, `dnsize`) |
| Área | Yosys `stat -liberty` | Área de celdas por bloque y del filtro completo |
| Actividad | Icarus Verilog | Simulación del **netlist** con los modelos de celdas SKY130 y el dataset `random_a`. La salida se compara con `y_out.hex` (512/512 muestras bit a bit), así que la actividad medida corresponde a un circuito correcto |
| Timing | OpenSTA | Reloj de 10 ns (100 MHz), incertidumbre 0.1 ns, `report_checks` y `report_worst_slack` (setup y hold) |
| Potencia | OpenSTA | `read_vcd` con la actividad real de cada señal y `report_power` |

Los resultados son **pre-layout**: sin cables ni árbol de reloj. El place & route agrega la capacitancia de los cables y la potencia del árbol de reloj, y corrige el hold y el fanout con buffers.

## Resultados: filtro en frecuencia

### Área

![Área y Fmax por bloque](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ppa_bloques.png)

| Bloque | Área [µm²] | Celdas | Flip-flops | % de la suma |
|---|---:|---:|---:|---:|
| `ols_buffer` | 13 962 | 792 | 372 | 2.5 % |
| `fft16` (FFT) | 169 549 | 19 629 | 1 572 | 30.1 % |
| `spec_mult` | 148 430 | 17 494 | 421 | 26.4 % |
| `fft16` (IFFT) | 223 079 | 26 242 | 1 796 | 39.7 % |
| `ols_output` | 7 466 | 869 | 164 | 1.3 % |
| **`freq_filter` (completo)** | **533 514** | **65 504** | **4 073** | |

- El núcleo **FFT → producto → IFFT ocupa el 96 %** del filtro. El armado de bloque y la salida son despreciables.
- La IFFT es un 32 % más grande que la FFT: trabaja en S(14,8) en todas las etapas, mientras que la FFT crece de S(11,8) a S(14,8), y por eso tiene más flip-flops (1796 contra 1572).
- Los porcentajes son sobre la suma de los bloques sintetizados por separado (562 486 µm²), que es mayor que el filtro completo: al aplanar el top, Yosys propaga constantes y elimina bits sin uso entre bloques.

### Timing

| Bloque | Slack setup [ns] | Fmax [MHz] | Fanout del inicio del camino crítico |
|---|---:|---:|---:|
| `ols_buffer` | 8.205 | 557 | 11 |
| `fft16` (FFT) | −3.046 | 76.7 | 655 |
| `spec_mult` | 4.980 | 199 | 21 |
| `fft16` (IFFT) | −5.814 | 63.2 | 826 |
| `ols_output` | 8.441 | 641 | 3 |
| **`freq_filter` (completo)** | **−5.703** | **63.7** | **826** |

Fmax = 1 / (T − slack), con T = 10 ns.

- **El filtro completo funciona a 63.7 MHz.** El camino crítico está en la IFFT y empieza en un registro `valid`: cada `valid` habilita un bloque entero de registros, con un fanout de 655 (FFT) a 826 (IFFT) entradas. La síntesis lógica no le pone buffers a esa red, y el retardo de cargar cientos de entradas domina el camino.
- **El camino de datos llega a 114 MHz.** Es la Fmax medida excluyendo los 9 registros `valid` con fanout mayor que 64, es decir, la que queda cuando ese fanout se resuelve. Se resuelve con buffers en place & route (`repair_design` de OpenROAD) o en el RTL replicando el registro `valid` por grupo de registros (*register cloning*, Módulo 9).
- `ols_buffer`, `spec_mult` y `ols_output` tienen margen de sobra: con el fanout resuelto, el límite lo ponen las mariposas de la FFT y la IFFT.
- El peor slack de hold es −0.396 ns en todos los bloques, y no es un camino de datos: es el chequeo de *removal* del reset asincrónico, porque `rst_n` entra con retardo externo 0 directo a los flip-flops. En los caminos de reloj el peor hold es de −0.015 a −0.069 ns, también desde puertos de entrada con retardo externo 0. Los dos dependen de las restricciones de entrada: se resuelven con un sincronizador de reset y, en place & route, con buffers de retardo (`repair_timing -hold`).

| Métrica | Valor |
|---|---|
| Fmax | 63.7 MHz (114 MHz en el camino de datos) |
| Throughput | 1 muestra compleja por ciclo: 63.7 Mmuestras/s |
| Latencia | 11 ciclos, desde la muestra que completa un bloque hasta la primera salida de ese bloque |

### Potencia

A 100 MHz, una muestra por ciclo, dataset `random_a`:

| Componente | Potencia | % |
|---|---:|---:|
| Interna (dentro de las celdas, incluye el reloj de los flip-flops) | 20.200 mW | 86 % |
| Conmutación (cargar las redes entre celdas) | 3.150 mW | 13 % |
| Fuga | 0.217 µW | ≈ 0 % |
| **Total** | **23.400 mW** | |

| Grupo de celdas | % de la potencia |
|---|---:|
| Secuencial (4 073 flip-flops) | 78 % |
| Combinacional | 22 % |

- **La potencia está dominada por los flip-flops.** Cada flip-flop consume energía en cada flanco de reloj, cambie o no su dato, y el diseño tiene 4 073. La lógica combinacional, que es la mayor parte del área, consume solo el 22 %.
- **La fuga es despreciable** en SKY130 HD a 25 °C: la potencia dinámica es la que importa.
- **Energía por muestra: 234 pJ** (23.4 mW / 100 Mmuestras/s). La potencia escala con la frecuencia y la energía por muestra no: a 63.7 MHz el filtro consume unos 14.9 mW.

### Potencia según la actividad de entrada

En un sistema real la entrada no trae una muestra válida en todos los ciclos. Se midió la potencia con distintos porcentajes de ciclos con `s_valid = 1` (100 MHz, mismo netlist):

![Potencia según la actividad](https://github.com/GarciaBigi/Complex_Digital_Filter/wiki/images/ppa_potencia_actividad.png)

| Ciclos con muestra | Interna [mW] | Conmutación [mW] | Total [mW] | Total relativo | Energía por muestra [pJ] |
|---:|---:|---:|---:|---:|---:|
| 100 % | 20.3 | 3.180 | 23.5 | 100 % | 235 |
| 50 % | 18.5 | 1.600 | 20.1 | 86 % | 402 |
| 25 % | 17.7 | 0.828 | 18.5 | 79 % | 740 |
| 10 % | 17.2 | 0.345 | 17.5 | 74 % | 1 750 |

En cada caso el netlist entregó las 512 muestras de salida iguales al golden. El punto de 100 % de esta medición da 23.5 mW, contra 23.4 mW de la tabla anterior: la diferencia viene de la versión de Yosys usada en cada corrida (0.44 y 0.46).

- **La potencia de conmutación es proporcional a la actividad**: con el 10 % de las muestras cae al 11 % (3.18 → 0.345 mW).
- **La potencia interna casi no baja**: de 20.3 a 17.2 mW. Queda un piso de unos 17 mW que es el reloj entrando a los 4 073 flip-flops en todos los ciclos, haya dato o no. Los enables evitan que cambien los datos, pero no que el reloj conmute.
- Con 10 veces menos trabajo útil el filtro consume solo un 26 % menos, y la **energía por muestra se multiplica por 7.4** (235 → 1 750 pJ).

Ese piso es lo que ataca el clock gating (ver abajo).

## Técnicas de bajo consumo

`P_dinámica = α · C · V² · f`. Desde el RTL, la forma más directa de bajar el consumo es reducir la actividad de conmutación α.

### Aplicadas en el diseño

| Técnica | Dónde | Efecto |
| --- | --- | --- |
| Enable en todos los registros | Todo el datapath: cada etapa carga solo con su `valid` | Los datos no conmutan en los ciclos sin bloque. Es la condición para el clock gating |
| Escritura por banco | `ols_buffer`: cada muestra se escribe en un solo registro, en lugar de desplazar 16 | 1 registro de 16 que conmuta por muestra |
| Twiddles triviales | Etapas 1 y 2 de la FFT y la IFFT: W = 1 y −j | Sin multiplicadores en esas etapas |
| ÷2 por etapa como corrimiento | IFFT | El escalado no agrega lógica |
| Wordlength mínimo | Todo el datapath, elegido con el barrido de anchos del golden | Menos bits: menos área y menos conmutación |

### Clock gating

Las mediciones apuntan a una técnica: el 78 % de la potencia está en los flip-flops, y con la entrada inactiva queda un piso de 17 mW que solo depende del reloj. El **clock gating** corta el reloj de un grupo de registros cuando su enable vale 0, con una celda ICG (latch + AND, `sky130_fd_sc_hd__dlclkp`).

En este diseño los enables ya existen (los `valid` de cada etapa), así que el clock gating se aplica directamente: una ICG por grupo de registros de etapa, controlada por su `valid`. Además:

- Con el filtro a máxima tasa, la FFT, el producto y la IFFT reciben un bloque cada 8 ciclos: sus registros cargan en 1 de cada 8 ciclos aunque la entrada tenga una muestra por ciclo. El clock gating ahorra potencia **incluso con actividad del 100 %**.
- La lógica de enable delante de cada flip-flop (el multiplexor que realimenta el dato anterior) se reemplaza por una sola ICG por grupo, lo que en general también reduce área.

### Celdas de bajo leakage

Las celdas `sky130_fd_sc_lp` no se usan: en SKY130 tienen mayor capacitancia que las HD, por lo que bajan la fuga pero suben la potencia dinámica (Ejercicio B del Módulo 10), y en este diseño la fuga es despreciable.

## Resumen

| Versión | Fmax [MHz] | Throughput | Latencia [ciclos] | Área [µm²] | Potencia a 100 MHz |
|---|---:|---|---:|---:|---:|
| Frecuencia: base (paralela + pipeline) | 63.7 (114 camino de datos) | 1 muestra/ciclo | 11 | 533 514 | 23.4 mW |
