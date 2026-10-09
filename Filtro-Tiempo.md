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
| Muestras por símbolo | _a definir_ |
| Normalización | _a definir (energía unitaria / ganancia DC)_ |

> Con 8 taps el filtro es una truncación de la respuesta ideal del RRC; el sps elegido determina cuántos símbolos abarca. Documentar la elección y su efecto en el espectro.

Tabla de coeficientes (completar con los valores del golden model):

| k | h[k] float | h[k] FXP (Qm.n) |
|---|---|---|
| 0 | | |
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |

## Implementación

- **Golden model float:** Giovanni (Tiempo Float).
- **Golden model FXP:** Brian (Tiempo FXP).
- **RTL:** Grupo Tiempo (Brian y Giovanni).

### Etapas de la arquitectura
1. Registro de desplazamiento de 8 muestras.
2. Multiplicación muestra × coeficiente.
3. Árbol de suma.
4. Ajuste de formato (redondeo/truncado y saturación).

## Versiones de desempeño

Ver [Paralelización y PPA](Paralelizacion-PPA): versión secuencial (referencia), pipeline y forma transpuesta/sistólica.

## Resultados

> Completar con espectro, diagrama de ojo y errores respecto del golden model.
