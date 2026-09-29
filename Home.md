# Automatización de Celda de Selección y Envasado de Mandarina — Fruver 1A S.A.

**Universidad de La Sabana — Facultad de Ingeniería**  
**Automatización y Control de Procesos & Internet Industrial de las Cosas (IIoT)**  
**Autores:** Jorge Doncel & David Santiago Buendia Londoño  

---

## 1. Ficha Técnica y Planteamiento del Proceso Agroindustrial

### 1.1 Contexto Operativo
La empresa **Fruver 1A S.A.** busca tecnificar su proceso de poscosecha para exportación de mandarinas hacia mercados internacionales (meta meta diaria: **100 cajas**). 

La celda desarrollada consta de dos sistemas de transporte coordinados:
* **Banda 1 (Transporte y Calibración):** Recibe las mandarinas recolectadas. Las frutas con calidad de exportación ($\ge 10\text{ cm}$) continúan por la línea principal, mientras que las de menor calibre se desvían para consumo local.
* **Banda 2 (Alimentación y Despacho de Cajas):** Posiciona una caja vacía bajo la rampa de llenado para recibir **50 mandarinas**. Al completarse la cuota, la Banda 1 se detiene y la Banda 2 avanza para trasladar la caja llena hacia la bahía de despacho y ubicar el siguiente contenedor.

### 1.2 Justificación del Escalamiento a Lote Demostrativo
Por motivos de tiempo de sustentación (5 minutos de demo en laboratorio), mantener 50 frutas y 100 cajas haría inviable la comprobación integral del ciclo. Por ende, se configuró un **Lote Demostrativo (Demo)** escalando los valores `PV` de los bloques contadores `CTU`:
* Conteo de fruta por caja: **3 a 5 unidades**.
* Conteo de cajas del lote: **2 unidades**.

La arquitectura de enclavamientos, transiciones y seguridades es exactamente la misma que rige a nivel industrial.

---

## 2. Criterios de Ingeniería y Normativas Aplicadas

* **IEC 61131-3:** Estandarización de la programación en Diagrama de Contactos (LADDER), tipificación rigurosa de variables (`BOOL`, `INT`, `TIME`) y empleo de bloques de función estándar (`TON`, `CTU`).
* **ISO 13850 y IEC 60204-1:** Seguridad funcional en paradas de emergencia (Categoría 0). El pulsador `BTN_STOP` desenclava asíncronamente todas las etapas activas y desenergiza los motores de inmediato, requiriendo rearme humano voluntario vía `BTN_START`.
* **Aislamiento Eléctrico:** Desacoplamiento de señales de control respecto a cargas inductivas mediante módulos de relé optoacoplados.

---

## 3. Configuración Eléctrica, Instrumentación y Potencia

### 3.1 Distribución Tri-Fuente de 5V DC
Para suprimir interferencias electromagnéticas y evitar reinicios del microcontrolador por conmutación de motores, se configuraron tres rieles independientes:
1. **Fuente de Potencia (5V DC):** Alimentación exclusiva para los motores DC de las cintas transportadoras.
2. **Fuente de Control (5V DC):** Conectada al pin `VIN` del microcontrolador ESP32 DevKit V1.
3. **Fuente de Instrumentación (5V DC):** Polarización de los sensores ópticos infrarrojos.
4. **Referencia Equipotencial (GND Común):** Todos los polos negativos se unifican en un nodo común centralizado para evitar bucles de masa.

### 3.2 Supresión de Flotación (Resistencias Pull-Down)
Cada botón físico (`BTN_START` y `BTN_STOP`) cuenta con una resistencia física de **$10\text{ k}\Omega$ conectada a GND**, garantizando lectura estable de $0\text{ V}$ en reposo y $3.3\text{ V}$ en accionamiento, evitando disparos por ruido estático.

### 3.3 Diagrama Esquemático de Conexión del ESP32

```
                       +-----------------------------+
                       |    ESP32 DEVKIT V1 (30P)    |
                       |                             |
 [BTN_START] --------- | GPIO 23 (%IX0.0)            |
   (+ 10k pulldown)    |                             |
 [BTN_STOP] ---------- | GPIO 22 (%IX0.1)            |
   (+ 10k pulldown)    |                             |
 [SENS_MANDARINA] ---- | GPIO 21 (%IX0.2)            |
   (Sensor Fruta)      |                             |
 [SENS_CAJA_FIN] ----- | GPIO 25 (%IX0.3)            |
   (Sensor Caja)       |                             |
                       |             GPIO 18 (%QX0.0)| ---> [RELE 1] --> Motor Banda 1 (Alta)
                       |             GPIO 19 (%QX0.1)| ---> [RELE 2] --> Motor Banda 2 (Baja)
                       |             GPIO 04 (%QX0.2)| ---> [LED VERDE] (Operacion / RUN)
                       |             GPIO 02 (%QX0.3)| ---> [LED ROJO] (Alerta / Falla)
                       |                             |
 [Fuente 2: 5V DC] --- | VIN                     GND | ---> GND COMUN (Fuentes 1, 2 y 3)
                       +-----------------------------+
```

---

## 4. Diccionario de Variables y Mapa de Direccionamiento IEC

### 4.1 Declaración Estructurada de Variables (OpenPLC)

```iec
VAR
  BTN_START : BOOL AT %IX0.0; (* pin 23 Pulsador Start (a GND) *)
  BTN_STOP : BOOL AT %IX0.1; (* pin 22 Pulsador Stop (a GND) *)
  SENS_MANDARINA : BOOL AT %IX0.2; (* pin 21 Sensor infrarrojo rampa (Active-LOW) *)
  SENS_CAJA_FIN : BOOL AT %IX0.3; (* pin 25 Sensor infrarrojo fin de banda (Active-LOW) *)
  MOT_BANDA_ALTA : BOOL AT %QX0.0; (* pin 18 IN1 del relé (Banda Alta) *)
  MOT_BANDA_BAJA : BOOL AT %QX0.1; (* pin 19 IN2 del relé (Banda Baja) *)
  LED_VERDE_RUN : BOOL AT %QX0.2; (* pin 4 Luz piloto sistema en marcha *)
  LED_ROJO_FALLA : BOOL AT %QX0.3; (* pin 2 Luz piloto parada / falla *)
  SYS_RUN : BOOL; (* Autoenclave maestro de sistema activo *)
  ETAPA_LLENADO : BOOL; (* Bandera: Etapa 1 activa (llenando caja con banda alta) *)
  ETAPA_TRANSP : BOOL; (* Bandera: Etapa 2 activa (evacuando caja en banda baja) *)
  ETAPA_ESPERA : BOOL; (* Bandera: Etapa 3 activa (esperando retiro y nueva caja) *)
  LOTE_COMPLETO : BOOL; (* Bandera: Producción finalizada (meta de 2 cajas alcanzada) *)
  PULSO_FRUTA : BOOL; (* Pulso positivo condicionado para conteo de mandarina *)
  PULSO_CAJA : BOOL; (* Pulso positivo de llegada de caja a posición final *)
  RESET_PROD : BOOL; (* Señal de reinicio del contador general de cajas *)
  CONT_FRUTAS : CTU; (* Bloque contador ascendente de mandarinas *)
  CONT_CAJAS : CTU; (* Bloque contador ascendente de cajas terminadas *)
  CTU0 : CTU;
  CTU1 : CTU;
  CAJA_LLENA : BOOL;
  CTU2 : CTU;
  CTU3 : CTU;
  CTU4 : CTU;
  LOTE_META : BOOL;
END_VAR
```

### 4.2 Variables de Simulación y Visualización (CODESYS V3.5)

| Identificador | Atributo | Tipo | Descripción |
|---|---|---|---|
| `Start_PB` | Entrada HMI | BOOL | Botón táctil de arranque en pantalla HMI |
| `Stop_Emerg` | Entrada HMI | BOOL | Botón táctil de parada de emergencia en HMI |
| `Simular_Descarte` | Entrada HMI | BOOL | Selector de descarte de mandarinas (< 10 cm) |
| `Banda_1_Motor` | Salida | BOOL | Accionamiento virtual de la Banda 1 |
| `Banda_2_Motor` | Salida | BOOL | Accionamiento virtual de la Banda 2 |
| `LED_Run` | Salida HMI | BOOL | Luz piloto verde de marcha en el HMI |
| `LED_Error` | Salida HMI | BOOL | Luz piloto roja de parada/alerta en el HMI |
| `Timer_Ciclo_Fruta` | Temporizador | TON | Temporizador de cadencia periódica de fruta (PT = 3s) |
| `Timer_Cambio_Caja` | Temporizador | TON | Temporizador de traslado de caja llena (PT = 3s) |

---

## 5. Secuencia Operativa y Modelo de Estados

```mermaid
stateDiagram-v2
    [*] --> Reposo : Encendido (LED Rojo ON, Motores OFF)
    Reposo --> Llenado : BTN_START presionado (LED Verde ON)
    state Llenado {
        [*] --> Banda1_Activa
        Banda1_Activa --> Pulso_Conteo : SENS_MANDARINA detectado
        Pulso_Conteo --> Banda1_Activa : Conteo < PV (5 Frutas)
    }
    Llenado --> Transporte_Caja : CAJA_LLENA activa -> Banda 1 OFF, Banda 2 ON
    Transporte_Caja --> Espera_Caja : SENS_CAJA_FIN activado -> Banda 2 OFF
    Espera_Caja --> Llenado : CONT_CAJAS < Meta Lote
    Espera_Caja --> Lote_Cumplido : CONT_CAJAS >= Meta (2 Cajas)
    Lote_Cumplido --> Reposo : Parada de producción
    Llenado --> Reposo : BTN_STOP (Parada Inmediata)
    Transporte_Caja --> Reposo : BTN_STOP (Parada Inmediata)
```

---

## 6. Desarrollo del Control en OpenPLC (Lógica Físico-Sensorial en ESP32)

El programa implementa un control reactivo gobernado por eventos en tiempo real:

* **Rungs 1 y 2 (Lazo Maestro de Seguridad y Reset General):**  
  `SYS_RUN` se enclava al pulsar `BTN_START` (sin stop ni fin de lote). Al presionar `BTN_STOP`, se activan bobinas `RESET` sobre `ETAPA_LLENADO`, `ETAPA_TRANSP` y `ETAPA_ESPERA`.  
  ![Rungs 1 y 2](images/openplc_rungs_01_02.png)

* **Rungs 3 a 5 (Señalización y Acondicionamiento de Señal):**  
  Manejo directo de `LED_VERDE_RUN` y `LED_ROJO_FALLA`. El Rung 5 genera el pulso `PULSO_FRUTA` filtrado por `SYS_RUN` y `ETAPA_LLENADO`.  
  ![Rungs 3 a 5](images/openplc_rungs_03_05.png)

* **Rungs 6 a 9 (Conteo de Fruta y Banda 1):**  
  El bloque contador `CTU` acumula los pulsos de mandarina ($PV=5$). Al activarse `CAJA_LLENA`, se apaga `MOT_BANDA_ALTA` y se activa `ETAPA_TRANSP`.  
  ![Rungs 6 a 8](images/openplc_rungs_06_08.png)  
  ![Rungs 8 a 9](images/openplc_rungs_08_09.png)

* **Rungs 10 a 14 (Despacho de Caja, Fin de Carrera y Lote):**  
  `MOT_BANDA_BAJA` opera hasta que la caja conmuta `SENS_CAJA_FIN`. El pulso incrementa `CONT_CAJAS` ($PV=2$). Al llegar a la meta, se enciende la bandera `LOTE_COMPLETO`.  
  ![Rungs 10 a 11](images/openplc_rungs_10_11.png)  
  ![Rungs 12 a 14](images/openplc_rungs_12_14.png)

---

## 7. Desarrollo de Supervisión HMI en CODESYS (Lógica Cronometrada)

En concordancia con el enunciado, la versión en CODESYS opera simulando la dinámica mediante **temporizadores determinísticos (`TON`)**:

![Interfaz HMI CODESYS](images/codesys_hmi.png)

* **Monitoreo Gráfico:** Esquematización interactiva de la Banda 1 (exportación) y Banda 2 (despacho de cajas), balizas virtuales de RUN y FALLA, y visualización numérica del conteo de unidades y cajas.
* **Control de Calidad:** Switch `SIMULAR DESCARTE (< 10 cm)` que inhibe el avance del contador de fruta para emular mandarinas desviadas a consumo local.
* **Lógica LADDER:**  
  `Timer_Ciclo_Fruta` ($PT=3\text{ s}$) se autorreinicia a través de su contacto negado `.Q`, emulando el avance uniforme de las frutas. Al completarse la caja, se detiene la Banda 1 y se dispara `Timer_Cambio_Caja` ($PT=3\text{ s}$) para simular el desplazamiento del empaque.  
  ![Lógica CODESYS 1](images/codesys_ladder_part1.png)  
  ![Lógica CODESYS 2](images/codesys_ladder_part2.png)

---

## 8. Registro de Ingeniería: Diagnóstico y Solución de Contingencias de Campo

### Caso 1: Caídas de Tensión Inductivas en Módulo de Potencia (Brownout)
* **Síntoma:** Al arrancar los motores de las cintas, el ESP32 se reseteaba repetidamente en un ciclo infinito.
* **Causa Física:** La corriente de arranque (*inrush current*) de los motores DC provocaba una caída severa de voltaje en el bus de 5V compartido, disparando la protección de brownout del microcontrolador.
* **Solución de Ingeniería:** Se separaron físicamente 3 fuentes de 5V (motores, ESP32 y sensores) unidas únicamente por la línea de tierra común (**GND compartido**), y se aisló el comando mediante un módulo de relés optoacoplados.

### Caso 2: Señales Fantasma por Entradas Digitales Flotantes
* **Síntoma:** Las bobinas en OpenPLC oscilaban sin accionar los botones físicos.
* **Causa Física:** Alta impedancia de los terminales de entrada del ESP32 captando ruido electromagnético ambiental.
* **Solución de Ingeniería:** Adición de resistencias físicas **pull-down de $10\text{ k}\Omega$ a GND** en cada contacto de botón.

---

## 9. Balance Final y Declaración del Uso de Asistencia IA

### Conclusiones
* Se logró automatizar la línea de clasificación y empaque satisfaciendo las especificaciones de Fruver 1A S.A., implementando la dualidad de proceso por tiempo en CODESYS y proceso por sensores en OpenPLC.
* La arquitectura tri-fuente con GND común y resistencias pulldown aseguró la fiabilidad y robustez industrial del prototipo físico.

### Declaración Obligatoria de Inteligencia Artificial (Numeral 2.b)
1. **Herramienta Consultada:** Google Antigravity y OpenAI ChatGPT.
2. **Consultas Técnicas y Respuestas:**
   * *Consulta sobre temporizador autorrearmable en CODESYS:*  
     * *Pregunta:* "¿Cómo estructurar un ciclo periódico continuo en LADDER con bloque TON para simular el flujo de mandarinas?"  
     * *Respuesta:* Conectar en la entrada `IN` del bloque un contacto normalmente cerrado referenciado a la salida del propio timer (`NOT Timer.Q`).
   * *Consulta sobre reinicio de ESP32 con motores DC:*  
     * *Pregunta:* "¿Por qué el ESP32 se reinicia al accionar los motores con el puente H/relé si la fuente entrega 5V?"  
     * *Respuesta:* El pico de corriente y ruido inductivo de los motores provocan brownout en el regulador del microcontrolador. Debe desacoplarse la alimentación utilizando fuentes independientes para motores y control, conectadas a un GND común.
   * *Consulta sobre entradas flotantes en OpenPLC:*  
     * *Pregunta:* "¿Cómo estabilizar las entradas digitales de botones en un ESP32 con OpenPLC?"  
     * *Respuesta:* Conectar resistencias pulldown de $10\text{ k}\Omega$ a tierra en cada pin GPIO para fijar el nivel de reposo a 0V.
3. **Validación Experimental:**  
   * Medición con multímetro de la tensión en el ESP32, verificando estabilidad en $4.98\text{ V}$ durante la marcha simultánea de ambos motores.
   * Comprobación en banco de pruebas físico de la supresión total de falsos disparos en la botonera.
   * Simulación y verificación paso a paso del lazo de temporización en CODESYS antes de exportar el HMI definitivo.
