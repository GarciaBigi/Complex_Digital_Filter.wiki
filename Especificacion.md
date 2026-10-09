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

> Completar a medida que el equipo los defina.

| Parámetro | Valor | Observación |
|---|---|---|
| Taps del FIR | 8 | Fijado por el enunciado |
| Roll-off | 0.5 | Fijado por el enunciado |
| Muestras por símbolo (sps) | _a definir_ | Condiciona la respuesta al impulso del RRC |
| Tamaño de bloque / FFT (N) | _a definir_ | Ver [Filtro en la frecuencia](Filtro-Frecuencia) |
| Superposición | 50 % | Fijado por el enunciado |
| Formato punto fijo (entrada) | _a definir_ | Qm.n |
| Formato punto fijo (coeficientes) | _a definir_ | Qm.n |
| Formato punto fijo (salida) | _a definir_ | Qm.n |
| Herramienta de síntesis | _a definir_ | |
| Frecuencia objetivo | _a definir_ | |

## Entradas y salidas

- **Entrada:** símbolos QPSK con componentes I y Q en {+1, −1}.
- **Salida:** señal filtrada (componentes I y Q), comparada contra el golden model.
- Los coeficientes del RRC son reales, por lo que el filtro se aplica de forma independiente sobre I y Q.
