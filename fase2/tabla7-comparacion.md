# Tabla 7: Predicción vs. Realidad

| Métrica | Predicción (Fase 1) | Medido (Fase 2) | Diferencia | Explicación |
| :--- | :---: | :---: | :---: | :--- |
| `ratio_wall/cpu` con 1 petición | ≈ 4 | 4.23 | +0.23 | El límite de 0,25 núcleos (25 ms cada 100 ms) multiplica el tiempo por 4, más una ligera sobrecarga de planificación del kernel. |
| `ratio_wall/cpu` con 2 peticiones | ≈ 8 | 8.00 (8.06 / 7.93) | 0.00 | Dos peticiones simultáneas se reparten el mismo 25% de CPU (12,5% cada una), duplicando el tiempo de espera. |
| Memoria base de la API | 25.1 MiB | 23.73 MiB | -1.37 MiB | Medición tomada justo al terminar de iniciar Gunicorn, antes de recibir tráfico adicional. |
| Llamada `/ram` donde ocurre OOM | Llamada 4 (85.1 MiB > 75 MiB) | Llamada 4 (`ExitCode=137`) | 0 | Al superar el límite estricto del cgroup (`77 MiB`, sin swap), el kernel activa el OOM Killer y envía `SIGKILL` (`128 + 9 = 137`). |
| Límite de peticiones `/slow` (`EMFILE`) | Máx. 125 simultáneas (256 FDs) | Fallo con `N=150` (`256/256` FDs) | 0 | Cada petición abre 2 sockets (nginx + Redis); al llegar a 256 descriptores abiertos, `accept()` falla con `Errno 24`. |
