---
layout: default
title: Inicio
nav_order: 1
description: "Documentación oficial del proyecto DELTA: Simulador de carreras 2DOF con telemetría en tiempo real y asistencia inteligente."
permalink: /
---

<div style="text-align: center; margin: 1.5rem 0 2rem 0;">
  <span class="badge-ibero">Universidad Iberoamericana CDMX</span>
  <h1 style="border: none; margin-top: 0.8rem; margin-bottom: 0.4rem; font-size: 2.3rem; color: #1a1a1a;">
    Proyecto DELTA · Simulador 2DOF
  </h1>
  <p style="font-size: 1.15rem; color: #555; max-width: 750px; margin: 0 auto;">
    Plataforma de movimiento de 2 Grados de Libertad (<em>Pitch</em> y <em>Roll</em>) acoplada a telemetría de alta frecuencia de Assetto Corsa con arquitectura de control embebido en tiempo real.
  </p>
</div>

---

## Visión General del Sistema

El proyecto **DELTA** es un simulador de dinámica vehicular desarrollado en el **Departamento de Ingenierías de la Universidad Iberoamericana Ciudad de México (Ingeniería Mecatrónica y Sistemas Ciberfísicos)**. Combina una plataforma física articulada mediante junta cardán central con un sistema de actuación diferencial electromecánico de alta respuesta y un agente de inteligencia artificial para telemetría y entrenamiento.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.2rem; margin: 1.8rem 0;">
  <div class="latex-box" style="margin: 0;">
    <div class="latex-box-title">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>
      Hardware y Control 2DOF
    </div>
    <p style="margin: 0; font-size: 0.95rem; color: #444;">
      Actuación con motorreductores <strong>NMRV040 40:1 (200 W, 24 V)</strong>, drivers <strong>BTS7960</strong> de 43 A, microcontrolador <strong>ESP32</strong> de doble núcleo, aislamiento galvánico USB y encoders magnéticos absolutos <strong>AS5600</strong>.
    </p>
    <div style="margin-top: 1rem;">
      <a href="{{ '/01-justificacion-hardware/' | relative_url }}" class="btn-ibero" style="font-size: 0.85rem; padding: 0.35rem 0.8rem;">Ver Memoria de Hardware →</a>
    </div>
  </div>

  <div class="latex-box" style="margin: 0;">
    <div class="latex-box-title">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/></svg>
      Gabinete y Evidencia Electrónica
    </div>
    <p style="margin: 0; font-size: 0.95rem; color: #444;">
      Memoria de fabricación física, diseño CAD y CNC de PCBs, integración en acrílico cortado con láser, cableado industrial con conectores GX-16 y evidencia en video.
    </p>
    <div style="margin-top: 1rem;">
      <a href="{{ '/02-gabinete-control-electronica/' | relative_url }}" class="btn-ibero" style="font-size: 0.85rem; padding: 0.35rem 0.8rem;">Ver Gabinete y Evidencia →</a>
    </div>
  </div>

  <div class="latex-box" style="margin: 0;">
    <div class="latex-box-title">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
      Telemetría Hard Real-Time
    </div>
    <p style="margin: 0; font-size: 0.95rem; color: #444;">
      Extracción directa desde la memoria compartida de Assetto Corsa (100–333 Hz), filtrado de <em>tilt-coordination</em> para la traslación de aceleraciones lineales en inclinaciones angulares de pitch y roll.
    </p>
    <div style="margin-top: 1rem;">
      <a href="{{ '/01-justificacion-hardware/#4-aproximación-analítica-de-latencia-end-to-end-pc-rightarrow-control-rightarrow-posición-deseada' | relative_url }}" class="btn-ibero" style="font-size: 0.85rem; padding: 0.35rem 0.8rem;">Ver Análisis de Latencia →</a>
    </div>
  </div>
</div>

---

## Contenido de la Documentación

1. **[Justificación del Hardware del Simulador]({{ '/01-justificacion-hardware/' | relative_url }}):**
   - **Diagrama Esquemático General:** Circuito de alimentación, potencia, control, sensores y auxiliares.
   - **Memoria Descriptiva Electrónica:** Detalle exhaustivo de las 5 etapas del circuito (AC/DC, Potencia 24V, Lógica ESP32, Sensores AS5600/DS18B20 y Rieles Auxiliares 12V/3.3V).
   - **Memoria de Cálculo y Validación Dinámica:** Especificaciones de carga, límites operativos, cinemática de frenada crítica, momentos de inercia, torques estáticos y dinámicos en KaTeX, factor de seguridad, validación de motorreductores 200W NMRV040 y tabla comparativa contra actuadores lineales.
   - **Análisis de Latencia PC → Control → Movimiento:** Presupuesto temporal extremo a extremo de lazo cerrado para los ejes de *Pitch* y *Roll*.

2. **[Gabinete de Control y Evidencia Electrónica]({{ '/02-gabinete-control-electronica/' | relative_url }}):**
   - **Contexto del Proyecto y Comportamiento del Sistema:** Arquitectura dual-core FreeRTOS, lazo PID a 1 kHz y desacoplamiento de telemetría.
   - **Selección de Componentes:** Criterios técnicos de fuentes 24V, puentes H BTS7960, encoders AS5600, sondas térmicas DS18B20 y conectores GX-16/XT60.
   - **Etapas de Desarrollo:** Diseño CAD, manufactura CNC de PCBs, modelado 3D, corte láser CO2 de acrílico y arnés de cableado.
   - **Evidencia Visual y Registro Audiovisual:** Galería de 16 fotografías técnicas y 8 videos documentando corte láser, pruebas en banco, caracterización de motorreductores, paro de emergencia, tacómetro LED y respuesta en cabina.

3. **[Prácticas]({{ '/docs/practicas/' | relative_url }}):** Diagramas de bloques, RTT WiFi vs Bluetooth, MQTT, Firestore y protocolos de comunicación.

---

<div class="custom-footer">
  <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;">
    <div>
      <strong>Universidad Iberoamericana Ciudad de México</strong><br>
      Ingeniería Mecatrónica y Sistemas Ciberfísicos · Proyecto DELTA
    </div>
    <div>
      <a href="https://github.com/Adr1anBaz/DELTA-pages" target="_blank" rel="noopener">Documentación pública en GitHub</a>
    </div>
  </div>
</div>
