---
title: Práctica 3 - MQTT
parent: Prácticas
nav_order: 3
---

# Práctica 3: Publicación de temperatura con MQTT

**Integrantes:** Sebastian de Jesus Enguilo Ruiz · Jose Adrian Bazaldua Huerta  
*Universidad Iberoamericana CDMX*

## Objetivo

Implementar y comprobar una comunicación MQTT local en la que un programa publica mediciones de temperatura y otro las recibe mediante un broker Mosquitto. La práctica verifica el uso del tópico `curso/equipo01/temperatura` con calidad de servicio QoS 1.

## Fundamento MQTT

MQTT es un protocolo de mensajería ligero orientado a eventos. Los clientes no se conectan entre sí: se conectan a un **broker**, que recibe cada publicación y la distribuye a los clientes que se hayan suscrito al tópico correspondiente.

El patrón es *publish/subscribe* (pub/sub). Un publicador envía un dato a un tópico sin conocer cuántos suscriptores existen ni dónde están; un suscriptor declara qué tópicos le interesan y recibe los mensajes que el broker le entrega. El tópico funciona como una ruta jerárquica que clasifica la información.

En esta práctica se usó QoS 1, denominado *at least once*. El broker confirma la recepción del mensaje con `PUBACK`; si la confirmación no llegara, el cliente puede reenviarlo. Por ello el receptor puede llegar a observar duplicados y debe ser capaz de manejarlos si son relevantes para la aplicación.

MQTT no equivale a HTTP. HTTP suele seguir el modelo petición-respuesta: un cliente consulta o envía algo a un servidor concreto y espera su respuesta. MQTT desacopla emisores y receptores mediante el broker, mantiene conexiones y permite que la llegada de un dato active a los suscriptores, en lugar de obligarlos a hacer *polling* periódico.

## Preparación en macOS

Se instalaron el broker y la biblioteca Python con Homebrew y `pip3`:

```bash
brew install mosquitto
pip3 install paho-mqtt
```

Se intentó iniciar Mosquitto como servicio con `brew services start mosquitto`, pero `launchctl` falló en este equipo. Como alternativa se ejecutó directamente en primer plano con salida detallada (o, de ser necesario, como proceso en segundo plano):

```bash
mosquitto -v
# Alternativa en segundo plano:
mosquitto -v > mosquitto.log 2>&1 &
```

La salida real confirma que Mosquitto 2.1.2 abrió el puerto 1883 en modo local; por tanto, los clientes de esta práctica solo podían conectarse desde el mismo equipo.

## Códigos

### `publicador.py`

```python
import paho.mqtt.client as mqtt
import time

BROKER = "localhost"
PORT = 1883
TOPIC = "curso/equipo01/temperatura"
CLIENT_ID = "publicador-python"

client = mqtt.Client(callback_api_version=mqtt.CallbackAPIVersion.VERSION2, client_id=CLIENT_ID)

def on_connect(client, userdata, flags, reason_code, properties):
    print("Publicador conectado" if reason_code == 0 else f"Error: {reason_code}")

client.on_connect = on_connect
client.connect(BROKER, PORT, 60)
client.loop_start()

try:
    while True:
        temp = input("Temperatura (°C): ")
        t1 = time.time()
        result = client.publish(TOPIC, temp, qos=1)
        result.wait_for_publish()
        t2 = time.time()
        print(f"Publicado: {temp} °C | Tiempo: {(t2-t1)*1000:.2f} ms")
except KeyboardInterrupt:
    print("\nPublicador detenido")
finally:
    client.loop_stop()
    client.disconnect()
```

### `suscriptor.py`

```python
import paho.mqtt.client as mqtt

BROKER = "localhost"
PORT = 1883
TOPIC = "curso/equipo01/temperatura"
CLIENT_ID = "suscriptor-python"

def on_connect(client, userdata, flags, reason_code, properties):
    if reason_code == 0:
        print("Suscriptor conectado")
        client.subscribe(TOPIC, qos=1)
        print(f"Suscrito a: {TOPIC}")
    else:
        print(f"Error: {reason_code}")

def on_message(client, userdata, message):
    contenido = message.payload.decode("utf-8")
    print(f"\nMensaje recibido")
    print(f"Tópico: {message.topic}")
    print(f"Temperatura: {contenido} °C")

client = mqtt.Client(callback_api_version=mqtt.CallbackAPIVersion.VERSION2, client_id=CLIENT_ID)
client.on_connect = on_connect
client.on_message = on_message

client.connect(BROKER, PORT, 60)
print("Esperando mensajes...")
client.loop_forever()
```

## Ejecución

En tres terminales, desde `practicas/pr3_mqtt`, se siguieron estos pasos:

1. Iniciar el broker: `mosquitto -v`.
2. Iniciar el receptor: `python3 suscriptor.py`.
3. Iniciar el emisor: `python3 publicador.py`, e introducir las temperaturas solicitadas.

Para conservar una ejecución repetible, los siete valores se enviaron también con una entrada canalizada. El broker permaneció disponible en `localhost:1883` y el suscriptor se inició antes que el publicador, de forma que su suscripción ya estaba activa al llegar el primer mensaje.

## Resultados

Se publicaron siete temperaturas en `curso/equipo01/temperatura`, todas con QoS 1. El suscriptor recibió los siete valores y el broker registró un `PUBACK` para cada identificador de mensaje.

### Salida del publicador

```text
Temperatura (°C): Publicador conectado
Publicado: 18.0 °C | Tiempo: 0.16 ms
Temperatura (°C): Publicado: 21.5 °C | Tiempo: 0.16 ms
Temperatura (°C): Publicado: 23.0 °C | Tiempo: 0.14 ms
Temperatura (°C): Publicado: 25.4 °C | Tiempo: 0.14 ms
Temperatura (°C): Publicado: 27.8 °C | Tiempo: 0.13 ms
Temperatura (°C): Publicado: 30.1 °C | Tiempo: 0.16 ms
Temperatura (°C): Publicado: 22.0 °C | Tiempo: 0.14 ms
Temperatura (°C): Traceback (most recent call last):
  File "publicador.py", line 20, in <module>
    temp = input("Temperatura (°C): ")
EOFError: EOF when reading a line
```

### Salida del suscriptor

```text
Esperando mensajes...
Suscriptor conectado
Suscrito a: curso/equipo01/temperatura

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 18.0 °C

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 21.5 °C

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 23.0 °C

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 25.4 °C

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 27.8 °C

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 30.1 °C

Mensaje recibido
Tópico: curso/equipo01/temperatura
Temperatura: 22.0 °C
```

### Temperaturas y tiempo de publicación

| Temperatura (°C) | Tiempo de publicación (ms) |
|---:|---:|
| 18.0 | 0.16 |
| 21.5 | 0.16 |
| 23.0 | 0.14 |
| 25.4 | 0.14 |
| 27.8 | 0.13 |
| 30.1 | 0.16 |
| 22.0 | 0.14 |

### Extracto del broker Mosquitto

El siguiente extracto real muestra la conexión de ambos clientes, la suscripción QoS 1 y el flujo de confirmaciones del primer y último mensaje. Los mensajes intermedios siguieron el mismo patrón hasta `m7`.

```text
New client connected from ::1:56390 as suscriptor-python (p4, c1, k60).
Sending CONNACK to suscriptor-python (0, 0)
Received SUBSCRIBE from suscriptor-python
        curso/equipo01/temperatura (QoS 1)
Sending SUBACK to suscriptor-python
New client connected from ::1:56391 as publicador-python (p4, c1, k60).
Sending CONNACK to publicador-python (0, 0)
Received PUBLISH from publicador-python (d0, q1, r0, m1, 'curso/equipo01/temperatura', ... (4 bytes))
Sending PUBLISH to suscriptor-python (d0, q1, r0, m1, 'curso/equipo01/temperatura', ... (4 bytes))
Sending PUBACK to publicador-python (m1, rc0)
Received PUBACK from suscriptor-python (Mid: 1, RC:0)
...
Received PUBLISH from publicador-python (d0, q1, r0, m7, 'curso/equipo01/temperatura', ... (4 bytes))
Sending PUBLISH to suscriptor-python (d0, q1, r0, m7, 'curso/equipo01/temperatura', ... (4 bytes))
Sending PUBACK to publicador-python (m7, rc0)
Received PUBACK from suscriptor-python (Mid: 7, RC:0)
```

El `EOFError` mostrado al final no corresponde a una publicación fallida: el *pipe* suministró las siete líneas y cerró la entrada estándar. El ciclo del programa pidió un octavo valor mediante `input()`; al no haber más entrada, Python lanzó la excepción. El código original contempla finalizar con `KeyboardInterrupt`, no con fin de archivo, y no se modificó para alterar esa conducta.

## Análisis profundo

### Pub/sub frente a cliente-servidor

En una relación cliente-servidor tradicional, cada consumidor debe conocer el servidor que expone los datos y solicitarle información. Si varios módulos necesitan una temperatura, cada uno debe hacer sus propias peticiones o el servidor debe diseñar un mecanismo específico para notificarlos. En pub/sub, el publicador solo expresa el hecho de que existe una nueva medición; Mosquitto decide a qué suscripciones distribuirla. Esto separa la producción del dato de su consumo y permite añadir otro receptor —por ejemplo, un registrador, una alarma o una interfaz— sin modificar el publicador.

### Broker local y tópico

Mosquitto fue el punto de encuentro en `localhost:1883`. El log indica que arrancó en modo local y que tanto publicador como suscriptor se conectaron mediante `::1`, la dirección IPv6 de loopback. El tópico `curso/equipo01/temperatura` identifica el flujo de datos: `curso` puede agrupar la práctica, `equipo01` identificar el origen y `temperatura` el tipo de medición. Esta convención hace posible crear filtros y consumidores selectivos sin acoplarlos al programa que toma la muestra.

### QoS 1 y la evidencia de entrega

QoS 1 ofrece entrega *al menos una vez*, no *exactamente una vez*. Para cada publicación, el broker registró `Sending PUBACK to publicador-python`; además, recibió el `PUBACK` del suscriptor para los identificadores del 1 al 7. El `wait_for_publish()` del publicador espera la confirmación de la publicación en su lado, por lo que los siete tiempos incluyen el intercambio necesario para que el broker acepte cada mensaje. Si una confirmación se perdiera, MQTT puede reenviar la publicación; por ello un consumidor de producción debe considerar mensajes duplicados, por ejemplo usando marcas de tiempo o identificadores de muestra.

### Qué representan los tiempos medidos

Los valores entre 0.13 y 0.16 ms no son una latencia extremo a extremo hasta el suscriptor. El código inicia el cronómetro inmediatamente antes de `client.publish()` y lo detiene después de `result.wait_for_publish()`. Por tanto mide el coste local de publicar y esperar la confirmación asociada al broker, no el instante en que el callback `on_message` del suscriptor procesa el dato. Tampoco incluye el tiempo de lectura del sensor ni una respuesta de aplicación desde el receptor.

La cifra es muy baja porque el tráfico nunca abandona la máquina: usa la interfaz loopback, no pasa por Wi-Fi, cable Ethernet, enrutadores ni un broker remoto. En una red real aparecerían serialización, contención, colas, propagación, rendimiento del punto de acceso, pérdida y reintentos. En una WAN se añadirían además los saltos de Internet y la distancia al broker. Por ello estos resultados demuestran el funcionamiento local, pero no deben utilizarse como presupuesto de latencia de una instalación distribuida.

### Relevancia para sistemas ciberfísicos

En DELTA, los sensores y la telemetría pueden producir información continuamente mientras otros módulos la consumen a ritmos distintos. MQTT permite que un sensor publique al ocurrir una muestra y que los módulos de visualización, registro, control o análisis se suscriban sin realizar *polling* contra el dispositivo. El desacoplamiento es útil cuando se añaden nuevos consumidores o se sustituyen componentes, aunque las decisiones de control de movimiento con requisitos estrictos deben evaluar también latencia, seguridad, fallos y el comportamiento del broker en una red real.

### Limitaciones de la práctica

- La temperatura se escribe de forma interactiva; no proviene de un sensor físico.
- Solo se utilizó un broker local, un publicador, un suscriptor y un tópico.
- No se activaron TLS, autenticación ni autorización de tópicos.
- No se configuró persistencia, sesiones duraderas ni mensajes retenidos.
- La medición no calcula latencia extremo a extremo ni evalúa pérdidas, duplicados o reconexiones en una red externa.

## Conclusiones

La práctica comprobó el flujo MQTT completo: el publicador envió siete temperaturas a `curso/equipo01/temperatura`, Mosquitto las encaminó y el suscriptor recibió las siete. Los registros muestran la suscripción y las confirmaciones QoS 1, que aportan evidencia de entrega al menos una vez. Los tiempos inferiores a 0.2 ms corresponden a una prueba local contra el broker y no representan la latencia de una red distribuida. MQTT resulta apropiado como base para telemetría desacoplada en sistemas ciberfísicos, siempre que una implantación real complete los aspectos de seguridad, persistencia y medición bajo condiciones de red representativas.
