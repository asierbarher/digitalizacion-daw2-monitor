# 🌱 Invernadero Agrícola de Alto Rendimiento (Zamora / Soria)
### UT2: Implementación de Tecnologías Habilitadoras Digitales (THD) e IoT en Local (Edge Computing)

![Módulo](https://img.shields.io/badge/Módulo-Digitalización_Aplicada_II_(DAW2A)-2e7d32)
![Hardware](https://img.shields.io/badge/Hardware-BBC_Micro:bit_v2-00897b)
![Paradigma](https://img.shields.io/badge/Arquitectura-Edge_Computing_&_IoT-1565c0)
![Región](https://img.shields.io/badge/PYME-Castilla_y_León_(Zamora_/_Soria)-6a1b9a)

**Autores:**
* Marcos Rodríguez
* Jesús Sánchez
* Asier Barbero

---

## 📋 1. Contexto del Proyecto (PYME)

Este proyecto desarrolla un nodo inteligente de monitorización y actuación en el borde (**Edge Computing**) para un **Invernadero Agrícola de Alto Rendimiento** ubicado en **Zamora/Soria (Castilla y León)**.

Con el objetivo de salvar la brecha entre el entorno operativo de campo (**OT**) y los sistemas de información (**IT**), la placa **BBC Micro:bit v2** procesa localmente las variables críticas del cultivo sin depender de la nube, reduciendo la latencia a cero ante cambios bruscos de temperatura, iluminación o rachas de viento, y enviando tramas estructuradas en formato **JSON** hacia la futura pasarela web.

---

## 🛠️ 2. Mapeo de las 5 Tecnologías Habilitadoras Digitales (THD)

| Tecnología Habilitadora (THD) | Función en el Sistema Ciberfísico (CPS) | Aplicación Concreta en el Invernadero |
| :--- | :--- | :--- |
| **1. Internet of Things (IoT) & Sensórica** | Captura de fenómenos físicos en tiempo real. | Monitorización continua con **BBC Micro:bit v2**: temperatura ambiental ($^\circ\text{C}$), nivel de luz ($0\text{--}255$) y aceleración vectorial en el eje Z / fuerza G ($\text{mg}$). |
| **2. Edge Computing** | Toma de decisiones con latencia cero en planta. | Evaluación local de umbrales críticos ($\text{temp} > 25^\circ\text{C}$, $\text{lux} < 50$ o fuerza G anómala) y activación inmediata de matriz LED, altavoz y **Pin P0** (relé de ventilación/sombreo). |
| **3. Conectividad LPWAN / 5G / WebUSB** | Canal de comunicación seguro y eficiente. | Envío periódico de tramas seriales estructuradas en formato **JSON** por puerto USB serie (**115200 baudios**) hacia la puerta de enlace web. |
| **4. Fabricación Aditiva (Impresión 3D)** | Personalización de carcasa e integración física. | Impresión en **PLA** (altura de capa $0.2\text{ mm}$, relleno $20\%$) del cajetín diseñado en Tinkercad con tolerancia de $+1.0\text{ mm}$ y acceso libre al puerto MicroUSB. |
| **5. Ciberseguridad & Trazabilidad OT** | Protección contra manipulaciones e inmutabilidad. | Validación de integridad de las tramas JSON transmitidas entre OT e IT y etiquetado de estados para el registro histórico industrial del cultivo. |

---

## ⚙️ 3. Algoritmo Edge Computing y Lógica de Control

El programa implementado en **MakeCode** (con extensiones en Python) ejecuta la siguiente lógica de borde:

1. **Inicialización (`al iniciar`):**
   * Redirige la comunicación serie a los pines `USB_TX` y `USB_RX` configurando una velocidad de **115200 baudios**.
   * Define la constante de umbral térmico `UMBRAL_TEMP = 25` ($^\circ\text{C}$).
2. **Adquisición y Evaluación (`para siempre`):**
   * Lee la temperatura (`temp`), el nivel de luminosidad (`lux`) y el valor absoluto de aceleración en el eje Z (`acc`).
   * Evalúa la condición de anomalía (`hayAnomalia`): se activa si `temp > 25`, `lux < 50` o si se supera el umbral de vibración/impacto estructural.
3. **Actuación Local Inmediata:**
   * **En estado de alerta (`hayAnomalia == True`):** Muestra un icono de advertencia (`X`) en la matriz LED, emite un tono acústico de alarma (`Do alto`) y activa el **Pin P0** (`escritura digital = 1`) para accionar el sistema de ventilación o mallas de sombreo.
   * **En estado normal (`hayAnomalia == False`):** Muestra un icono de verificación (`Check`), detiene cualquier sonido activo y desactiva el **Pin P0** (`escritura digital = 0`).
4. **Telemetría Serial:**
   * Construye y envía una línea en formato **JSON** por el puerto serie.

### Diagrama de Flujo del Nodo Edge

```mermaid
flowchart TD
    A([Inicio del sistema]) --> B[Configurar Puerto Serie USB a 115200 baudios<br/>Fijar UMBRAL_TEMP = 25]
    B --> C[Leer sensores Micro:bit v2:<br/>temp, lux, acc Z]
    C --> D{¿Anomalía detectada?<br/>temp > 25 o lux < 50<br/>o acc > umbral}
    D -- Sí --> E[Matriz LED: Icono Alerta X<br/>Altavoz: Tono alarma Do alto<br/>Pin P0 = 1 Activar relé]
    D -- No --> F[Matriz LED: Icono OK<br/>Altavoz: Silenciar sonidos<br/>Pin P0 = 0 Desactivar relé]
    E --> G[Construir y enviar trama JSON<br/>por Serial USB]
    F --> G
    G --> H[Esperar ciclo de muestreo]
    H --> C
```

---

## 📡 4. Especificación de la Trama Serial (JSON)

En cada ciclo de ejecución, el nodo transmite por el puerto serie USB (`115200 baudios`) una trama JSON compacta como la capturada en el monitor serie:

```json
{"temp":21,"lux":128,"acc":1023}
```

### Diccionario de Datos de la Trama

| Clave JSON | Tipo | Unidad / Rango | Descripción |
| :--- | :--- | :--- | :--- |
| `"temp"` | `Integer` | $^\circ\text{C}$ | Temperatura interior medida por el sensor integrado de la Micro:bit. |
| `"lux"` | `Integer` | $0\text{--}255$ | Nivel de intensidad lumínica captado por la matriz de LEDs. |
| `"acc"` | `Integer` | $\text{mg}$ (mili-g) | Valor absoluto de la aceleración en el eje Z (reposo $\approx 1023\text{ mg}$). |

---

## 🖨️ 5. Fabricación Aditiva e Integración Física (Carcasa 3D)

Para proteger la electrónica frente a las condiciones de humedad y polvo propias del invernadero, se ha diseñado y depurado una carcasa a medida en **Tinkercad** compuesta por base y tapa:

* **Correcciones de diseño aplicadas:** Eliminación de solapamientos en la malla, ajuste de encajes internos y apertura frontal/lateral para permitir la lectura correcta del sensor de luz y la ventilación térmica.
* **Accesibilidad:** Ranura inferior dimensionada para conectar el cable **MicroUSB** sin pinzamientos.
* **Parámetros de laminación (Slicing):**
  * **Material:** Filamento PLA
  * **Altura de capa:** $0.2\text{ mm}$
  * **Relleno (Infill):** $20\%$
  * **Temperatura de extrusor:** $200^\circ\text{C}$
  * **Tolerancia de ajuste:** $+1.0\text{ mm}$

---

## 📂 6. Estructura de Archivos (`ut2-thd-microbit`)

```text
ut2-thd-microbit/
├── README.md            # Documentación técnica, diagrama de flujo y especificación JSON
├── main.hex             # Ejecutable compilado para BBC Micro:bit v2 (MakeCode)
├── carcasa_base.stl     # Modelo 3D de la base de la carcasa (Tinkercad)
└── carcasa_tapa.stl     # Modelo 3D de la tapa protectora (Tinkercad)
```