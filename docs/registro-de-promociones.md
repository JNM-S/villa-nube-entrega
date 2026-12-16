# Registro de promociones · Villa Nube

> Tu evidencia de la Clase 10. Una fila por cada cambio que intentaste llevar a un entorno, **incluidos los que rechazaste o revertiste**. Mira el ejemplo en `clases/clase-10/ejemplos/registro-de-promociones-ejemplo.md` del curso.

**Repositorio:** https://github.com/JNM-S/villa-nube-entrega
**Ensayado con:** ☒ mi minikube  ☐ Codespaces  ☐ salidas guardadas (`ejercicios/salidas/`)

## 1 · Las promociones

| # | Versión | Entorno | ¿Qué pasó en Argo CD? (sincronía y salud) | ¿Qué dijeron las pruebas (P1 a P4)? | Decisión | Commit |
|---|---|---|---|---|---|---|
| 1 | 1.0.0 | desarrollo y produccion | Synced y Healthy en 27 s, sin correr `kubectl apply` | Producción: 5 pasaron, 0 fallaron | Primer sync | `f1fbedd` |
| 2 | 1.2.0 | desarrollo | Synced y Healthy en 6 s | Desarrollo: P1 y P2 bien; **P3 y P4 fallaron con 500** (2 pasaron, 2 fallaron) | ☐ Aprobar ☒ Rechazar producción. Revertí desarrollo con `git revert` | `808188c` → revert `57bc344` |
| 3 | 1.1.0 | desarrollo | Synced pero **Degraded** a los 96 s: pod nuevo en `0/1`, pod viejo (`1.0.0`) atendiendo | Logs del pod `0/1`: `Falta la variable CANAL_ATENCION: no puedo atender`. Al agregarla en `entornos/desarrollo/configuracion.yaml`: Healthy en 33 s y 5 de 5 | Arreglo de configuración en Git | `9765277`, arreglo `5ba2e44` |
| 4 | 1.1.0 | produccion | Synced pero **Degraded**: se promovió la versión sin su configuración. Los dos pods de `1.0.0` siguieron atendiendo | Antes del arreglo: 5 de 5 con `"version":"1.0.0"`. Después de agregar `CANAL_ATENCION`: Healthy en 18 s y 5 de 5 con `"version":"1.1.0"` | ☒ Aprobar. Arreglo de configuración en Git | `64dc519`, arreglo `ebde333` |

## 2 · La aprobación

- ¿Quién estaba en la lista de revisores de `produccion`? `JNM-S` (en un equipo real sería otra persona con `Prevent self-review` activado).
- ¿Qué miraste **antes** de aprobar o rechazar? Las pruebas funcionales `probar-entorno.sh desarrollo` (P1 a P4). Con la `1.2.0`, Argo CD decía `Healthy` pero P3 y P4 dieron `500`, así que rechacé. Con la `1.1.0`, `Healthy` y 5 de 5 en verde, así que aprobé (y aprendí que faltaba revisar que producción también tuviera `CANAL_ATENCION`).
- Copia el mensaje del commit de producción (o la línea de la ejecución rechazada): `Promover villa-nube 1.1.0 a produccion · Motivo: Canal de atención · Pidió: JNM-S · Aprobó: JNM-S · Comentario: Desarrollo en 1.1.0 Healthy y P1-P4 en verde` (commit `64dc519`).

## 3 · Volver atrás

- ¿Qué commit revertiste? ¿Cuánto tardó Argo CD en dejar el entorno como antes? Revertí `808188c` (creando `57bc344`). Argo CD lo aplicó en ~6 s desde que detectó el commit nuevo en Git (más el ciclo de consulta de hasta 30 s) y `desarrollo` volvió a `1.0.0` con 5 de 5 pruebas pasando.
- ¿Qué **no** se devuelve con un `git revert`? Los datos ni los cambios de esquema en la base de datos (como en la versión `2.0.0` de la Clase 6). Volver a la imagen anterior no revierte migraciones ni datos ya escritos.

## 4 · El cambio a mano

- ¿Qué cambiaste con `kubectl` y qué hizo Argo CD? Escalé producción a 5 réplicas (`kubectl scale ... --replicas=5`) y Argo CD lo devolvió a 2 réplicas en 1 segundo. Luego cambié la imagen a `1.0.0` (`kubectl set image ...`) y Argo CD la devolvió a `1.1.0` automáticamente (`self-heal`).
- ¿En qué situación real te gustaría que Argo CD **no** deshiciera un cambio a mano? En una emergencia crítica (por ejemplo, de madrugada) donde un ajuste urgente no puede esperar el ciclo completo de PR y aprobación. En lugar de apagar `self-heal` para siempre, se pausa temporalmente solo para esa aplicación, se registra en el incidente y se lleva el cambio a Git ese mismo día antes de reactivarlo.
