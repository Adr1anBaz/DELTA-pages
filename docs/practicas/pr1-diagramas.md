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
  <a href="{{ '/assets/img/esquema_general_simulador.png' | relative_url }}" target="_blank" title="Clic para ampliar el esquema eléctrico">
    <img src="{{ '/assets/img/esquema_general_simulador.png' | relative_url }}" alt="Esquema eléctrico general del simulador 2DOF" class="schematic-img">
  </a>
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

La etapa de potencia parte de dos fuentes de **24 V**, una por actuador. El **E-Stop** corta físicamente el positivo de 24 V y también informa al ESP32 para deshabilitar las señales de control. Antes de los controladores **BTS7960**, cada canal incluye protección con fusibles, diodos Schottky, TVS y capacitores de reserva. Los BTS7960 accionan los motores de 200 W acoplados a los reductores **NMRV040**.

La realimentación de posición proviene de los sensores **AS5600**, conectados al ESP32 mediante dos buses **I2C** independientes. Las sondas **DS18B20** monitorizan la temperatura de motores y reductores a través del bus **1-Wire**. La comunicación de consignas y telemetría usa **UART**, mientras I2C y 1-Wire permiten integrar los sensores con el control central.

## Relación con el resto de prácticas

Esta arquitectura define los puntos donde se generan y recogen los datos que se emplean después en telemetría y MQTT, en la comunicación por buses y en la persistencia de mediciones y estados del simulador.

## Conclusiones

Los diagramas permiten verificar la separación entre control, potencia y seguridad, así como la ruta completa de las señales de mando y realimentación. El ESP32 enlaza la interfaz con el Host PC, los actuadores y los sensores, mientras el aislamiento, las protecciones y el E-Stop reducen el riesgo sobre la electrónica y la operación del sistema.
