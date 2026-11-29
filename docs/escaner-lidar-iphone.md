# Plan: escáner portátil LiDAR + iPhone para levantamientos inmobiliarios

**Estado:** planeación. El Livox todavía no está comprado.
**Equipo con el que ya se cuenta:** iPhone 17 Pro, Blackmagic Camera ProDock, Cardputer Zero (por confirmar) y mini PC con Proxmox.

---

## 1. Objetivo

Un equipo de mano que, en un solo recorrido por la propiedad, entregue:

- Nube de puntos 3D con precisión de **±2 cm** y alcance de **hasta ~40–70 m**.
- Nube **coloreada** con el video del iPhone.
- **Video 4K** de la propiedad, que también sirve como tour.
- **Plano 2D** y **m² por espacio**.
- **Link web (Potree)** para que el cliente vea la nube en su navegador.

---

## 2. Arquitectura general

```
 EN CAMPO (equipo de mano)                     EN OFICINA (mini PC con Proxmox)
 ┌─────────────────────────────────────┐       ┌──────────────────────────────────────┐
 │ Livox Mid-360 ──Ethernet/PTP──┐     │       │ VM "escáner" (Ubuntu 22.04 + ROS 2)  │
 │                               ▼     │ Wi-Fi │   FAST-LIO2 / Point-LIO              │
 │                    Raspberry Pi 5   │  o    │   sincronía con timecode → color     │
 │   (reloj maestro, graba, timecode)  │ SSD   │   exportación LAS / E57, plano, m²   │
 │                               │     │──────►├──────────────────────────────────────┤
 │        timecode LTC → BNC     ▼     │       │ LXC "almacén": recibe grabaciones    │
 │   iPhone 17 Pro + ProDock (video)   │       ├──────────────────────────────────────┤
 └─────────────────────────────────────┘       │ LXC "visor": Potree (link al cliente)│
                                               └──────────────────────────────────────┘
```

**Regla:** en campo solo se **graba**. Todo el procesamiento pesado se hace en la oficina.

---

## 3. Componentes

| Componente | Función | Estado |
|---|---|---|
| **Livox Mid-360** | LiDAR 360° × 59°, ~200,000 pts/s, ±2 cm, IMU integrada | Por comprar |
| **Raspberry Pi 5 (8 GB)** | Reloj maestro PTP, generador de timecode, grabación, vista en vivo (Foxglove) | Por comprar |
| **iPhone 17 Pro** | Video 4K y monitor de campo | ✅ Ya se tiene |
| **Blackmagic Camera ProDock** | Timecode por BNC, genlock por BNC (Tri-Sync/Black Burst), entrada de 12 V, roscas 1/4-20 | ✅ Ya se tiene |
| **App Blackmagic Camera** | Graba con timecode por cuadro, exposición y enfoque fijos, sin estabilización | Gratis |
| **Mini PC con Proxmox** | Procesamiento, almacenamiento, visor web | ✅ Ya se tiene |
| **Cardputer Zero** (opcional) | Pruebas de timecode ahora; después, control remoto con pantalla | Por confirmar |

### ¿Por qué Livox Mid-360 y no Unitree L2?

| | Unitree L2 | **Livox Mid-360** |
|---|---|---|
| Precio aprox. | $7,000–9,000 MXN | $14,000–18,000 MXN |
| Puntos por segundo | ~64,000 | **~200,000** |
| Alcance (superficies oscuras / claras) | ~15 m / ~30 m | **~40 m / ~70 m** |
| Software SLAM disponible | Limitado | **Muy amplio** (FAST-LIO2, Point-LIO, FAST-LIVO2, GLIM) |

Al Mid-360 no lo alcanza a ver lo que está debajo de −7° desde el sensor. Por eso se **monta inclinado 30–45°**.

---

## 4. Sincronía LiDAR ↔ iPhone

### Fase 1: timecode (suficiente para colorear)

1. La Pi 5 es el **maestro PTP** (`linuxptp`) y el Livox se sincroniza a ella por Ethernet.
2. La Pi genera **timecode LTC a 30 fps non-drop** desde su reloj (`libltc`). Lo saca por una **tarjeta de sonido USB** con un cable de 3.5 mm a BNC hacia la entrada **Timecode In** del ProDock.
3. La app Blackmagic Camera graba a **30 fps** con el timecode externo en cada cuadro.
4. En el procesamiento se pasa del timecode de cada cuadro al tiempo de la Pi, de ahí a la pose del LiDAR, y se colorea la nube.
5. **Verificación:** un buzzer en un GPIO de la Pi hace un clic cada 60 s, a un tiempo PTP conocido. El clic se busca en el audio del video para confirmar la alineación.

### Fase 2: genlock (tiempo de exposición exacto)

- Un generador **Black Burst** económico conectado a **Genlock In** del ProDock.
- Un separador de sync **LM1881** toma esa misma señal y manda los pulsos verticales a un GPIO de la Pi, que les pone tiempo PTP.
- Resultado: se conoce en el reloj de la Pi el inicio exacto de cada cuadro, lo que permite usar **FAST-LIVO2** en el procesamiento.

### Impacto del error de tiempo (a 5 m, girando a 90°/s)

| Error de sincronía | Desfase del color |
|---|---|
| 30 ms (manual) | ~24 cm ❌ |
| 5 ms | ~4 cm ⚠️ |
| <1 ms (timecode/genlock) | <1 cm ✅ |

---

## 5. Configuración obligatoria del iPhone (app Blackmagic Camera)

- Lente principal **1x**, siempre la misma.
- **Estabilización desactivada.**
- **Enfoque, exposición, ISO y balance de blancos fijos.**
- **30 fps** con timecode de la entrada externa.
- Montaje **rígido**: el ProDock atornillado con 1/4-20 a la placa del equipo.
- Calibrar **una sola vez** la posición del iPhone respecto al Livox con `direct_visual_lidar_calibration`.
- Caminar a ritmo normal y sin giros bruscos, porque el iPhone tiene rolling shutter.

---

## 6. Alimentación del equipo de mano

| Consumidor | Voltaje | Consumo aprox. |
|---|---|---|
| Livox Mid-360 | 9–27 V (se usan 12 V) | ~6.5 W |
| ProDock + carga del iPhone | 12 V (DC con seguro) | ~15–20 W |
| Raspberry Pi 5 + SSD | 5 V USB-C | ~8–12 W |
| **Total** | | **~30–40 W** |

- **Power bank de 100 W con 3 salidas USB-C PD:**
  - 12 V al Livox, con cable trigger.
  - 12 V al ProDock, con cable trigger.
  - 5 V a la Pi.
- Autonomía estimada con ~74 Wh: **1.5–2 h**.

---

## 7. Mini PC con Proxmox (oficina)

| Contenedor | Contenido |
|---|---|
| **VM "escáner"** | Ubuntu 22.04, ROS 2 Humble, FAST-LIO2 / Point-LIO, scripts de sincronía, coloreado y exportación |
| **LXC "almacén"** | Recibe las grabaciones de la Pi (rsync/Samba) |
| **LXC "visor"** | Potree: publica la nube como link web para el cliente |

**Recomendado para la VM:** 4 o más núcleos, **16 GB de RAM**, SSD con espacio de sobra (5–20 GB por propiedad) y passthrough de la iGPU para decodificar el video 4K o ProRes.

**No usar Proxmox en campo.** El PTP y la tarjeta de sonido necesitarían passthrough, y eso agrega puntos de falla. Si la mini PC va en el equipo, debe ser con Ubuntu directo y alimentación de 12 V.

---

## 8. Lista de materiales (por comprar)

| Pieza | Precio aprox. (MXN) |
|---|---|
| Livox Mid-360 | 14,000–18,000 |
| Cable divisor M12 de 1 a 3 (**confirmar si viene incluido**) | 300–600 |
| Raspberry Pi 5 8 GB + disipador activo | 2,000–2,500 |
| SSD NVMe 256 GB + HAT para la Pi | 800–1,000 |
| Tarjeta de sonido USB + cable 3.5 mm → BNC | 200–400 |
| Power bank de 100 W con 3 puertos USB-C PD | 1,200–2,000 |
| 2 cables trigger USB-C PD → 12 V (Livox y ProDock) | 200–500 |
| Cable Ethernet corto | ~50 |
| Buzzer piezoeléctrico + cables | 50–100 |
| Placa y mango impresos en 3D, tornillos M3 y 1/4-20 | 300–600 |
| **Total Fase 1** | **≈ 19,000–25,700** |
| *(Fase 2)* Generador Black Burst + LM1881 + cable BNC | 1,000–2,000 |

---

## 9. Software por desarrollar

**Raspberry Pi 5 (campo)**
1. Instalación: ROS 2 Humble (Docker), Livox-SDK2, livox_ros_driver2 y linuxptp.
2. Servicio **generador de timecode LTC** atado al reloj del sistema.
3. Servicio de **clic de verificación** con el buzzer.
4. Script de **grabación** (`ros2 bag` de `/livox/lidar` y `/livox/imu`) y puente de **Foxglove** para ver la nube en el iPhone.
5. **Subida automática** de las grabaciones a la mini PC al volver a la red.

**Mini PC (oficina)**
6. FAST-LIO2 o Point-LIO sobre la grabación para obtener la nube registrada.
7. Lectura del timecode del video, alineación con el LiDAR y coloreado.
8. Exportación a **LAS / E57**, **plano 2D** y **m² por espacio**.
9. Publicación en **Potree** con link para el cliente.

---

## 10. Hoja de ruta

| Paso | Qué | Requiere comprar |
|---|---|---|
| 1 | Grabar con la app Blackmagic Camera y verificar que el timecode quede en los metadatos | Nada |
| 2 | Generador LTC en el Cardputer Zero o la Pi → probar con el ProDock | Tarjeta de sonido + cable a BNC (~$300) |
| 3 | Preparar la VM de procesamiento en Proxmox | Nada |
| 4 | Comprar el Livox, la Pi 5 y la alimentación; armar el equipo | Fase 1 |
| 5 | Calibrar el iPhone respecto al Livox y hacer escaneos de prueba contra cinta o medidor láser | — |
| 6 | (Opcional) Genlock y FAST-LIVO2 | Fase 2 |

---

## 11. Pendientes por verificar

- [ ] Si la entrada de timecode del ProDock es solo BNC o también 3.5 mm (las fuentes no coinciden).
- [ ] Si la app Blackmagic Camera guarda el timecode por cuadro en el archivo (metadata de QuickTime).
- [ ] El consumo real del ProDock a 12 V.
- [ ] Si el cable M12 de 1 a 3 viene en la caja del Livox.
- [ ] Especificaciones de la mini PC: CPU, RAM, disco y voltaje de alimentación.
- [ ] Si el Cardputer Zero ya se tiene en mano.
