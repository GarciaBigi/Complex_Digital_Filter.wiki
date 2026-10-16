# Arquitectura y diagrama de bloques

## Visión general del sistema

```mermaid
flowchart LR
    subgraph GEN["Generación de estímulos"]
        PRBS["PRBS / bits<br/>(I y Q)"] --> MAP["Mapper QPSK<br/>±1 ± j"]
        MAP --> UP["Expansor ↑OS=2<br/>(inserta ceros)"]
    end

    UP -- "x[n] complejo<br/>S(8,6)" --> SPLIT(( ))

    SPLIT --> FIR
    SPLIT --> FD

    subgraph FIR["Filtro en el dominio del tiempo"]
        direction LR
        DL["Línea de retardo<br/>8 × z⁻¹"] --> MAC["8 mult. reales × 2 (I,Q)<br/>(4 si se pliega: h simétrico)<br/>+ árbol de sumas"]
    end

    subgraph FD["Filtro en el dominio de la frecuencia (overlap-save 50 %)"]
        direction LR
        SP["S/P + buffer<br/>16 muestras<br/>(8 viejas + 8 nuevas)"] --> FFT["FFT 16<br/>radix-2 DIT<br/>4 etapas × 8 mariposas"]
        FFT --> MUL["Multiplicación espectral<br/>Y[k] = X[k]·H[k]<br/>16 mult. complejos"]
        ROMH[("ROM H[k]")] --> MUL
        MUL --> IFFT["IFFT 16<br/>÷2 por etapa"]
        IFFT --> DISC["Descarte<br/>y_c[0..7]"]
        DISC --> PS["P/S<br/>y_c[8..15]"]
        ROMW[("ROM twiddles<br/>W₁₆ᵏ")] -.-> FFT
        ROMW -.-> IFFT
    end

    FIR -- "y_t[n]" --> CMP{"Comparación<br/>tiempo vs frecuencia<br/>fijo vs flotante"}
    PS -- "y_f[n]" --> CMP
    CMP --> UART["Interfaz serie<br/>(UART)"]
```

Diagrama tomado de la documentación del golden en punto fijo (`Golden_model/frec_pf/docs/arquitectura.md`). La interfaz serie todavía no está definida (ver [Interfaz serie](Interfaz-Serie)).

## Detalle del filtro en frecuencia

![Diagrama de bloques del filtro en frecuencia](images/diagrama_bloques.png)

El diagrama con los formatos de punto fijo de cada etapa está en [Filtro en la frecuencia](Filtro-Frecuencia#arquitectura-del-bloque).

## Descripción de las etapas

### 1. Generación de estímulos
Símbolos QPSK (±1 ± j) con semilla fija, sobremuestreados por Ts = 2 (un cero entre símbolos). En hardware, los estímulos llegan por la interfaz serie.

### 2. Interfaz serie (RX)
Recibe las muestras de entrada y las entrega a los filtros. _A definir: protocolo, ancho de palabra, sincronización._

### 3. Filtro en el dominio del tiempo
FIR de 8 taps con coeficientes RRC (roll-off 50 %): línea de retardo, multiplicadores por coeficiente, árbol de suma y ajuste de formato (redondeo y saturación). Como h es simétrico, la versión plegada usa 4 multiplicadores por componente en lugar de 8. Detalle en [Filtro en el tiempo](Filtro-Tiempo).

### 4. Filtro en el dominio de la frecuencia
Overlap-save con 50 % de superposición: armado de bloque (8 muestras previas + 8 nuevas), FFT de 16 puntos, multiplicación espectral por H[k], IFFT de 16 puntos y descarte de las primeras 8 salidas. Detalle en [Filtro en la frecuencia](Filtro-Frecuencia).

### 5. Interfaz serie (TX)
Entrega la señal filtrada al exterior. _A definir._

### 6. Verificación
Comparación de resultados entre float, FXP y RTL, y entre filtro en el tiempo y en frecuencia. Detalle en [Verificación](Verificacion).
