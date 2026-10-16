# Especificación

## Requisitos del enunciado

| # | Requisito |
|---|---|
| R1 | Filtro en el **dominio del tiempo**: FIR de **8 taps**, tipo **RRC** (root raised cosine), **roll-off 50 %** |
| R2 | Filtro en el **dominio de la frecuencia**: procesamiento **por bloques** con **superposición del 50 %** |
| R3 | Señales de entrada de prueba: símbolos **QPSK (±1)** |
| R4 | Diagrama de bloques completo con descripción detallada de cada etapa |
| R5 | Comparación **punto flotante vs punto fijo** con distintos conjuntos de datos |
| R6 | Completar la **interfaz serie** y verificar correspondencia de resultados entre ambas versiones |
| R7 | Implementación **paralela** (pipeline, sistólica, folded u otra) y análisis de mejoras de desempeño |
| R8 | En frecuencia: **máxima paralelización posible** de FFT, multiplicación espectral e IFFT |
| R9 | Diagrama de **Gantt** con distribución de tareas y aporte individual |
| R10 | Presentación y defensa en la fecha acordada |

## Parámetros de diseño

Notación de punto fijo: S(NB, NBF) = NB bits totales con signo, NBF bits fraccionarios.

| Parámetro | Valor | Observación |
|---|---|---|
| Taps del FIR | 8 | Fijado por el enunciado |
| Roll-off | 0.5 | Fijado por el enunciado |
| Período de símbolo Ts (muestras por símbolo) | 2 | Usado en los dos modelos de frecuencia; **confirmar con el Grupo Tiempo** |
| Normalización de h[n] | max\|H[k]\| = 1 | Acordada en frecuencia (el filtro no amplifica ninguna frecuencia); **confirmar con el Grupo Tiempo** |
| Tamaño de bloque / FFT (N) | 16 | Mínimo que cumple N/2 ≥ P − 1 = 7. Ver [Filtro en la frecuencia](Filtro-Frecuencia) |
| Método por bloques | Overlap-save | |
| Superposición | 50 % | Fijado por el enunciado |
| Formato de entrada | Frecuencia: S(8,6). Tiempo: _a definir_ | |
| Formato de coeficientes | Frecuencia: H[k] y twiddles S(10,8). Tiempo: _a definir_ | |
| Formato de salida | Frecuencia: S(10,8). Tiempo: _a definir_ | |
| Redondeo / overflow | Frecuencia: half-up + saturación. Tiempo: _a definir_ | |
| Herramienta de síntesis | Yosys + OpenSTA, SKY130 HD | Propuesta (ver [Paralelización y PPA](Paralelizacion-PPA)) |
| Frecuencia objetivo | _a definir_ | |

## Entradas y salidas

- **Entrada:** símbolos QPSK con componentes I y Q en {+1, −1}, sobremuestreados por Ts = 2 con un cero intercalado entre símbolos (sin escalar).
- **Salida:** señal filtrada (componentes I y Q), comparada contra el golden model.
- Los coeficientes del RRC son reales, por lo que el filtro se aplica de forma independiente sobre I y Q.
