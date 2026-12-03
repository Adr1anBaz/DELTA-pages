---
layout: default
title: Resultados, Pruebas e Hipótesis
nav_order: 6
description: "Resultados experimentales, pruebas de resistencia térmica y eléctrica, validación de hipótesis, encuesta cuantificada de usuarios (N=10) y conclusiones de la Etapa 1 del simulador DELTA 2DOF (Fórmula 4)."
permalink: /resultados-validacion/
---

# Resultados, Pruebas de Validación e Hipótesis (Etapa 1)
{: .no_toc }

<span class="badge-ibero">Universidad Iberoamericana CDMX</span>
<span class="badge-ibero" style="background:#1e293b;">Validación Experimental · Simulador DELTA 2DOF (Fórmula 4)</span>

Esta sección concentra los **resultados objetivos y cuantitativos** obtenidos durante las pruebas de operación del simulador de carreras **DELTA 2DOF (Fórmula 4)**, contrastados contra las **hipótesis de ingeniería** planteadas al inicio de la **Primera Etapa**, e integra el análisis estructurado de percepción con usuarios ($N = 10$) en sesiones con realidad virtual.

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Resumen Ejecutivo de Indicadores Experimentales

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem; margin: 1.5rem 0;">
  <div class="latex-box" style="margin: 0; border-top: 4px solid #E00034; text-align: center;">
    <div style="font-size: 0.78rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Prueba de Resistencia</div>
    <div style="font-size: 1.65rem; font-weight: 800; color: #E00034; margin: 0.25rem 0;">~2 Horas</div>
    <div style="font-size: 0.85rem; color: #475569;">Operación continua sin fatiga ni fallos</div>
  </div>
  <div class="latex-box" style="margin: 0; border-top: 4px solid #0366d6; text-align: center;">
    <div style="font-size: 0.78rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Consumo Real por Motor</div>
    <div style="font-size: 1.65rem; font-weight: 800; color: #0366d6; margin: 0.25rem 0;">5 – 8 A</div>
    <div style="font-size: 0.85rem; color: #475569;">Margen &gt;3.7× sobre fuente de 30 A</div>
  </div>
  <div class="latex-box" style="margin: 0; border-top: 4px solid #16a34a; text-align: center;">
    <div style="font-size: 0.78rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Latencia Control + UART</div>
    <div style="font-size: 1.65rem; font-weight: 800; color: #16a34a; margin: 0.25rem 0;">~7 – 11 ms</div>
    <div style="font-size: 0.85rem; color: #475569;">0% mareo en sesiones VR (umbral 20–50 ms)</div>
  </div>
  <div class="latex-box" style="margin: 0; border-top: 4px solid #6f42c1; text-align: center;">
    <div style="font-size: 0.78rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Realismo Percibido (VR)</div>
    <div style="font-size: 1.65rem; font-weight: 800; color: #6f42c1; margin: 0.25rem 0;">80% (8/10)</div>
    <div style="font-size: 0.85rem; color: #475569;">70% muy cómodos · 0% cinetosis</div>
  </div>
</div>

---

## 2. Matriz de Validación de Hipótesis de Ingeniería

Para evaluar de manera objetiva la **Etapa 1** del simulador **DELTA 2DOF**, se definieron seis hipótesis técnicas verificables mediante pruebas instrumentadas en laboratorio y ensayos con pilotos:

| ID | Hipótesis Planteada | Criterio Objetivo de Validación | Resultado Experimental Observado | Dictamen |
|:---:|:---|:---|:---|:---:|
| **H1** | La transmisión de telemetría por **UART** + control PID a **1 kHz** mantiene la latencia por debajo del umbral de mareo en VR (**20–50 ms**). | Latencia electrónica-control $< 15\,\text{ms}$ y ausencia de cinetosis en uso prolongado con visores VR. | Latencia acumulada en cadena UART/PID de **~7–11 ms**; respuesta fluida sin desfase perceptible y **0 casos de mareo (0/10)** incluso en sesiones continuas de hasta **2 horas**. | **VALIDADA** |
| **H2** | La selección de motorreductores **NMRV040 (200 W)** y la junta universal soportan pilotos de **80–85 kg** más el chasis móvil (**30–35 kg**) sin sobrecarga eléctrica ni daño mecánico. | Operación estable con masa total móvil de **110–120 kg**, corriente $< 15\,\text{A}$/motor y junta universal sin deformación. | Pilotos de **80–85 kg** + plataforma de **30–35 kg** operaron con normalidad; picos de corriente medidos de solo **5–8 A por motor** y **cero daño estructural** en la junta universal 2DOF. | **VALIDADA** |
| **H3** | El gabinete de control con ventilación forzada (12 V) y las fuentes **24 V / 30 A** sostienen sesiones extensas sin sobrecalentamiento. | Operación continua $\ge 1.5\,\text{h}$ sin disparos térmicos en DS18B20 ni sobretemperatura en drivers/fuentes. | Prueba continua de **~2 horas** sin fatiga del sistema: sondas **DS18B20** en rango estándar; inspección manual en **BTS7960** y **fuentes 24 V / 30 A** confirmó temperatura tibia habitual. | **VALIDADA** |
| **H4** | La longitud seleccionada de **manivela** y **barra roscada M10** proporciona reacción rápida y fidelidad dinámica en frenadas y curvas de **Fórmula 4**. | Respuesta ágil sin holguras mecánicas y sensación física coherente con la telemetría de frenado/giro. | Excelente tiempo de respuesta y reacción inmediata al frenado; los participantes confirmaron que los movimientos corresponden a los de conducción real. | **VALIDADA** |
| **H5** | La experiencia integral (movimiento 2DOF + visores VR) resulta realista y cómoda para usuarios de distinto perfil. | $\ge 75\%$ de percepción de realismo y $\ge 70\%$ de comodidad operativa en pruebas con $N = 10$ usuarios. | **80% (8/10)** calificó la experiencia con VR como muy realista y **70% (7/10)** se sintió muy cómodo; **30% (3/10)** percibió la intensidad como brusca/exagerada. | **VALIDADA** *(Ajuste de perfiles en Etapa 2)* |
| **H6** | Un solo microcontrolador **ESP32** (dividido en dos núcleos) puede ejecutar simultáneamente la conexión **WiFi con la aplicación móvil**, lectura de sensores no críticos y el control **PID de los dos motores** sin degradación. | Operación simultánea fluida de app móvil WiFi + sensores auxiliares + lazo PID 1 kHz libre de interrupciones o micro-tirones. | Al activar WiFi junto con todas las E/S en un solo ESP32 aparecieron comportamientos tipo **"tics"** en los motores. Probados por separado funcionan correctamente, pero se concluye la necesidad de **dos ESP32 dedicados** (uno para WiFi/app móvil/sensores no críticos y otro exclusivo para control PID de los 2 motores y 2 encoders AS5600). | **NO VALIDADA** *(Requiere 2× ESP32 en Etapa 2)* |

---

## 3. Resultados Objetivos de Desempeño Electromecánico, Térmico y de Latencia

### 3.1. Telemetría por UART, Latencia End-to-End y Cinetosis Vestibular

La arquitectura de comunicación entre la estación de simulación (*Assetto Corsa*) y el microcontrolador **ESP32** vía **UART con aislamiento galvánico ADuM3160**, acoplada al lazo cerrado **PID en el Core 1 @ 1000 Hz (1 ms)** y modulación **PWM a 20 kHz**, produjo una transferencia de telemetría rápida y determinista:

| Etapa del Lazo Cerrado | Mecanismo Implementado | Tiempo / Latencia Caracterizada | Estado |
|:---|:---|---:|:---:|
| Extracción de telemetría PC ($\Delta t_1$) | Lectura de memoria compartida *Assetto Corsa* | 3.0 – 5.0 ms | Óptimo |
| Cálculo cinemático y filtro *tilt* ($\Delta t_2$) | Mapeo *Pitch/Roll* a consignas angulares | 0.5 – 1.0 ms | Óptimo |
| Transmisión serial aislada ($\Delta t_3$) | **UART** a alta velocidad vía **ADuM3160** | 0.8 – 1.5 ms | Óptimo |
| Lazo de control embebido ($\Delta t_4$) | **ESP32 Core 1** · PID a 1 kHz + I2C 400 kHz | 1.0 ms | Determinista |
| Conmutación y respuesta eléctrica ($\Delta t_5 + \Delta t_6$) | Drivers **BTS7960** (20 kHz) + inductancia motor | 1.55 – 2.55 ms | Óptimo |
| **Latencia Electrónica-Control Acumulada** | **PC → UART → ESP32 → Motor** | **~6.85 – 11.05 ms** | **Muy por debajo de 20–50 ms** |

> **Impacto directo en Realidad Virtual:** Al mantenerse el retardo de actuación electrónica muy por debajo del umbral visuo-vestibular humano (**20–50 ms**), el sistema **no generó ningún episodio de mareo (cinetosis)** durante las pruebas con visores VR, incluyendo sesiones continuas de hasta **2 horas** de conducción.

---

### 3.2. Prueba de Resistencia Continua (~2 Horas) y Estabilidad Térmica

El simulador fue sometido a una jornada de prueba continua de **aproximadamente 2 horas ininterrumpidas** bajo ciclos repetitivos de frenado, aceleración y cambios de dirección:

- **Estabilidad operativa:** El sistema completó las 2 horas sin mostrar fatiga, pérdidas de paso, reinicios del microcontrolador ni degradación en la respuesta del lazo PID.
- **Sensores térmicos DS18B20 (motores):** Las lecturas digitales se mantuvieron estables dentro de la banda operativa estándar, sin alcanzar umbrales de advertencia ni disparo de protección térmica.
- **Inspección térmica directa en gabinete (drivers y fuentes):** La revisión manual sobre los disipadores de los puentes H **BTS7960** y las carcasas de las fuentes conmutadas **24 V / 30 A** confirmó únicamente una temperatura **tibia habitual** de operación prolongada, validando la eficacia de la ventilación forzada de 12 V (2 ventiladores alimentados desde la PCB auxiliar).

---

### 3.3. Capacidad de Carga, Distribución Estructural y Consumo de Corriente

Los ensayos con carga real permitieron validar tanto el dimensionamiento mecánico como el margen eléctrico de las etapas de potencia:

| Parámetro Evaluado | Valor Medido / Validado | Capacidad Nominal del Sistema | Margen / Conclusión Técnica |
|:---|:---|:---|:---|
| Masa del piloto probada | **80 – 85 kg** | Diseñado para $\sim 80\,\text{kg}$ | Cumple al 100% con el criterio de diseño |
| Masa de la plataforma móvil | **30 – 35 kg** | Chasis aluminio + asiento + periféricos | Masa total móvil validada: **110 – 120 kg** |
| Soporte de carga estática | **Junta universal 2DOF** | Cardán central de acero | Absorbe la mayor parte del peso estático; **sin daños, desgaste ni holgura** tras las pruebas |
| Corriente real por motor | **5 – 8 A pico** | Fuentes: **30 A c/u** · Drivers: **43 A pico** | Opera al **17%–27%** de la fuente (**factor de seguridad > 3.75×**) |
| Geometría cinemática | **Manivela + barra roscada M10** | Rótulas M10 + transmisión NMRV040 | Tiempos de respuesta rápidos y reacción realista al frenado |

> **Validación de la selección de actuadores:** El hecho de que los motores demanden picos de solo **5 a 8 A** moviendo un conjunto piloto+chasis de **110–120 kg** demuestra que el **balanceo de masas sobre la junta universal 2DOF** y la **relación 40:1 de los reductores NMRV040** fueron dimensionados correctamente: los motores solo vencen el momento de inercia y el desbalanceo dinámico sin trabajar forzados ni sobrecalentarse. Traducido a consumo de red AC, la plataforma 2DOF demanda apenas **~0.38 kW** (**~0.80 kW** incluyendo PC VR, volante MOZA y Meta Quest 3), equivalente a **~$3.60 MXN por hora de práctica** en tarifa comercial CFE PDBT (ver desglose mensual completo en [Costos y Corrida Financiera]({{ '/costos-cotizacion/#7-consumo-eléctrico-y-costo-operativo-mensual-con-cfe-méxico' | relative_url }})).

### Visualización Comparativa de Márgenes de Ingeniería (Pruebas de Simulación)

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.2rem; margin: 1.2rem 0 1.8rem 0;">

  <div class="latex-box" style="margin: 0; background: #ffffff;">
    <div style="font-weight: 700; font-size: 0.95rem; color: #1a1a1a; margin-bottom: 0.9rem;">Margen Eléctrico por Motor (Amperes)</div>
    <div style="margin-bottom: 0.75rem;">
      <div style="display: flex; justify-content: space-between; font-size: 0.82rem; margin-bottom: 3px;">
        <span><strong>Pico real medido (piloto 80–85 kg)</strong></span>
        <span style="font-weight: 700; color: #16a34a;">5 – 8 A</span>
      </div>
      <div style="background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden;">
        <div style="width: 18.6%; background: #16a34a; height: 100%; border-radius: 6px;"></div>
      </div>
    </div>
    <div style="margin-bottom: 0.75rem;">
      <div style="display: flex; justify-content: space-between; font-size: 0.82rem; margin-bottom: 3px;">
        <span>Capacidad nominal Fuente 24 V</span>
        <span style="font-weight: 700; color: #0366d6;">30 A (3.75× margen)</span>
      </div>
      <div style="background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden;">
        <div style="width: 69.8%; background: #0366d6; height: 100%; border-radius: 6px;"></div>
      </div>
    </div>
    <div>
      <div style="display: flex; justify-content: space-between; font-size: 0.82rem; margin-bottom: 3px;">
        <span>Capacidad pico Driver BTS7960</span>
        <span style="font-weight: 700; color: #64748b;">43 A (5.38× margen)</span>
      </div>
      <div style="background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden;">
        <div style="width: 100%; background: #64748b; height: 100%; border-radius: 6px;"></div>
      </div>
    </div>
  </div>

  <div class="latex-box" style="margin: 0; background: #ffffff;">
    <div style="font-weight: 700; font-size: 0.95rem; color: #1a1a1a; margin-bottom: 0.9rem;">Margen de Latencia Anti-Mareo en VR (ms)</div>
    <div style="margin-bottom: 0.75rem;">
      <div style="display: flex; justify-content: space-between; font-size: 0.82rem; margin-bottom: 3px;">
        <span><strong>DELTA 2DOF (PC → UART → PID 1 kHz)</strong></span>
        <span style="font-weight: 700; color: #16a34a;">~7 – 11 ms (0% mareo)</span>
      </div>
      <div style="background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden;">
        <div style="width: 22%; background: #16a34a; height: 100%; border-radius: 6px;"></div>
      </div>
    </div>
    <div style="margin-bottom: 0.75rem;">
      <div style="display: flex; justify-content: space-between; font-size: 0.82rem; margin-bottom: 3px;">
        <span>Inicio umbral perceptual visuo-vestibular</span>
        <span style="font-weight: 700; color: #d97706;">20 ms</span>
      </div>
      <div style="background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden;">
        <div style="width: 40%; background: #f59e0b; height: 100%; border-radius: 6px;"></div>
      </div>
    </div>
    <div>
      <div style="display: flex; justify-content: space-between; font-size: 0.82rem; margin-bottom: 3px;">
        <span>Umbral crítico de cinetosis (mareo VR)</span>
        <span style="font-weight: 700; color: #E00034;">50 ms</span>
      </div>
      <div style="background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden;">
        <div style="width: 100%; background: #E00034; height: 100%; border-radius: 6px;"></div>
      </div>
    </div>
  </div>

</div>

---

### 3.4. Hallazgo Crítico en Etapa 1: Concurrencia WiFi (App Móvil ApexMotion 2DOF) vs. Control en un Solo ESP32

El proyecto DELTA se complementa con una aplicación móvil desarrollada en un repositorio independiente —**[ApexMotion 2DOF App](https://github.com/SebasEng/apexmotion-2dof-app)** (*React Native / Expo SDK 58 + Supabase + MQTT*)—, diseñada específicamente para habilitar el **modelo de negocio de locales comerciales (20 unidades)** mediante:
- **Agenda y reservas por cabina** (login con Google OAuth + PKCE, selección de cabina, fecha, hora y duración).
- **Check-in y desbloqueo por código QR** (escaneo del QR físico de la cabina para emitir credenciales temporales MQTT solo durante la sesión vigente).
- **Mesa de control («Garage») en tiempo real:** gemelo digital 3D del monoplaza sincronizado con la telemetría, selector de modo **Fórmula 4 (F4)**, control de tiras LED WS2815, monitoreo MQTT y botón de paro remoto de seguridad.

Al realizar la integración simultánea de esta aplicación vía **WiFi** con el control completo del simulador sobre un **único microcontrolador ESP32**, se presentó el **único problema operativo relevante** de la Etapa 1 (Hipótesis **H6 — No Validada**):

- **Comportamiento observado:** A pesar de tener los procesos divididos en los dos núcleos del ESP32, al sumar la pila WiFi con la gran cantidad de entradas y salidas activas (2 encoders I2C, 2 motores PWM, 2 sensores de temperatura, paro de emergencia, relé, LEDs y UART), el sistema comenzó a presentar pequeñas anomalías de sincronización manifestadas como **"tics" o micro-tirones** en los motores.
- **Validación de la partición Dual-Core:** Es importante destacar que **cada subsistema probado por separado funcionó correctamente**, y que **la división en dos núcleos sí fue efectiva** para separar sensores y tareas no críticas en tiempo real (como las sondas de temperatura DS18B20 y monitoreo auxiliar) en el Core 0, manteniendo un excelente tiempo de respuesta del lazo **PID** para los dos motores en el Core 1.
- **Solución aplicada para cierre de Etapa 1:** Se optó por **deshabilitar temporalmente el módulo WiFi** en el ESP32 principal, dejándolo dedicado al enlace cableado UART, control PID y sensado local. Con esta medida los *"tics"* desaparecieron por completo y se logró la operación continua estable de **~2 horas**.
- **Decisión de arquitectura para la Etapa 2 (Sistema con Doble ESP32):** Para habilitar de forma simultánea y sin interferencias la aplicación móvil WiFi junto con el control de movimiento de alta frecuencia, la siguiente versión contemplará **dos microcontroladores ESP32 independientes**:
  1. **ESP32 #1 (Telemetría, Cálculos y Conectividad WiFi):** Encargado de la conexión WiFi con la aplicación móvil, puente MQTT, cálculos de telemetría y periféricos auxiliares no críticos (temperatura, iluminación).
  2. **ESP32 #2 (Control Crítico en Tiempo Real):** Dedicado **exclusivamente** al lazo cerrado **PID de los dos motores** y a la lectura continua de los **dos encoders magnéticos AS5600**, eliminando por completo cualquier contención por interrupciones de red.

<div class="schematic-wrapper" style="margin: 1.4rem 0;">
  <video controls playsinline preload="metadata" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_hallazgo_wifi_app_movil_tics.mp4' | relative_url }}#t=0.5" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_hallazgo_wifi_app_movil_tics.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Evidencia en Video (Hipótesis H6 — No Validada):</strong> Registro del comportamiento tipo <em>"tics"</em> y anomalías de sincronización al operar simultáneamente la conexión WiFi / aplicación móvil y el control de movimiento sobre un único ESP32, motivo por el cual se define la arquitectura de doble ESP32 para la Etapa 2.
  </div>
</div>

---

## 4. Evaluación Experimental con Usuarios ($N = 10$): Cuantificación de Percepción

Para complementar los datos instrumentados con la experiencia real del piloto (*Human-in-the-Loop*), se realizaron pruebas controladas con una muestra de **$N = 10$ participantes** utilizando el simulador con visores VR. Las observaciones cualitativas se estructuraron en tres métricas objetivas:

| Métrica Evaluada ($N = 10$ participantes) | Respuesta Favorable | Oportunidad de Mejora | Interpretación Ingenieril |
|:---|---:|---:|:---|
| **Comodidad / Intensidad de movimiento** | **7 / 10 (70%)**<br/>Muy cómodos | **3 / 10 (30%)**<br/>Sensación brusca o exagerada | El hardware tiene sobrada aceleración; conviene agregar perfiles de suavizado por software (*Suave / Estándar F4 / Agresivo*). |
| **Realismo e inmersión con visores VR** | **8 / 10 (80%)**<br/>Muy realista | **2 / 10 (20%)**<br/>Dificultad inicial para abstraerse | Alta coherencia entre movimiento físico y visual; el 20% refleja la curva normal de adaptación inicial al VR. |
| **Tolerancia vestibular (ausencia de mareo)** | **10 / 10 (100%)**<br/>Sin mareo | **0 / 10 (0%)**<br/>Casos de cinetosis | Valida la baja latencia UART + PID 1 kHz y la correcta dirección de las fuerzas *Pitch/Roll*. |

<h4 style="text-align: center; margin: 1.5rem 0 0.25rem 0; color: #1a1a1a;">Comodidad e Intensidad de Movimiento (N = 10)</h4>

```mermaid
pie showData
    "Muy cómodos (70%)" : 7
    "Sensación brusca / exagerada (30%)" : 3
```

<h4 style="text-align: center; margin: 1.5rem 0 0.25rem 0; color: #1a1a1a;">Realismo Percibido con Visores VR (N = 10)</h4>

```mermaid
pie showData
    "Muy realista (80%)" : 8
    "Adaptación inicial requerida (20%)" : 2
```

### Análisis Técnico de la Retroalimentación Subjetiva
- **¿Por qué el 30% percibió el movimiento como brusco?** Los motorreductores NMRV040 acoplados a la longitud actual de manivela entregan aceleraciones angulares muy rápidas. Aunque esto favorece la sensación de frenada agresiva típica de un monoplaza **Fórmula 4**, para usuarios sin experiencia previa en simuladores de movimiento puede sentirse exagerado. **Esta observación es positiva desde el punto de vista de hardware**, ya que es trivial limitar suavemente la ganancia y la rampa de aceleración por software, mientras que corregir falta de potencia requeriría rediseñar la mecánica.
- **Coherencia direccional de fuerzas:** Los participantes confirmaron que la dirección y el comportamiento de los movimientos (cabeceo hacia adelante al frenar, inclinación lateral en curva) coinciden con lo que se experimenta en un vehículo real.

---

## 5. Conclusiones de la Primera Etapa y Hoja de Ruta (Etapa 2)

<div class="latex-box accent-box">
  <div class="latex-box-title">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
    Conclusiones Consolidadas de la Etapa 1
  </div>
  <ol style="margin: 0.5rem 0 0 0; padding-left: 1.25rem; line-height: 1.6;">
    <li><strong>Plataforma Electromecánica Sobradamente Validada:</strong> La arquitectura de 2 motorreductores NMRV040 (200 W), fuentes conmutadas 24 V / 30 A, PCBs de protección KBPC-5010/C1 y junta universal 2DOF soportó jornadas continuas de <strong>~2 horas</strong> con pilotos de <strong>80–85 kg</strong> operando apenas a <strong>5–8 A por motor</strong> y temperaturas tibias estables.</li>
    <li><strong>Baja Latencia y Cero Cinetosis en VR:</strong> La telemetría por UART aislada y el lazo PID a 1 kHz mantuvieron la respuesta electrónica en <strong>~7–11 ms</strong>, logrando <strong>0% de mareo</strong> en todas las pruebas con realidad virtual y <strong>80% de aprobación en realismo</strong>.</li>
    <li><strong>Cinemática y Rigidez Confirmadas:</strong> La longitud de manivela, las barras roscadas M10 y la junta universal demostraron respuesta ágil en frenado y resistencia mecánica sin daños ni holguras.</li>
    <li><strong>Mejoras Prioritarias para la Etapa 2:</strong> (a) Migrar a una <strong>arquitectura de doble ESP32</strong> (un ESP32 dedicado a WiFi/App móvil/telemetría y un segundo ESP32 exclusivo para el lazo PID de los 2 motores y lectura de los 2 encoders AS5600) para eliminar los "tics" al usar la app móvil; (b) incorporar <strong>perfiles seleccionables de intensidad y filtrado <em>washout</em></strong> (<em>Confort / F4 Estándar / Competición</em>) atendiendo al 30% de usuarios que percibió movimientos bruscos; y (c) avanzar hacia periféricos Direct Drive (MOZA Racing).</li>
  </ol>
</div>
