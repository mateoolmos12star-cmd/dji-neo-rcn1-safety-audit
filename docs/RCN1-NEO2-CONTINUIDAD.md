# RC-N1 / Neo 2: continuidad y auditoría de seguridad

**Fecha de revisión:** 2026-12-19

**Alcance:** inspección de código y pruebas offline; no se conectó un dron ni un
control durante esta revisión.

## Alcance y límites

Este repositorio contiene un cliente experimental para Neo 2. Durante el
desarrollo se describió un adaptador RC-N1 independiente, pero su código y sus
pruebas no forman parte de este repositorio. Sus lecturas USB, calibración de
canales y verificaciones de paquetes en memoria son resultados reportados que
no pueden reproducirse aquí.

La integración del adaptador con el transporte de red del Neo 2 no está
implementada ni validada. Codificar un paquete DUML, abrir una sesión o recibir
un ACK no demuestra que el dron haya ejecutado un comando. El proyecto no
afirma tener un failsafe de pérdida de enlace validado de forma general.

El trabajo descrito aquí se limita a inspección de código y pruebas offline.
No se debe usar un dron o control para validar estos hallazgos. En particular,
no se deben enviar comandos DUML desconocidos ni comandos de vuelo durante las
pruebas.

## Organización del repositorio

La estructura existente separa el paquete Python (`src/neo2_control`), las
pruebas (`tests`), la documentación (`docs`), ejemplos, archivos de despliegue,
integraciones y herramientas. `.gitignore` excluye cachés Python, artefactos de
compilación, entornos virtuales y metadatos egg; ninguno está versionado en el
commit revisado. No se movieron archivos: la organización actual es coherente
y varias pruebas importan helpers de otras pruebas directamente.

## Vigencia y recuperación del peer WLM

La inspección de `src/neo2_control/wlm_link.py` encontró lo siguiente:

- `_time()` considera vencido al peer cuando
  `now - peer_seen_at >= maximum_age`.
- Si no hay un canal de vuelo establecido y un cambio de servicio confirmado,
  el vencimiento cierra el enlace como fallido.
- Si esa ruta ya está establecida, el vencimiento activa `peer_stale`, marca
  obsoletos los controles y deshabilita la disponibilidad de cámara. Los
  controles de vuelo ordinarios deberían ser rechazados por las comprobaciones
  de frescura de `FlightChannel`.
- `on_beacon()` rechaza peers ajenos o no vinculados y cierra el enlace si
  cambia la generación de sesión del peer seleccionado. Un beacon válido del
  mismo peer y generación elimina `peer_stale` y restaura la frescura de
  control.
- `next_packet()` vuelve a calcular la disponibilidad de ruta.
  `flight_send_allowed()` valida la transmisión pendiente y delega la
  autorización a `FlightChannel.can_send()`. La frescura se actualiza en
  `_time()`, no se comprueba directamente en este método.

El código distingue así entre el vencimiento del beacon y el cierre del
transporte. Es una política de software, no una prueba de que la ruta o el
comportamiento de emergencia sean seguros en hardware real.

## Caducidad y carrera TOCTOU

En `src/neo2_control/session.py`, el emisor UDP autoriza un datagrama, configura
opciones del socket, llama a `sock.send()` y luego registra el envío. El plazo
puede vencer entre la autorización y la llamada al socket. La ruta `sent()`
registra un envío tardío, pero no puede impedirlo retroactivamente.

`tests/test_flight_channel.py` demuestra este límite: autoriza a los 0.199 s
para un plazo de 0.2 s, registra el envío a los 0.201 s y espera que
`sent_after_deadline` sea verdadero. Esto demuestra una ventana TOCTOU en la
ruta de software. Una segunda comprobación justo antes de `send()` podría
reducirla, pero no eliminaría una interrupción del planificador entre esa
comprobación y la llamada al kernel.

## Evidencia y cobertura pendiente

| Caso | Evidencia actual | Límite pendiente |
| --- | --- | --- |
| Peer vencido y control ordinario | `test_preflight_cancels_unsent_packet_without_advancing_forward_counter` cubre la cancelación de un TAKEOFF pendiente cuando vence el peer. | Es una simulación; no demuestra el comportamiento en hardware. |
| Control stale y LAND | `test_stale_peer_rejects_pending_ordinary_control_and_expired_landing` verifica en WLM que un TAKEOFF pendiente se cancela al caducar el peer y que un LAND con plazo vencido no pasa preflight. `test_stale_control_keeps_an_emergency_landing_already_scheduled` verifica la excepción de emergencia en FlightChannel; `test_landing_has_priority_over_pending_mode_follow_without_dropping_follow_reply` verifica prioridad WLM con peer fresco. | El test WLM combina peer stale y LAND vencido; no aísla si un LAND aún vigente se permite cuando el peer está stale. No acredita seguridad física. |
| Recuperación de la misma generación | `test_same_generation_peer_recovery_restores_ordinary_control` verifica que un beacon fresco del mismo peer y generación limpia `peer_stale` y restaura la autorización ordinaria simulada. | No valida recuperación física ni todas las secuencias de beacon duplicado o reordenado. |
| Reinicio/cambio de generación | Pruebas de preflight y reconexión cubren cancelación o rechazo cuando cambia la generación. | Los cambios de generación siguen siendo simulados; no acreditan el comportamiento del firmware. |
| Plazo entre preflight y envío | La prueba del canal registra un envío tardío después de un preflight exitoso. | No se puede garantizar la cancelación una vez que se alcanza el envío al socket. |
| ACK | Las pruebas exigen un envío registrado antes de aceptar una respuesta correlacionada y mantienen `execution_confirmed=False`. | Un ACK no demuestra ejecución física. |

Estas observaciones de código y pruebas no son una certificación de seguridad.
Antes de cambiar la política de control, conviene añadir una prueba offline que
aisle el envío de un LAND aún vigente con peer stale en la frontera WLM.

## Validación de esta revisión

- Suite focalizada offline: **78 pruebas aprobadas** en
  `tests/test_flight_channel.py`, `tests/test_flight_wlm_preflight.py` y
  `tests/test_wlm_link.py`.
- Recolección de la suite completa: **2.970 pruebas recopiladas** y **8
  errores de recolección** porque faltan los módulos opcionales `numpy` y
  `spatial_capture` en el entorno actual. No se ejecutó la suite completa.
- Las pruebas ejecutadas usan canales simulados y fixtures en localhost; no se
  generó tráfico con dispositivos físicos ni con el dron.

### Verificación posterior a publicación — 2026-12-20

- `.venv/bin/python -m pytest -q tests/test_flight_wlm_preflight.py`:
  **24 passed, 0 failed, 0 skipped** (0.19 s).
- `.venv/bin/python -m pytest -q tests/test_flight_channel.py tests/test_wlm_link.py tests/test_wlm_camera_reconnect.py`:
  **80 passed, 0 failed, 0 skipped** (5.10 s).
- En ambas ejecuciones: **104 passed, 0 failed, 0 skipped**. Estas son pruebas
  offline con fixtures; no se conectó un RC-N1 o Neo 2 ni se transmitieron
  comandos.
- La suite completa no se volvió a recolectar en esta verificación. La
  recolección anterior de 2026-12-19 registró 2.970 tests y 8 errores por
  dependencias opcionales ausentes; véase el detalle en
  [validación de publicación](RELEASE-VALIDATION.md).

Consulta el [registro de validación de publicación](RELEASE-VALIDATION.md).
