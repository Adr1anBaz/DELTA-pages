---
title: Práctica 2 - RTT WiFi vs Bluetooth
parent: Prácticas
nav_order: 2
---

# Práctica 2: RTT WiFi vs Bluetooth

**Integrantes:** Sebastian de Jesus Enguilo Ruiz · Jose Adrian Bazaldua Huerta  
*Universidad Iberoamericana CDMX*

## Objetivo y método

Se comparó el tiempo de ida y vuelta (*round-trip time*, RTT) de WiFi y Bluetooth en cuatro escenarios: base, a 1 metro, a 10 metros y con obstáculo. Cada registro conserva las mediciones en microsegundos (µs); también se muestra el promedio convertido a milisegundos (ms) para facilitar la comparación.

Solo se usaron como RTT las líneas con el formato `RTT (us): valor`. Los paquetes perdidos se contabilizaron por separado y no entraron en el promedio, la desviación estándar ni los cuartiles. La varianza empleada para las gráficas y el análisis es la **varianza poblacional**, pues resume todas las mediciones registradas en cada archivo.

Un extracto de `test1_wifi` ilustra la separación entre ambos tipos de entrada:

```text
Iteracion: 1 | RTT (us): 33611
Iteracion: 14 | Paquete Perdido
Iteracion: 15 | RTT (us): 519
```

## Resultados completos

| Archivo | Escenario | Tecnología | Muestras | Perdidos | Pérdida (%) | Promedio (µs) | Promedio (ms) | Desv. est. (µs) | Mín. (µs) | Q1 (µs) | Mediana (µs) | Q3 (µs) | Máx. (µs) |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `test1_blue` | Base | Bluetooth | 100 | 0 | 0.00 | 31403.19 | 31.40 | 6313.32 | 19544 | 33720.00 | 34443.00 | 34962.50 | 49131 |
| `test1_wifi` | Base | WiFi | 99 | 1 | 0.98 | 2439.22 | 2.44 | 5982.94 | 519 | 529.50 | 534.00 | 538.00 | 33611 |
| `test1metro_blue` | 1 metro | Bluetooth | 100 | 0 | 0.00 | 31737.63 | 31.74 | 10395.21 | 19296 | 19696.00 | 34058.00 | 34396.00 | 49763 |
| `test1metro_wifi` | 1 metro | WiFi | 99 | 1 | 0.98 | 831.31 | 0.83 | 1994.17 | 539 | 546.00 | 549.00 | 550.00 | 16988 |
| `test10metro_blue` | 10 metros | Bluetooth | 100 | 0 | 0.00 | 34395.72 | 34.40 | 11677.19 | 19209 | 33859.00 | 34089.00 | 34354.50 | 94673 |
| `test10metro_wifi` | 10 metros | WiFi | 98 | 2 | 1.96 | 1039.58 | 1.04 | 4839.80 | 537 | 544.00 | 546.00 | 549.00 | 48706 |
| `testobs_blue` | Obstáculo | Bluetooth | 100 | 0 | 0.00 | 29314.31 | 29.31 | 6764.51 | 19479 | 19726.00 | 33914.00 | 34188.00 | 34454 |
| `testobs_wifi` | Obstáculo | WiFi | 100 | 0 | 0.00 | 8699.56 | 8.70 | 5351.72 | 3436 | 4780.00 | 7013.00 | 10980.00 | 38482 |

### Promedios de RTT

![Promedios de RTT]({{ '/assets/practicas/pr2/promedios_rtt.svg' | relative_url }})

### Varianza poblacional del RTT

![Varianza de RTT]({{ '/assets/practicas/pr2/varianza_rtt.svg' | relative_url }})

### Paquetes perdidos

![Paquetes perdidos]({{ '/assets/practicas/pr2/paquetes_perdidos.svg' | relative_url }})

### Cajas y bigotes por corrida

![Caja y bigotes por experimento]({{ '/assets/practicas/pr2/caja_bigotes_experimentos.svg' | relative_url }})

### Cajas y bigotes por tecnología

![Caja y bigotes por tecnología]({{ '/assets/practicas/pr2/caja_bigotes_tecnologia.svg' | relative_url }})

### Cajas y bigotes por escenario

![Caja y bigotes por escenario]({{ '/assets/practicas/pr2/caja_bigotes_escenarios.svg' | relative_url }})

## Análisis

WiFi fue más rápido en los cuatro escenarios: sus promedios van de **0.83 a 8.70 ms**, frente a aproximadamente **29 a 34 ms** de Bluetooth. Bluetooth no registró pérdidas en las ocho corridas Bluetooth; WiFi perdió 1 paquete en base y a 1 metro, y 2 a 10 metros.

La peor corrida Bluetooth fue la de 10 metros, con 34.40 ms de promedio, desviación estándar de 11677.19 µs y máximo de 94673 µs. La distancia de 10 metros también concentra la mayor varianza poblacional de Bluetooth (136356843.48 µs²), por lo que además de ser más lenta fue la más dispersa de sus pruebas.

Para WiFi, el obstáculo elevó el promedio hasta 8.70 ms, por encima de base (2.44 ms), 1 metro (0.83 ms) y 10 metros (1.04 ms). Aunque su promedio es bajo en base y a 10 metros, sus máximos de 33611 y 48706 µs, respectivamente, revelan mediciones atípicas altas.

Por ello la mediana completa la lectura del promedio. En WiFi base, la mediana es 534 µs mientras el promedio es 2439.22 µs; a 10 metros, la mediana es 546 µs frente a 1039.58 µs. Los diagramas de caja y bigotes muestran que unos pocos valores altos pueden desplazar el promedio, mientras que la mediana y los cuartiles describen mejor el grupo central de las mediciones.

## Conclusiones

- WiFi obtuvo la menor latencia promedio en todos los escenarios medidos; la corrida más rápida fue WiFi a 1 metro, con 831.31 µs (0.83 ms).
- Bluetooth entregó todos los paquetes de sus corridas, pero con RTT promedio cercano a 29–34 ms y mayor dispersión a 10 metros.
- El obstáculo afectó especialmente a WiFi: su promedio subió a 8699.56 µs (8.70 ms), aunque siguió siendo menor que los promedios Bluetooth.
- Para elegir una tecnología con estos datos, WiFi favorece la respuesta rápida; Bluetooth mostró ausencia de pérdidas en la muestra. La interpretación de estabilidad debe considerar mediana, cuartiles y valores atípicos, no solo el promedio.
