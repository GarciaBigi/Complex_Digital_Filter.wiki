# Punto flotante vs punto fijo

## Objetivo

Evaluar el comportamiento de la implementación en punto flotante (referencia) frente a la de punto fijo, usando distintos conjuntos de datos.

## Formatos de punto fijo

| Señal | Formato | Bits | Justificación |
|---|---|---|---|
| Entrada | | | |
| Coeficientes | | | |
| Acumulador / intermedios | | | |
| Salida | | | |

En el filtro de frecuencia, documentar además el formato de cada etapa de la FFT (crecimiento de bits y escalado) y de la multiplicación espectral.

## Políticas numéricas

- Redondeo vs truncado: _a definir_
- Saturación vs desbordamiento (wrap): _a definir_

## Métricas de comparación

| Métrica | Descripción |
|---|---|
| Error máximo | `max |y_float − y_fxp|` |
| MSE | Error cuadrático medio |
| SQNR | Relación señal a ruido de cuantización (dB) |
| EVM | Magnitud del vector de error sobre los símbolos |
| Desbordamientos | Cantidad de saturaciones o wraps detectados |

## Resultados

### Filtro en el tiempo

| Conjunto de datos | Error máx. | MSE | SQNR (dB) |
|---|---|---|---|
| | | | |

### Filtro en la frecuencia

| Conjunto de datos | Error máx. | MSE | SQNR (dB) |
|---|---|---|---|
| | | | |

## Conclusiones

> Completar: cantidad mínima de bits que cumple el criterio de aceptación y compromiso entre precisión y área.
