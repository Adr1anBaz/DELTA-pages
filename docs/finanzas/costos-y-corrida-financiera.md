---
layout: default
title: Costos y Corrida Financiera
nav_order: 5
description: "Desglose de inversión real del prototipo DELTA 2DOF, justificación de costos de ingeniería y cotización comercial formal llave en mano (MXN / USD)."
permalink: /costos-cotizacion/
---

<div class="no-katex" markdown="1">

# Costos, Presupuesto Real y Corrida Financiera
{: .no_toc }

<span class="badge-ibero">Universidad Iberoamericana CDMX</span>
<span class="badge-ibero" style="background:#1e293b;">Análisis Financiero &amp; Cotización Comercial</span>

En esta sección se documenta la **inversión real ejecutada** en el prototipo de electrónica y actuación del **simulador de carreras DELTA 2DOF** —diseñado para **mejorar la experiencia de conducción** y **especializado en pruebas de vehículos de categoría Fórmula 4 (F4)**—, seguida de la **justificación técnica de costos**, la **valuación del tiempo profesional de los 4 líderes de área con referencia industrial en Estados Unidos** y una **cotización comercial formal llave en mano** pensada para la entrega a un equipo o cliente externo.

> **Nota sobre divisas:** Todos los importes se expresan en **Pesos Mexicanos (MXN)** acompañados de su equivalente referencial en **Dólares Estadounidenses (USD)** calculado a un tipo de cambio de referencia de **$20.00 MXN / USD**.

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Resumen Ejecutivo de Inversión Real del Prototipo (BOM)

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1rem; margin: 1.5rem 0;">
  <div class="latex-box" style="margin: 0; border-top: 4px solid #E00034; text-align: center;">
    <div style="font-size: 0.82rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Inversión Real Prototipo (BOM)</div>
    <div style="font-size: 1.7rem; font-weight: 800; color: #E00034; margin: 0.25rem 0;">$16,873.03 MXN</div>
    <div style="font-size: 0.9rem; color: #475569;">≈ $843.65 USD · 128 piezas</div>
  </div>
  <div class="latex-box" style="margin: 0; border-top: 4px solid #0366d6; text-align: center;">
    <div style="font-size: 0.82rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Cotización Comercial F4 (Subtotal)</div>
    <div style="font-size: 1.7rem; font-weight: 800; color: #0366d6; margin: 0.25rem 0;">$126,000.00 MXN</div>
    <div style="font-size: 0.9rem; color: #475569;">≈ $6,300.00 USD · Más IVA</div>
  </div>
  <div class="latex-box" style="margin: 0; border-top: 4px solid #16a34a; text-align: center;">
    <div style="font-size: 0.82rem; text-transform: uppercase; color: #64748b; font-weight: 600;">Total Llave en Mano F4 (con IVA)</div>
    <div style="font-size: 1.7rem; font-weight: 800; color: #16a34a; margin: 0.25rem 0;">$146,160.00 MXN</div>
    <div style="font-size: 0.9rem; color: #475569;">≈ $7,308.00 USD · IVA 16% incl.</div>
  </div>
</div>

### Gran Tabla de Totales por Proveedor (Prototipo Ejecutado)

Para facilitar el control presupuestal, las compras de componentes base y accesorios electrónicos realizadas con **UNIT Electronics** se presentan de manera unificada, manteniendo separadas las partidas de **AliExpress** (actuación principal) y **Compras en el Centro (CDMX)**.

| Proveedor / Categoría | Cant. Piezas | Subtotal (MXN) | Equivalente (USD) | Participación (%) | Enfoque Principal del Gasto |
|:---|---:|---:|---:|---:|:---|
| **AliExpress** *(Mayor inversión)* | 5 | **$10,504.53** | $525.23 | **62.26%** | Motorreductores 200W DC, ejes y acoplamiento universal |
| **UNIT Electronics** *(Unificado)* | 59 | **$3,720.00** | $186.00 | **22.05%** | Fuentes 24V, sensores, relés, conectores GX-16/XT60, cableado, impresión 3D y no-break |
| **Compras en el Centro (CDMX)** | 64 | **$2,648.50** | $132.43 | **15.70%** | Electrónica discreta, encoders AS5600, KBPC-5010, placas fenólicas, LED WS2815 y rótulas M10 |
| **GRAN TOTAL PROTOTIPO** | **128** | **$16,873.03** | **$843.65** | **100.00%** | **Electrónica, potencia, sensado y actuación 2DOF** |

<h4 style="text-align: center; margin: 1.5rem 0 0.25rem 0; color: #1a1a1a;">Distribución del Gasto Real del Prototipo (MXN)</h4>

```mermaid
pie showData
    "AliExpress (Actuación 2DOF - 62.3%)" : 10504.53
    "UNIT Electronics Unificado (22.0%)" : 3720.00
    "Compras en el Centro CDMX (15.7%)" : 2648.50
```

---

## 2. Desglose Detallado de Compras del Prototipo

### 2.1. UNIT Electronics (Tabla Unificada)

Incluye tanto los módulos principales adquiridos inicialmente como los componentes adicionales de interconexión, borneras, conectores industriales y respaldo eléctrico consolidados bajo **UNIT Electronics**.

| Componente / Descripción | Cant. | Precio Unit. (MXN) | Subtotal (MXN) | Equivalente (USD) |
|:---|---:|---:|---:|---:|
| Botón de encendido | 1 | $86.00 | $86.00 | $4.30 |
| Fuente de alimentación conmutada 24 V / 30 A (para motores) | 2 | $560.00 | $1,120.00 | $56.00 |
| Sensor de temperatura digital DS18B20 | 2 | $30.00 | $60.00 | $3.00 |
| Regulador Step-Down LM2596 | 1 | $36.00 | $36.00 | $1.80 |
| Módulo relevador con optoacoplador | 2 | $38.00 | $76.00 | $3.80 |
| Conectores de Aviación GX-16 Macho y Hembra — 2 Pines | 3 | $17.00 | $51.00 | $2.55 |
| Conectores de Aviación GX-16 Macho y Hembra — 4 Pines | 4 | $18.00 | $72.00 | $3.60 |
| Conectores de Aviación GX-16 Macho y Hembra — 5 Pines | 3 | $21.00 | $63.00 | $3.15 |
| Conector de potencia compatible XT60 (Par) | 3 | $18.00 | $54.00 | $2.70 |
| Esponja limpia cautín | 1 | $3.00 | $3.00 | $0.15 |
| Cables Dupont largos 20 cm (HH / MH / MM) | 1 | $20.00 | $20.00 | $1.00 |
| Bloque de conexión KF25C 7.62 mm — 2 Pines | 6 | $9.00 | $54.00 | $2.70 |
| Conectores XH2.54 mm verticales — 2 Pines | 4 | $4.00 | $16.00 | $0.80 |
| Tubo de soldadura 60/40 1 mm (17 g) | 1 | $69.00 | $69.00 | $3.45 |
| Cable flexible TRVV 6 vías calibre 22 AWG (1 m) | 2 | $55.00 | $110.00 | $5.50 |
| Cable flexible TRVV 4 vías calibre 22 AWG (1 m) | 2 | $41.00 | $82.00 | $4.10 |
| Bornera KF301 paso 5 mm — 3 Pines | 9 | $4.00 | $36.00 | $1.80 |
| Bornera KF301 paso 5 mm — 2 Pines | 6 | $3.00 | $18.00 | $0.90 |
| Bloque de terminal DA803R-500 5 mm — 4 Pines | 2 | $14.00 | $28.00 | $1.40 |
| Bloque de terminal DA803R-500 5 mm — 6 Pines | 2 | $18.00 | $36.00 | $1.80 |
| Impresión 3D rack soporte de gabinete (PETG) | 1 | $230.00 | $230.00 | $11.50 |
| No-Break (precio aproximado base de prueba) | 1 | $1,400.00 | $1,400.00 | $70.00 |
| **Total UNIT Electronics (Unificado)** | **59** | — | **$3,720.00** | **$186.00** |

---

### 2.2. Compras en el Centro (CDMX)

Adquisiciones directas en tiendas especializadas de electrónica y ferretería industrial en el Centro Histórico de la Ciudad de México.

| Categoría | Componente / Descripción | Cant. | Precio Unit. (MXN) | Subtotal (MXN) | Equivalente (USD) |
|:---|:---|---:|---:|---:|---:|
| Electrónica | Botón tipo paro de emergencia 15 A (2 vías) | 1 | $100.00 | $100.00 | $5.00 |
| Electrónica | Ventilador de 12 V | 2 | $65.00 | $130.00 | $6.50 |
| Electrónica | Tira LED WS2815 (2 m, 12 V / 15 A) | 1 | $500.00 | $500.00 | $25.00 |
| Electrónica | Fusibles de 15 A | 2 | $30.00 | $60.00 | $3.00 |
| Electrónica | Interruptor general 30 A | 1 | $100.00 | $100.00 | $5.00 |
| Electrónica | Aislador USB ADuM3160 | 1 | $180.00 | $180.00 | $9.00 |
| Electrónica | Capacitor 47 pF cerámico | 10 | $1.00 | $10.00 | $0.50 |
| Electrónica | Resistencia de 4.7 kΩ | 5 | $0.50 | $2.50 | $0.13 |
| Electrónica | Resistencias de 100 Ω | 10 | $0.50 | $5.00 | $0.25 |
| Electrónica | Placa de cobre fenólica 20 × 30 cm (una cara) | 1 | $58.00 | $58.00 | $2.90 |
| Electrónica | Placa de cobre fenólica 20 × 30 cm (doble cara) | 2 | $62.00 | $124.00 | $6.20 |
| Electrónica | Resistencia de 2.2 kΩ | 10 | $0.50 | $5.00 | $0.25 |
| Electrónica | Encoder magnético absoluto AS5600 | 2 | $65.00 | $130.00 | $6.50 |
| Electrónica | Puente Rectificador KBPC5010 (50 A / 1000 V) | 3 | $19.00 | $57.00 | $2.85 |
| Electrónica | Capacitor electrolítico 4700 µF / 50 V (C1) | 4 | $13.00 | $52.00 | $2.60 |
| Electrónica | Regulador Step-Down LM2596 (respaldo) | 1 | $36.00 | $36.00 | $1.80 |
| Electrónica | Módulo de entrada IEC320 C14 AC 250 V 10 A con interruptor | 1 | $31.00 | $31.00 | $1.55 |
| Electrónica | Cable calibre 14 AWG grueso (5 m) | 1 | $100.00 | $100.00 | $5.00 |
| Mecánica | Rótulas M10 (articulaciones de barras de empuje) | 4 | $200.00 | $800.00 | $40.00 |
| Mecánica | Barra roscada M10 | 2 | $84.00 | $168.00 | $8.40 |
| **Total Compras en el Centro** | | **64** | — | **$2,648.50** | **$132.43** |

---

### 2.3. AliExpress (Actuación y Transmisión Principal — 62.26% del Prototipo)

Representa el núcleo electromecánico de mayor costo en el prototipo, al concentrar los motorreductores de alto torque y la junta universal de carga.

| Componente / Descripción | Cant. | Precio Unit. (MXN) | Subtotal (MXN) | Equivalente (USD) |
|:---|---:|---:|---:|---:|
| Reductor de Velocidad de Engranaje Helicoidal / Sinfín 200 W DC (NMRV040) | 2 | $4,400.00 | $8,800.00 | $440.00 |
| Eje de salida simple/doble para reductor | 2 | $390.00 | $780.00 | $39.00 |
| Acoplamiento universal (cardán central de carga) | 1 | $924.53 | $924.53 | $46.23 |
| **Total AliExpress** | **5** | — | **$10,504.53** | **$525.23** |

---

### 2.4. Directorio de Proveedores Evaluados para Corte Láser CNC y Metalmecánica

Para la fabricación de placas de refuerzo, manivelas y anclajes de acero al carbón cortados por láser CNC se contactó y evaluó a los siguientes proveedores industriales:

| Empresa | Teléfono / WhatsApp | Correo / Sitio Web | Ubicación / Notas |
|:---|:---|:---|:---|
| **Afiro** | 55 6725 0358 / 55 6725 0360 | ingenieria@afiro.com.mx · [afiro.com.mx](https://afiro.com.mx/) | Cuajimalpa, CDMX · Contacto inicial realizado |
| **Metal Workers** | 52 55 6194 5647 | — | Cayapos 16, Puerta Grande, Álvaro Obregón, CDMX |
| **Zarqui CNC** | 55 3310 4581 | [zarquicnc.com](https://zarquicnc.com/) | Solicitud de cotización enviada |
| **JLLASER** | 55 2465 0033 | ventas@jllaserdemexico.com · [jllaserdemexico.com](https://www.jllaserdemexico.com/) | Irapuato 255, CDMX |
| **Edra México** | 55 5685 2371 | ventas@edramexico.mx · [edramexico.mx](https://www.edramexico.mx/) | Isidro Serna 5 · Cotización solicitada vía web |
| **Tecma** | 55 4949 9218 | contacto@tecmamx.com · [tecmamx.com](https://tecmamx.com/) | Lázaro Cárdenas 20 · Contacto vía WhatsApp |

---

## 3. Justificación de Costos y Valuación de Ingeniería (Estándar Industrial EE. UU.)

El presupuesto del prototipo (**$16,873.03 MXN**) refleja exclusivamente la adquisición de componentes electrónicos y actuadores del banco académico. Al llevar el simulador **DELTA 2DOF** a un **equipo comercial llave en mano orientado a mejorar la experiencia de conducción y especializado en pruebas de vehículos de Fórmula 4 (F4)** para una escudería, academia de manejo o cliente externo, una cotización profesional debe integrar tres pilares: **hardware y periféricos grado competición**, **horas-hombre de ingeniería especializada de los 4 líderes de área** e **instalación con soporte técnico dedicado**.

### 3.1. Alcance de Hardware y Periféricos Comerciales F4

1. **Integración completa de hardware de control y potencia:** Electrónica validada del prototipo más microcontrolador ESP32, drivers BTS7960, corte láser CNC de gabinete acrílico, fresado de las 4 PCBs (principal, 2× protección KBPC-5010/C1 y auxiliar 12 V) y consumibles de ensamble industrial.
2. **Estructura mecánica certificada y ergonomía F4:** Perfil de aluminio estructural extruido (40×40 / 40×80), escuadras, tornillería T-nut, corte láser de placas de acero CNC (manivelas, base y soportes) y asiento deportivo tipo *bucket* con rieles ajustables y arnés de 4 puntos.
3. **Ecosistema de conducción Direct Drive (MOZA Racing):** Kit **MOZA Racing Direct Drive** (base de volante de transmisión directa, volante deportivo y pedalera metálica progresiva), indispensable para replicar la fidelidad de dirección y frenada de un monoplaza **Fórmula 4**.
4. **Inmersión en Realidad Virtual (Meta Quest 3):** Visor **Meta Quest 3** con cable Link de alta velocidad y correa ergonómica para sesiones continuas de práctica en pista sin fatiga.
5. **Respaldo eléctrico profesional (No-Break / UPS):** Unidad **UPS de 1500 VA / 900 W** con regulación automática de voltaje (AVR) y protección contra sobrecargas, evitando cortes bruscos que desenergicen la plataforma en plena prueba F4.

### 3.2. Valuación de Ingeniería de Desarrollo 0 → 1 (Costo NRE — Referencia Industrial EE. UU.)

En la industria de ingeniería mecatrónica, manufactura avanzada y simulación automotriz en **Estados Unidos**, los especialistas líderes (*Lead Engineers / Senior Consultants*) facturan entre **$84 y $98 USD/hora**. La siguiente tabla cuantifica el **valor económico del tiempo profesional (Ingeniería No Recurrente / NRE)** que representó desarrollar el simulador DELTA 2DOF **de cero a uno** (diseño de PCBs, arquitectura dual-core PID, estructura CAD/CNC y telemetría F4):

> **Nota financiera clave:** Esta valuación refleja el **valor de desarrollo inicial (0 → 1)** ya amortizado en la plataforma DELTA. **No se traslada como cargo directo a la cotización comercial por unidad**, ya que los diseños, firmware, PCBs y software ya están construidos y validados; en la propuesta comercial al cliente, el valor de los 4 líderes se engloba únicamente en la partida de **Instalación en Sitio, Puesta en Marcha y Soporte Técnico Especializado F4**.

<div style="overflow-x: auto; margin: 1rem 0 1.5rem 0;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88rem;">
    <thead>
      <tr style="background: #1e293b; color: #ffffff;">
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #0f172a;">Líder de Área / Especialidad</th>
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #0f172a;">Responsable DELTA</th>
        <th style="padding: 0.65rem; text-align: right; border: 1px solid #0f172a;">Tarifa Ref. EE. UU. (USD/hr)</th>
        <th style="padding: 0.65rem; text-align: right; border: 1px solid #0f172a;">Equiv. (MXN/hr)</th>
        <th style="padding: 0.65rem; text-align: center; border: 1px solid #0f172a;">Horas 0 → 1</th>
        <th style="padding: 0.65rem; text-align: right; border: 1px solid #0f172a;">Valuación (MXN)</th>
        <th style="padding: 0.65rem; text-align: right; border: 1px solid #0f172a;">Valuación (USD)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;"><strong>Líder de Electrónica, Control y Cinemática 2DOF</strong><br/><span style="font-size: 0.8rem; color: #475569;">Diseño de 3 PCBs, gabinete de control, sensado AS5600/DS18B20 y sintonización PID 1 kHz para dinámica F4</span></td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Sebastian de Jesus Enguilo Ruiz</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$98.00 USD</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,960.00</td>
        <td style="padding: 0.6rem; text-align: center; border: 1px solid #e2e8f0;">35 hrs</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$68,600.00</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$3,430.00</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;"><strong>Líder de Manufactura Mecánica y Estructura</strong><br/><span style="font-size: 0.8rem; color: #475569;">Ensamble de chasis estructural, ergonomía de puesto de conducción F4, montaje de asiento y rigidez</span></td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Elías Santiago Jiménez Hernández</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$84.00 USD</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,680.00</td>
        <td style="padding: 0.6rem; text-align: center; border: 1px solid #e2e8f0;">25 hrs</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$42,000.00</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$2,100.00</td>
      </tr>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;"><strong>Líder de Manufactura, Prototipado 3D y Transmisión</strong><br/><span style="font-size: 0.8rem; color: #475569;">Modelado CAD 3D, corte láser de acero CNC, impresión 3D, manivelas y barras de sujeción (push-rods)</span></td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Jose Adrian Bazaldua Huerta</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$84.00 USD</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,680.00</td>
        <td style="padding: 0.6rem; text-align: center; border: 1px solid #e2e8f0;">25 hrs</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$42,000.00</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$2,100.00</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;"><strong>Líder de Software y Telemetría de Simulación</strong><br/><span style="font-size: 0.8rem; color: #475569;">Telemetría Assetto Corsa F4, puente MQTT/Serial, mapeo de consignas angulares y panel interactivo</span></td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Fernando Pérez González</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$98.00 USD</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,960.00</td>
        <td style="padding: 0.6rem; text-align: center; border: 1px solid #e2e8f0;">35 hrs</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$68,600.00</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$3,430.00</td>
      </tr>
    </tbody>
    <tfoot>
      <tr style="background: #f1f5f9;">
        <td colspan="4" style="padding: 0.65rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 700;">VALUACIÓN TOTAL DE DESARROLLO 0 → 1 (NRE — REFERENCIA)</td>
        <td style="padding: 0.65rem; text-align: center; border: 1px solid #cbd5e1; font-weight: 700;">120 hrs</td>
        <td style="padding: 0.65rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 800; white-space: nowrap;">$221,200.00 MXN</td>
        <td style="padding: 0.65rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 800; white-space: nowrap;">$11,060.00 USD</td>
      </tr>
    </tfoot>
  </table>
</div>

---

## 4. Cotización Formal y Corrida Financiera Empresarial

<div class="latex-box" style="border-left: 5px solid #E00034; background: #ffffff; padding: 1.5rem; margin: 1.5rem 0;">

  <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 1rem; border-bottom: 2px solid #E00034; padding-bottom: 1rem; margin-bottom: 1.2rem;">
    <div>
      <div style="font-size: 1.35rem; font-weight: 800; color: #1a1a1a;">DELTA MOTION SYSTEMS · INGENIERÍA 2DOF (FÓRMULA 4)</div>
      <div style="font-size: 0.88rem; color: #555;">Simuladores de Carreras 2DOF para Pruebas y Entrenamiento F4 · Ciudad de México</div>
    </div>
    <div style="text-align: right; font-size: 0.88rem; color: #334155;">
      <div><strong>Folio:</strong> COT-DELTA-2026-001</div>
      <div><strong>Moneda:</strong> MXN (Equiv. USD @ $20.00)</div>
      <div><strong>Vigencia:</strong> 30 días naturales</div>
    </div>
  </div>

  <h3 style="margin-top: 0.5rem; color: #1a1a1a;">Propuesta Económica — Simulador de Carreras «DELTA 2DOF Pro · Edición Fórmula 4 (F4)» (Llave en Mano)</h3>

  <div style="overflow-x: auto; margin: 1rem 0;">
    <table style="width: 100%; border-collapse: collapse; font-size: 0.9rem;">
      <thead>
        <tr style="background: #E00034; color: #ffffff;">
          <th style="padding: 0.65rem; text-align: center; border: 1px solid #b00028; width: 7%;">Partida</th>
          <th style="padding: 0.65rem; text-align: left; border: 1px solid #b00028; width: 49%;">Concepto y Alcance Técnico Incluido</th>
          <th style="padding: 0.65rem; text-align: center; border: 1px solid #b00028; width: 6%;">Cant.</th>
          <th style="padding: 0.65rem; text-align: right; border: 1px solid #b00028; width: 13%;">P. Unit. (MXN)</th>
          <th style="padding: 0.65rem; text-align: right; border: 1px solid #b00028; width: 13%;">Importe (MXN)</th>
          <th style="padding: 0.65rem; text-align: right; border: 1px solid #b00028; width: 12%;">Equiv. (USD)</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">01</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Sistema de Actuación 2DOF y Gabinete de Control Electrónico DELTA</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">2× motorreductores NMRV040 200W DC, ejes, acoplamiento universal, rótulas M10, 2× fuentes conmutadas 24V/30A, 2× drivers BTS7960, ESP32 Dual-Core, 4 PCBs CNC (principal, 2× protección KBPC-5010/C1, auxiliar 12V), encoders AS5600, sondas DS18B20, relé 12V, step-down LM2596, conectores GX-16/XT60, paro de emergencia, iluminación WS2815 y gabinete de acrílico + impresión 3D.</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$25,900.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$25,900.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,295.00</td>
        </tr>
        <tr style="background: #f8fafc;">
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">02</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Estructura Mecánica, Chasis de Aluminio, Corte Láser CNC y Asiento Deportivo F4</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Perfiles de aluminio estructural 40×40 y 40×80 con escuadras y tornillería T-nut, corte láser de placas de acero CNC (base, refuerzos y manivelas), asiento deportivo tipo <em>bucket</em> con correderas y arnés de 4 puntos.</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$23,100.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$23,100.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,155.00</td>
        </tr>
        <tr>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">03</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Periféricos de Conducción Direct Drive — Ecosistema MOZA Racing</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Bundle MOZA Racing Direct Drive (base de motor directo, volante deportivo con levas metálicas y pedalera metálica de alta precisión calibrada para frenada de monoplaza Fórmula 4).</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$20,300.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$20,300.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,015.00</td>
        </tr>
        <tr style="background: #f8fafc;">
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">04</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Sistema de Realidad Virtual Inmersiva — Meta Quest 3</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Visor Meta Quest 3, cable Link de alta velocidad (5 m) y correa ergonómica de sujeción balanceada para sesiones continuas de entrenamiento en circuito.</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$17,500.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$17,500.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$875.00</td>
        </tr>
        <tr>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">05</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Sistema de Respaldo Eléctrico y Protección — No-Break / UPS</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Unidad UPS interactiva de 1500 VA / 900 W con regulación automática de voltaje (AVR) y supresor de picos para protección ante cortes de energía y apagado seguro del gabinete.</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$4,900.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$4,900.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$245.00</td>
        </tr>
        <tr style="background: #f8fafc;">
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">06</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Suite de Software DELTA, Telemetría F4 (Assetto Corsa) y Sintonización PID</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Licenciamiento e integración de puente de telemetría (Assetto Corsa F4 → MQTT/Serial), panel web interactivo de diagnóstico/control, perfiles de circuitos F4 y ajuste fino de controladores PID @ 1 kHz.</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$8,400.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$8,400.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$420.00</td>
        </tr>
        <tr>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">07</td>
          <td style="padding: 0.65rem; border: 1px solid #e2e8f0;">
            <strong>Instalación en Sitio, Puesta en Marcha y Soporte Técnico Especializado F4</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Traslado en CDMX y Área Metropolitana, ensamble integral en sitio, nivelación, calibración de ceros magnéticos AS5600, pruebas de seguridad (E-Stop), capacitación operativa y <strong>soporte técnico especializado F4</strong> impartido directamente por los líderes de área (ajuste de perfiles de circuito, telemetría y mantenimiento preventivo).</span>
          </td>
          <td style="padding: 0.65rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$25,900.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$25,900.00</td>
          <td style="padding: 0.65rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$1,295.00</td>
        </tr>
      </tbody>
      <tfoot>
        <tr style="background: #f1f5f9;">
          <td colspan="4" style="padding: 0.7rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 700;">SUBTOTAL EQUIPO LLAVE EN MANO F4 (SIN IVA)</td>
          <td style="padding: 0.7rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 700; white-space: nowrap;">$126,000.00</td>
          <td style="padding: 0.7rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 700; white-space: nowrap;">$6,300.00</td>
        </tr>
        <tr style="background: #f8fafc;">
          <td colspan="4" style="padding: 0.7rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 600;">IVA (16% — México)</td>
          <td style="padding: 0.7rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 600; white-space: nowrap;">$20,160.00</td>
          <td style="padding: 0.7rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 600; white-space: nowrap;">$1,008.00</td>
        </tr>
        <tr style="background: #fff0f2; color: #b00028;">
          <td colspan="4" style="padding: 0.85rem; text-align: right; border: 1px solid #f5c2c7; font-weight: 800; font-size: 1rem;">TOTAL COTIZACIÓN FORMAL (IVA INCLUIDO)</td>
          <td style="padding: 0.85rem; text-align: right; border: 1px solid #f5c2c7; font-weight: 800; font-size: 1rem; white-space: nowrap;">$146,160.00 MXN</td>
          <td style="padding: 0.85rem; text-align: right; border: 1px solid #f5c2c7; font-weight: 800; font-size: 1rem; white-space: nowrap;">$7,308.00 USD</td>
        </tr>
      </tfoot>
    </table>
  </div>

  <h4 style="margin-top: 1.5rem; color: #1a1a1a;">Partida Opcional (Si el cliente no dispone de estación de cómputo propia)</h4>

  <div style="overflow-x: auto; margin: 0.75rem 0 1.25rem 0;">
    <table style="width: 100%; border-collapse: collapse; font-size: 0.88rem;">
      <thead>
        <tr style="background: #334155; color: #ffffff;">
          <th style="padding: 0.6rem; text-align: center; border: 1px solid #1e293b; width: 10%;">Partida</th>
          <th style="padding: 0.6rem; text-align: left; border: 1px solid #1e293b; width: 50%;">Concepto Opcional</th>
          <th style="padding: 0.6rem; text-align: center; border: 1px solid #1e293b; width: 6%;">Cant.</th>
          <th style="padding: 0.6rem; text-align: right; border: 1px solid #1e293b; width: 11%;">P. Unit. (MXN)</th>
          <th style="padding: 0.6rem; text-align: right; border: 1px solid #1e293b; width: 12%;">Total + IVA (MXN)</th>
          <th style="padding: 0.6rem; text-align: right; border: 1px solid #1e293b; width: 11%;">Equiv. (USD)</th>
        </tr>
      </thead>
      <tbody>
        <tr style="background: #f8fafc;">
          <td style="padding: 0.6rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">OPT-01</td>
          <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">
            <strong>Estación PC Gamer VR-Ready</strong><br/>
            <span style="font-size: 0.82rem; color: #475569;">Procesador gama alta, 32 GB RAM, SSD NVMe 1 TB, GPU dedicada RTX serie 4070, configurada con Assetto Corsa y drivers VR.</span>
          </td>
          <td style="padding: 0.6rem; text-align: center; border: 1px solid #e2e8f0;">1</td>
          <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; white-space: nowrap;">$35,000.00</td>
          <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$40,600.00 MXN</td>
          <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700; white-space: nowrap;">$2,030.00 USD</td>
        </tr>
      </tbody>
    </table>
  </div>

  <hr style="border: none; border-top: 1px solid #e2e8f0; margin: 1.25rem 0;" />

  <h3 style="margin-top: 0.5rem; color: #1a1a1a;">Condiciones Comerciales y Garantía</h3>
  <ul style="margin: 0.5rem 0 0 0; padding-left: 1.25rem; font-size: 0.9rem; color: #334155; line-height: 1.55;">
    <li><strong>Forma de pago:</strong> 50% de anticipo al confirmar la orden de compra, 30% contra evidencia de ensamble y pruebas en banco de laboratorio, y 20% restante contra entrega, instalación y firma de acta de aceptación en sitio.</li>
    <li><strong>Tiempo de fabricación y entrega:</strong> 4 a 6 semanas hábiles a partir de la recepción del anticipo.</li>
    <li><strong>Garantía:</strong> 12 meses contra defectos de fabricación en estructura metálica, gabinete de control y PCBs propias; garantía directa de fabricante en periféricos MOZA Racing, Meta Quest 3 y UPS.</li>
    <li><strong>Soporte técnico:</strong> Incluye 30 días de acompañamiento remoto para ajuste de perfiles de pista y telemetría posteriores a la puesta en marcha.</li>
    <li><strong>Requisitos del sitio:</strong> Contacto eléctrico polarizado de 120 V AC / 20 A con tierra física verificada y espacio libre mínimo de 2.2 m × 1.6 m.</li>
  </ul>

</div>

---

## 5. Modelos de Negocio y Esquemas de Comercialización

Además de la venta unitaria, **DELTA 2DOF Pro** está concebido para operar bajo **tres modalidades comerciales escalables**, adaptadas tanto a clientes B2B (academias y escuderías de Fórmula 4) como a la operación de centros propios de simulación de alta afluencia:

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; margin: 1.4rem 0;">

  <div class="latex-box" style="margin: 0; border-top: 4px solid #E00034; background: #ffffff;">
    <div style="font-size: 0.75rem; font-weight: 700; text-transform: uppercase; color: #E00034;">Modelo de Negocio 1 · Local Propio</div>
    <h4 style="margin: 0.25rem 0 0.5rem 0; color: #1a1a1a;">Centro / Lounge F4 (20 Unidades)</h4>
    <div style="font-size: 1.25rem; font-weight: 800; color: #1a1a1a; margin-bottom: 0.5rem;">$250 MXN <span style="font-size: 0.8rem; font-weight: 500; color: #64748b;">/ sesión 30 min</span></div>
    <p style="font-size: 0.86rem; color: #475569; margin: 0;">Operación de local propio con <strong>20 cabinas DELTA 2DOF</strong> gestionadas mediante la <strong>App Móvil ApexMotion 2DOF</strong> (agenda digital y desbloqueo por <strong>código QR</strong>). ROI estimado de <strong>4 a 10 meses</strong> según ocupación (20%–35%).</p>
  </div>

  <div class="latex-box" style="margin: 0; border-top: 4px solid #0366d6; background: #ffffff;">
    <div style="font-size: 0.75rem; font-weight: 700; text-transform: uppercase; color: #0366d6;">Opción 2 · Arrendamiento B2B</div>
    <h4 style="margin: 0.25rem 0 0.5rem 0; color: #1a1a1a;">Renta Mensual (Academias / Escuderías)</h4>
    <div style="font-size: 1.25rem; font-weight: 800; color: #1a1a1a; margin-bottom: 0.5rem;">$19,500 MXN <span style="font-size: 0.8rem; font-weight: 500; color: #64748b;">/ mes + IVA</span></div>
    <p style="font-size: 0.86rem; color: #475569; margin: 0;">($22,620 MXN IVA incl. / $1,131 USD/mes). Equipo completo sin descapitalización inicial, mantenimiento preventivo, soporte directo de los 4 líderes y <strong>opción a compra</strong> acreditando hasta el 40% de rentas.</p>
  </div>

  <div class="latex-box" style="margin: 0; border-top: 4px solid #16a34a; background: #ffffff;">
    <div style="font-size: 0.75rem; font-weight: 700; text-transform: uppercase; color: #16a34a;">Opción 3 · Venta Directa</div>
    <h4 style="margin: 0.25rem 0 0.5rem 0; color: #1a1a1a;">Compra Llave en Mano F4</h4>
    <div style="font-size: 1.25rem; font-weight: 800; color: #1a1a1a; margin-bottom: 0.5rem;">$146,160 MXN <span style="font-size: 0.8rem; font-weight: 500; color: #64748b;">IVA incl.</span></div>
    <p style="font-size: 0.86rem; color: #475569; margin: 0;">($126,000 MXN + IVA / $7,308 USD). Propiedad total, 12 meses de garantía, instalación en sitio y recuperación de inversión equivalente a <strong>~2 jornadas reales de pista F4</strong> ahorradas.</p>
  </div>

</div>

### 5.1. Modelo de Negocio 1: Corrida Financiera de Local Propio (20 Unidades + App Móvil QR)

Este esquema aprovecha el auge del *simracing* y del automovilismo (Fórmula 1 / Fórmula 4 en México) instalando un **centro comercial de simulación con 20 unidades DELTA 2DOF**, dirigido a pilotos junior en formación, entusiastas del automovilismo, ligas universitarias y grupos corporativos.

Toda la operación del local se automatiza a través del repositorio independiente **[ApexMotion 2DOF App](https://github.com/SebasEng/apexmotion-2dof-app)** (React Native + Supabase + MQTT):
- El cliente inicia sesión con Google, elige su cabina (`CAB-01` a `CAB-20`), fecha, horario y duración.
- Al llegar al local, **escanea el código QR físico de la cabina**; el sistema valida su reserva vigente en Supabase y habilita automáticamente la cabina y su mesa de control (modo F4, telemetría 3D en vivo, iluminación WS2815 y paro de seguridad remoto).

<div style="overflow-x: auto; margin: 1rem 0 1.5rem 0;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88rem;">
    <thead>
      <tr style="background: #1e293b; color: #ffffff;">
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #0f172a;">Concepto Financiero (Local de 20 Cabinas DELTA 2DOF)</th>
        <th style="padding: 0.65rem; text-align: right; border: 1px solid #0f172a;">Escenario Conservador (20% ocup.)</th>
        <th style="padding: 0.65rem; text-align: right; border: 1px solid #0f172a;">Escenario Objetivo (35% ocup.)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">
          <strong>CAPEX — Flota de 20 unidades DELTA 2DOF</strong><br/>
          <span style="font-size: 0.8rem; color: #64748b;"><em>Costo directo por volumen: ~$79,000 MXN c/u</em></span>
        </td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0;">$1,580,000 MXN<br/><span style="font-size: 0.8rem; color: #64748b;">($79,000 USD)</span></td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0;">$1,580,000 MXN<br/><span style="font-size: 0.8rem; color: #64748b;">($79,000 USD)</span></td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;"><strong>CAPEX — Adecuación de local, red eléctrica/UPS, mobiliario y lanzamiento</strong></td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0;">$420,000 MXN<br/><span style="font-size: 0.8rem; color: #64748b;">($21,000 USD)</span></td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0;">$420,000 MXN<br/><span style="font-size: 0.8rem; color: #64748b;">($21,000 USD)</span></td>
      </tr>
      <tr style="background: #f1f5f9;">
        <td style="padding: 0.65rem; border: 1px solid #cbd5e1; font-weight: 700;">INVERSIÓN INICIAL TOTAL (CAPEX)</td>
        <td style="padding: 0.65rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 800;">$2,000,000 MXN<br/><span style="font-size: 0.8rem; font-weight: 600; color: #475569;">($100,000 USD)</span></td>
        <td style="padding: 0.65rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 800;">$2,000,000 MXN<br/><span style="font-size: 0.8rem; font-weight: 600; color: #475569;">($100,000 USD)</span></td>
      </tr>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">
          <strong>Horas vendidas / mes</strong><br/>
          <span style="font-size: 0.8rem; color: #64748b;"><em>20 cabinas × 10 h/día × 26 días × % ocupación</em></span>
        </td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 600;">1,040 horas / mes</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 600;">1,820 horas / mes</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">
          <strong>Ingresos Mensuales Brutos</strong><br/>
          <span style="font-size: 0.8rem; color: #64748b;"><em>Tarifa $250 MXN / 30 min = $500 MXN / hora</em></span>
        </td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">$520,000 MXN<br/><span style="font-size: 0.8rem; font-weight: 500; color: #64748b;">($26,000 USD)</span></td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">$910,000 MXN<br/><span style="font-size: 0.8rem; font-weight: 500; color: #64748b;">($45,500 USD)</span></td>
      </tr>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">
          <strong>OPEX Mensual Estimado</strong><br/>
          <span style="font-size: 0.8rem; color: #64748b;"><em>Renta local CDMX $120k · Nómina $110k · Luz/red $35k · Manto./mkt $55k</em></span>
        </td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0;">-$320,000 MXN<br/><span style="font-size: 0.8rem; color: #64748b;">(-$16,000 USD)</span></td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #e2e8f0;">-$320,000 MXN<br/><span style="font-size: 0.8rem; color: #64748b;">(-$16,000 USD)</span></td>
      </tr>
      <tr style="background: #f0fff4; color: #166534;">
        <td style="padding: 0.7rem; border: 1px solid #bbf7d0; font-weight: 800;">UTILIDAD OPERATIVA MENSUAL ESTIMADA (EBITDA)</td>
        <td style="padding: 0.7rem; text-align: right; border: 1px solid #bbf7d0; font-weight: 800;">$200,000 MXN ($10,000 USD)</td>
        <td style="padding: 0.7rem; text-align: right; border: 1px solid #bbf7d0; font-weight: 800;">$590,000 MXN ($29,500 USD)</td>
      </tr>
      <tr style="background: #fff0f2; color: #b00028;">
        <td style="padding: 0.7rem; border: 1px solid #f5c2c7; font-weight: 800;">RETORNO DE INVERSIÓN ESTIMADO (PAYBACK)</td>
        <td style="padding: 0.7rem; text-align: right; border: 1px solid #f5c2c7; font-weight: 800;">~10.0 meses</td>
        <td style="padding: 0.7rem; text-align: right; border: 1px solid #f5c2c7; font-weight: 800;">~3.4 a 5.0 meses</td>
      </tr>
    </tbody>
  </table>
</div>

### 5.2. Opción 2: Renta Mensual B2B para Academias y Escuderías F4

Pensada para **academias de karting/F4, universidades y escuderías** que desean incorporar entrenamiento en simulador sin desembolsar capital inicial (gasto operativo deducible):

- **Renta mensual por unidad:** **$19,500.00 MXN + IVA** (**$22,620.00 MXN IVA incl.** / **$1,131.00 USD/mes**), contrato mínimo de 6 meses.
- **Descuento por flotilla (3+ unidades):** 10% de descuento en la renta mensual.
- **Incluye:** Plataforma 2DOF completa con MOZA Direct Drive, Meta Quest 3, UPS, integración F4, mantenimiento preventivo mensual y soporte técnico prioritario por los 4 líderes de área.
- **Opción a compra:** Si la academia decide adquirir definitivamente el equipo al término del contrato, se acredita hasta el **40% de las rentas pagadas** hacia el valor de compra llave en mano.

### 5.3. Opción 3: Compra Directa Llave en Mano

Detallada en la **Sección 4 (`COT-DELTA-2026-001`)** por **$126,000.00 MXN + IVA** (**$146,160.00 MXN IVA incluido** / **$7,308.00 USD**). Frente a un costo promedio de **$60,000 a $120,000 MXN por jornada real de pista en Fórmula 4**, el cliente amortiza la inversión completa en **~2 días de pruebas ahorrados**.

---

## 6. Benchmark Comparativo del Mercado (DELTA vs. Competencia)

Para demostrar la competitividad de **DELTA 2DOF Pro (Edición Fórmula 4)** frente a las alternativas disponibles actualmente para un cliente en México:

<div style="overflow-x: auto; margin: 1rem 0 1.5rem 0;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88rem;">
    <thead>
      <tr style="background: #1e293b; color: #ffffff;">
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #0f172a; width: 22%;">Factor de Evaluación</th>
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #0f172a; width: 24%;">Simulador Estático Comercial</th>
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #0f172a; width: 26%;">2DOF / 3DOF Importado<br/><small style="font-weight:400;">(D-BOX / NLR / DOF Reality + periféricos)</small></th>
        <th style="padding: 0.65rem; text-align: left; border: 1px solid #b00028; background: #E00034; width: 28%;">DELTA 2DOF Pro (Fórmula 4)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0; font-weight: 700;">Precio Llave en Mano</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">$50,000 – $70,000 MXN</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">$260,000 – $500,000+ MXN<br/><small style="color:#64748b;">(+ flete internacional y aduanas)</small></td>
        <td style="padding: 0.6rem; border: 1px solid #f5c2c7; background: #fff5f7; font-weight: 700; color: #b00028;">$146,160 MXN IVA incl.<br/><small>($7,308 USD · Hasta 55% menor costo)</small></td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0; font-weight: 700;">Retroalimentación Física (Pitch / Roll)</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Nula (solo visual)</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Sí (2DOF / 3DOF)</td>
        <td style="padding: 0.6rem; border: 1px solid #f5c2c7; background: #fff5f7; font-weight: 600;">Sí · Lazo PID 1 kHz (~7–11 ms · 0% mareo VR)</td>
      </tr>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0; font-weight: 700;">Periféricos (Direct Drive + VR + UPS)</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Generalmente se venden aparte</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">No incluidos en precio base del actuador</td>
        <td style="padding: 0.6rem; border: 1px solid #f5c2c7; background: #fff5f7; font-weight: 600;">MOZA Direct Drive + Meta Quest 3 + UPS incluidos</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0; font-weight: 700;">App Móvil con Agenda y QR (Locales)</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">No incluye</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Software propietario cerrado / licencias anuales</td>
        <td style="padding: 0.6rem; border: 1px solid #f5c2c7; background: #fff5f7; font-weight: 600;">ApexMotion 2DOF propia (reservas, QR y control 3D)</td>
      </tr>
      <tr>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0; font-weight: 700;">Soporte Técnico y Refacciones</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Básico / terceros</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Extranjero (semanas de espera y envío en USD)</td>
        <td style="padding: 0.6rem; border: 1px solid #f5c2c7; background: #fff5f7; font-weight: 600;">Directo en CDMX por los 4 líderes · Refacciones locales</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0; font-weight: 700;">Esquemas de Renta B2B / Local</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Poco atractivo comercialmente</td>
        <td style="padding: 0.6rem; border: 1px solid #e2e8f0;">Solo compra de contado</td>
        <td style="padding: 0.6rem; border: 1px solid #f5c2c7; background: #fff5f7; font-weight: 600;">Compra, Renta Mensual B2B y Modelo Local 20 u.</td>
      </tr>
    </tbody>
  </table>
</div>

---

## 7. Consumo Eléctrico y Costo Operativo Mensual con CFE (México)

Con base en las mediciones experimentales obtenidas en las pruebas continuas de 2 horas (**5 – 8 A pico por motor a 24 V DC**), se calcula la demanda eléctrica real de una estación **DELTA 2DOF Pro** operando en México bajo tarifas vigentes de la **Comisión Federal de Electricidad (CFE)**.

### 7.1. Desglose de Potencia Real por Estación (1 Simulador Completo)

<div style="overflow-x: auto; margin: 1rem 0 1.4rem 0;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.88rem;">
    <thead>
      <tr style="background: #1e293b; color: #ffffff;">
        <th style="padding: 0.6rem; text-align: left; border: 1px solid #0f172a;">Subsistema</th>
        <th style="padding: 0.6rem; text-align: left; border: 1px solid #0f172a;">Base de Cálculo Real</th>
        <th style="padding: 0.6rem; text-align: right; border: 1px solid #0f172a;">Potencia Promedio (AC)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Actuadores 2DOF + Fuentes 24 V / 30 A</strong></td>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;">2 motores × 24 V × 6.0 A prom. (picos 8 A) ÷ 85% eficiencia</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">~339 W</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Gabinete de Control y Etapa 12 V</strong></td>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;">ESP32, 2× ventiladores 12 V, 2× tiras LED WS2815 y relé</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">~35 W</td>
      </tr>
      <tr style="background: #f1f5f9;">
        <td style="padding: 0.6rem; border: 1px solid #cbd5e1; font-weight: 700;">Subtotal Plataforma 2DOF + Gabinete (sin PC)</td>
        <td style="padding: 0.6rem; border: 1px solid #cbd5e1; font-size: 0.82rem; color: #475569;">Equivalente a <strong>0.38 kWh por hora de uso</strong></td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #cbd5e1; font-weight: 800;">~374 W (0.38 kW)</td>
      </tr>
      <tr>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Periféricos Direct Drive y Realidad Virtual</strong></td>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;">MOZA Racing Direct Drive (~60 W) + Meta Quest 3 (~15 W)</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">~75 W</td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Estación PC Gamer VR-Ready</strong></td>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;">GPU RTX + CPU ejecutando Assetto Corsa + VR continuo</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">~350 W</td>
      </tr>
      <tr style="background: #fff0f2; color: #b00028;">
        <td style="padding: 0.65rem; border: 1px solid #f5c2c7; font-weight: 800;">TOTAL ESTACIÓN COMPLETA OPERATIVA</td>
        <td style="padding: 0.65rem; border: 1px solid #f5c2c7; font-size: 0.82rem;"><strong>0.80 kWh por hora de práctica</strong> (~$3.60 MXN/h comercial CFE)</td>
        <td style="padding: 0.65rem; text-align: right; border: 1px solid #f5c2c7; font-weight: 800;">~799 W (0.80 kW)</td>
      </tr>
    </tbody>
  </table>
</div>

### 7.2. Proyección de Consumo y Costo Mensual CFE por Escenario de Práctica

Se consideran dos tarifas de referencia de **CFE en México (CDMX, IVA incluido)**:
- **Tarifa Doméstica 1 (uso residencial / hogar):** promedio referencial **$1.50 MXN / kWh** *(nota: en tarifa DAC sin subsidio el costo asciende a ~$6.50 MXN / kWh)*.
- **Tarifa Comercial PDBT (academias, escuderías y locales comerciales):** referencia **$4.50 MXN / kWh**.

<div style="overflow-x: auto; margin: 1rem 0 1.4rem 0;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.86rem;">
    <thead>
      <tr style="background: #E00034; color: #ffffff;">
        <th style="padding: 0.6rem; text-align: left; border: 1px solid #b00028;">Escenario de Práctica / Operación</th>
        <th style="padding: 0.6rem; text-align: center; border: 1px solid #b00028;">Uso Mensual</th>
        <th style="padding: 0.6rem; text-align: right; border: 1px solid #b00028;">Solo 2DOF<br/><small>(0.38 kW)</small></th>
        <th style="padding: 0.6rem; text-align: right; border: 1px solid #b00028;">Estación Total<br/><small>(0.80 kW)</small></th>
        <th style="padding: 0.6rem; text-align: right; border: 1px solid #b00028;">Costo CFE Doméstica<br/><small>($1.50/kWh)</small></th>
        <th style="padding: 0.6rem; text-align: right; border: 1px solid #b00028;">Costo CFE Comercial<br/><small>PDBT ($4.50/kWh)</small></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Piloto particular (práctica ligera)</strong><br/><span style="font-size: 0.78rem; color: #64748b;"><em>2 h/día · 20 días al mes</em></span></td>
        <td style="padding: 0.55rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">40 h / mes</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">15.2 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">32.0 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">$48.00 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($2.40 USD)</span></td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">$144.00 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($7.20 USD)</span></td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Entrenamiento F4 (Academia / Escudería)</strong><br/><span style="font-size: 0.78rem; color: #64748b;"><em>4 h/día · 26 días al mes</em></span></td>
        <td style="padding: 0.55rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">104 h / mes</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">39.5 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">83.2 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">$124.80 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($6.24 USD)</span></td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">$374.40 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($18.72 USD)</span></td>
      </tr>
      <tr>
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Uso comercial intensivo (1 cabina)</strong><br/><span style="font-size: 0.78rem; color: #64748b;"><em>8 h/día · 26 días al mes</em></span></td>
        <td style="padding: 0.55rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">208 h / mes</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">79.0 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">166.4 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">$249.60 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($12.48 USD)</span></td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">$748.80 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($37.44 USD)</span></td>
      </tr>
      <tr style="background: #f8fafc;">
        <td style="padding: 0.55rem; border: 1px solid #e2e8f0;"><strong>Mes completo continuo (1 cabina)</strong><br/><span style="font-size: 0.78rem; color: #64748b;"><em>10 h/día · 30 días al mes</em></span></td>
        <td style="padding: 0.55rem; text-align: center; border: 1px solid #e2e8f0; font-weight: 700;">300 h / mes</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">114.0 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">240.0 kWh</td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0;">$360.00 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($18.00 USD)</span></td>
        <td style="padding: 0.55rem; text-align: right; border: 1px solid #e2e8f0; font-weight: 700;">$1,080.00 MXN<br/><span style="font-size: 0.76rem; color: #64748b;">($54.00 USD)</span></td>
      </tr>
      <tr style="background: #f0fff4; color: #166534;">
        <td style="padding: 0.6rem; border: 1px solid #bbf7d0;"><strong>Local Comercial (20 cabinas · 35% ocup.)</strong><br/><span style="font-size: 0.78rem; color: #15803d;"><em>Modelo de Negocio 1 · 1,820 h vendidas/mes</em></span></td>
        <td style="padding: 0.6rem; text-align: center; border: 1px solid #bbf7d0; font-weight: 800;">1,820 h / mes</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #bbf7d0; font-weight: 700;">691.6 kWh</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #bbf7d0; font-weight: 800;">1,456.0 kWh</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #bbf7d0;">N/A (Comercial)</td>
        <td style="padding: 0.6rem; text-align: right; border: 1px solid #bbf7d0; font-weight: 800;">$6,552.00 MXN<br/><span style="font-size: 0.76rem;">($327.60 USD)</span></td>
      </tr>
    </tbody>
  </table>
</div>

> **Conclusión de eficiencia operativa:** Operar una estación completa de simulación DELTA 2DOF F4 cuesta apenas **$3.60 MXN por hora** en tarifa comercial CFE PDBT (**$1.71 MXN/hora** si se contabiliza únicamente la plataforma 2DOF sin PC). Incluso operando **un mes entero de forma intensiva (208–300 horas/mes)**, el recibo eléctrico es de apenas **$749 a $1,080 MXN/mes**, representando menos del **1%** frente a los ingresos de operación o al costo de una sola jornada real en autódromo.

</div>
