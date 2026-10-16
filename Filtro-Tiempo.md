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
| Muestras por símbolo (Ts) | 2 (propuesta, igual que el filtro en frecuencia; **confirmar**) |
| Normalización | max\|H[k]\| = 1 (propuesta, igual que el filtro en frecuencia; **confirmar**) |

Con Ts = 2, los 8 taps abarcan 4 símbolos. Con cantidad par de taps el filtro es simétrico (h[k] = h[7−k]), con fase lineal y un retardo de 3.5 muestras.

Coeficientes float con esa convención (los mismos que usa el filtro en frecuencia, `Golden_model/frec_float/vectors/h_float.csv`). La columna FXP la completa el Grupo Tiempo:

| k | h[k] float | h[k] FXP |
|---|---|---|
| 0 | 0.007687 | |
| 1 | −0.077948 | |
| 2 | 0.077948 | |
| 3 | 0.484309 | |
| 4 | 0.484309 | |
| 5 | 0.077948 | |
| 6 | −0.077948 | |
| 7 | 0.007687 | |

Usar la misma normalización en los dos filtros permite comparar sus salidas directamente. Si el Grupo Tiempo elige otra, hay que avisar al Grupo Frecuencia.

## Implementación

- **Golden model float:** Giovanni (Tiempo Float).
- **Golden model FXP:** Brian (Tiempo FXP).
- **RTL:** Grupo Tiempo (Brian y Giovanni).

### Etapas de la arquitectura
1. Registro de desplazamiento de 8 muestras.
2. Multiplicación muestra × coeficiente (versión plegada: se suma x[n−k] + x[n−7+k] antes de multiplicar, 4 multiplicadores por componente).
3. Árbol de suma.
4. Ajuste de formato (redondeo/truncado y saturación).

## Versiones de desempeño

Ver [Paralelización y PPA](Paralelizacion-PPA): versión secuencial (referencia), pipeline y forma transpuesta/sistólica.

## Resultados

> Completar con espectro, diagrama de ojo y errores respecto del golden model.
