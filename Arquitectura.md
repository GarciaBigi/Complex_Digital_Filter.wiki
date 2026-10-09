# Arquitectura y diagrama de bloques

> Insertar aquí el diagrama de bloques final (por ejemplo `images/diagrama_bloques.png`). Es una tarea de **todo el equipo** (Semana 1).

![Diagrama de bloques](images/diagrama_bloques.png)

## Visión general del sistema

```
                        ┌─────────────────────────┐
 Entrada serie ───────► │  Interfaz serie (RX)    │
                        └────────────┬────────────┘
                                     │ símbolos QPSK (I, Q)
                  ┌──────────────────┴──────────────────┐
                  ▼                                     ▼
     ┌──────────────────────────┐        ┌──────────────────────────────┐
     │ Filtro en el TIEMPO      │        │ Filtro en la FRECUENCIA      │
     │ FIR RRC 8 taps (β = 0.5) │        │ Bloques, 50 % superposición  │
     └─────────────┬────────────┘        └──────────────┬───────────────┘
                   │                                    │
                   └──────────────────┬─────────────────┘
                                      ▼
                        ┌─────────────────────────┐
                        │  Interfaz serie (TX)    │ ───► Salida serie
                        └─────────────────────────┘
```

> El esquema anterior es provisorio. Reemplazarlo por el diagrama definitivo del equipo.

## Descripción de las etapas

### 1. Interfaz serie (RX)
Recibe los símbolos de entrada y los entrega al filtro correspondiente. _Completar: protocolo, ancho de palabra, sincronización._

### 2. Filtro en el dominio del tiempo
FIR de 8 taps con coeficientes RRC (roll-off 50 %). Etapas: registro de desplazamiento, multiplicadores por coeficiente, suma y ajuste de formato (truncado/redondeo y saturación). Detalle en [Filtro en el tiempo](Filtro-Tiempo).

### 3. Filtro en el dominio de la frecuencia
Procesamiento por bloques con 50 % de superposición. Etapas: segmentación con solapamiento, FFT, multiplicación espectral por la respuesta en frecuencia del filtro, IFFT y recomposición de la salida. Detalle en [Filtro en la frecuencia](Filtro-Frecuencia).

### 4. Interfaz serie (TX)
Entrega la señal filtrada al exterior. _Completar._

### 5. Verificación
Comparación de resultados entre float, FXP y RTL. Detalle en [Verificación](Verificacion).
