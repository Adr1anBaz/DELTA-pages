---
title: Práctica 5 - Protocolos de Comunicación
parent: Prácticas
nav_order: 5
---

# Protocolos de Comunicación entre dos ESP32

**Integrantes:** Sebastian de Jesus Enguilo Ruiz · Jose Adrian Bazaldua Huerta  
*Universidad Iberoamericana CDMX*

## Objetivo

Comparar la latencia de cuatro protocolos cableados entre dos ESP32: UART, I2C, SPI y 1-Wire. Para cada alternativa se realizaron **1000 mensajes** y se registró la latencia promedio reportada por el firmware, con el fin de relacionar la arquitectura del bus con su uso posible en un sistema ciberfísico como DELTA.

## Fundamento de los protocolos

- **UART** es un enlace serie asíncrono punto a punto. Usa dos líneas de datos, TX y RX, además de tierra común; no comparte reloj y cada extremo configura el mismo baudrate. En esta práctica un ESP32 inicia el mensaje y el otro lo devuelve como eco, aunque UART no define roles fijos de *master* y *slave*.
- **I2C** es un bus síncrono de dos líneas: SDA para datos y SCL para reloj. El *master* genera el reloj e inicia las transacciones; cada *slave* se identifica mediante una dirección, aquí `0x08`. SDA y SCL son líneas abiertas que requieren resistencias *pull-up*.
- **SPI** emplea un *master* que entrega el reloj SCLK y selecciona al dispositivo mediante SS, además de MOSI y MISO. El intercambio es síncrono y de doble sentido: mientras se desplaza un bit hacia el *slave*, puede recibirse otro en sentido contrario.
- **1-Wire** usa una única línea de datos, DQ, y tierra común. El *master* controla el inicio, el reset y los intervalos de tiempo; los dispositivos responden dentro de *slots* temporizados. La línea requiere un *pull-up* y está pensada para periféricos sencillos, no para alto caudal.

## UART

### Armado
- GND común y 3V3 común.
- Pines: GPIO18 ↔ GPIO18, GPIO19 ↔ GPIO19  
  (Master: TX=18 / RX=19; Slave: TX=19 / RX=18).

### Códigos

**Master** (mide RTT/2):

```cpp
#include <HardwareSerial.h>
HardwareSerial SerialUART(1);

void setup() {
  Serial.begin(115200);
  SerialUART.begin(BAUD, SERIAL_8N1, 19, 18); // RX=19, TX=18
  delay(1000);
  Serial.println("t_us");
}

void loop() {
  for (int i = 0; i < 1000; i++) {
    unsigned long t1 = micros();
    SerialUART.println(i);
    while (!SerialUART.available()) {}
    SerialUART.readStringUntil('\n');
    unsigned long t2 = micros();
    Serial.println((t2 - t1) / 2);
  }
  while (1) {}
}
```

**Slave** (eco):

```cpp
#include <HardwareSerial.h>
HardwareSerial SerialUART(1);

void setup() {
  SerialUART.begin(BAUD, SERIAL_8N1, 18, 19); // RX=18, TX=19
}

void loop() {
  if (SerialUART.available()) {
    String msg = SerialUART.readStringUntil('\n');
    SerialUART.println(msg);
  }
}
```

### Resultados

![Comparación de latencia UART]({{ '/assets/practicas/uart-comparison.svg' | relative_url }})

| Baudrate | Latencia promedio (µs) |
|----------|------------------------|
| 115200   | 637.3                  |
| 460800   | 121.0                  |
| 921600   | 187.5                  |

## I2C

### Armado
- GND común.
- SDA (GPIO21) ↔ SDA, SCL (GPIO22) ↔ SCL.
- Pull-ups de 4.7 kΩ de SDA y SCL a 3.3V.

### Códigos

**Master:**

```cpp
#include <Wire.h>
#define SLAVE_ADDR 0x08

void setup() {
  Serial.begin(115200);
  Wire.begin();
  delay(1000);
  Serial.println("t_us");
}

void loop() {
  for (int i = 0; i < 1000; i++) {
    unsigned long t1 = micros();
    Wire.beginTransmission(SLAVE_ADDR);
    Wire.println(i);
    Wire.endTransmission();
    Wire.requestFrom(SLAVE_ADDR, 10);
    while (Wire.available()) Wire.read();
    unsigned long t2 = micros();
    Serial.println((t2 - t1) / 2);
  }
  while (1) {}
}
```

**Slave:**

```cpp
#include <Wire.h>
#define SLAVE_ADDR 0x08

void setup() {
  Wire.begin(SLAVE_ADDR);
  Wire.onReceive(onReceive);
  Wire.onRequest(onRequest);
}

void loop() {}

void onReceive(int len) {
  while (Wire.available()) Wire.read();
}

void onRequest() {
  Wire.println("ok");
}
```

### Resultados

![Latencia I2C]({{ '/assets/practicas/i2c-comparison.svg' | relative_url }})

| Protocolo | Latencia promedio (µs) |
|-----------|------------------------|
| I2C       | 859.3                  |

## SPI

### Armado
- GND común.
- MOSI (GPIO23) ↔ MOSI
- MISO (GPIO19) ↔ MISO
- SCLK (GPIO18) ↔ SCLK
- SS (GPIO5) ↔ SS

### Códigos

**Master:**

```cpp
#include <SPI.h>
#define SS 5

void setup() {
  Serial.begin(115200);
  SPI.begin(18, 19, 23, SS);
  pinMode(SS, OUTPUT);
  digitalWrite(SS, HIGH);
  delay(1000);
  Serial.println("t_us");
}

void loop() {
  for (int i = 0; i < 1000; i++) {
    unsigned long t1 = micros();
    digitalWrite(SS, LOW);
    SPI.transfer(i & 0xFF);
    uint8_t resp = SPI.transfer(0x00);
    digitalWrite(SS, HIGH);
    unsigned long t2 = micros();
    Serial.println((t2 - t1) / 2);
  }
  while (1) {}
}
```

**Slave:**

```cpp
#include <SPI.h>
#define SS 5

void setup() {
  SPI.begin(18, 19, 23, SS);
  pinMode(SS, INPUT);
}

void loop() {
  if (digitalRead(SS) == LOW) {
    uint8_t data = SPI.transfer(0x55);
  }
}
```

### Resultados

![Latencia SPI]({{ '/assets/practicas/spi-comparison.svg' | relative_url }})

| Protocolo | Latencia promedio (µs) |
|-----------|------------------------|
| SPI       | 16.0                   |

## 1-Wire

### Armado
- GND común.
- DQ (GPIO4) ↔ DQ.
- Pull-up de 4.7 kΩ de DQ a 3.3V.

### Códigos

**Master:**

```cpp
#include <OneWire.h>
#define DQ 4
OneWire ow(DQ);

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("t_us");
}

void loop() {
  for (int i = 0; i < 1000; i++) {
    unsigned long t1 = micros();
    ow.reset();
    ow.write(0xCC);
    ow.write(0x44);
    delayMicroseconds(100);
    unsigned long t2 = micros();
    Serial.println((t2 - t1) / 2);
  }
  while (1) {}
}
```

**Slave:**

```cpp
#include <OneWire.h>
#define DQ 4
OneWire ow(DQ);

void setup() {
  pinMode(DQ, INPUT_PULLUP);
}

void loop() {
  if (digitalRead(DQ) == LOW) {
    delayMicroseconds(30);
    pinMode(DQ, OUTPUT);
    digitalWrite(DQ, LOW);
    delayMicroseconds(100);
    pinMode(DQ, INPUT_PULLUP);
  }
}
```

### Resultados

![Latencia 1-Wire]({{ '/assets/practicas/onewire-comparison.svg' | relative_url }})

| Protocolo | Latencia promedio (µs) |
|-----------|------------------------|
| 1-Wire    | 1097.5                 |

## Comparación global

La tabla reúne los promedios de los 1000 mensajes de cada prueba. Para UART se muestra su mejor resultado, obtenido a 460800 baud; también se evaluaron 115200 baud (637.3 µs) y 921600 baud (187.5 µs).

| Protocolo | Configuración considerada | Latencia promedio (µs) |
|---|---|---:|
| SPI | Enlace master/slave con SCLK, MOSI, MISO y SS | 16.0 |
| UART | Mejor resultado: 460800 baud | 121.0 |
| I2C | Master con slave en dirección `0x08` | 859.3 |
| 1-Wire | Bus DQ con pull-up | 1097.5 |

## Análisis de resultados

### Qué mide el firmware

Las cifras no son el tiempo de una transmisión de ida aislada. En UART, SPI e I2C, el ESP32 que actúa como master toma `micros()` antes de enviar, espera una respuesta o eco y toma el tiempo final; después publica `(t2 - t1) / 2`. Por ello se trata de una estimación de latencia de un sentido a partir de un recorrido de ida y vuelta (RTT/2). Incluye el código de transmisión, recepción y respuesta de ambos ESP32, no solo el desplazamiento de bits por el cable.

El programa de 1-Wire sigue la misma convención de dividir entre dos, pero su secuencia medida ejecuta reset, comandos y una espera temporizada. Debe interpretarse como el coste de esa operación de protocolo en este firmware, no como una latencia universal de cualquier dispositivo 1-Wire.

### Por qué SPI fue el más rápido

SPI obtuvo 16.0 µs, el menor promedio. El master proporciona un reloj dedicado y el desplazamiento de datos es *full duplex*: MOSI y MISO operan de forma simultánea. No necesita bits de inicio/parada como UART, ni direccionamiento y confirmaciones por byte como I2C; el control de la transacción se reduce principalmente a SS y al reloj. Ese menor *overhead* explica de forma coherente su ventaja en esta prueba corta entre dos placas.

### Lectura de UART y sus baudrates

UART alcanzó su mejor promedio en 460800 baud, con 121.0 µs. A 115200 baud fue 637.3 µs, coherente con que cada carácter tarda más al tener menor velocidad. Sin embargo, 921600 baud produjo 187.5 µs, peor que 460800 baud. Esto no permite concluir que 921600 sea intrínsecamente más lento: es una hipótesis fundada que, a esa velocidad, el coste de software, buffers, planificación del bucle o errores de temporización pese más que el tiempo de bits. Habría que repetir la prueba con distribución de muestras, tamaños de mensaje controlados e instrumentación adicional para identificar la causa.

### Costes de I2C y 1-Wire

I2C promedió 859.3 µs. Antes del contenido útil, el master debe emitir condiciones de inicio, seleccionar la dirección del slave y procesar ACK; además, la lectura requiere una solicitud posterior. Su naturaleza half-duplex, las líneas con *pull-up* y el intercambio de control ayudan a conectar varios periféricos con pocos pines, pero añaden coste frente a SPI.

1-Wire alcanzó 1097.5 µs. El ahorro de conductores se logra usando una sola línea y una señalización estrictamente temporizada: reset, detección de presencia y *slots* para comandos y datos. Es una elección razonable para sensores compatibles y cableado simple, pero ese esquema no está orientado a intercambios rápidos entre controladores.

### Relevancia para DELTA

En DELTA, SPI o UART son candidatos para enlaces internos que necesiten respuesta rápida, por ejemplo entre un controlador y un módulo de adquisición. I2C resulta conveniente para sensores direccionables y telemetría local cuando la prioridad es ahorrar pines más que minimizar microsegundos. 1-Wire puede ser útil para sensores sencillos de baja frecuencia, pero no debería emplearse como canal de control de un sistema 2DOF: su latencia y temporización lo hacen inadecuado para cerrar un lazo de movimiento rápido.

### Limitaciones

- Cada promedio resume 1000 mensajes entre dos ESP32; no se muestran dispersión, máximos, mínimos ni pérdidas.
- El código mide en un bucle de software y la estimación RTT/2 incorpora el procesamiento de ambos extremos; no es una medición con analizador lógico del tiempo físico en el cable.
- El resultado depende del cableado, pines, resistencias *pull-up*, tamaño efectivo de los mensajes y configuración de cada bus.
- Las pruebas son cableadas y no incluyen Wi-Fi, red IP, interferencia radioeléctrica ni congestión.

## Conclusiones

La práctica comparó cuatro enlaces cableados con 1000 mensajes por protocolo entre dos ESP32. SPI fue el más rápido, con 16.0 µs, gracias a su reloj dedicado, transferencia full duplex y bajo *overhead*. UART ofreció una alternativa sencilla y rápida; su mejor punto medido fue 121.0 µs a 460800 baud, mientras que el resultado a 921600 baud recuerda que elevar el baudrate no garantiza por sí solo menor latencia del sistema completo.

I2C (859.3 µs) y 1-Wire (1097.5 µs) intercambian velocidad por ventajas prácticas: direccionamiento de periféricos y menor número de conductores, respectivamente. La selección para DELTA debe responder a la función: SPI o UART para intercambio rápido, I2C para sensores locales y 1-Wire para sensores simples no críticos. Estas cifras sirven como referencia del montaje evaluado; una decisión de control debe validarse también con variabilidad, cableado final y condiciones reales de operación.
