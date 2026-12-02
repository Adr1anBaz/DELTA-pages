---
layout: default
title: Inicio
nav_order: 1
description: "Documentación oficial del proyecto DELTA: Simulador de carreras 2DOF con telemetría en tiempo real, gabinete de control electrónico y evidencia de manufactura."
permalink: /
---

<div style="text-align: center; margin: 1.5rem 0 1.2rem 0;">
  <span class="badge-ibero">Universidad Iberoamericana CDMX</span>
  <h1 style="border: none; margin-top: 0.8rem; margin-bottom: 0.4rem; font-size: 2.3rem; color: #1a1a1a;">
    Proyecto DELTA · Simulador de Carreras 2DOF (Fórmula 4)
  </h1>
  <p style="font-size: 1.15rem; color: #555; max-width: 820px; margin: 0 auto;">
    Simulador de carreras de <strong>2 Grados de Libertad (<em>Pitch</em> y <em>Roll</em>)</strong> diseñado para <strong>mejorar la experiencia de conducción y el entrenamiento de pilotos</strong>, especializado en <strong>pruebas de vehículos de categoría Fórmula 4 (F4)</strong> mediante telemetría de alta frecuencia en Assetto Corsa, control embebido en tiempo real y gabinete electrónico industrializado.
  </p>
</div>

<!-- ========================================== -->
<!-- VIDEO PRINCIPAL DE DEMOSTRACIÓN            -->
<!-- ========================================== -->
<div class="schematic-wrapper" style="margin: 1.4rem 0 1.8rem 0; border-top: 3px solid #E00034;">
  <div style="font-weight: 700; font-size: 1.08rem; color: #1a1a1a; margin-bottom: 0.75rem; display: flex; align-items: center; justify-content: center; gap: 8px;">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><polygon points="5 3 19 12 5 21 5 3"/></svg>
    Demostración Principal en Operación: Simulador de Carreras DELTA 2DOF (Fórmula 4)
  </div>
  <video controls playsinline preload="metadata" style="width: 100%; max-height: 520px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_demostracion_principal_delta_2dof_f4.mp4' | relative_url }}#t=0.5" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_demostracion_principal_delta_2dof_f4.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video Principal:</strong> Demostración en vivo del simulador de carreras <strong>DELTA 2DOF</strong> operando en pruebas de conducción para <strong>Fórmula 4 (F4)</strong>, integrando movimiento de cabeceo (<em>Pitch</em>) y balanceo (<em>Roll</em>) en tiempo real, realidad virtual y gabinete de control electrónico.
  </div>
</div>

<!-- ========================================== -->
<!-- INTEGRANTES Y ROLES DEL PROYECTO           -->
<!-- ========================================== -->
<div class="latex-box" style="margin: 1.5rem 0 2rem 0; border-left: 5px solid #E00034; background: #fafafa;">
  <div class="latex-box-title" style="font-size: 1.15rem; font-weight: 700; color: #1a1a1a; display: flex; align-items: center; gap: 8px;">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
    Equipo de Desarrollo y Roles de Ingeniería
  </div>
  <p style="font-size: 0.92rem; color: #555; margin: 0.4rem 0 1rem 0;">
    Distribución de responsabilidades y especialidades técnicas para el diseño, manufactura, control y software del simulador DELTA 2DOF:
  </p>
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem;">
    
    <!-- SEBASTIAN -->
    <div style="background: #ffffff; border: 1px solid #e1e4e8; border-radius: 6px; padding: 1rem; border-top: 3px solid #E00034;">
      <div style="display: flex; align-items: center; gap: 0.75rem; margin-bottom: 0.65rem;">
        <img src="{{ '/assets/img/equipo/sebasfoto.png' | relative_url }}" alt="Sebastian de Jesus Enguilo Ruiz" style="width: 56px; height: 56px; object-fit: cover; object-position: center top; border-radius: 8px; border: 2px solid #E00034; flex-shrink: 0;">
        <div style="min-width: 0;">
          <div style="font-weight: 700; font-size: 1rem; color: #1a1a1a; line-height: 1.25;">Sebastian de Jesus Enguilo Ruiz</div>
          <div style="display: inline-block; background: #fff0f2; color: #E00034; font-size: 0.76rem; font-weight: 600; padding: 2px 8px; border-radius: 12px; margin-top: 4px; border: 1px solid #ffd1d8;">
            Líder de Electrónica, Control y Cinemática 2DOF
          </div>
        </div>
      </div>
      <ul style="margin: 0; padding-left: 1.2rem; font-size: 0.88rem; color: #444; line-height: 1.45;">
        <li>Diseño de arquitectura y selección de componentes electrónicos.</li>
        <li>Dimensionamiento de motores NMRV040 y componentes mecánicos base 2DOF.</li>
        <li>Diseño CAD/CNC, manufactura e integración del gabinete de control con sensado (AS5600 y DS18B20).</li>
        <li>Desarrollo e implementación de la ley de control PID en lazo cerrado @ 1 kHz en FreeRTOS ESP32.</li>
      </ul>
    </div>

    <!-- ELIAS SANTIAGO -->
    <div style="background: #ffffff; border: 1px solid #e1e4e8; border-radius: 6px; padding: 1rem; border-top: 3px solid #2ea44f;">
      <div style="display: flex; align-items: center; gap: 0.75rem; margin-bottom: 0.65rem;">
        <img src="{{ '/assets/img/equipo/foto_elias.jpg' | relative_url }}" alt="Elías Santiago Jiménez Hernández" style="width: 56px; height: 56px; object-fit: cover; object-position: center top; border-radius: 8px; border: 2px solid #2ea44f; flex-shrink: 0;">
        <div style="min-width: 0;">
          <div style="font-weight: 700; font-size: 1rem; color: #1a1a1a; line-height: 1.25;">Elías Santiago Jiménez Hernández</div>
          <div style="display: inline-block; background: #f0fff4; color: #22863a; font-size: 0.76rem; font-weight: 600; padding: 2px 8px; border-radius: 12px; margin-top: 4px; border: 1px solid #c3e6cb;">
            Líder de Manufactura Mecánica y Estructura
          </div>
        </div>
      </div>
      <ul style="margin: 0; padding-left: 1.2rem; font-size: 0.88rem; color: #444; line-height: 1.45;">
        <li>Manufactura, ensamble y ajuste de la estructura del chasis móvil.</li>
        <li>Montaje ergonómico y fijación de asiento de carreras y plataforma del piloto.</li>
        <li>Fabricación y maquinado de piezas mecánicas estructurales, base y anclajes.</li>
      </ul>
    </div>

    <!-- JOSE ADRIAN -->
    <div style="background: #ffffff; border: 1px solid #e1e4e8; border-radius: 6px; padding: 1rem; border-top: 3px solid #0366d6;">
      <div style="display: flex; align-items: center; gap: 0.75rem; margin-bottom: 0.65rem;">
        <img src="{{ '/assets/img/equipo/foto_adrian.jpg' | relative_url }}" alt="Jose Adrian Bazaldua Huerta" style="width: 56px; height: 56px; object-fit: cover; object-position: center top; border-radius: 8px; border: 2px solid #0366d6; flex-shrink: 0;">
        <div style="min-width: 0;">
          <div style="font-weight: 700; font-size: 1rem; color: #1a1a1a; line-height: 1.25;">Jose Adrian Bazaldua Huerta</div>
          <div style="display: inline-block; background: #f1f8ff; color: #0366d6; font-size: 0.76rem; font-weight: 600; padding: 2px 8px; border-radius: 12px; margin-top: 4px; border: 1px solid #c8e1ff;">
            Líder de Manufactura, Prototipado 3D y Transmisión
          </div>
        </div>
      </div>
      <ul style="margin: 0; padding-left: 1.2rem; font-size: 0.88rem; color: #444; line-height: 1.45;">
        <li>Manufactura y ensamble estructural de perfiles y soporte del simulador.</li>
        <li>Prototipado rápido de piezas mecánicas mediante modelado CAD 3D e impresión 3D (FDM).</li>
        <li>Diseño y preparación de piezas para corte láser de acero CNC (placas de refuerzo, manivelas y soportes).</li>
        <li>Desarrollo y ensamble de brazos de manivela y barras de sujeción (push-rods).</li>
        <li>Montaje, pruebas mecánicas de articulaciones rótula y rigidez estructural.</li>
      </ul>
    </div>

    <!-- FERNANDO -->
    <div style="background: #ffffff; border: 1px solid #e1e4e8; border-radius: 6px; padding: 1rem; border-top: 3px solid #6f42c1;">
      <div style="display: flex; align-items: center; gap: 0.75rem; margin-bottom: 0.65rem;">
        <img src="{{ '/assets/img/equipo/foto_fer.jpg' | relative_url }}" alt="Fernando Pérez González" style="width: 56px; height: 56px; object-fit: cover; object-position: center top; border-radius: 8px; border: 2px solid #6f42c1; flex-shrink: 0;">
        <div style="min-width: 0;">
          <div style="font-weight: 700; font-size: 1rem; color: #1a1a1a; line-height: 1.25;">Fernando Pérez González</div>
          <div style="display: inline-block; background: #fbf5ff; color: #6f42c1; font-size: 0.76rem; font-weight: 600; padding: 2px 8px; border-radius: 12px; margin-top: 4px; border: 1px solid #e2d1f9;">
            Líder de Software y Telemetría de Simulación
          </div>
        </div>
      </div>
      <ul style="margin: 0; padding-left: 1.2rem; font-size: 0.88rem; color: #444; line-height: 1.45;">
        <li>Conexión e integración con la API de telemetría de Assetto Corsa.</li>
        <li>Extracción de aceleraciones y velocidad angular (Pitch/Roll) en tiempo real.</li>
        <li>Implementación del puente de comunicación MQTT y pruebas del sistema en planta.</li>
        <li>Mapeo de telemetría a consignas (targets angulares) y creación de panel interactivo de pruebas.</li>
      </ul>
    </div>

  </div>
</div>

El diseño mecánico de partida es de Lluís Castella Delgado (2025). El equipo DELTA lo tomó como referencia y construyó un prototipo con adaptaciones, descritas en [Construcción del simulador]({{ '/construccion/' | relative_url }}).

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
      Gabinete de Control
    </div>
    <p style="margin: 0; font-size: 0.95rem; color: #444;">
      Memoria de fabricación física, diseño CAD y CNC de PCBs, integración en acrílico cortado con láser, cableado industrial con conectores GX-16 y evidencia en video.
    </p>
    <div style="margin-top: 1rem;">
      <a href="#3-etapas-de-desarrollo-del-gabinete-de-control" class="btn-ibero" style="font-size: 0.85rem; padding: 0.35rem 0.8rem;">Explorar Gabinete ↓</a>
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
  <div class="latex-box" style="margin: 0;">
    <div class="latex-box-title">Construcción del simulador</div>
    <p style="margin: 0; font-size: 0.95rem; color: #444;">Fotos y videos del trabajo en el taller, desde la preparación de los perfiles hasta los ensayos con usuario y realidad virtual.</p>
    <div style="margin-top: 1rem;">
      <a href="{{ '/construccion/' | relative_url }}" class="btn-ibero" style="font-size: 0.85rem; padding: 0.35rem 0.8rem;">Ver avances de construcción</a>
    </div>
  </div>
</div>

---

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Contexto del Proyecto DELTA y Comportamiento del Sistema

El proyecto **DELTA** es un **simulador de carreras de 2 Grados de Libertad (2DOF: Cabeceo / *Pitch* y Balanceo / *Roll*)** desarrollado en el **Departamento de Ingenierías de la Universidad Iberoamericana Ciudad de México (Ingeniería Mecatrónica y Sistemas Ciberfísicos)**. Está diseñado para **mejorar la experiencia de conducción y el entrenamiento técnico**, y **especializado en pruebas dinámicas de vehículos de categoría Fórmula 4 (F4)**, reproduciendo con máxima fidelidad y sin retardo perceptible las aceleraciones inerciales (frenadas intensas, aceleraciones longitudinales y fuerzas laterales en curva) generadas en *Assetto Corsa*.

```mermaid
flowchart LR
    subgraph PC["Estación de Simulación (PC)"]
        direction TB
        AC["Assetto Corsa<br/>(Telemetría 60-100 Hz)"] --> App["Python / Web Dashboard<br/>(Filtros Washout + UI)"]
    end

    subgraph Gabinete["Gabinete de Control Electrónico DELTA"]
        direction TB
        subgraph ESP["PCB Principal (ESP32 Dual-Core FreeRTOS)"]
            direction TB
            C0["Core 0 (PRO_CPU)<br/>WiFi / MQTT / Serial<br/>DS18B20 · E-Stop · Switch · Relé (0/1)"]
            C1["Core 1 (APP_CPU)<br/>Lazo Crítico PID (1 kHz)<br/>I2C Fast-Mode (400 kHz) · PWM 20 kHz"]
        end
        PWR["2x Fuentes Conmutadas<br/>24V DC / 30A (720W c/u)"]
        PROT1["PCB Protección M1<br/>(KBPC-5010 + Cap C1)"]
        PROT2["PCB Protección M2<br/>(KBPC-5010 + Cap C1)"]
        BTS1["Driver BTS7960 (M1)"]
        BTS2["Driver BTS7960 (M2)"]
        BUCK["Step-Down LM2596<br/>(24V → 12V)"]
        REL["Relé 5V<br/>(Abre/Cierra paso 12V)"]
        AUX["PCB Auxiliar 12V<br/>(2x Tiras LED + 2x Ventiladores)"]
        PWR --> PROT1 --> BTS1
        PWR --> PROT2 --> BTS2
        PWR --> BUCK --> REL --> AUX
        C0 -->|"Control lógico (0/1)"| REL
        C1 -->|"PWM + EN"| BTS1
        C1 -->|"PWM + EN"| BTS2
    end

    subgraph Plataforma["Chasis y Mecánica 2DOF"]
        direction TB
        M1["Motorreductor NMRV040 #1 (200W)"]
        M2["Motorreductor NMRV040 #2 (200W)"]
        S1["Encoder AS5600 #1"]
        S2["Encoder AS5600 #2"]
        LED["2x Tiras LED WS2815<br/>(12V + Datos compartidos)"]
        M1 -.-> S1
        M2 -.-> S2
    end

    App <-->|"USB-C (Web Serial) / MQTT"| C0
    BTS1 --> M1
    BTS2 --> M2
    S1 -->|"I2C Bus 1"| C1
    S2 -->|"I2C Bus 2"| C1
    AUX -->|"12V + Datos RMT"| LED
    C0 -->|"Pin Datos LED"| AUX

    style AC fill:#fff5f7,stroke:#E00034,stroke-width:1.5px
    style App fill:#fff5f7,stroke:#E00034,stroke-width:1.5px
    style C0 fill:#f1f5f9,stroke:#334155,stroke-width:1.5px
    style C1 fill:#fff0f2,stroke:#E00034,stroke-width:2px
    style PWR fill:#fef3c7,stroke:#d97706,stroke-width:1.5px
    style PROT1 fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px
    style PROT2 fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px
    style BUCK fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px
    style REL fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px
    style AUX fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px
    style BTS1 fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px
    style BTS2 fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px
    style M1 fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px
    style M2 fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px
```

### Comportamiento Operativo del Sistema

1. **Lazo Cerrado Ultrarrápido (1 ms / 1 kHz):**  
   El **Core 1** del microcontrolador ejecuta de forma exclusiva la lectura angular de los sensores magnéticos absolutos de 12 bits mediante dos buses I2C independientes configurados en *Fast-Mode* (400 kHz), calculando el error angular del camino más corto y modulando señales PWM a **20 kHz** (frecuencia inaudible y de máxima eficiencia para los puentes H).
2. **Desacoplamiento de Comunicaciones y Seguridad:**  
   El **Core 0** administra la telemetría en tiempo real mediante **Web Serial (USB-C)** a 20 Hz y **MQTT** a 10 Hz hacia el broker institucional, monitorea las temperaturas de los motores, verifica las señales que avisan si los motores están alimentados y procesa interrupciones inmediatas de la seta de paro de emergencia (*E-Stop*).
3. **Mecanismo de Doble Habilitación y Conmutación del Riel de 12 V:**  
   El sistema contempla dos modos de encendido concurrentes: **físico** (mediante switch de encendido hacia masa con resistencia pull-up interna) y **software** (a través de la consola serial o el botón de activación de la interfaz web). Cuando el sistema está habilitado y el paro de emergencia está liberado, la PCB principal activa la señal lógica (`0/1`) del **relé**, el cual abre/cierra el paso de los **12 V** (previamente reducidos desde los 24 V de la fuente mediante el convertidor *step-down* LM2596) para energizar la **PCB auxiliar de 12 V** (ventiladores de refrigeración y tiras LED), al tiempo que habilita las señales de control hacia los drivers BTS7960.

---

## 2. Proceso de Selección y Dimensionamiento de Componentes

La electrónica del simulador se diseñó para operar en régimen severo de inversión rápida de sentido de giro con cargas inerciales vivas (asiento, piloto y periféricos de conducción). A continuación se desglosan los criterios de selección de los componentes integrados en el gabinete de control:

| Componente | Modelo / Especificación | Criterio de Selección y Justificación Técnica |
|:---|:---|:---|
| **Unidad de Control** | ESP32 DevKit V1 (38 pines, dual-core @ 240 MHz) | Microcontrolador de doble núcleo Xtensa LX6 montado sobre la PCB principal. Aísla en hardware el lazo crítico de control PID (Core 1) de la pila de red y serial (Core 0), garantizando determinismo temporal (<1 ms) sin *jitter*. |
| **Fuentes de Potencia** | **2x Fuentes conmutadas industriales 24 VDC / 30 A (720 W c/u)** | Alimentación desacoplada e independiente de alta corriente para cada motor. Evita caídas de tensión cruzadas (*brownouts*) durante aceleraciones o frenados bruscos simultáneos. |
| **Protección de Potencia** | **2x PCBs con puente rectificador KBPC-5010 + Capacitor C1** | Una placa por cada motor. Del puente rectificador KBPC-5010 se emplea únicamente un diodo en serie para bloquear corrientes de retorno (*back-EMF*) generadas por el motor y aislar la fuente conmutada; el capacitor C1 absorbe picos de voltaje para impedir que la fuente entre en protección o se apague. |
| **Drivers de Potencia** | 2x Módulos Puente H BTS7960 (43 A pico) | Transistores MOSFET de baja resistencia de encendido ($R_{DS(on)} \approx 16\text{ m}\Omega$), entrada de enable combinada y disipador de aluminio sobredimensionado capaz de soportar la corriente de bloqueo de los motores NMRV040. |
| **Sensores de Posición** | 2x Encoders magnéticos absolutos AS5600 (12 bits) | Resolución de **0.087°** (4096 pasos por vuelta). Lectura sin contacto mecánico directo mediante imán de neodimio diametral, eliminando el desgaste físico, holguras y ruido inherentes a potenciómetros resistivos. |
| **Sensores Térmicos** | 2x Sondas digitales DS18B20 (1-Wire, encapsulado acero inox) | Monitoreo térmico directo para ambos motores. Lectura no bloqueante por software para proteger la etapa electromecánica ante sobrecargas sostenidas. |
| **Regulador Step-Down** | Convertidor Buck DC-DC LM2596 ajustable | Recibe los **24 V** de la fuente conmutada y los convierte de forma eficiente a **12 V** para alimentar la etapa auxiliar sin disipar calor excesivo. |
| **Relé de Paso 12 V** | Módulo de relé 5V Songle (10 A / 250 VAC - 30 VDC) | Controlado lógicamente (`0/1`) desde la PCB principal; su función específica es **abrir o cerrar el paso de los 12 V** provenientes del *step-down* hacia la PCB auxiliar de 12 V (dos tiras LED y dos ventiladores). |
| **Conectores de Señal** | Conectores metálicos de aviación GX-16 (2 y 4 pines) | Conexión roscada de alta confiabilidad mecánica para buses I2C, sondas térmicas y paro de emergencia. Impiden desconexiones accidentales provocadas por la vibración del simulador. |
| **Conectores de Potencia** | Conectores XT60 (dorados, 60 A continuo) | Baja resistencia de contacto y conexión polarizada segura para las líneas principales de 24 V hacia los motores. |
| **Gabinete y Enfriamiento** | Acrílico cristal de 3 mm + 2x ventiladores brushless de 80 mm (12 V) | Flujo de aire forzado directo hacia los drivers y fuentes, alimentado desde la PCB auxiliar de 12 V dentro de un chasis modular de varios niveles. |

---

## 3. Etapas de Desarrollo del Gabinete de Control

El desarrollo del gabinete electrónico siguió una metodología iterativa dividida en cinco etapas fundamentales:

```mermaid
flowchart TD
    E1["<b>Etapa 1:</b> Diseño CAD de 3 Modelos de PCB<br/>(Principal, 2x Protección Potencia y Auxiliar 12V)"] --> E2["<b>Etapa 2:</b> Fabricación CNC por Aislamiento<br/>(Fresado de Pistas y Perforado de Vías)"]
    E2 --> E3["<b>Etapa 3:</b> Validación Integral de PCBs en Banco<br/>(Paso Previo al Ensamble del Gabinete)"]
    E3 --> E4["<b>Etapa 4:</b> Modelado 3D, Corte Láser y Cableado<br/>(Gabinete de Acrílico, Conectores GX-16 y XT60)"]
    E4 --> E5["<b>Etapa 5:</b> Integración Final y Sintonización PID<br/>(Pruebas Dinámicas 2DOF en Laboratorio)"]

    style E1 fill:#fff5f7,stroke:#E00034,stroke-width:1.5px
    style E2 fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style E3 fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style E4 fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style E5 fill:#E00034,stroke:#b00028,stroke-width:2px,color:#ffffff
```

### Etapa 1: Diseño CAD y Ruteado de Circuitos Impresos (3 Modelos / 4 Placas Físicas)
Se concibió una arquitectura modular basada en **tres diseños independientes de PCB** (fabricando **4 placas físicas en total**) para aislar la lógica de control, la protección de alta corriente y el riel auxiliar de 12 V:
1. **PCB Principal / General (la placa más grande, 1 unidad):** Alberga el socket para el ESP32 DevKit de 38 pines y concentra todas las entradas y salidas principales del sistema: los **dos encoders AS5600**, los **dos sensores de temperatura** para ambos motores, las salidas **PWM y control** hacia los puentes H **BTS7960**, la entrada del **paro de emergencia (*E-Stop*)**, el **encendido del sistema mediante switch**, las **señales de monitoreo que avisan si los motores están alimentados**, todas las conexiones lógicas del **relé** (alimentación, polarización y pin de control `0/1` para habilitar el paso de 12 V) y **terminales auxiliares de tierra (GND)** extendidas para conectar fácilmente cualquier módulo adicional.
2. **PCB de Protección de Potencia (con capacitor C1 y puente rectificador KBPC-5010, 2 unidades — una por motor):** Actúa como circuito de protección y aislamiento entre cada fuente conmutada de **24 V / 30 A** y su respectivo motor/driver. Incorpora un **capacitor electrolítico C1** para suprimir picos de voltaje y un **puente rectificador KBPC-5010** del cual se aprovecha únicamente un diodo interno para bloquear corrientes de retorno (*back-EMF*) generadas por el motor, protegiendo los componentes y evitando que la fuente conmutada entre en protección o se apague. Al contar con dos motores independientes, se instalan **dos placas idénticas** de este modelo.
3. **PCB Auxiliar de 12 V (la placa más pequeña, 1 unidad):** Es el módulo encargado de distribuir todo el subsistema que opera a **12 V**. Recibe los 12 V provenientes del convertidor *step-down* LM2596 (24 V → 12 V) únicamente cuando el **relé** permite su paso, y reparte energía hacia **las dos tiras LED** (que comparten un mismo pin de datos derivado hacia ambas) y hacia las **terminales dedicadas de los dos ventiladores** encargados de refrigerar el gabinete.

### Etapa 2: Fabricación Física mediante Fresado CNC
A diferencia de procesos químicos convencionales, las placas se manufacturaron mediante **aislamiento mecánico por fresado CNC de alta precisión**, garantizando canales de aislamiento definidos, perforado exacto de barrenos pasantes (*through-hole*) y superficies de cobre de alto calibre.

### Etapa 3: Modelado 3D y Manufactura Aditiva/Sustractiva
Para optimizar el volumen del gabinete y garantizar una refrigeración óptima:
- Se diseñó un **chasis modular en impresión 3D** que se fija directamente sobre las dos fuentes de alimentación conmutadas de 24 V, creando un segundo piso para la PCB de control, el relé y los módulos BTS7960 en disposición lateral simétrica.
- Se fabricó la envolvente exterior en **acrílico cristal de 3 mm cortado por láser CO2**, con ensambles tipo almenado (*finger joints*) y perforaciones troqueladas para los conectores GX-16, conector XT60, toma de corriente AC con fusible e interruptor de llave.

### Etapa 4: Ensamble Mecatrónico, Arnés y Cableado Industrial
El cableado se ejecutó respetando normas de compatibilidad electromagnética:
- Separación física de los conductores de potencia (calibre 14/12 AWG) respecto a los cables de señal I2C apantallados.
- Conexiones externas 100% desmontables mediante conectores de aviación GX-16 para encoders y sensores térmicos, facilitando el mantenimiento y transporte del simulador.

---

## 4. Evidencia Visual Detallada del Proceso

A continuación se presenta el registro fotográfico y documental clasificado por fases de ingeniería:

### 4.1. Diseño CAD de las Placas de Circuito Impreso (PCB)

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 1.5rem; margin: 1.5rem 0;">

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cad_controladora_esp32_dualcore.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cad_controladora_esp32_dualcore.jpg' | relative_url }}" alt="Diseño CAD Placa Controladora Principal ESP32" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.1:</strong> Diseño CAD de la <strong>PCB principal / general</strong> (la placa más grande, 1 unidad). Concentra las entradas y salidas principales: socket para ESP32 de 38 pines, los 2 encoders AS5600 (I2C), los 2 sensores de temperatura de los motores, señales PWM hacia los puentes H BTS7960, paro de emergencia, switch de encendido, señales que avisan si los motores están alimentados, etapa lógica del relé (alimentación, polarización y pin 0/1) y terminales auxiliares de tierra (GND) para módulos adicionales.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cad_distribucion_potencia.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cad_distribucion_potencia.jpg' | relative_url }}" alt="Diseño CAD PCB de Protección de Potencia" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.2:</strong> Diseño CAD de la <strong>PCB de protección de potencia</strong> (se fabrican 2 unidades, una por cada motor). Integra el capacitor electrolítico <strong>C1</strong> para amortiguar picos de voltaje y un puente rectificador <strong>KBPC-5010</strong> del cual se utiliza únicamente un diodo para bloquear corrientes de retorno (*back-EMF*) y aislar la fuente conmutada de 24 V / 30 A, evitando que entre en protección o se apague.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cad_distribucion_auxiliar.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cad_distribucion_auxiliar.jpg' | relative_url }}" alt="Diseño CAD PCB Auxiliar de 12V" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.3:</strong> Diseño CAD de la <strong>PCB auxiliar de 12 V</strong> (la placa más pequeña, 1 unidad). Recibe los 12 V que deja pasar el relé (previamente reducidos desde 24 V en el <em>step-down</em> LM2596) y distribuye toda la etapa de 12 V: las <strong>dos tiras LED</strong> (que comparten el mismo pin de datos repartido hacia ambas) y las terminales dedicadas para los <strong>dos ventiladores</strong> de refrigeración del gabinete.
    </div>
  </div>

</div>

---

### 4.2. Fabricación CNC por Aislamiento Mecánico de Cobre

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 1.5rem; margin: 1.5rem 0;">

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cnc_placa_controladora_fresada.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cnc_placa_controladora_fresada.jpg' | relative_url }}" alt="Placa Controladora Fresada en CNC" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.4:</strong> Placa controladora principal tras el proceso de ruteado de aislamiento en fresadora CNC. Se observa la definición de las pistas de señal y el contorno de aislamiento perimetral.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cnc_perforado_vias_componentes.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cnc_perforado_vias_componentes.jpg' | relative_url }}" alt="Perforado CNC de Vías y Huellas" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.5:</strong> Proceso de taladrado de barrenos pasantes para el socket del ESP32, resistencias y borneras de conexión atornillables.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cnc_set_completo_placas.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cnc_set_completo_placas.jpg' | relative_url }}" alt="Set Completo de Placas Fresadas" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.6:</strong> Conjunto completo de los tres modelos de PCB fabricados en CNC (4 placas en total): la PCB principal general del ESP32 (derecha), las <strong>dos PCBs de protección de potencia</strong> con C1 y KBPC-5010 (una por cada motor) y la PCB auxiliar de distribución de 12 V (la más pequeña).
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/pcb_cnc_placa_potencia_aislamiento.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/pcb_cnc_placa_potencia_aislamiento.jpg' | relative_url }}" alt="Detalle de PCB de Protección de Potencia" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.7:</strong> Detalle de una de las dos <strong>PCBs de protección de potencia</strong> (etapa de capacitor C1 y diodo de bloqueo del puente KBPC-5010), fresada con pistas anchas y aislamiento reforzado para cada canal de 24 V / 30 A.
    </div>
  </div>

</div>

---

### 4.3. Modelado 3D, Manufactura y Ensamble del Gabinete de Control

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 1.5rem; margin: 1.5rem 0;">

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/gabinete_cad_modelo_3d_distribucion.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/gabinete_cad_modelo_3d_distribucion.jpg' | relative_url }}" alt="Modelo 3D CAD del Gabinete" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.8:</strong> Modelo digital 3D CAD del gabinete de control. Ilustra la disposición en dos niveles: fuentes conmutadas en la base, chasis rojo de sujeción, módulos BTS7960 en voladizo lateral, ventiladores de enfriamiento y placas de control.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/gabinete_estructura_soporte_impresion3d.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/gabinete_estructura_soporte_impresion3d.jpg' | relative_url }}" alt="Chasis Estructural en Impresión 3D" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.9:</strong> Estructura física impresa en 3D montada rígidamente sobre las dos fuentes de poder de 24 V. Integra conductos de ventilación forzada y torretas para fijación de circuitos impresos.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/gabinete_vista_frontal_fuentes_drivers.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/gabinete_vista_frontal_fuentes_drivers.jpg' | relative_url }}" alt="Ensamble Físico Frontal" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.10:</strong> Vista frontal del ensamble electrónico. En la parte inferior se aprecian las dos fuentes conmutadas de 24 V / 30 A con sus regletas AC/DC; en el nivel intermedio se ubican el convertidor <em>step-down</em> LM2596 (24 V → 12 V) y el módulo de relé azul que habilita el paso de los 12 V hacia la PCB auxiliar (tiras LED y ventiladores).
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/gabinete_cableado_interior_conectores_gx16.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/gabinete_cableado_interior_conectores_gx16.jpg' | relative_url }}" alt="Cableado Interno del Gabinete" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.11:</strong> Vista superior del gabinete con arnés de cableado industrial terminado: 4 conectores GX-16 en el panel superior (I2C encoders y sondas), 2 conectores GX-16 laterales, conector XT60 de potencia y distribución de masa común.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0; grid-column: 1 / -1;">
    <a href="{{ '/assets/img/evidencia_gabinete/gabinete_banco_pruebas_interfaz_web.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/gabinete_banco_pruebas_interfaz_web.jpg' | relative_url }}" alt="Gabinete Integrado en Banco de Pruebas con Interfaz Web" class="schematic-img" style="max-height: 480px; object-fit: contain;">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.12:</strong> Gabinete de control completamente integrado en el banco de pruebas de laboratorio. A la izquierda se observa la seta de paro de emergencia (E-Stop), el switch de llave maestro de encendido y la sonda de temperatura DS18B20; a la derecha, la laptop ejecutando el dashboard de telemetría y control web en tiempo real.
    </div>
  </div>

</div>

---

### 4.4. Integración en el Simulador 2DOF y Puesto del Piloto

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 1.5rem; margin: 1.5rem 0;">

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/simulador_chasis_completo_aluminio.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/simulador_chasis_completo_aluminio.jpg' | relative_url }}" alt="Chasis Completo del Simulador 2DOF" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.13:</strong> Vista completa del simulador de carreras en el laboratorio de mecatrónica de la Universidad Iberoamericana CDMX: estructura de perfil de aluminio estructural 40x40, asiento tipo baquet con arnés de 4 puntos y volante de carreras.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/simulador_pedalera_tira_led_tacometro.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/simulador_pedalera_tira_led_tacometro.jpg' | relative_url }}" alt="Pedalera y Tira LED WS2815" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.14:</strong> Detalle de la bancada de pedales y la tira LED WS2815 montada sobre el riel longitudinal, operando como tacómetro de RPM progresivo en verde y rojo.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/simulador_integracion_mecanica_motorreductores.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/simulador_integracion_mecanica_motorreductores.jpg' | relative_url }}" alt="Integración Mecánica de Motorreductores" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.15:</strong> Vista lateral del sistema de actuación mecánico: motorreductores NMRV040 anclados a la base del chasis con varillaje de empuje conectado al bastidor articulado del asiento.
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <a href="{{ '/assets/img/evidencia_gabinete/simulador_perspectiva_cockpit_piloto.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/evidencia_gabinete/simulador_perspectiva_cockpit_piloto.jpg' | relative_url }}" alt="Perspectiva del Puesto del Piloto" class="schematic-img">
    </a>
    <div class="schematic-caption">
      <strong>Figura 4.16:</strong> Perspectiva desde la posición del piloto durante pruebas en cabina, apreciándose la visual de la barra LED periférica y el cableado hacia el gabinete electrónico.
    </div>
  </div>

</div>

---

## 5. Videos de Evidencia y Validación Funcional

A continuación se presentan los registros en video de las pruebas funcionales de los subsistemas electrónicos, mecánicos y de seguridad:

### 5.1. Manufactura del Gabinete: Corte Láser CO2 de Paneles Acrílicos

<div class="schematic-wrapper">
  <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_fabricacion_corte_laser_acrilico_gabinete_poster.jpg' | relative_url }}" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_fabricacion_corte_laser_acrilico_gabinete.mp4' | relative_url }}" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_fabricacion_corte_laser_acrilico_gabinete.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video 5.1:</strong> Proceso de corte láser CNC en acrílico cristal de 3 mm para las tapas y paredes del gabinete de control electrónico, incorporando ensambles tipo almenado y troqueles para los conectores GX-16.
  </div>
</div>

---

### 5.2. Caracterización del Motorreductor NMRV040 con Encoder AS5600

<div class="schematic-wrapper">
  <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_test_banco_motor_nmrv040_encoder_poster.jpg' | relative_url }}" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_test_banco_motor_nmrv040_encoder.mp4' | relative_url }}" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_test_banco_motor_nmrv040_encoder.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video 5.2:</strong> Prueba de funcionamiento en banco del conjunto motor DC 24V 200W y reductor de corona/sinfín NMRV040 con sensor magnético AS5600 acoplado rígidamente en la tapa superior roja impresa en 3D.
  </div>
</div>

---

### 5.3. Prueba de Control de Posición en Lazo Cerrado PID del Brazo de Manivela

<div class="schematic-wrapper">
  <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_test_movimiento_brazo_manivela_pid_poster.jpg' | relative_url }}" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_test_movimiento_brazo_manivela_pid.mp4' | relative_url }}" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_test_movimiento_brazo_manivela_pid.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video 5.3:</strong> Verificación del control de posición angular en lazo cerrado PID ejecutado por el ESP32 en el Core 1 (1 kHz). El brazo de manivela naranja responde con precisión y estabilidad a las consignas angulares fijadas.
  </div>
</div>

---

### 5.4. Verificación de Giro y Alineación del Sensor Magnético

<div class="schematic-wrapper">
  <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_test_giro_continuo_motorreductor_poster.jpg' | relative_url }}" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_test_giro_continuo_motorreductor.mp4' | relative_url }}" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_test_giro_continuo_motorreductor.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video 5.4:</strong> Prueba de rotación y verificación de concentricidad del imán de neodimio diametral frente al circuito integrado AS5600 para asegurar lectura libre de pérdidas de sincronismo en 360°.
  </div>
</div>

---

### 5.5. Validación Integral en Banco del Sistema Electrónico y las PCBs (Paso Previo al Gabinete)

<div class="schematic-wrapper">
  <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_test_paro_emergencia_seguridad_poster.jpg' | relative_url }}" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_test_paro_emergencia_seguridad.mp4' | relative_url }}" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_test_paro_emergencia_seguridad.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video 5.5:</strong> Prueba integral en banco del sistema electrónico completo operando sobre las PCBs manufacturadas (placa principal general, placas de protección de potencia con KBPC-5010/C1 y placa auxiliar de 12 V). Esta validación tuvo como objetivo comprobar que todas las placas, señales de control, sensores, relé de 12 V y comunicación con la interfaz funcionaran correctamente en conjunto como <strong>paso previo indispensable antes de proceder al ensamble definitivo del gabinete de control estructurado</strong>.
  </div>
</div>

---

### 5.6. Tacómetro de RPM Dinámico con Tira LED WS2815

<div class="schematic-wrapper">
  <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_test_iluminacion_led_tacometro_poster.jpg' | relative_url }}" style="width: 100%; max-height: 480px; border-radius: 6px; background: #000;">
    <source src="{{ '/assets/video/video_test_iluminacion_led_tacometro.mp4' | relative_url }}" type="video/mp4">
    Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_test_iluminacion_led_tacometro.mp4' | relative_url }}">Descargar video</a>.
  </video>
  <div class="schematic-caption">
    <strong>Video 5.6:</strong> Prueba en penumbra del control de iluminación direccionable WS2815 a 12V gobernado por el periférico RMT del Core 0, mostrando el escalonamiento de RPM desde ralentí verde hasta corte de inyección rojo.
  </div>
</div>

---

### 5.7. Pruebas Dinámicas Integrales del Simulador 2DOF en Laboratorio

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 1.5rem; margin: 1.5rem 0;">

  <div class="schematic-wrapper" style="margin: 0;">
    <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_test_simulador_completo_movimiento_cabina_poster.jpg' | relative_url }}" style="width: 100%; max-height: 400px; border-radius: 6px; background: #000;">
      <source src="{{ '/assets/video/video_test_simulador_completo_movimiento_cabina.mp4' | relative_url }}" type="video/mp4">
      Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_test_simulador_completo_movimiento_cabina.mp4' | relative_url }}">Descargar video</a>.
    </video>
    <div class="schematic-caption">
      <strong>Video 5.7:</strong> Prueba dinámica del simulador 2DOF completo con piloto en cabina, telemetría bidireccional activa y respuesta de cabeceo (*pitch*) y balanceo (*roll*).
    </div>
  </div>

  <div class="schematic-wrapper" style="margin: 0;">
    <video controls preload="metadata" poster="{{ '/assets/img/evidencia_gabinete/video_demostracion_completa_laboratorio_poster.jpg' | relative_url }}" style="width: 100%; max-height: 400px; border-radius: 6px; background: #000;">
      <source src="{{ '/assets/video/video_demostracion_completa_laboratorio.mp4' | relative_url }}" type="video/mp4">
      Su navegador no soporta reproducción de video HTML5. <a href="{{ '/assets/video/video_demostracion_completa_laboratorio.mp4' | relative_url }}">Descargar video</a>.
    </video>
    <div class="schematic-caption">
      <strong>Video 5.8:</strong> Demostración de operación continua en el laboratorio de robótica de la Universidad Iberoamericana CDMX, integrando el gabinete electrónico, volante Logitech, pedales y visualización de telemetría.
    </div>
  </div>

</div>

---

## 6. Resumen de Estado del Proyecto y Conclusiones Técnicas

<div class="latex-box accent-box">
  <div class="latex-box-title">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
    Hitos Técnicos Consolidados en la Etapa Actual
  </div>
  <ul>
    <li><strong>Arquitectura Dual-Core Validada:</strong> El microcontrolador ESP32 sostiene de manera estricta y determinista un lazo de control PID a <strong>1000 Hz (1 ms)</strong> en el Core 1, sin verse afectado por tareas asíncronas de red, WebSockets o lectura térmica ejecutadas en el Core 0.</li>
    <li><strong>Gabinete Industrializado:</strong> La transición de prototipado en protoboard hacia PCBs fresadas en CNC, arnés con conectores de aviación GX-16 y gabinete cerrado en acrílico con refrigeración forzada resuelve los problemas de interferencia electromagnética (EMI), caídas de tensión y vibración mecánica.</li>
    <li><strong>Seguridad Operativa Multinivel:</strong> Se cuenta con corte de energía físico inmediato mediante seta de paro con interrupción por hardware (ISR), interruptor maestro de llave y comando de parada por software desde la interfaz web.</li>
    <li><strong>Sensado Absoluto Inmune a Fricción:</strong> El uso de encoders magnéticos AS5600 elimina los fallos de calibración por potenciómetros analógicos, otorgando lectura angular absoluta precisa desde el encendido del sistema.</li>
  </ul>
</div>

---

## 7. Otras Secciones de la Documentación

1. **[Justificación del Hardware del Simulador]({{ '/01-justificacion-hardware/' | relative_url }}):**
   - **Diagrama Esquemático General:** Circuito de alimentación, potencia, control, sensores y auxiliares.
   - **Memoria Descriptiva Electrónica:** Detalle de las 5 etapas del circuito (AC/DC, Potencia 24V, Lógica ESP32, Sensores AS5600/DS18B20 y Rieles Auxiliares 12V/3.3V).
   - **Memoria de Cálculo y Validación Dinámica:** Especificaciones de carga, límites operativos, cinemática de frenada crítica, momentos de inercia, torques estáticos y dinámicos en KaTeX.
   - **Análisis de Latencia PC → Control → Movimiento:** Presupuesto temporal extremo a extremo de lazo cerrado para los ejes de *Pitch* y *Roll*.

2. **[Gabinete de Control y Evidencia Electrónica]({{ '/02-gabinete-control-electronica/' | relative_url }}):** Memoria fotográfica y en video del diseño de las 3 PCBs, fresado CNC, corte láser, cableado industrial y pruebas en banco.

3. **[Construcción del simulador]({{ '/construccion/' | relative_url }}):** Fabricación, ensamble y ensayos del prototipo, con crédito al diseño de referencia y un video de la secuencia completa.

4. **[Costos y Corrida Financiera]({{ '/costos-cotizacion/' | relative_url }}):** Presupuesto real ejercido del prototipo (UNIT Electronics unificado, Compras en el Centro y AliExpress), directorio de proveedores CNC y cotización comercial formal llave en mano (MXN / USD).

5. **[Resultados, Pruebas e Hipótesis]({{ '/resultados-validacion/' | relative_url }}):** Validación de hipótesis (Etapa 1), pruebas continuas de 2 horas, mediciones térmicas y de corriente (5–8 A), latencia UART/PID, evaluación con usuarios ($N = 10$) y conclusiones.

6. **[Prácticas de Sistemas Embebidos]({{ '/docs/practicas/' | relative_url }}):** Diagramas de bloques, RTT WiFi vs Bluetooth, MQTT, Firestore y protocolos de comunicación.

---

<div class="custom-footer">
  <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;">
    <div>
      <strong>Universidad Iberoamericana Ciudad de México</strong><br>
      Ingeniería Mecatrónica y Sistemas Ciberfísicos · Proyecto DELTA
    </div>
    <div>
      <a href="https://github.com/Adr1anBaz/DELTA-pages" target="_blank" rel="noopener">Repositorio público en GitHub</a>
    </div>
  </div>
</div>
