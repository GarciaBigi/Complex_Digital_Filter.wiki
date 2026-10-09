# Filtros complejos en dominio del tiempo y de la frecuencia

Trabajo práctico de diseño digital: implementación de un **filtro FIR de 8 taps (RRC, roll-off 50 %)** en el dominio del tiempo y de un **filtro por bloques con FFT (superposición 50 %)** en el dominio de la frecuencia, con señales de prueba **QPSK (±1)**.

## Objetivo

Diseñar, verificar y optimizar ambas arquitecturas, comparando punto flotante contra punto fijo y evaluando mejoras de desempeño mediante implementaciones paralelas (pipeline, sistólica, folded u otra equivalente).

## Índice

| Página | Contenido |
|---|---|
| [Especificación](Especificacion) | Requisitos del enunciado y parámetros de diseño |
| [Arquitectura y diagrama de bloques](Arquitectura) | Diagrama completo y descripción de cada etapa |
| [Filtro en el tiempo (FIR RRC)](Filtro-Tiempo) | Diseño del FIR de 8 taps |
| [Filtro en la frecuencia (bloques)](Filtro-Frecuencia) | FFT, multiplicación espectral e IFFT con 50 % de superposición |
| [Punto flotante vs punto fijo](Float-vs-FXP) | Metodología y resultados de la comparación |
| [Interfaz serie](Interfaz-Serie) | Protocolo y verificación de correspondencia de resultados |
| [Paralelización y optimización PPA](Paralelizacion-PPA) | Estrategias y resultados de desempeño, área y potencia |
| [Verificación y pruebas](Verificacion) | Conjuntos de datos y criterios de aceptación |
| [Planificación (Gantt)](Planificacion) | Cronograma y aporte individual |
| [Equipo](Equipo) | Integrantes y responsabilidades |

## Estructura del repositorio

> Completar con la estructura real del repo (por ejemplo `golden_model/`, `rtl/`, `tb/`, `docs/`).

```
.
├── golden_model/   # Modelos en Python (float y FXP)
├── rtl/            # Implementación RTL (tiempo y frecuencia)
├── tb/             # Testbenches
├── docs/           # Documentación e imágenes
└── README.md
```

## Estado del proyecto

| Fase | Duración | Estado |
|---|---|---|
| Golden Model Python | 1 semana | ⬜ Pendiente |
| Implementación RTL | 2 semanas | ⬜ Pendiente |
| Mejora PPA y documentación | 1 semana | ⬜ Pendiente |
