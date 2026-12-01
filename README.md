# Laboratorio de Sistemas Operativos: Contenedores, Namespaces, Cgroups y Señales

Manual técnico, evidencias y análisis experimental sobre el aislamiento de procesos en Linux mediante Docker, namespaces, cgroups v2 y señales del kernel.

---

## 1. Requisitos e Instalación

* **Sistema operativo:** Windows 10/11 con **WSL2** (Kernel `6.18.58.1-microsoft-standard-WSL2`) y distribución **Ubuntu**.
* **Motor de contenedores:** Docker Engine y Docker Compose v2.
* **Herramientas de diagnóstico:** `curl`, `python3`, `strace`, `iproute2` (`ss`), `util-linux` (`lsns`, `nsenter`).

## 2. Ejecución del Laboratorio

```bash
# Levantar los servicios en segundo plano
docker compose up -d --build

# Verificar estado de los contenedores
docker compose ps

# Probar conectividad a través del proxy inverso (nginx -> order-api)
curl http://localhost:8000/
```

---

## 3. Evidencias por Práctica

### Práctica 1 — Entorno WSL2, Despliegue y Cálculos Base
![Entorno WSL2](evidencias/p1/p1-01-entorno-wsl.png)
![Estado Compose y PID](evidencias/p1/p1-02-compose-ps.png)
![Cálculos iniciales](evidencias/p1/p1-03-calculos.png)
* **Qué observé:** El sistema corre sobre Linux con `cgroup2fs` activo y 4 núcleos disponibles. Al levantar los 3 contenedores (`gateway`, `order-api`, `redis`), `curl localhost:8000/` responde `OK visita=10 pid_ns=1`, confirmando que `python app.py` (PID `1039` en el host) es el proceso raíz (`PID 1`) dentro de su namespace. `calculos.py --medir` establece la memoria base en `25.1 MiB` y `5` descriptores de archivo iniciales.

### Práctica 2 — Aislamiento con Namespaces y Límites en Cgroups v2
![NSpid del proceso](evidencias/p2/p2-01-nspid.png)
![Namespaces del contenedor](evidencias/p2/p2-02-namespaces.png)
![Parámetros Cgroups v2](evidencias/p2/p2-03-cgroups.png)
* **Qué observé:** El archivo `/proc/1039/status` muestra `NSpid: 1039 1` (PID externo vs. interno), y `lsns` confirma inodos independientes para `mnt`, `uts`, `ipc`, `pid`, `cgroup`, `net` y `time`. En el cgroup del contenedor se verifican los límites configurados: `cpu.max = 25000 100000` (25% de un núcleo), `memory.max = 80740352` (~77 MiB), `memory.swap.max = 0` y `pids.max = 300`.

### Práctica 3 — Planificación y Throttling de CPU
![Throttling de CPU](evidencias/p3/p3-01-cpu-throttling.png)
* **Qué observé:** Con 1 petición a `/cpu`, `cpu_s=4.232` y `wall_s=17.899` (`ratio_wall/cpu = 4.23`, coincidiendo con la predicción `≈ 4`). Con 2 peticiones simultáneas, ambas se reparten el 25% de CPU y el tiempo real se duplica (`ratio_wall/cpu = 8.06` y `7.93`, coincidiendo con la predicción `≈ 8`), incrementando `nr_throttled` de `217` a `713` en `cpu.stat`.

### Práctica 4 — Límite de Memoria y OOM Killer
![OOM Killer en /ram](evidencias/p4/p4-01-oom-killer.png)
![Eventos Docker OOM](evidencias/p4/p4-02-docker-events.png)
* **Qué observé:** Partiendo de `23.73 MiB`, las primeras tres llamadas a `/ram` retienen `15`, `30` y `45 MiB` (llegando a `77704 kB` de RSS). En la cuarta llamada se supera el límite de `77 MiB` sin swap; el kernel invoca al OOM Killer y termina el proceso con `OOMKilled=true` y `ExitCode=137` (`SIGKILL`), haciendo que nginx devuelva `502 Bad Gateway`.

### Práctica 5 — Descriptores de Archivo (`EMFILE` / `Errno 24`)
![FDs iniciales](evidencias/p5/p5-01-fd-inicial.png)
![Saturación de FDs en /slow](evidencias/p5/p5-02-emfile-slow.png)
* **Qué observé:** Con `N=50` peticiones `/slow` se abren `180` FDs y con `N=100` se abren `230` FDs sin errores. Al lanzar `N=150` peticiones simultáneas se alcanza el tope de `256` descriptores (`ulimit -n`), provocando que la llamada al sistema `accept()` falle en el kernel con `[Errno 24] No file descriptors available`.

### Práctica 6 — Señales del Kernel (`SIGTERM` vs. `SIGKILL`) y Cierre Limpio
![Strace SIGTERM](evidencias/p6/p6-01-sigterm-strace.png)
![Reinicio limpio](evidencias/p6/p6-02-reinicio.png)
* **Qué observé:** Al ejecutar `docker compose stop order-api`, Docker envía `SIGTERM` (`si_signo=SIGTERM`) al proceso PID 1 del contenedor. Como `app.py` tiene un manejador para la señal 15, cierra ordenadamente sus sockets (`close()` visibles en `strace`) y su conexión a Redis (`Saliendo limpiamente (exit 0)`) en lugar de esperar el tiempo de gracia y recibir `SIGKILL`.

---

## 4. Diagrama de Red

![Diagrama de red](diagramas/red.png)

---

## 5. Resultados y Entregables

* [Tabla 7: Predicción vs. Realidad](fase2/tabla7-comparacion.md)
* [Video demostrativo (Prácticas 4 y 6)](fase2/video.md)
* [Cuestionario de la Fase 1](fase1/cuestionario.md)
