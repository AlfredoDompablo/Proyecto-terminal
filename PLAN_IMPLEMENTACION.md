# Plan de Tareas: Robustecimiento del Capítulo de Implementación (Tesis MONICA)

Este documento registra la hoja de ruta interactiva para completar paso a paso las secciones faltantes en el archivo `Documento/11-Implementacion.tex`, alineando la redacción con el código real del repositorio (`MONICA`) y los requerimientos del jurado examinador de UPIITA - IPN.

---

## Estado Global de Tareas

| # | Tarea | Subsistema | Prioridad | Estado |
|---|---|---|---|---|
| **1** | [Formulación Matemática y Ponderaciones del ICA](#tarea-1-formulación-matemática-del-ica) | Web / Backend | **Alta** | ✅ **Completada** |
| **2** | [Diseño, Ruteo y Ensamble de la Placa PCB](#tarea-2-diseño-ruteo-y-ensamble-de-la-placa-pcb) | Hardware / Electrónica | **Alta** | ✅ **Completada** |
| **3** | [Concurrencia FreeRTOS y Doble Núcleo (Core 0 para GNSS)](#tarea-3-concurrencia-freertos-y-doble-núcleo) | Firmware Nodo | **Alta** | ✅ **Completada** |
| **4** | [Máquina de Estados Finita (FSM) del Firmware](#tarea-4-máquina-de-estados-finita-fsm) | Firmware / Arquitectura | **Media** | ✅ **Completada** |
| **5** | [Conversión de Sondas y Calibración del ADC](#tarea-5-conversión-y-calibración-de-sensores) | Electrónica / Sensado | **Media** | ⏳ Pendiente |
| **6** | [Evidencia Fotográfica del Prototipo Físico](#tarea-6-evidencia-fotográfica-del-hardware-real) | Hardware Físico | **Media** | ⏳ Pendiente |

---

## Detalle de Tareas

### Tarea 1: Formulación Matemática del ICA
* **Ubicación:** Subsección 11.6.3 (*Seguridad y Visualización Telemétrica*).
* **Objetivo:** Documentar el modelo matemático real implementado en `src/lib/waterQuality.ts`.
* **Acciones realizadas:**
  1. ✅ Se incorporó la ecuación formal del Índice de Calidad del Agua ponderado:
     $$\text{ICA} = \frac{\sum_{i=1}^{n} W_i \cdot q_i}{\sum_{i=1}^{n} W_i} = \frac{W_{\text{pH}} \cdot q_{\text{pH}} + W_{\text{OD}} \cdot q_{\text{OD}} + W_{\text{Turb}} \cdot q_{\text{Turb}} + W_{\text{CE}} \cdot q_{\text{CE}}}{W_{\text{pH}} + W_{\text{OD}} + W_{\text{Turb}} + W_{\text{CE}}}$$
  2. ✅ Se dividió la tabla en dos para mayor claridad:
     * **Tabla 6.6:** Pesos asignados ($W_{\text{OD}} = 0.17$, $W_{\text{Turb}} = 0.17$, $W_{\text{CE}} = 0.17$, $W_{\text{pH}} = 0.15$) con su respectivo criterio de asignación ecológica.
     * **Tabla 6.7:** Escala de clasificación de calidad del agua en 5 rangos ($90-100$, $70-89$, $50-69$, $25-49$, $0-24$) con su color representativo en la interfaz.

---

### Tarea 2: Diseño, Ruteo y Ensamble de las Placas PCB
* **Ubicación:** Subsección 11.1.4 (*Tarjeta Principal*), 11.2.4 (*Tarjeta de Cámara*) y 11.4.2 (*Tarjeta Shield del Concentrador*).
* **Objetivo:** Documentar la materialización física del circuito electrónico en tres placas PCB dedicadas diseñadas en Altium Designer y fabricadas en JLCPCB.
* **Acciones realizadas:**
  1. ✅ Se documentó la **Tarjeta Principal** ($53.50 \times 70.00\,\text{mm}$): sustrato FR-4 de 2 capas (1.6 mm, 1 oz Cu, HASL), plano de masa continuo GND, integración del cargador solar MPPT **CN3791** (panel 6V / 0.95W, LiPo 3.7V 1500mAh, $V_{\text{MPPT}} \approx 4.99\,\text{V}$), desconexión `SOL_DIS`, multiplexor MM74HC4052M, MOSFETs AO3400A/AO3401A y 21 puntos de prueba (TP1 a TP21). Se incorporaron las Figuras 6.1 (Draftsman), 6.2 (Esquemático Pág. 1: MPPT y energía), 6.3 (Esquemático Pág. 2: Control, MCU, MUX y UART) y 6.4 (Esquemático Pág. 3: Conmutación de potencia y sensores).
  2. ✅ Se documentó la integración física en gabinete **IP67** con prensaestopas PG7/M12 para las 5 sondas y panel solar.
  3. ✅ Se documentó la **Tarjeta de Cámara** ($30.00 \times 60.65\,\text{mm}$): módulo Freenove ESP32-S3 WROOM CAM con sensor OV5640, e interfaz HMI local en cara inferior (OLED I2C 0.96" + encoder rotativo) para calibración de parámetros ópticos en campo. Se incorporaron las Figuras 6.5 (Draftsman) y 6.6 (Esquemático).
  4. ✅ Se documentó la **Tarjeta Shield del Concentrador** ($29.00 \times 66.00\,\text{mm}$): acoplamiento inferior del adaptador MicroSD hacia el bus HSPI (GPIO 4 a 7), aislando el bus de LoRa en la estación base fija. Se incorporaron las Figuras 6.12 (Draftsman) y 6.13 (Esquemático).

---

### Tarea 3: Concurrencia FreeRTOS y Doble Núcleo (SMP)
* **Ubicación:** Subsección 11.1.1 (*Plataforma de Procesamiento y Control*).
* **Objetivo:** Justificar cómo se evita el desbordamiento de búfer serial del receptor GPS UC6580.
* **Acciones realizadas:**
  1. ✅ Se redactó la subsubsección `subsubsec:freertos_gps` explicando la asignación de `gpsTask` al **Core 0** con `xTaskCreatePinnedToCore()`.
  2. ✅ Se describió la distribución asimétrica de núcleos: Core 0 dedicado al procesamiento continuo de sentencias NMEA (TinyGPS++), mientras el **Core 1** maneja el lazo principal `loop()`, la radio LoRa y la pantalla TFT.
  3. ✅ Se documentó el criterio de frescura de coordenadas (`gps.location.age() < 5000` ms) y el envío del paquete `NACK` con carga útil `GPS_NO_FIX` en caso de falta de cobertura satelital.

---

### Tarea 4: Máquina de Estados Finita (FSM)
* **Ubicación:** Subsección 11.3.5 (*Mecanismo de Bajo Consumo mediante CAD y Despertar Sincronizado* - `subsubsec:maquina_estados_firmware`).
* **Objetivo:** Modelar formalmente el comportamiento del firmware del nodo sensor como un autómata determinista no bloqueante.
* **Acciones realizadas:**
  1. ✅ Se redactó la subsubsección explicando el bucle no bloqueante con `millis()`, el periodo de inactividad de 180 s y la ventana de gracia de 35 s (`isGracePeriodActive`).
  2. ✅ Se detallaron las 4 fases de bajo consumo: reposo ligero (*Light Sleep* a 1.5 mA, radio a $1\,\mu\text{A}$), despertar con temporizador de 1500 ms, estabilización de 10 ms del cristal TCXO con ganancia reforzada (*RX Boosted Gain*), escaneo `CAD_ONLY` de 1.5 ms y conmutación al preámbulo extendido de 7500 símbolos en caso de detección.
  3. ✅ Se incorporó el diagrama formal de la máquina de estados en TikZ (`Figura 6.5`, `fig:estados_sleep_cad`), con todas sus transiciones, decisiones y lazos de retorno.
  4. ✅ Se documentó la interfaz de supervisión local en la pantalla TFT ST7735 y se integró la Figura 6.6 (`fig:pantallas_tft_estados`) con las capturas de los estados `ESCUCHANDO`, `DURMIENDO` y `REPETIDOR`.

---

### Tarea 5: Conversión y Calibración de Sensores
* **Ubicación:** Subsección 11.1.2 (*Acondicionamiento y Lectura Síncrona de Sensores*).
* **Objetivo:** Explicar el paso de milivoltios leídos por el convertidor ADC del ESP32-S3 a magnitudes fisicoquímicas reales.
* **Acciones a realizar:**
  1. Detallar el uso de la función calibrada de fábrica por eFuse `analogReadMilliVolts()`.
  2. Explicar las ecuaciones de calibración para pH, turbidez (curva a NTU), conductividad eléctrica y temperatura digital OneWire (DS18B20).

---

### Tarea 6: Evidencia Fotográfica del Hardware Real
* **Ubicación:** Sección 11.1 (*Nodo Sensor*) o 11.4 (*Nodo Concentrador*).
* **Objetivo:** Mostrar al jurado el resultado físico tangible del proyecto.
* **Acciones a realizar:**
  1. Identificar y seleccionar las fotografías disponibles del prototipo físico (placas ensambladas, multiplexor/MOSFETs, sondas, gabinete o pruebas de laboratorio).
  2. Insertar las figuras en LaTeX con descripción técnica de los módulos visibles.

---

## Próximo Paso Sugerido
Proceder con la **Tarea 2 (Diseño, Ruteo y Ensamble de la Placa PCB)** o con la **Tarea 3 (Concurrencia FreeRTOS y Doble Núcleo en Core 0)**.

