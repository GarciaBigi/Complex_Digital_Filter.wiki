# Planificación (Gantt)

Cronograma del proyecto con la distribución de tareas y el aporte individual de cada integrante. Duración total: **4 semanas**.

![Diagrama de Gantt](images/gantt_proyecto_semanas.png)

## Fases

| Fase | Duración | Semanas |
|---|---|---|
| 1. Golden Model Python (Tiempo y Frecuencia) | 1 semana | 1 |
| 2. Implementación RTL | 2 semanas | 2 y 3 |
| 3. Mejora PPA y documentación | 1 semana | 4 |

## Tareas y responsables

| Tarea | Responsable |
|---|---|
| 1.1 Diagrama de bloques | Todos |
| 1.2 Tiempo Float | Giovanni |
| 1.3 Tiempo FXP | Brian |
| 1.4 Frecuencia Float | Luka |
| 1.5 Frecuencia FXP | Ian |
| 2.1 Grupo Tiempo (RTL) | Brian y Giovanni |
| 2.2 Grupo Frecuencia (RTL) | Luka e Ian |
| 3.1 Rápida en Tiempo (Performance) | Brian |
| 3.2 Lenta en Tiempo (Área/Power) | Giovanni |
| 3.3 Paralelización en Frecuencia (Performance) | Ian |
| 3.4 Síntesis y Low Power (Power/Área) | Luka |
| 3.5 Documentación | Todos |

## Entregables por tarea

| Tarea | Responsable | Entregable en el repositorio |
|---|---|---|
| 1.2 Tiempo Float | Giovanni | `Golden_model/tiempo_float/` |
| 1.3 Tiempo FXP | Brian | `Golden_model/tiempo_pf/` |
| 1.4 Frecuencia Float | Luka | `Golden_model/frec_float/` |
| 1.5 Frecuencia FXP | Ian | `Golden_model/frec_pf/` |
| 2.1 Grupo Tiempo (RTL) | Brian y Giovanni | `RTL/tiempo/`: `fir_serial` y su testbench |
| 2.2 Grupo Frecuencia (RTL) | Luka | `RTL/frec/`: `ols_buffer`, `spec_mult` y sus testbenches |
| 2.2 Grupo Frecuencia (RTL) | Ian | `RTL/frec/`: `butterfly`, `fft_stage`, `fft16`, `ols_output`, `freq_filter` y sus testbenches |
| 3.4 Síntesis y Low Power | Luka | `RTL/frec/sim/ppa.sh`, `tb_power_freq_filter` y resultados en [Paralelización y PPA](Paralelizacion-PPA) |
