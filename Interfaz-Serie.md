# Interfaz serie

## Objetivo

Completar la interfaz serie de entrada y salida y verificar que los resultados de las dos versiones (tiempo y frecuencia) correspondan entre sí y con el golden model.

## Especificación de la interfaz

| Ítem | Valor |
|---|---|
| Protocolo | UART |
| Datos (filtro en frecuencia) | Entrada S(8,6) por componente (16 bits por muestra compleja); salida S(10,8) por componente (20 bits por muestra compleja) |
| Orden de bits | _a definir_ |
| Sincronización / señales de control | _a definir_ |

## Diagrama de tiempos

> Insertar diagrama de tiempos (por ejemplo desde WaveDrom o simulación).

## Verificación de correspondencia

1. Generar símbolos QPSK en el golden model.
2. Enviarlos por la interfaz serie al RTL.
3. Capturar la salida serie.
4. Comparar bit a bit contra el golden model FXP.
5. Comparar el filtro en el tiempo contra el filtro en la frecuencia sobre el mismo conjunto de datos.

| Prueba | Resultado |
|---|---|
| RTL tiempo vs golden FXP | |
| RTL frecuencia vs golden FXP | |
| Tiempo vs frecuencia | |
