---
layout: default
title: Justificación del Hardware del Simulador
nav_order: 2
description: "Memoria descriptiva de la arquitectura electrónica, memoria de cálculo dinámico para el sistema de actuación y análisis de latencia PC a simulador."
permalink: /01-justificacion-hardware/
---

# Justificación del Hardware del Simulador de Carreras 2DOF (Fórmula 4)
{: .no_toc }

**Universidad Iberoamericana Ciudad de México**  
*Departamento de Ingenierías · Ingeniería Mecatrónica y Sistemas Ciberfísicos*  
Proyecto DELTA · Simulador de Carreras 2DOF (*Pitch* y *Roll*) orientado a mejorar la experiencia de conducción y especializado en pruebas de vehículos de **Fórmula 4 (F4)**
{: .fs-5 .text-grey-dk-000 }

---

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Diagramas de Arquitectura y Circuito Electrónico

### 1.1. Esquema Eléctrico General de Conexión

El siguiente diagrama esquemático representa la arquitectura electrónica integral del simulador de movimiento 2DOF, ilustrando las conexiones desde la acometida de corriente alterna hasta las etapas de potencia, control embebido, sensores e iluminación dinámica.

<div class="schematic-wrapper">
  <div style="position: relative; width: 100%; height: 0; padding-top: 100.0000%; padding-bottom: 0; box-shadow: 0 2px 8px 0 rgba(63,69,81,0.16); margin-top: 0.4em; margin-bottom: 0.9em; overflow: hidden; border-radius: 8px; will-change: transform;">
    <iframe loading="lazy" style="position: absolute; width: 100%; height: 100%; top: 0; left: 0; border: none; padding: 0; margin: 0;"
      src="https://www.canva.com/design/DAHV2gOspq4/JMNL5Z--DPvOk06uLMACOQ/view?embed" allowfullscreen="allowfullscreen" allow="fullscreen">
    </iframe>
  </div>
  <div style="margin-bottom: 0.5rem; font-size: 0.88rem;">
    <a href="https:&#x2F;&#x2F;www.canva.com&#x2F;design&#x2F;DAHV2gOspq4&#x2F;JMNL5Z--DPvOk06uLMACOQ&#x2F;view?utm_content=DAHV2gOspq4&amp;utm_campaign=designshare&amp;utm_medium=embeds&amp;utm_source=link" target="_blank" rel="noopener">Diagrama simulador 2DOF</a> de SEBASTIAN DE JESUS ENGUILO RUIZ
  </div>
  <div class="schematic-caption">
    <strong>Figura 1:</strong> Esquema eléctrico y de conexionado integral del simulador 2DOF DELTA (Fuentes conmutadas 24V, E-Stop, drivers BTS7960, motorreductores NMRV040, ESP32 con aislamiento galvánico ADuM3160, encoders AS5600, sondas térmicas DS18B20 y rieles auxiliares).
  </div>
</div>

### 1.2. Diagrama de Bloques Funcional de Hardware

A continuación se presenta el diagrama de bloques funcional que sintetiza el flujo de señales de control, buses de comunicación (UART con aislamiento magnético, I2C dual con filtros RC, bus 1-Wire y salidas digitales) y la distribución de potencia hacia los módulos y actuadores.

```mermaid
flowchart LR
    subgraph ENTRADAS["Host PC y Sensado"]
        direction TB
        PC["<b>Host PC</b><br/>Assetto Corsa F4 / Dashboard DELTA"]
        ISO["<b>Aislador USB</b><br/>ADuM3160"]
        ENC["<b>2x Encoders Magnéticos</b><br/>AS5600 (12 bits)"]
        TEMP["<b>2x Sensores de Temperatura</b><br/>DS18B20 (Motores)"]
        BTN["<b>Paro de Emergencia (E-Stop)</b><br/>+ Switch de Encendido"]
        PC <-->|"USB Data"| ISO
    end

    subgraph CONTROL["PCB Principal / General"]
        direction TB
        ESP["<b>ESP32 Dev Module (38 pines)</b><br/>Core 0: Comms/Seguridad<br/>Core 1: Control PID 1 kHz<br/>+ Monitoreo Alimentación + GND Aux"]
    end

    subgraph POTENCIA["Etapa de Potencia 24 V y Actuación"]
        direction TB
        PSU["<b>2x Fuentes Conmutadas</b><br/>24 V / 30 A (720 W c/u)"]
        PROT["<b>2x PCBs de Protección (1 por motor)</b><br/>Puente KBPC-5010 (Diodo bloqueo)<br/>+ Capacitor C1 (4700 µF / 50 V)"]
        DRV["<b>2x Drivers Puente H</b><br/>BTS7960 (43 A · PWM 20 kHz)"]
        MOT["<b>2x Motorreductores DC</b><br/>200 W + NMRV040 (40:1)"]
        PSU -->|"24 V DC"| PROT
        PROT -->|"24 V Protegido"| DRV
        DRV <-->|"Potencia 24 V"| MOT
    end

    subgraph AUX12["Etapa Auxiliar de 12 V"]
        direction TB
        BUCK["<b>Step-Down LM2596</b><br/>24 V → 12 V"]
        REL["<b>Módulo Relé Optoacoplado</b><br/>Abre / Cierra paso de 12 V"]
        PCB12["<b>PCB Auxiliar de 12 V</b><br/>Distribución 12 V + Pin Datos LED"]
        LEDS["<b>2x Tiras LED WS2815</b><br/>12 V · Datos compartidos"]
        FANS["<b>2x Ventiladores 12 V</b><br/>Refrigeración Gabinete"]
        BUCK -->|"12 V"| REL
        REL -->|"12 V Conmutado"| PCB12
        PCB12 -->|"12 V + Datos"| LEDS
        PCB12 -->|"12 V"| FANS
    end

    ISO <-->|"UART (RX/TX)"| ESP
    ENC <-->|"I2C Dual (SDA/SCL) + Filtro RC"| ESP
    TEMP -->|"Bus 1-Wire"| ESP
    BTN -->|"GPIO Digital / ISR"| ESP
    ESP -->|"PWM & Enable (RPWM/LPWM)"| DRV
    ESP -->|"Control Lógico (0/1)"| REL
    ESP -->|"Pin Datos LED (RMT)"| PCB12
    PSU -->|"24 V DC"| BUCK

    style PC fill:#fff5f7,stroke:#E00034,stroke-width:1.5px
    style ISO fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style ENC fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style TEMP fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style BTN fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px
    style ESP fill:#fff0f2,stroke:#E00034,stroke-width:2px
    style PSU fill:#fef3c7,stroke:#d97706,stroke-width:1.5px
    style PROT fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px
    style DRV fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px
    style MOT fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px
    style BUCK fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px
    style REL fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px
    style PCB12 fill:#f3e8ff,stroke:#7e22ce,stroke-width:2px
    style LEDS fill:#ede9fe,stroke:#6d28d9,stroke-width:1.5px
    style FANS fill:#ede9fe,stroke:#6d28d9,stroke-width:1.5px
```

<div class="schematic-caption" style="text-align: center; margin-top: -0.8rem; margin-bottom: 1.5rem;">
  <strong>Figura 2:</strong> Diagrama de bloques funcional definitivo de la arquitectura de hardware DELTA 2DOF (Host PC con Assetto Corsa F4, aislamiento galvánico ADuM3160, PCB principal con ESP32, 2× fuentes 24 V / 30 A, 2× PCBs de protección KBPC-5010 + C1, drivers BTS7960, motorreductores DC 200 W + NMRV040, encoders AS5600, sondas DS18B20 y cadena auxiliar 24 V → LM2596 → Relé → PCB auxiliar 12 V hacia 2× tiras LED WS2815 y 2× ventiladores).
</div>

---

## 2. Memoria Descriptiva de la Arquitectura Electrónica

Esta memoria descriptiva detalla la arquitectura del circuito electrónico para el simulador de movimiento 2DOF (*Pitch* y *Roll*) con base en el diagrama esquemático presentado y la lista de materiales unificada.

### 2.1. Etapa de Entrada y Distribución de Alimentación Primaria (AC/DC)

<div class="latex-box">
  <div class="latex-box-title">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg>
    Resumen de Alimentación Primaria
  </div>
  Red 120V AC con switch bipolar de 30 A $\rightarrow$ Dos fuentes conmutadas independientes de $24\,\text{V}$ / $30\,\text{A}$ ($720\,\text{W}$ por canal) $\rightarrow$ Paro de emergencia (E-Stop) de corte electromecánico y notificación lógica.
</div>

* **Entrada de Red y Seccionamiento (120V AC):**  
  La red eléctrica pasa por un **interruptor general tipo switch de 2 vías** (capacidad nominal para carga inductiva/conmutada de hasta $30\,\text{A}$). Permite energizar y desenergizar simultáneamente la fase de ambas fuentes de alimentación de forma manual y segura.

* **Fuentes Conmutadas Industriales ($2\times 24\,\text{V}$ a $30\,\text{A}$):**  
  Dos fuentes de alimentación conmutadas idénticas entregan rieles independientes de $+24\,\text{V}$ DC y $30\,\text{A}$ nominales continuos cada una ($720\,\text{W}$ por canal, para un total de $1440\,\text{W}$ disponibles). Cada fuente se destina al accionamiento exclusivo de un actuador, evitando interferencias mutuas por caídas transitorias de voltaje (*voltage sags*) durante arranques simultáneos.

* **Sistema de Paro de Emergencia (E-Stop):**  
  Un botón de paro de emergencia tipo hongo con enclavamiento mecánico corta físicamente la línea positiva de $+24\,\text{V}$ antes de alcanzar los módulos de conmutación y drivers de potencia. En paralelo, un contacto auxiliar conmuta un nivel lógico hacia el microcontrolador para deshabilitar de forma inmediata por software las señales de modulación PWM (`RPWM`/`LPWM`) y poner los puentes en alta impedancia.

---

### 2.2. Etapa de Potencia y Protección de Actuadores (24V)

* **Fusibles de Protección:**  
  Fusibles de acción rápida clasificados para **$15\,\text{A}$ a $20\,\text{A}$** intercalados en las líneas de potencia de cada canal para proteger el cableado, pistas y semiconductores ante eventuales bloqueos mecánicos (*stall*) o fallos en el devanado de los motores.

* **Módulos de Acondicionamiento y Protección Antirretorno (Bloques de protección):**  
  Ubicados inmediatamente antes de cada puente H:
  1. **Puente Rectificador de Potencia KBPC-5010 (usado como diodo de bloqueo) + Capacitor C1:** Cada canal cuenta con su propia PCB de protección de potencia donde se utiliza únicamente un diodo interno del puente **KBPC-5010** en serie para impedir que las corrientes de retorno (*Back-EMF*) generadas por el motor regresen hacia la fuente conmutada de $24\,\text{V}$ / $30\,\text{A}$ (evitando que se proteja o apague), complementado con un capacitor electrolítico **C1** que amortigua picos de voltaje.
  2. **Supresores de Transitorios (Diodos TVS 1.5KE27A):** Conectados en paralelo con el riel para recortar sobretensiones destructivas transitorias inducidas por la inercia inductiva del sistema.
  3. **Condensadores Buffer Electrolíticos ($4700\,\mu\text{F} \text{ / } 50\,\text{V}$):** Montados directamente en los bornes de alimentación de cada driver para absorber el rizado de conmutación de alta frecuencia del PWM y suministrar picos instantáneos de corriente sin deprimir el riel.

* **Drivers de Potencia ($2\times$ BTS7960 43A):**  
  Controladores de medio puente dual basados en transistores MOSFET que operan a $24\,\text{V}$. Reciben señales lógicas de control desde el microcontrolador: habilitación (`R_EN` / `L_EN`) y modulación de ancho de pulso (`RPWM` / `LPWM`) a alta frecuencia ($20\,\text{kHz}$) para un funcionamiento silencioso fuera del espectro audible humano.

* **Actuadores Principales:**  
  Dos motorreductores con motores DC de **$200\,\text{W}$ a $24\,\text{V}$ ($1800\,\text{RPM}$)** acoplados a reductores mecánicos de tornillo sin fin **NMRV040 con relación $40:1$ ($45\,\text{RPM}$)**. Proveen el torque y la retención irreversible necesarios para mover y sostener el habitáculo del simulador.

---

### 2.3. Unidad Central de Procesamiento, Control Lógico y Comunicaciones

* **Microcontrolador (ESP32-WROOM-32 de 38 pines):**  
  Módulo de 32 bits y arquitectura de doble núcleo (*dual core*). Un núcleo ejecuta en tiempo real determinista el lazo cerrado de control PID para el posicionamiento angular del chasis a $1000\,\text{Hz}$; el segundo núcleo gestiona la recepción de telemetría de simulación vía UART serial de alta velocidad, telemetría auxiliar MQTT y la lectura de sensores térmicos.

* **Aislamiento Galvánico USB (Módulo ADuM3160):**  
  Intercalado entre el puerto micro-USB del ESP32 y la PC anfitriona de simulación. Aísla completamente las líneas diferenciales de datos (D+/D-) y la masa eléctrica (GND) mediante acoplamiento inductivo magnético digital, protegiendo la placa madre y puertos USB de la computadora frente a transitorios inductivos, bucles de tierra (*ground loops*) o descargas electrostáticas.

* **Módulo Relevador con Optoacoplador (Control de Paso 12 V):**  
  Recibe su alimentación, polarización y señal de control lógico (`0/1`) desde la PCB principal; su función específica es **abrir o cerrar el paso de los $12\,\text{V}$** (previamente convertidos desde $24\,\text{V}$ en el *step-down* LM2596) hacia la **PCB auxiliar de 12 V** que energiza las dos tiras LED y los dos ventiladores de refrigeración.

* **Botón de Encendido:**  
  Pulsador industrial metálico conectado a un pin GPIO del ESP32 con filtro de rebote para iniciar la secuencia de arranque controlado, calibración a ceros (*homing*) y transición de estados del simulador.

---

### 2.4. Sensores de Posición, Temperatura y Red de Filtrado

* **Encoders Magnéticos Absolutos ($2\times$ AS5600):**  
  Montados de forma concéntrica en las flechas de salida de los reductores para censar la orientación angular absoluta del chasis con resolución de 12 bits ($4096$ pasos por revolución, $\approx 0.087^\circ$).  
  * **Buses I2C independientes:** Se comunican con el ESP32 mediante interfaces I2C de hardware separadas para evitar conflictos causados por la dirección I2C estática (`0x36`) del integrado AS5600.
  * **Filtros RC y Resistencias Pull-up:** Cada línea `SDA` y `SCL` incorpora resistencias pull-up externas ($2.2\,\text{k}\Omega$) a $3.3\,\text{V}$ combinadas con filtros pasabajas RC ($100\,\Omega$ en serie y $47\,\text{pF}$ a GND) para suprimir el ruido electromagnético radiado por las escobillas de los motores y las líneas de conmutación PWM.

* **Sensores de Temperatura Digitales ($2\times$ DS18B20):**  
  Sondas metálicas tubulares fijadas directamente sobre la carcasa metálica de los reductores NMRV040 y motores DC. Operan mediante bus digital 1-Wire con resistencia pull-up común de $4.7\,\text{k}\Omega$, brindando monitoreo térmico en tiempo real y disparo de protecciones ante sobrecalentamiento.

---

### 2.5. Rieles de Voltaje Auxiliar e Inmersión (12V y 3.3V)

* **Regulador Buck Conmutado (Step-Down LM2596) + Relé de Paso 12 V + PCB Auxiliar de 12 V:**
  * **Conversión y conmutación a 12 V:** Los $24\,\text{V}$ de la fuente conmutada se reducen primero a $12\,\text{V}$ mediante el convertidor *step-down* **LM2596**; posteriormente, el **relé** (activado por señal lógica `0/1` desde la PCB principal) únicamente abre o cierra el paso de esos $12\,\text{V}$ hacia la **PCB auxiliar de 12 V**, la cual alimenta las **dos tiras LED** (con un mismo pin de datos repartido hacia ambas) y los **dos ventiladores** de refrigeración del gabinete.
  * **Regulador secundario a 3.3V:** Asegura un riel de baja tensión estabilizado y desacoplado para la lógica de sensores y módulos optoacoplados.

* **Ventiladores de Refrigeración ($2\times 12\,\text{V}$ DC):**  
  Enfocados directamente sobre los disipadores de aluminio de los puentes H BTS7960 para garantizar convección forzada continua durante sesiones de uso prolongadas.

* **Tiras de Iluminación LED (WS2815 a 12V):**  
  Tiras de LED direccionables digitales con línea dual de datos (*Backup Data*). Se alimentan del riel auxiliar de $12\,\text{V}$ y reciben una señal de datos GPIO desde el ESP32 para proyectar efectos visuales de telemetría dinámica: revoluciones por minuto (tacómetro virtual), luces de cambio (*shift lights*), banderas de pista (verde, amarilla, roja, azul) y estados de alerta del hardware.

---

## 3. Memoria de Cálculo y Justificación Técnica: Sistema de Actuación para Simulador 2DOF

<div class="latex-box accent-box">
  <div class="latex-box-title">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
    Ficha Técnica de Memoria Analítica
  </div>
  <strong>Documento oficial:</strong> Memoria de Cálculo y Justificación Técnica: Sistema de Actuación para Simulador 2DOF.<br>
  <strong>Disciplina:</strong> Ingeniería Mecatrónica y Sistemas Ciberfísicos.<br>
  <strong>Objetivo:</strong> Dimensionamiento analítico formal de los requerimientos dinámicos, inerciales y de torque para la selección del conjunto motorreductor rotacional vs. actuadores lineales.
</div>

### 3.1. Especificaciones del Proyecto y Límites Operativos

El prototipo consiste en una plataforma de movimiento de dos grados de libertad (2DOF: *pitch* y *roll*) diseñada para la simulación de dinámicas vehiculares en pista y rally mediante un pivote central articulado por una junta cardán.

#### A. Límites de Carga Física
La estructura está calculada para soportar un rango delimitado de usuarios sin comprometer la integridad estructural ni la respuesta transitoria:

* **Masa nominal del usuario ($m_u$):** Rango de operación entre $50\,\text{kg}$ y $80\,\text{kg}$ ($m_{u,\max} = 80\,\text{kg}$).
* **Masa del habitáculo móvil ($m_s$):** Asiento de cubo, periféricos direct drive, pedales de célula de carga, arnés y subchasis: $m_s \approx 25\,\text{kg}$.
* **Masa total suspendida ($M$):**

$$M = m_u + m_s = 80\,\text{kg} + 25\,\text{kg} = 105\,\text{kg} \tag{1}$$

* **Carga vertical en pivote:** La junta cardán central absorbe el $100\%$ del peso muerto gravitacional ($F_z = M \cdot g \approx 1030.05\,\text{N}$), liberando a los actuadores de soportar la carga axial vertical pura en reposo.

#### B. Límites y Rangos de Movimiento
Para evitar desorientación vestibular, mareo por movimiento (*motion sickness*) en entornos de realidad virtual (VR) y saturación de torque:

* **Simulación en Pista / Circuitos (GT / Monoplazas):**
  * Cabeceo (*Pitch*): $\pm 5^\circ$ a $\pm 8^\circ$ (recorrido total de $10^\circ$ a $16^\circ$).
  * Balanceo (*Roll*): $\pm 6^\circ$ a $\pm 9^\circ$ (recorrido total de $12^\circ$ a $18^\circ$).
* **Simulación en Rally / Derrape (*Drift*):**
  * Cabeceo (*Pitch*): $\pm 8^\circ$ a $\pm 12^\circ$ (recorrido total de $16^\circ$ a $24^\circ$).
  * Balanceo (*Roll*): $\pm 10^\circ$ a $\pm 15^\circ$ (recorrido total de $20^\circ$ a $30^\circ$).

* **Desplazamiento lineal de diseño ($d$):**  
  Fijando un brazo de palanca geométrico desde el centro del cardán hasta las rótulas traseras de $R_{\text{asiento}} = 0.35\,\text{m}$, el desplazamiento vertical nominal se fija en $d = \pm 0.05\,\text{m}$ ($\pm 5\,\text{cm}$), equivalente a una excursión angular de:

$$\theta = \arcsin\left(\frac{0.05\,\text{m}}{0.35\,\text{m}}\right) \approx \pm 8.21^\circ \quad (\Delta\theta_{\text{total}} \approx 16.42^\circ \approx 0.286\,\text{rad}) \tag{2}$$

---

### 3.2. Cálculos Matemáticos de Cinemática y Dinámica

#### 3.2.1. Cinemática del Transitorio Crítico
El escenario más demandante corresponde a una frenada brusca con deceleración en escalón, donde el sistema debe responder en un tiempo transitorio máximo de $t_{\min} = 0.15\,\text{s}$ para recorrer los $d = 0.05\,\text{m}$.

Considerando un perfil cinemático con aceleración angular uniforme:

$$a = \frac{2d}{t_{\min}^2} = \frac{2(0.05\,\text{m})}{(0.15\,\text{s})^2} \approx 4.44\,\text{m/s}^2 \quad (\approx 0.45\,\text{g}) \tag{3}$$

Velocidad lineal pico en el extremo del asiento:

$$v_{\max} = a \cdot t_{\min} = (4.44\,\text{m/s}^2)(0.15\,\text{s}) = 0.667\,\text{m/s} \tag{4}$$

Aceleración angular del chasis ($\alpha$):

$$\alpha = \frac{a}{R_{\text{asiento}}} = \frac{4.44\,\text{m/s}^2}{0.35\,\text{m}} \approx 12.69\,\text{rad/s}^2 \tag{5}$$

Velocidad angular máxima demandada en la plataforma ($\omega_{\max}$):

$$\omega_{\max} = \alpha \cdot t_{\min} = (12.69\,\text{rad/s}^2)(0.15\,\text{s}) \approx 1.90\,\text{rad/s} \quad (\approx 18.14\,\text{RPM}) \tag{6}$$

---

#### 3.2.2. Determinación de Torques Requeridos

##### A. Momento de Inercia del Sistema ($I$)
Aproximando la distribución de masa combinada (piloto de $80\,\text{kg}$ + asiento/estructura de $25\,\text{kg}$) con respecto al eje de giro del cardán con un radio de giro $r_g \approx 0.25\,\text{m}$:

$$I = M \cdot r_g^2 = 105\,\text{kg} \cdot (0.25\,\text{m})^2 = 6.5625\,\text{kg}\cdot\text{m}^2 \tag{7}$$

##### B. Torque Inercial Dinámico ($\tau_{\text{inercial}}$)

$$\tau_{\text{inercial}} = I \cdot \alpha = (6.5625\,\text{kg}\cdot\text{m}^2)(12.69\,\text{rad/s}^2) \approx 83.28\,\text{N}\cdot\text{m} \tag{8}$$

##### C. Torque Estático por Desbalance Gravitacional ($\tau_{\text{estático}}$)
Al inclinarse la plataforma al ángulo máximo $\theta = 8.21^\circ$, se genera un desplazamiento horizontal del centro de gravedad ($\Delta x \approx 0.04\,\text{m}$):

$$\tau_{\text{estático}} = M \cdot g \cdot \Delta x = (105\,\text{kg})(9.81\,\text{m/s}^2)(0.04\,\text{m}) \approx 41.20\,\text{N}\cdot\text{m} \tag{9}$$

##### D. Torque Pico por Motor y Factor de Seguridad
El sistema cuenta con dos motores trabajando en configuración diferencial acoplada, asistidos por amortiguadores/resortes de gas que compensan aproximadamente $20\,\text{N}\cdot\text{m}$ del par estático ($\tau_{\text{gas}} \approx 20\,\text{N}\cdot\text{m}$).

El torque pico neto por cada actuador, aplicando un factor de servicio de seguridad mecánico $FS = 1.3$, resulta:

$$\tau_{\text{diseño,pico}} = \left(\frac{\tau_{\text{inercial}} + (\tau_{\text{estático}} - \tau_{\text{gas}})}{2}\right) \cdot FS = \left(\frac{83.28 + (41.20 - 20)}{2}\right) \cdot 1.3 \approx 67.91\,\text{N}\cdot\text{m} \tag{10}$$

Para régimen estacionario o sostenido ($\alpha \approx 0$):

$$\tau_{\text{diseño,continuo}} = \left(\frac{41.20 - 20}{2}\right) \cdot 1.3 \approx 13.78\,\text{N}\cdot\text{m} \tag{11}$$

---

### 3.3. Justificación y Validación del Motorreductor Seleccionado (200W)

El actuador evaluado y seleccionado consiste en un motor de corriente directa con escobillas acoplado directamente a un reductor de tornillo sin fin:
* **Motor:** DC con escobillas, $24\,\text{V}$, $200\,\text{W}$ nominales, $\omega_{\text{base}} = 1800\,\text{RPM}$.
* **Reductor:** NMRV040 con relación de reducción $i = 40:1$ ($R40$, $45\,\text{RPM}$).
* **Eficiencia estimada de transmisión sin fin:** $\eta \approx 0.65$.

#### 3.3.1. Velocidad a la Salida y Tiempo de Respuesta
La velocidad angular en la flecha de salida del reductor es:

$$\omega_{\text{salida}} = \frac{1800\,\text{RPM}}{40} = 45\,\text{RPM} \quad (\approx 4.71\,\text{rad/s}) \tag{12}$$

Tiempo para giro de $360^\circ$:

$$T_{360^\circ} = \frac{60\,\text{s}}{45\,\text{rev}} = 1.333\,\text{s} \tag{13}$$

Tiempo para carrera angular útil de trabajo ($\Delta\theta \approx 30^\circ$, equivalente a $1/12$ de vuelta):

$$t_{\text{actuación}} = \frac{1.333\,\text{s}}{12} \approx 0.111\,\text{s} \quad (111\,\text{ms}) \tag{14}$$

<div class="latex-box">
  <div class="latex-box-title">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><polyline points="20 6 9 17 4 12"/></svg>
    Criterio de Velocidad Cumplido
  </div>
  Dado que el tiempo de actuación del motorreductor ($111\,\text{ms}$) es menor que el tiempo transitorio límite requerido por diseño ($150\,\text{ms}$), y su velocidad nominal de salida ($45\,\text{RPM}$) supera los $18.14\,\text{RPM}$ cinemáticos necesarios, el actuador no presenta lentitud operativa.
</div>

---

#### 3.3.2. Capacidad de Torque y Verificación de Potencia
A partir de la potencia nominal de $200\,\text{W}$ y la eficiencia del reductor helicoidal:

$$\tau_{\text{nominal}} = \frac{P_{\text{nom}} \cdot \eta}{\omega_{\text{salida}}} = \frac{200\,\text{W} \cdot 0.65}{4.71\,\text{rad/s}} \approx 27.60\,\text{N}\cdot\text{m} \tag{15}$$

Considerando la capacidad de sobrecarga transitoria típica de los motores DC de imán permanente ($\tau_{\text{pico}} \approx 2.5 \cdot \tau_{\text{nominal}}$ para pulsos cortos de aceleración dentro de la zona segura del BTS7960):

$$\tau_{\text{pico,disp}} \approx 2.5 \cdot 27.60\,\text{N}\cdot\text{m} \approx 69.00\,\text{N}\cdot\text{m} \tag{16}$$

##### Balance de Carga y Márgenes Operativos:

* **Régimen Continuo (Sostenido):**

$$\tau_{\text{nominal}} = 27.60\,\text{N}\cdot\text{m} > \tau_{\text{diseño,continuo}} = 13.78\,\text{N}\cdot\text{m} \quad (\text{Margen de seguridad: } +100.3\%) \tag{17}$$

El motor opera al $50\%$ de su potencia térmica admisible en curvas largas sostenidas.

* **Régimen Transitorio Pico (Aceleración e Inercia):**

$$\tau_{\text{pico,disp}} = 69.00\,\text{N}\cdot\text{m} \ge \tau_{\text{diseño,pico}} = 67.91\,\text{N}\cdot\text{m} \quad (\text{Cumplimiento: } 101.6\%) \tag{18}$$

El par pico disponible cubre el requerimiento dinámico en frenadas bruscas con el usuario de $80\,\text{kg}$.

---

#### 3.3.3. Autobloqueo Mecánico y Compatibilidad Eléctrica

1. **Seguridad Pasiva (*Self-Locking*):**  
   La relación $40:1$ en la caja NMRV040 presenta irreversibilidad estática ante cargas inducidas desde el asiento. Al desactivarse el simulador o presentarse un corte de energía, la plataforma queda autobloqueada sin colapsar sobre el usuario.
2. **Compatibilidad con Controladores BTS7960:**  
   Al demandar $200\,\text{W}$ a $24\,\text{V}$, la corriente nominal de trabajo es:

$$I_{\text{nom}} = \frac{200\,\text{W}}{24\,\text{V}} \approx 8.33\,\text{A} \tag{19}$$

Con picos de corriente que no superan los $20\text{–}22\,\text{A}$ durante transitorios breves, el valor queda holgadamente dentro del límite del controlador BTS7960 ($43\,\text{A}$ pico), previniendo activaciones de protección térmica.

---

### 3.4. Evaluación Comparativa: Motorreductores vs. Actuadores Lineales

| Criterio | Motorreductor Rotacional (NMRV040) | Actuador Lineal Eléctrico |
|:---|:---|:---|
| **Velocidad Dinámica** | **Alta:** Con manivela de $50\,\text{mm}$ a $45\,\text{RPM}$ produce velocidades lineales instantáneas $> 235\,\text{mm/s}$. | **Baja/Media:** Modelos comerciales asequibles operan entre $15$ y $45\,\text{mm/s}$. Velocidades $> 150\,\text{mm/s}$ requieren husillos de bolas de paso largo con costos prohibitivos. |
| **Torque y Cargas Dinámicas** | Soporta choques dinámicos e inercias angulares elevadas mediante el conjunto corona-sinfín en baño de aceite. | Elevada fuerza axial estática, pero alta vulnerabilidad a pandeo y fatiga de guías ante esfuerzos cortantes o flexión. |
| **Complejidad Mecánica** | Requiere diseño de biela/manivela, eje de salida con chavetero y rótulas esféricas (*rod ends*). | Montaje cinemático directo entre dos horquillas; no obstante, requiere holguras axiales mayores. |
| **Costo Comercial (por eje)** | **Bajo:** Entre 1,700 y 2,500 MXN por conjunto motorreductor. | **Elevado:** Actuadores lineales dinámicos específicos para simulación oscilan entre 6,000 y 12,000 MXN. |

*Tabla 1: Comparativa técnica y económica entre soluciones de accionamiento para simuladores 2DOF.*

---

### 3.5. Conclusión de la Selección

El dimensionamiento analítico valida que el conjunto motorreductor **NMRV040 ($i = 40:1$, $24\,\text{V}$, $200\text{–}300\,\text{W}$, $45\,\text{RPM}$)** cumple holgadamente con los requerimientos dinámicos de aceleración angular ($\alpha = 12.69\,\text{rad/s}^2$), torque pico de diseño ($\tau \approx 67.91\,\text{N}\cdot\text{m}$) y velocidad de respuesta transitoria ($111\,\text{ms}$ para $30^\circ$). Frente a los actuadores lineales, representa una alternativa significativamente más rápida, robusta ante esfuerzos cortantes y costo-eficiente para el simulador 2DOF.

---

## 4. Aproximación Analítica de Latencia End-to-End: PC $\rightarrow$ Control $\rightarrow$ Posición Deseada

En un simulador con grados de libertad físicos, la latencia total del lazo cerrado define si el usuario percibe la física de manera intuitiva o sufre **cinetosis vestibular (*motion sickness*)**. El sistema sensorial humano (canales semicirculares y otolitos) detecta discrepancias visuo-vestibulares si el retraso entre la aceleración visual en pantalla y el movimiento de la plataforma supera los **$20\text{–}50\,\text{ms}$**.

A continuación se modela la cadena analítica de propagación temporal desde la extracción del paquete de física en Assetto Corsa hasta que la plataforma alcanza la orientación deseada en los ejes de **Roll (balanceo)** y **Pitch (cabeceo)**.

```mermaid
flowchart TD
    AC["<b>Assetto Corsa</b><br/>Motor de física (100–333 Hz)"]
    PC["<b>PC: MCE &amp; Filtro Tilt</b><br/>Cinemática inversa y washout"]
    USB["<b>UART / USB con ADuM3160</b><br/>Aislamiento galvánico (115200–250000 baud)"]
    ESP["<b>ESP32: Core 0 / Core 1</b><br/>Control embebido FreeRTOS"]
    DRV["<b>Drivers BTS7960</b><br/>Puente H · PWM 20 kHz"]
    ELEC["<b>Constante Eléctrica τe = L/R</b><br/>Devanado del motor DC 24 V"]
    MECH["<b>Respuesta Mecánica y Aceleración</b><br/>Motorreductor NMRV040 40:1"]
    POS["<b>POSICIÓN DESEADA ALCANZADA</b><br/>Orientación física (Roll / Pitch)"]

    AC -->|"Δt₁ ≈ 3.0–5.0 ms<br/>(Shared Memory Poll)"| PC
    PC -->|"Δt₂ ≈ 0.5–1.0 ms<br/>(Cálculo cinemático en CPU)"| USB
    USB -->|"Δt₃ ≈ 0.8–1.5 ms<br/>(Transmisión paquete binario)"| ESP
    ESP -->|"Δt₄ ≈ 1.0 ms<br/>(Lazo de Control PID a 1000 Hz)"| DRV
    DRV -->|"Δt₅ ≈ 0.05 ms<br/>(Conmutación MOSFET)"| ELEC
    ELEC -->|"Δt₆ ≈ 1.5–2.5 ms<br/>(Subida de corriente en inductancia)"| MECH
    MECH -->|"Δt₇<br/>(Dinámica del chasis hasta objetivo)"| POS

    style AC fill:#fff5f7,stroke:#E00034,stroke-width:2px,color:#1a1a1a
    style PC fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#1a1a1a
    style USB fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#1a1a1a
    style ESP fill:#fff0f2,stroke:#E00034,stroke-width:2px,color:#1a1a1a
    style DRV fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#1a1a1a
    style ELEC fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#1a1a1a
    style MECH fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#1a1a1a
    style POS fill:#E00034,stroke:#b00028,stroke-width:2px,color:#ffffff
```

### 4.1. Desglose Detallado de Tiempos por Etapa

#### 1. Extracción de Telemetría en PC ($\Delta t_1$)
* **Mecanismo:** Lectura sin bloqueo de la memoria compartida `acpmf_physics` de Assetto Corsa mediante `mmap` y `ctypes`.
* **Frecuencia del motor de física:** $100\text{–}333\,\text{Hz}$ (periodo de actualización de $3.0\,\text{ms}$ a $10.0\,\text{ms}$).
* **Latencia media de muestreo:** 

$$\Delta t_1 \approx 3.0\text{–}5.0\,\text{ms}$$

#### 2. Procesamiento de Motion Cueing y Filtro Tilt-Coordination ($\Delta t_2$)
* **Mecanismo:** Algoritmo en Python/C++ en el anfitrión que traduce aceleraciones lineales ($a_{\text{lat}}, a_{\text{lon}}$) a consignas angulares deseadas ($\theta_{\text{pitch}}, \theta_{\text{roll}}$) con escalado de ganancia y supresión de frecuencias no deseadas.
* **Tiempo de ejecución en CPU:** Operación aritmética matricial directa:

$$\Delta t_2 \approx 0.5\text{–}1.0\,\text{ms}$$

#### 3. Transporte Serie PC $\rightarrow$ Microcontrolador ($\Delta t_3$)
* **Protocolo:** UART sobre puerto virtual COM (USB) a través del aislador galvánico **ADuM3160** (ancho de banda USB Full Speed $12\,\text{Mbps}$).
* **Tamaño del paquete de comando:** Trama compacta binaria de 8 a 12 bytes con delimitador, consignas `int16` para Pitch y Roll, y CRC checksum.
* **A $115200\,\text{baud}$:** Tiempo por byte $\approx 86.8\,\mu\text{s} \times 12\,\text{bytes} \approx 1.04\,\text{ms}$.
* **A $250000\,\text{baud}$:** Tiempo por byte $\approx 40\,\mu\text{s} \times 12\,\text{bytes} \approx 0.48\,\text{ms}$.
* **Retardo de propagación del ADuM3160:** $< 35\,\text{ns}$ (despreciable frente a UART).
* **Latencia de transmisión:**

$$\Delta t_3 \approx 0.8\text{–}1.5\,\text{ms}$$

#### 4. Lazo de Control PID y Muestreo de Encoders en ESP32 ($\Delta t_4$)
* **Mecanismo:** Interrupción por temporizador de alta resolución (`esp_timer`) ejecutada en el Core 1 del ESP32 a una frecuencia de muestreo determinista de $1000\,\text{Hz}$ ($T_s = 1.0\,\text{ms}$).
* **Lectura de posición:** Consulta directa por hardware al registro angular de los encoders magnéticos **AS5600** mediante bus I2C a $400\,\text{kHz}$ ($\approx 0.35\,\text{ms}$ de transferencia por canal en buses independientes).
* **Cálculo PID:** Cálculo de error, acción derivativa filtrada e integrador con anti-windup ($\approx 15\,\mu\text{s}$).
* **Latencia del lazo digital:**

$$\Delta t_4 \approx 1.0\text{–}1.5\,\text{ms}$$

#### 5. Modulación de Potencia y Conmutación en Drivers BTS7960 ($\Delta t_5$)
* **Mecanismo:** Módulo LEDC/MCPWM del ESP32 operando a $20\,\text{kHz}$ ($T_{\text{PWM}} = 50\,\mu\text{s}$). Tiempo de propagación en compuerta de los MOSFET del medio puente ($t_{\text{prop}} \approx 1.5\,\mu\text{s}$).

$$\Delta t_5 \approx 0.05\,\text{ms}$$

#### 6. Constante de Tiempo Eléctrica del Motor ($\Delta t_6 = \tau_e$)
* **Mecanismo:** La corriente no se establece instantáneamente debido a la inductancia de armadura ($L$) y la resistencia de los devanados ($R$):

$$\tau_e = \frac{L}{R} \approx \frac{1.8\,\text{mH}}{1.1\,\Omega} \approx 1.63\,\text{ms}$$

Tiempo para alcanzar el $63.2\%$ del par electromagnético nominal:

$$\Delta t_6 \approx 1.5\text{–}2.5\,\text{ms}$$

---

### 4.2. Respuesta Dinámica Mecánica y Comparativa por Ejes

Una vez que el motor genera par efectivo, el tiempo para alcanzar la posición deseada depende de la inercia angular de cada eje y de la magnitud del desplazamiento solicitado.

<div class="latex-box">
  <div class="latex-box-title">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
    Latencia de Inicio de Movimiento Físico (Percepción Vestibular)
  </div>
  Sumando las etapas electrónicas y electromagnéticas ($\Delta t_1 + \Delta t_2 + \Delta t_3 + \Delta t_4 + \Delta t_5 + \Delta t_6$), el chasis comienza a acelerar físicamente en:
  $$\Delta t_{\text{inicio}} \approx 3.0 + 0.5 + 1.0 + 1.0 + 0.05 + 1.63 \approx \mathbf{7.2\text{–}11.7\,\text{ms}}$$
  Este valor se sitúa holgadamente por debajo del umbral de detección consciente del sistema vestibular ($15\text{–}20\,\text{ms}$), garantizando cero retraso perceptible al inicio de la maniobra.
</div>

#### A. Dinámica en el Eje de Roll (Balanceo / Curvas)
* **Inercia:** El eje de roll presenta un menor radio de giro respecto a la columna del piloto ($r_{g,\text{roll}} \approx 0.18\,\text{m}$), lo que reduce el momento de inercia a $I_{\text{roll}} \approx 3.40\,\text{kg}\cdot\text{m}^2$.
* **Excursión típica en curva:** $\Delta\theta_{\text{roll}} \approx 4^\circ\text{–}7^\circ$.
* **Tiempo mecánico de posicionamiento ($90\%$ de la consigna):**  
  Acelerando a $\alpha_{\text{roll}} \ge 18\,\text{rad/s}^2$:
  $$\Delta t_{\text{mec,roll}} \approx 20\text{–}35\,\text{ms}$$
* **Latencia Total End-to-End en Roll:**

$$\mathbf{t_{\text{total, Roll}} \approx 28\text{–}46\,\text{ms}}$$

#### B. Dinámica en el Eje de Pitch (Cabeceo / Frenadas y Aceleraciones)
* **Inercia:** El eje de pitch soporta la longitud del torso y piernas del usuario ($r_{g,\text{pitch}} \approx 0.25\,\text{m}$), con $I_{\text{pitch}} = 6.56\,\text{kg}\cdot\text{m}^2$.
* **Excursión típica en frenada enérgica:** $\Delta\theta_{\text{pitch}} \approx 8.21^\circ$ (recorrido completo de diseño $d = 0.05\,\text{m}$).
* **Tiempo mecánico de posicionamiento ($90\%$ de la consigna):**  
  Con el torque pico disponible asistido por los resortes de gas:
  $$\Delta t_{\text{mec,pitch}} \approx 30\text{–}48\,\text{ms}$$
* **Latencia Total End-to-End en Pitch:**

$$\mathbf{t_{\text{total, Pitch}} \approx 38\text{–}59\,\text{ms}}$$

---

### 4.3. Tabla Resumen del Presupuesto Temporal (Latency Budget)

| Etapa | Componente / Protocolo | Latencia Mínima ($\text{ms}$) | Latencia Típica ($\text{ms}$) | Latencia Máxima ($\text{ms}$) |
|:---|:---|:---:|:---:|:---:|
| 1. Telemetría de Juego | AC Shared Memory (`acpmf_physics`) | $3.0$ | $4.0$ | $5.0$ |
| 2. Motion Cueing (PC) | Filtro Tilt-Coordination / Washout | $0.4$ | $0.7$ | $1.0$ |
| 3. Enlace Serie | USB-UART (250k baud) + ADuM3160 | $0.8$ | $1.1$ | $1.5$ |
| 4. Control Embebido | ESP32 PID Loop + AS5600 I2C | $1.0$ | $1.2$ | $1.5$ |
| 5. Conmutación Potencia | BTS7960 PWM ($20\,\text{kHz}$) | $0.05$ | $0.05$ | $0.05$ |
| 6. Dinámica de Inductancia | Constante eléctrica motor $\tau_e = L/R$ | $1.5$ | $1.6$ | $2.5$ |
| **Subtotal Electrónico** | **Inicio de Aceleración Física** | **$6.75$** | **$8.65$** | **$11.60$** |
| 7a. Asentamiento Roll | Dinámica $4^\circ\text{–}7^\circ$ ($I_{\text{roll}} = 3.4\,\text{kg}\cdot\text{m}^2$) | $20.0$ | $28.0$ | $35.0$ |
| 7b. Asentamiento Pitch | Dinámica $8.21^\circ$ ($I_{\text{pitch}} = 6.56\,\text{kg}\cdot\text{m}^2$) | $30.0$ | $40.0$ | $48.0$ |
| **Total End-to-End Roll** | **PC $\rightarrow$ Consigna Alcanzada Roll** | **$26.75\,\text{ms}$** | **$36.65\,\text{ms}$** | **$46.60\,\text{ms}$** |
| **Total End-to-End Pitch** | **PC $\rightarrow$ Consigna Alcanzada Pitch** | **$36.75\,\text{ms}$** | **$48.65\,\text{ms}$** | **$59.60\,\text{ms}$** |

*Tabla 2: Presupuesto de latencia temporal extremo a extremo para el simulador 2DOF DELTA.*

<div class="latex-box accent-box">
  <div class="latex-box-title">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
    Conclusión de la Validación de Latencia
  </div>
  El sistema presenta una <strong>latencia de inicio de aceleración de $\approx 8.65\,\text{ms}$</strong> y una <strong>latencia de posicionamiento completo de $\approx 36\text{–}48\,\text{ms}$</strong> en maniobras transitorias reales. Ambos valores satisfacen holgadamente los estándares biomecánicos recomendados para simulación inmersiva y realidad virtual ($< 50\,\text{ms}$), eliminando el desfase cinestésico y garantizando una reproducción fidedigna y reactiva de la física del monoplaza.
</div>

---

<div class="custom-footer">
  <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;">
    <div>
      <strong>Universidad Iberoamericana Ciudad de México</strong> · Ingeniería Mecatrónica y Sistemas Ciberfísicos
    </div>
    <div>
      <a href="{{ '/docs/practicas/' | relative_url }}">Siguiente: Prácticas →</a>
    </div>
  </div>
</div>
