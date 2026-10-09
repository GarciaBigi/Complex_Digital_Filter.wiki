# Filtro en el dominio de la frecuencia (procesamiento por bloques)

## Descripción

El filtrado se realiza por convolución rápida con FFT, procesando la señal en bloques con **50 % de superposición**:

```
Entrada → Segmentación (50 %) → FFT → × H[k] → IFFT → Recomposición → Salida
```

## Etapas

| Etapa | Descripción |
|---|---|
| Segmentación | Se forman bloques de N muestras avanzando N/2 por bloque |
| FFT | Transformada de cada bloque (N puntos) |
| Multiplicación espectral | Producto punto a punto con la respuesta en frecuencia `H[k]` del filtro RRC |
| IFFT | Transformada inversa del producto |
| Recomposición | Descarte o suma de las muestras solapadas, según el método elegido |

## Decisiones de diseño (a definir por el equipo)

### Método de recomposición
- **Overlap-save:** se descartan las muestras corrompidas por la convolución circular.
- **Overlap-add:** se suman las colas de bloques consecutivos.

### Tamaño de bloque
Con overlap-save y 50 % de superposición, el avance por bloque es N/2, por lo que deben quedar al menos `M − 1` muestras de solapamiento, siendo M el largo de la respuesta al impulso. Con un filtro de 8 taps, **N = 16** cumple esa condición y es potencia de 2, lo que simplifica la FFT. Validar esta elección en el golden model.

### Respuesta en frecuencia H[k]
Se obtiene aplicando la FFT de N puntos a los coeficientes del RRC con relleno de ceros. Puede precalcularse y almacenarse como constante.

## Paralelización

El enunciado pide el **mayor grado de paralelización posible** en FFT, multiplicación espectral e IFFT. Opciones a evaluar:

| Bloque | Opciones |
|---|---|
| FFT / IFFT | Totalmente paralela (combinacional o pipeline por etapas), radix-2 / radix-4, arquitecturas SDF / MDC |
| Multiplicación espectral | N multiplicadores complejos en paralelo |
| Datapath completo | Pipeline entre FFT → producto → IFFT para mantener throughput de un bloque por ciclo |

Resultados y comparación en [Paralelización y PPA](Paralelizacion-PPA).

## Implementación

- **Golden model float:** Luka (Frecuencia Float).
- **Golden model FXP:** Ian (Frecuencia FXP).
- **RTL:** Grupo Frecuencia (Luka e Ian).

## Resultados

> Completar con comparación de salida frente al filtro en el tiempo y errores numéricos.
