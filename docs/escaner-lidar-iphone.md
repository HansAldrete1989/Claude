# Escáner portátil LiDAR + iPhone para levantamientos inmobiliarios

Documento de diseño del equipo. Estado: **planeación (hardware aún no comprado)**.

## Objetivo

Equipo de mano que, en un solo recorrido, entregue:

- Nube de puntos 3D precisa (±2 cm) con alcance de hasta ~40–70 m.
- Nube coloreada con el video del iPhone.
- Video 4K de la propiedad (tour).
- Plano 2D y metros cuadrados por espacio.

## Componentes principales

| Componente | Función |
|---|---|
| Livox Mid-360 | LiDAR 360° × 59°, ~200,000 pts/s, IMU integrada |
| Raspberry Pi 5 (8 GB) | Reloj maestro (PTP), generador de timecode, grabación ROS 2 |
| iPhone 17 Pro | Cámara 4K, monitor en campo (Foxglove) |
| Blackmagic Camera ProDock | Entrada de timecode (BNC) y genlock (BNC, Tri-Sync o Black Burst), alimentación de 12 V |
| App Blackmagic Camera | Grabación con timecode por cuadro, exposición y enfoque fijos, sin estabilización |

## Arquitectura de sincronía

```
 Livox Mid-360 ──Ethernet / PTP──► Raspberry Pi 5 (reloj maestro)
                                        │
                                        ├─ Tarjeta de sonido USB → LTC → BNC Timecode In ─┐
                                        │                                                  ▼
                                        │                                     ProDock ──► iPhone 17 Pro
                                        │                                                  ▲
                                        └─ (Fase 2) GPIO ◄─ separador de sync ◄── generador Black Burst
                                                                                           │
                                                                              BNC Genlock In┘
```

### Fase 1: timecode (suficiente para colorear)

1. La Pi es maestro PTP (`linuxptp`) y el Livox Mid-360 se sincroniza a ella.
2. La Pi genera **LTC a 30 fps (non-drop)** a partir de su reloj del sistema (`libltc`) y lo saca por una tarjeta de sonido USB a la entrada BNC de timecode del ProDock.
3. La app Blackmagic Camera graba a **30 fps** con el timecode en cada cuadro.
4. En el procesamiento: timecode del cuadro → tiempo de la Pi → pose del LiDAR → coloreado.
5. Verificación: un buzzer en un GPIO de la Pi emite un clic cada 60 s a un tiempo PTP conocido, y se detecta en el audio del video.

### Fase 2: genlock (exposición con tiempo exacto)

- Un generador Black Burst económico alimenta el BNC Genlock del ProDock.
- Un separador de sync (p. ej. LM1881) toma la misma señal y envía los pulsos verticales a un GPIO de la Pi, que los marca con tiempo PTP.
- Resultado: el inicio de cada cuadro se conoce en el reloj de la Pi, lo que permite usar FAST-LIVO2 en el procesamiento posterior.

## Configuración obligatoria de la cámara

- Lente principal 1x, siempre la misma.
- Estabilización desactivada.
- Enfoque, exposición, ISO y balance de blancos fijos.
- 30 fps, con el timecode de la entrada externa activado.
- Montaje rígido (ProDock con tornillos 1/4-20 a la placa del equipo).

## Alimentación (~40 W en total, estimado)

| Consumidor | Voltaje | Consumo aprox. |
|---|---|---|
| Livox Mid-360 | 9–27 V (se usan 12 V) | ~6.5 W |
| ProDock + carga del iPhone | 12 V (DC con seguro) | ~15–20 W |
| Raspberry Pi 5 + SSD | 5 V USB-C | ~8–12 W |

Opción: power bank de 100 W con 3 salidas USB-C PD, más 2 cables trigger a 12 V (Livox y ProDock). Autonomía estimada con ~74 Wh: 1.5–2 h.

## Lista de materiales (por comprar)

| Pieza | Precio aprox. (MXN) |
|---|---|
| Livox Mid-360 | 14,000–18,000 |
| Cable divisor M12 de 1 a 3 (confirmar si viene incluido) | 300–600 |
| Raspberry Pi 5 8 GB + disipador activo | 2,000–2,500 |
| SSD NVMe 256 GB + HAT | 800–1,000 |
| Tarjeta de sonido USB + cable 3.5 mm → BNC | 200–400 |
| Power bank 100 W con 3 puertos USB-C PD | 1,200–2,000 |
| 2 cables trigger USB-C PD → 12 V (DC para el Livox y conector con seguro para el ProDock) | 200–500 |
| Buzzer piezoeléctrico + cables | 50–100 |
| Placa y mango impresos en 3D, tornillos M3 y 1/4-20 | 300–600 |
| **Total aprox.** | **19,000–25,700** |
| *(Fase 2)* Generador Black Burst + LM1881 + cable BNC | 1,000–2,000 |

## Software (por desarrollar)

1. **Pi:** instalación de ROS 2 Humble (Docker), Livox-SDK2, livox_ros_driver2 y linuxptp.
2. **Pi:** servicio generador de LTC atado al reloj del sistema + servicio de clic de verificación.
3. **Pi:** script de grabación (`ros2 bag` de `/livox/lidar` y `/livox/imu`) y puente de Foxglove para ver la nube en el iPhone.
4. **Laptop:** FAST-LIO2 o Point-LIO sobre la grabación → nube registrada.
5. **Laptop:** lectura del timecode del video, alineación, coloreado y exportación a LAS/E57.
6. **Laptop:** plano 2D y m² por espacio.

## Pendientes por verificar

- Si la entrada de timecode del ProDock es solo BNC o también 3.5 mm (las fuentes no coinciden).
- Si la app Blackmagic Camera expone el timecode por cuadro en el archivo (metadata de QuickTime).
- El consumo real del ProDock a 12 V.
- Si el cable M12 de 1 a 3 viene en la caja del Livox.
