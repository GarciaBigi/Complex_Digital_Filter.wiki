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

## Estrategias de bajo consumo

> Completar con las técnicas aplicadas (clock gating, reducción de actividad, ajuste de anchos de palabra, etc.).

## Resultados

| Versión | Fmax (MHz) | Throughput | Latencia (ciclos) | Área | Potencia |
|---|---|---|---|---|---|
| Tiempo — base | | | | | |
| Tiempo — rápida | | | | | |
| Tiempo — lenta | | | | | |
| Frecuencia — base | | | | | |
| Frecuencia — paralela | | | | | |
| Frecuencia — síntesis low power | | | | | |

## Análisis

> Completar: mejora porcentual respecto de la versión base y compromiso entre performance, área y potencia.
