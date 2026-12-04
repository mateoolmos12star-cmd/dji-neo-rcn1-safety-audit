# Continuidad del proyecto: DJI RC-N1 + DJI Neo 2

## 1. Objetivo general

Continuar el desarrollo de un adaptador experimental que permita utilizar un
control físico DJI RC-N1 (el control del Mini 2) como fuente de entradas para
el sistema experimental `dji-neo2-lan-client`, orientado al DJI Neo 2.

El objetivo inmediato **no es volar el dron**. Es revisar, endurecer y validar
el software de forma segura, principalmente mediante pruebas locales,
simulaciones y análisis estático.

La integración física con el Neo 2 todavía **no está validada**. No se debe
asumir que generar paquetes DUML, recibir ACK o abrir una sesión equivale a
controlar el dron.

## 2. Equipo y entorno

- Sistema: EndeavourOS / Arch Linux.
- Usuario de Linux: `np`.
- PC: Dell Latitude E7270.
- CPU: 4 hilos.
- RAM: 15 GiB.
- Python del sistema: `/usr/bin/python`.
- Proyecto Neo 2: `~/DJI-Research/proyectos/dji-neo2-lan-client`.
- Proyecto de diagnóstico RC-N1: `~/DJI-Research/diagnostico_rcn1`.

Usar instrucciones y comandos compatibles con Arch Linux. Preferir comandos de
inspección antes de modificar archivos.

## 3. Restricciones de seguridad obligatorias

Estas restricciones tienen prioridad sobre cualquier objetivo de integración:

1. Mantener el DJI Neo 2 apagado y desconectado durante las investigaciones de
   código y protocolo, salvo que se justifique una prueba segura y el usuario
   la autorice explícitamente.
2. No enviar comandos DUML desconocidos al RC-N1.
3. El único comando DUML permitido en las pruebas del RC-N1 es lectura de
   sticks `SET 0x06 / CMD 0x01`.
4. No usar `CMD 0x24` ni otros comandos desconocidos.
5. No enviar comandos de vuelo, emparejamiento, escritura ni control al Neo 2.
6. No ejecutar takeoff, land, yaw ni programas de vuelo como pruebas.
7. No conectar directamente el adaptador RC-N1 al transporte físico del Neo 2.
8. No utilizar el dron real para probar el código.
9. No asumir que un ACK confirma ejecución física. El propio código registra
   `execution_confirmed=False`.
10. No afirmar que existe un failsafe garantizado. La documentación del
    proyecto dice que el comportamiento de link-loss/failsafe no está
    completamente validado.
11. No ejecutar tests que abran conexiones físicas o envíen tráfico a
    dispositivos reales. Revisar primero qué hacen.
12. Las pruebas permitidas deben ser locales, simuladas y aisladas,
    preferiblemente con fixtures y sockets localhost.
13. No usar `sudo` para resolver permisos del RC-N1 sin diagnosticar primero.
14. No hacer cambios masivos ni reestructurar el proyecto sin explicar el
    motivo y mostrar primero el diagnóstico.

## 4. Estado comprobado del DJI RC-N1

El control se conecta por USB:

- VID/PID: `2ca3:1020`.
- Producto: DJI C5.
- Puerto serie: `/dev/ttyACM0`.
- Velocidad: 115200 baudios.
- Otro puerto: `/dev/ttyACM1` (log).
- El usuario `np` pertenece al grupo `uucp` y puede abrir el puerto sin
  root.

Se comprobó que una solicitud DUML de lectura `0x01` permite obtener los
valores de los sticks.

| Canal | Offset | Función |
| --- | ---: | --- |
| 1 | 13 | Stick derecho horizontal (`right`) |
| 2 | 16 | Stick derecho vertical (`forward`) |
| 3 | 19 | Stick izquierdo vertical (`up`) |
| 4 | 22 | Stick izquierdo horizontal (`turn_right`) |
| 5 | 25 | Sin uso identificado |
| 6 | 28 | Sin uso identificado |

Valores RAW comprobados:

- Mínimo: 364.
- Centro: 1024.
- Máximo: 1684.

El adaptador normaliza los cuatro canales a un rango de `-250` a `250`.
Se comprobó físicamente que los cuatro sticks se leen y se mueven
correctamente.

## 5. Adaptador RC-N1 ya implementado

Archivos principales:

- `~/DJI-Research/diagnostico_rcn1/rcn1_safety.py`
- `~/DJI-Research/diagnostico_rcn1/rcn1_neo2_adapter.py`
- `~/DJI-Research/diagnostico_rcn1/rcn1_neo2_bridge.py`
- `~/DJI-Research/diagnostico_rcn1/test_rcn1_safety.py`
- `~/DJI-Research/diagnostico_rcn1/simular_rcn1_neo2.py`

### Seguridad del adaptador

`rcn1_safety.py` implementa `RCN1SafetyGate`:

- Empieza bloqueado.
- Exige muestras neutrales antes de habilitar.
- Exige diez muestras neutrales consecutivas.
- El movimiento durante el proceso reinicia el contador.
- Comprueba que los canales sean cuatro enteros dentro del rango permitido.
- Detecta datos obsoletos.
- Bloquea ante desconexión.
- Reconectar no habilita automáticamente.
- Bloquea si hay una interrupción temporal excesiva entre muestras.
- Exige una nueva habilitación explícita.

Los 12 tests de seguridad pasaron.

### Funcionamiento comprobado

`rcn1_neo2_bridge.py`:

- Lee el RC-N1 a 20 Hz.
- Envía únicamente la solicitud DUML de lectura `0x01` al control.
- Mapea los cuatro sticks.
- Pasa los valores por `RCN1SafetyGate`.
- Permite habilitación local mediante la tecla `a`.
- Permite salir con `q`.
- Genera el paquete virtual en memoria, pero **no** lo transmite por red.

Prueba real anterior:

- 345 muestras aceptadas.
- 82 paquetes generados en memoria.
- Los cuatro ejes respondieron correctamente.
- Estado final `usb_disconnected`, esperado al cerrar.
- Puerto cerrado.
- Transporte deshabilitado.
- Cero paquetes transmitidos al Neo 2.

### Simulación

`simular_rcn1_neo2.py` probó siete vectores:

- Centro.
- Direcciones de los sticks.
- Valores máximos y mínimos.

La codificación y decodificación coincidieron en todos los casos. Cada paquete
generado tenía 31 bytes. Esto solo valida la representación en memoria, no la
respuesta física del Neo 2.

## 6. Proyecto Neo 2

Repositorio local: `~/DJI-Research/proyectos/dji-neo2-lan-client`.

Repositorio remoto:
`https://github.com/smichea/dji-neo2-lan-client.git`.

Commit conocido: `a80e3e1`.

Es un cliente Python experimental para DJI Neo 2 con:

- BLE.
- Wi-Fi.
- DUML.
- SWUDP.
- Vídeo.
- Telemetría.
- Sesiones de comunicación.
- Interfaz de operador.
- Simulación.
- Canal experimental de control.

Documentación importante:

- `docs/PROTOCOL.md`
- `docs/VALIDATION.md`
- `docs/RELEASE-VALIDATION.md`
- `docs/PUBLIC-SNAPSHOT.md`

Código importante:

- `src/neo2_control/flight.py`
- `src/neo2_control/flight_channel.py`
- `src/neo2_control/controller.py`
- `src/neo2_control/controller_runtime.py`
- `src/neo2_control/control_owner.py`
- `src/neo2_control/control_transport.py`
- `src/neo2_control/command_ingress.py`
- `src/neo2_control/wlm_link.py`
- `src/neo2_control/session.py`
- `src/neo2_control/flight_connection.py`
- `src/neo2_control/duml.py`
- `src/neo2_control/duml_stream.py`

No se ha validado que el control físico del Neo 2 sea seguro ni completo.

## 7. Conexión conceptual entre ambos proyectos

El RC-N1 entrega cuatro canales:

`right, forward, up, turn_right`

El adaptador los convierte a cuatro valores enteros entre `-250` y `250`.

En el proyecto Neo 2 existe:

`virtual_joystick(channels, sequence)`

Este helper acepta cuatro enteros entre `-1000` y `1000` y construye un
paquete DUML en memoria. La función está en
`src/neo2_control/flight.py`.

La codificación comprobada produce un paquete de 31 bytes.

> La función de codificación no demuestra que el firmware del Neo 2 acepte el
> paquete ni que los ejes tengan la semántica esperada. No integrar todavía el
> envío físico.

## 8. Investigación actual: caducidad, carreras y seguridad del envío

Este es el punto exacto donde quedó el trabajo. Se está revisando el camino que
autoriza un paquete de vuelo antes de enviarlo por UDP.

### Hallazgo A: ventana TOCTOU

En `src/neo2_control/session.py`, el bucle de envío sigue conceptualmente
este orden:

```python
def send(datagram):
    allowed = client.datagram_send_allowed(
        datagram,
        time.monotonic()
    )

    if not allowed:
        return True

    sock.setsockopt(
        socket.IPPROTO_IP,
        socket.IP_TOS,
        datagram.tos
    )

    send_started_ns = time.monotonic_ns()
    count = sock.send(datagram.raw)
    send_completed_ns = time.monotonic_ns()

    client.datagram_sent(
        datagram,
        send_completed_ns / 1e9
    )
```

La autorización ocurre **antes** de `setsockopt()` y de `sock.send()`.
Esto genera una pequeña ventana TOCTOU: un paquete puede superar la
comprobación de autorización y caducar antes de llegar a `sock.send()`.

### Hallazgo B: el envío tardío se registra, pero no se impide

En `flight_channel.py`:

- `can_send()` verifica que `now < expires_at`.
- `sent()` registra si el paquete se envió después de su deadline mediante
  `sent_after_deadline`.
- El registro tardío no impide el envío porque se realiza después de
  `sock.send()`.

Hay una prueba que demuestra este comportamiento:

`test_actual_send_after_preflight_deadline_is_reported_without_claiming_it_was_cancelled`

La prueba permite `can_send()` en `0.199` y luego registra el envío en
`0.201`. Esto demuestra que la comprobación y el envío no son atómicos.

No prometer que una segunda comprobación elimina absolutamente la carrera: el
planificador del sistema operativo puede interrumpir el proceso entre la última
comprobación y el envío al kernel.

### Hallazgo C: caducidad del peer WLM

En `src/neo2_control/wlm_link.py`, `_time()` contiene una lógica similar a:

```python
if self.state not in ('closed', 'failed') and self.peer_seen_at is not None and (
    now - self.peer_seen_at >= self.maximum_age
):
    if (
        self.flight_channel is None
        or self.service_switch is None
        or not self.service_switch.committed
    ):
        self.close(now, 'peer_beacon_expired', failed=True)
    elif not self.peer_stale:
        self.peer_stale = True
        self.state, self.reason = (
            'awaiting_current_beacon',
            'peer_beacon_expired'
        )
        self.flight_channel.set_control_fresh(False, now)
        if self.camera_channel is not None:
            self.camera_channel.set_ready(False, now)
        self.event(
            'wlm_link_peer_stale',
            application_ready=False
        )
```

Cuando existe un canal de vuelo y el cambio de servicio está confirmado, el
enlace no se cierra al caducar el peer. Se marca `peer_stale=True` y se
deshabilitan controles frescos.

La documentación y el código indican que, durante esta condición, solo
neutral/LAND podrían conservar una ruta de emergencia. Hay que revisar si ese
comportamiento está bien delimitado y si realmente es seguro.

### Hallazgo D: `flight_send_allowed()`

En `wlm_link.py`:

```python
def flight_send_allowed(self, sequence, now):
    self._time(now)

    if (
        self.state in ('closed', 'failed')
        or self.flight_channel is None
        or self.pending is None
        or self.pending.kind != 'wlm_link_flight'
        or self.pending.sequence != sequence
    ):
        return False

    ready = (
        self.service_switch is not None
        and self.service_switch.committed
        and self.modes == self.service_switch.target_modes
        and self.peer_modes is not None
        and self.peer_modes.command in (4, 5, 6, 7)
        and self.prepare_wifi(self.modes) is True
    )

    if not ready:
        self.flight_channel.set_ready(False, now)

    if not self.flight_channel.can_send(sequence, now):
        self.pending = None
        return False

    return True
```

A diferencia de `camera_send_allowed()`, esta función no comprueba
explícitamente que el peer siga fresco mediante `peer_seen_at` y
`maximum_age`.

`FlightChannel.can_send()` sí comprueba `control_fresh` para controles
ordinarios, pero LAND tiene un tratamiento de emergencia y puede quedar exento
de esa condición.

No cambiar esta lógica sin estudiar el diseño y sus pruebas. La excepción LAND
podría ser intencional, aunque su seguridad real no está demostrada.

## 9. Tests revisados anteriormente

### `tests/test_flight_wlm_preflight.py`

Usa enlaces y peers simulados. Incluye:

- Cancelación de paquetes no enviados ante cambios de backend.
- Cambios de modos.
- Revocación.
- Deadline.
- Peer expirado.
- Reboot.
- Comprobación de que el contador de forwarding no avanza al cancelar.
- Prioridad de LAND frente a un cambio de modo pendiente.
- Correlación estricta de ACK.
- ACK sin afirmar ejecución física.

No se debe interpretar como prueba de vuelo real.

### `tests/test_flight_channel.py`

Incluye:

- TAKEOFF/LAND explícitos.
- Expiración.
- Separación entre route readiness y autoridad.
- Cancelación de controles obsoletos.
- ACK no equivale a ejecución.
- Superseding de controles.
- Cadencia de envío.
- Cancelación de paquetes expirados.
- Revocación y cierre.
- La prueba de carrera descrita anteriormente.

### `tests/test_wlm_link.py`

Pruebas generales de WLM y expiración de peer. El cliente genérico no siempre
usa canal de vuelo.

### `tests/test_wlm_camera_reconnect.py`

Pruebas del canal de cámara y reconexión. No confundir sus garantías con las
del canal de vuelo.

## 10. Próximo paso exacto

El último resultado revisado era una repetición del análisis del envío UDP y no
incluía `next_packet()` ni todos los cambios de `peer_stale`.

Ejecutar únicamente este bloque de inspección:

```bash
cd ~/DJI-Research/proyectos/dji-neo2-lan-client

echo "===== NEXT_PACKET ====="
grep -n -B 20 -A 85 "def next_packet" src/neo2_control/wlm_link.py

echo
echo "===== CAMBIOS DE READY ====="
grep -n -B 6 -A 12 "flight_channel.set_ready" src/neo2_control/wlm_link.py

echo
echo "===== PEER STALE ====="
grep -n -B 8 -A 15 "peer_stale" src/neo2_control/wlm_link.py

echo
echo "===== PRUEBAS DE CADUCIDAD Y LAND ====="
grep -RniE "peer_stale|peer_beacon_expired|ordinary_control_ready|landing" \
  tests/test_flight_wlm_preflight.py \
  tests/test_flight_channel.py \
  tests/test_wlm_link.py
```

Con esa salida, continuar el análisis.

## 11. Plan de trabajo recomendado

### Fase 1: comprender el estado actual

1. Verificar que las rutas y archivos existen.
2. Revisar `git status` y el commit actual.
3. No modificar nada.
4. Ejecutar el comando de inspección de la sección 10.
5. Revisar el bloque completo de recuperación de `peer_stale` en
   `WlmLink.feed()`.
6. Revisar `next_packet()` y todos los lugares que cambian
   `FlightChannel.ready`.
7. Revisar las pruebas correspondientes y confirmar si cubren los casos reales
   de caducidad.

### Fase 2: análisis de riesgos

Preparar una tabla con:

- Condición.
- Comportamiento actual.
- Riesgo.
- Test que lo cubre.
- Test que falta.
- Cambio recomendado.

Prestar especial atención a:

- Peer caducado.
- Recuperación del peer.
- Cambio de generación o reboot.
- Servicio WLM comprometido.
- Pérdida de `control_fresh`.
- LAND en estado stale.
- Deadline entre autorización y `sock.send()`.
- Paquetes pendientes cuando se cancela una intención.
- Contadores de secuencia/forwarding al cancelar.
- ACK antes o después del envío.

### Fase 3: pruebas aisladas

Diseñar primero tests unitarios y de integración localhost para:

1. Peer caducado con control ordinario pendiente.
2. Peer caducado con LAND pendiente.
3. Peer recuperado con mismo peer y misma generación.
4. Peer recuperado después de reboot/cambio de sesión.
5. Control que caduca entre preflight y envío.
6. Revocación entre preflight y envío.
7. Cierre del enlace durante un envío pendiente.
8. ACK recibido sin transmisión real.
9. Cancelación sin avance indebido de secuencias.

Las pruebas no deben abrir una conexión con el dron real ni enviar paquetes a
una IP externa.

### Fase 4: posibles correcciones

No aplicar todavía. Primero entregar diagnóstico.

Posibles áreas de mejora:

- Mover operaciones no esenciales fuera de la ventana de autorización.
- Realizar una comprobación final del deadline inmediatamente antes de
  `sock.send()`.
- Registrar con claridad autorización, inicio y fin del envío.
- Definir explícitamente qué acciones están permitidas cuando
  `peer_stale=True`.
- Añadir pruebas que distingan controles ordinarios de acciones de emergencia.
- Garantizar que la recuperación del peer no reactive controles antiguos.
- Asegurar que una intención cancelada no pueda reutilizarse.

No afirmar que la doble comprobación elimina por completo TOCTOU.

### Fase 5: integración RC-N1

Solo después de cerrar el análisis y validar las pruebas locales:

- Revisar la interfaz entre `rcn1_safety.py` y `virtual_joystick`.
- Mantener el adaptador sin transporte de red.
- Conservar el gate de seguridad.
- No conectar todavía el canal físico de Neo 2.
- Separar claramente generación de paquetes, autorización, envío y
  confirmación.
- Pedir autorización explícita antes de cualquier prueba física futura.

## 12. Forma de trabajo

Preferencias de colaboración:

- Español.
- Instrucciones directas.
- Comandos completos listos para copiar.
- Un paso por vez.
- Revisar la salida antes de avanzar.
- Explicaciones claras de qué se ha comprobado y qué sigue siendo una
  hipótesis.

No hacer modificaciones silenciosas. Antes de cambiar archivos:

1. Explicar el problema demostrado.
2. Indicar qué archivos se modificarían.
3. Mostrar la solución propuesta.
4. Hacer copia de seguridad cuando corresponda.
5. Ejecutar pruebas locales.
6. Mostrar el diff y resultados.

## 13. Entrega esperada

Antes de modificar código, producir un informe de diagnóstico con:

1. Estado del repositorio y archivos.
2. Análisis de `peer_stale`, `next_packet()` y `set_ready()`.
3. Análisis de la carrera TOCTOU.
4. Lista de riesgos demostrados frente a riesgos hipotéticos.
5. Tests existentes y cobertura faltante.
6. Plan mínimo de correcciones, ordenado por prioridad.

Esperar aprobación del usuario antes de modificar código.

## Estado final que debe conservarse

El RC-N1 ya está leído y convertido a cuatro ejes; el paquete virtual se
codifica y decodifica en memoria; el envío al Neo 2 **no está implementado ni
validado**. La prioridad actual es auditar la seguridad y consistencia temporal
del canal WLM/FlightChannel, no hacer volar el dron.
