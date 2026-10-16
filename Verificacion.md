# Verificación y pruebas

## Entorno

| Etapa | Herramienta |
|---|---|
| Golden models | Python 3 con numpy y matplotlib; punto fijo con fxpmath 0.4.10 |
| Tests del golden FXP | `Golden_model/frec_pf/python_math/test_math.py` (6 tests) |
| Simulación RTL | _a definir_ (Icarus Verilog propuesto, también lo usa el flujo de potencia) |

## Flujo de verificación

```
Golden model float ──► Golden model FXP ──► RTL ──► Comparación
```

- **Float:** se valida contra la convolución lineal directa (filtro en el tiempo).
- **FXP:** se compara contra el float (SQNR, error en LSB) y genera los vectores del RTL.
- **RTL:** se compara bit a bit contra los vectores del FXP, también etapa por etapa.

## Vectores de prueba

| Origen | Ubicación | Formato |
|---|---|---|
| Float (frecuencia) | `Golden_model/frec_float/vectors/` | CSV en float: h, H[k], x_in, y_ref |
| FXP (frecuencia) | `Golden_model/frec_pf/vectors/<dataset>/` | Hex para `$readmemh`, palabras complejas `{im, re}`: x_in, bloques, cada etapa de FFT e IFFT, producto espectral, y_out |
| FXP (ROM) | `Golden_model/frec_pf/vectors/rom/` | `H.hex`, `twiddle.hex`, `golden_params.svh` (anchos de cada nodo) |

## Conjuntos de datos

| Conjunto | Descripción | Propósito | Frecuencia float | Frecuencia FXP | Tiempo |
|---|---|---|---|---|---|
| Aleatorio | Símbolos QPSK pseudoaleatorios | Caso típico | ✔ (256 y 4096 símbolos) | ✔ (`random_a`, `random_b`) | |
| Constante | Todos los símbolos iguales | Respuesta en continua | ✔ | ✔ | |
| Alternante | Secuencia +1 / −1 | Máxima frecuencia de símbolo | ✔ | ✔ | |
| Impulso | Un símbolo seguido de ceros | Verificar los coeficientes | ✔ | ✔ | |
| Amplitud máxima | Signos alineados con los de h (suma constructiva máxima) | Desbordamiento y saturación | — | ✔ (`worst_case`) | |
| Largo no múltiplo de 8 | 203 símbolos | Relleno del último bloque | ✔ | — | |
| Con ruido | QPSK más ruido gaussiano | Robustez numérica | ✗ | ✗ | |

## Criterios de aceptación

| Comparación | Criterio |
|---|---|
| Float vs convolución lineal | Error ≤ 1e-12 (`assert` en `frec_float.py`) |
| Float vs FXP | _a definir_ (por ejemplo SQNR mínimo o error máximo en LSB) |
| FXP vs RTL | Coincidencia bit a bit, en la salida y en cada etapa |
| Tiempo vs frecuencia | En float: igualdad a ~1e-16. En FXP no son bit-exact entre sí (distinta aritmética): _a definir_ (por ejemplo error ≤ algunos LSB) |

## Resultados

| Prueba | Conjunto | Resultado |
|---|---|---|
| Frecuencia float vs convolución lineal | 6 datasets | ✔ Error máximo 3.38e-16 |
| Frecuencia FXP vs float | 6 datasets | ✔ SQNR 39.7 – 68.0 dB, error ≤ 2.08 LSB, 0 overflows |
| Tests del golden FXP | — | ✔ 6/6 |
| Vectores FXP regenerados vs repo | 6 datasets + ROM | ✔ 74/74 archivos idénticos |
| Tiempo float / FXP | | Pendiente |
| RTL | | Pendiente |

Detalle en [Filtro en la frecuencia](Filtro-Frecuencia) y [Float vs FXP](Float-vs-FXP).
