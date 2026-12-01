# Tabla 7: Predicción vs. Realidad

| Prueba | Predicho (`calculos.py` o guía) | Medido | Diferencia | ¿Por qué? |
| :--- | :---: | :---: | :---: | :--- |
| `ratio_wall/cpu` con 1 petición | ≈ 4 | 4.23 | +0.23 | El límite de 0,25 núcleos (25 ms cada 100 ms) multiplica el tiempo por 4, más una ligera sobrecarga de planificación del kernel. |
| `ratio_wall/cpu` con 2 peticiones | ≈ 8 | 8.00 (8.06 / 7.93) | 0.00 | Dos peticiones simultáneas se reparten el mismo 25% de CPU (12,5% cada una), duplicando el tiempo de espera. |
| Memoria base de la API | 25.1 MiB | 23.73 MiB | -1.37 MiB | Medición tomada justo al terminar de iniciar Gunicorn, antes de recibir tráfico adicional. |
| Llamada a `/ram` que dispara el OOM | Llamada 4 | Llamada 4 | 0 | En la 4.ª llamada se acumulan `23.73 + 60 = 83.73 MiB`, superando el límite `memory.max` de `77 MiB` sin swap. |
| Exit code tras el OOM | 137 | 137 | 0 | Al superar el límite de memoria sin swap, el OOM Killer envía `SIGKILL` (señal 9): `128 + 9 = 137`. |
| Descriptores con `N = 50` | 105 (≈ 104) | 180 | +75 | Quedaban conexiones cerrándose (`TIME_WAIT`/hilos liberando sockets) de la prueba de verificación previa. |
| Descriptores con `N = 100` | 205 (≈ 204) | 230 | +25 | Se sumaron algunos descriptores residuales de la tanda anterior antes de estabilizarse. |
| Máximo de peticiones simultáneas | 125 (256 FDs) | 126 (256 FDs) | +1 | Con 4 FDs base abiertos en ese instante, `(256 - 4) / 2 = 126` peticiones simultáneas antes del `Errno 24`. |
| Tiempo de `docker stop` con `SIGTERM` | ≈ 3 s | 13.5 s (17.38 s real) | +10.5 s | Venía de saturar los 256 descriptores en la Práctica 5, por lo que cerrar todos los hilos/sockets tomó más de los 10 s de gracia. |
| Exit code con `SIGTERM` | 0 | 137 (log: `exit 0`) | +137 | Aunque la API imprimió `Saliendo limpiamente (exit 0)`, al tardar 13.5 s Docker envió `SIGKILL` a los 10 s. |
| Tiempo de `docker stop` con `SIGKILL` | ≈ 10 s | 11.9 s (12.55 s real) | +1.9 s | Docker espera 10 s tras `SIGTERM` y, como `SHUTDOWN_DELAY=15` es mayor, fuerza el cierre con `SIGKILL`. |
| Exit code con `SIGKILL` | 137 | 137 | 0 | El proceso fue terminado abruptamente por `SIGKILL` (señal 9) antes de completar su cierre limpio. |
