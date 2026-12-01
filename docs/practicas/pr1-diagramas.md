---
title: Práctica 1 - Diagramas de bloques
parent: Prácticas
nav_order: 1
---

# Práctica 1: Diagramas de bloques del simulador 2DOF

**Integrantes:** Sebastian de Jesus Enguilo Ruiz · Jose Adrian Bazaldua Huerta  
*Universidad Iberoamericana CDMX*

## Objetivo

Elaborar el esquema eléctrico y el diagrama de bloques funcional del simulador 2DOF para identificar sus etapas de alimentación, control, potencia, sensado y seguridad.

## Resultados

El esquema eléctrico reúne las conexiones de alimentación, control y potencia del simulador; el diagrama funcional resume el recorrido de las señales entre el equipo anfitrión, el controlador y los actuadores.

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
    <strong>Figura 1:</strong> Esquema eléctrico y de conexionado del simulador 2DOF, con fuentes de 24 V, paro de emergencia, control, potencia y sensores.
  </div>
</div>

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
  <strong>Figura 2:</strong> Diagrama de bloques funcional definitivo del hardware: Host PC (Assetto Corsa F4), aislamiento ADuM3160, PCB principal con ESP32, 2× fuentes 24 V / 30 A, 2× PCBs de protección KBPC-5010 + C1, potencia BTS7960, motorreductores NMRV040, sensores AS5600/DS18B20 y cadena auxiliar 24 V → LM2596 → Relé → PCB auxiliar 12 V (2× tiras LED + 2× ventiladores).
</div>

## Descripción de bloques

El **Host PC** entrega las consignas de simulación al controlador. La conexión con el **ESP32** atraviesa el aislador galvánico **ADuM3160**, que separa eléctricamente a la computadora de la electrónica del simulador. El ESP32 concentra el control lógico: recibe la información, ejecuta el control de posición y genera las señales de habilitación y PWM para cada canal.

La etapa de potencia parte de dos fuentes conmutadas de **24 V / 30 A** (720 W por canal), una por actuador. El **E-Stop** corta físicamente el positivo de 24 V y también informa al ESP32 para deshabilitar las señales de control. Antes de los controladores **BTS7960**, cada canal cuenta con su propia PCB de protección de potencia con fusibles, un puente rectificador **KBPC-5010** (usado como diodo de bloqueo contra corrientes de retorno hacia la fuente) y un capacitor electrolítico **C1** (4700 µF / 50 V) contra picos de voltaje. Los BTS7960 accionan los motores de 200 W acoplados a los reductores **NMRV040**.

La realimentación de posición proviene de los sensores **AS5600**, conectados al ESP32 mediante dos buses **I2C** independientes. Las sondas **DS18B20** monitorizan la temperatura de motores y reductores a través del bus **1-Wire**. La comunicación de consignas y telemetría usa **UART**, mientras I2C y 1-Wire permiten integrar los sensores con el control central.

## Relación con el resto de prácticas

Esta arquitectura define los puntos donde se generan y recogen los datos que se emplean después en telemetría y MQTT, en la comunicación por buses y en la persistencia de mediciones y estados del simulador.

## Conclusiones

Los diagramas permiten verificar la separación entre control, potencia y seguridad, así como la ruta completa de las señales de mando y realimentación. El ESP32 enlaza la interfaz con el Host PC, los actuadores y los sensores, mientras el aislamiento, las protecciones y el E-Stop reducen el riesgo sobre la electrónica y la operación del sistema.
