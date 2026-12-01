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

<div class="schematic-wrapper">
  <a href="{{ '/assets/img/diagrama_bloques_hardware.jpg' | relative_url }}" target="_blank" title="Clic para ampliar el diagrama de bloques">
    <img src="{{ '/assets/img/diagrama_bloques_hardware.jpg' | relative_url }}" alt="Diagrama de bloques funcional del hardware del simulador 2DOF" class="schematic-img">
  </a>
  <div class="schematic-caption">
    <strong>Figura 2:</strong> Diagrama de bloques funcional del hardware: Host PC, aislamiento, ESP32, protección, potencia, actuadores y sensores.
  </div>
</div>

## Descripción de bloques

El **Host PC** entrega las consignas de simulación al controlador. La conexión con el **ESP32** atraviesa el aislador galvánico **ADuM3160**, que separa eléctricamente a la computadora de la electrónica del simulador. El ESP32 concentra el control lógico: recibe la información, ejecuta el control de posición y genera las señales de habilitación y PWM para cada canal.

La etapa de potencia parte de dos fuentes conmutadas de **24 V / 30 A** (720 W por canal), una por actuador. El **E-Stop** corta físicamente el positivo de 24 V y también informa al ESP32 para deshabilitar las señales de control. Antes de los controladores **BTS7960**, cada canal cuenta con su propia PCB de protección de potencia con fusibles, un puente rectificador **KBPC-5010** (usado como diodo de bloqueo contra corrientes de retorno hacia la fuente) y un capacitor electrolítico **C1** (4700 µF / 50 V) contra picos de voltaje. Los BTS7960 accionan los motores de 200 W acoplados a los reductores **NMRV040**.

La realimentación de posición proviene de los sensores **AS5600**, conectados al ESP32 mediante dos buses **I2C** independientes. Las sondas **DS18B20** monitorizan la temperatura de motores y reductores a través del bus **1-Wire**. La comunicación de consignas y telemetría usa **UART**, mientras I2C y 1-Wire permiten integrar los sensores con el control central.

## Relación con el resto de prácticas

Esta arquitectura define los puntos donde se generan y recogen los datos que se emplean después en telemetría y MQTT, en la comunicación por buses y en la persistencia de mediciones y estados del simulador.

## Conclusiones

Los diagramas permiten verificar la separación entre control, potencia y seguridad, así como la ruta completa de las señales de mando y realimentación. El ESP32 enlaza la interfaz con el Host PC, los actuadores y los sensores, mientras el aislamiento, las protecciones y el E-Stop reducen el riesgo sobre la electrónica y la operación del sistema.
