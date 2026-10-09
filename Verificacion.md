# Verificación y pruebas

## Entorno

> Completar con herramientas de simulación y scripts usados.

## Flujo de verificación

```
Golden model float ──► Golden model FXP ──► RTL ──► Comparación
```

## Conjuntos de datos

| Conjunto | Descripción | Propósito |
|---|---|---|
| Aleatorio | Símbolos QPSK (±1) pseudoaleatorios | Caso típico |
| Constante | Todos los símbolos iguales | Respuesta en continua |
| Alternante | Secuencia +1 / −1 | Máxima frecuencia de símbolo |
| Impulso | Un símbolo seguido de ceros | Verificar los coeficientes |
| Amplitud máxima | Valores al límite del formato | Desbordamiento y saturación |
| Con ruido | QPSK más ruido gaussiano | Robustez numérica |

## Criterios de aceptación

| Comparación | Criterio |
|---|---|
| Float vs FXP | _a definir (por ejemplo SQNR mínimo)_ |
| FXP vs RTL | Coincidencia bit a bit |
| Tiempo vs frecuencia | _a definir_ |

## Resultados

| Prueba | Conjunto | Resultado |
|---|---|---|
| | | |
