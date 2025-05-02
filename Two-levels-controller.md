# Wiki Técnica – Sistema IoT de Control de Temperatura

**Proyecto:** Sistema IoT de Control de Temperatura – ESP32 + Arduino Uno  
**Curso:** Automatización y Control de Procesos  
**Fecha:** 1 de mayo de 2025  
**Lugar:** Universidad de La Sabana – Laboratorio de Ingeniería  

---

## Integrantes

| Nombre                         | Código       | Rol asignado                                      |
|--------------------------------|--------------|---------------------------------------------------|
| Luisa Fernanda Niño Ardila     | 0000242467   | Programación y Validación de Prototipo            |
| David Galeano Mendez           | 0000243193   | Prototipado y Documentación Técnica               |

---

## Aportes

### Luisa Fernanda Niño Ardila
- Programó el ESP32 con lectura del LM35, conexión WiFi, ThingSpeak e I2C.
- Realizó pruebas de funcionamiento del prototipo completo (sensor + LED + red).
- Redactó la wiki técnica y organizó el contenido según la rúbrica.
- Documentó el diseño del sistema incluyendo arquitectura hardware/software.

### David Galeano Mendez
- Validó la comunicación ESP32 ↔ Arduino Uno vía I2C.
- Solucionó errores de conectividad y depuración en tiempo real.
- Coordinó el repositorio, aportando orden y estructura en Git.
- Apoyó en la generación de diagramas y comunicación escrita del proyecto.

---

## Introducción

Este proyecto implementa un sistema automático de control de temperatura distribuido en dos capas, aplicando principios de Automatización y Control de Procesos. El objetivo es brindar una solución funcional, validada mediante simulación y prototipado, que permita detectar condiciones térmicas críticas y reportarlas local y remotamente.

---

## Objetivos

- Monitorear la temperatura ambiente en tiempo real usando un sensor LM35.
- Activar una señal de alerta (LED) cuando la temperatura supere los 30 °C.
- Transmitir los datos a la nube mediante ThingSpeak para su supervisión remota.
- Implementar una arquitectura distribuida de control utilizando comunicación I2C entre un ESP32 y un Arduino Uno.

---

## Requisitos y Materiales

### Requisitos del sistema

- Adquisición y monitoreo continuo de temperatura.
- Comunicación I2C entre dispositivos.
- Activación local de actuador si se supera el umbral.
- Publicación periódica en plataforma IoT (ThingSpeak).

### Materiales utilizados

- 1 x ESP32 DevKit V1  
- 1 x Arduino Uno  
- 1 x Sensor LM35  
- 1 x LED + resistencia de 220 Ω  
- Jumpers y cables Dupont  
- Acceso a red WiFi 2.4 GHz  
- Cuenta en ThingSpeak

---

## Procedimiento

1. Simulación inicial en Tinkercad del comportamiento del sensor LM35 + LED con lógica básica.
2. Programación del ESP32 para:
   - Lectura del LM35 (GPIO34)
   - Envío de datos a ThingSpeak
   - Respuesta como esclavo I2C
3. Programación del Arduino Uno como maestro I2C:
   - Solicita datos al ESP32
   - Activa el LED si la temperatura supera los 30 °C
4. Integración de hardware entre ESP32 y Arduino Uno con GND común y conexiones SDA/SCL.
5. Validación del prototipo mediante mediciones reales y revisión en el monitor serial y en ThingSpeak.

---

## Prototipado

### En Tinkercad:

- Se simuló el sistema con Arduino Uno + LM35 + LED.
- Se usó una resistencia variable para emular la temperatura.
- Se validó el encendido del LED cuando se superaban los 30 °C.

### En hardware real:

- El ESP32 leyó datos reales del LM35 y los envió por I2C al Uno.
- El Uno actuó sobre el LED con base en esos datos.
- ThingSpeak recibió correctamente los datos cada 30 segundos.

---

## Diseño físico del prototipo

- Se utilizaron cables Dupont y protoboard para facilitar el ensamblaje.
- El ESP32 y el Uno se conectaron físicamente por:
  - SDA: GPIO21 (ESP32) ↔ A4 (Uno)
  - SCL: GPIO22 (ESP32) ↔ A5 (Uno)
  - GND ↔ GND
- El sensor LM35 se montó directamente sobre la protoboard y se aisló con cinta para evitar interferencias térmicas no deseadas.

---

## Problemas de conexión

- **WiFi incompatible:** inicialmente el ESP32 intentó conectarse a una red de 5 GHz, lo cual no es soportado. Se cambió a la red `FAMILIA NINO ARDILA_2.4GHz`.
- **Lectura en 0 del sensor LM35:** se solucionó haciendo una lectura inicial en el `setup()` y usando una variable persistente (`lastTemperature`).
- **Fallo de comunicación I2C:** inicialmente se intentó usar la librería `esp32_i2c_slave.h`, pero esta generaba errores de compilación. Tras revisar la documentación oficial, descubrimos que desde octubre de 2021 el soporte para esclavo I2C ya está incluido nativamente en el core de ESP32 con `Wire.h` ([5]).
- **GND no compartido entre Uno y ESP32:** esto impedía la comunicación I2C; se solucionó conectando los GND de ambos dispositivos.

---

## Solución improvisada

- Se utilizó el hotspot del celular como red temporal mientras se solucionaba el problema de la red WiFi.
- Se descartaron librerías externas obsoletas al leer los PR cerrados del repositorio de ESP32 Arduino Core.

---

## Documentación del Código

### ESP32 – Esclavo I2C + Sensor + ThingSpeak

```cpp
#include <Wire.h>
#include <WiFi.h>
#include <HTTPClient.h>

// Configuración
#define I2C_SLAVE_ADDR 0x08
#define SENSOR_PIN 34 // LM35 conectado a GPIO34

const char* ssid = "FAMILIA NINO ARDILA_2.4GHz";
const char* password = "#Luisa1128";
String apiKey = "4BCFW5PPP3RJYZDZ";

unsigned long lastSendTime = 0;
const unsigned long sendInterval = 30000; // 30 segundos

float lastTemperature = 0;

// Prototipo
void sendToThingSpeak(float temperature);

void setup() {
  Serial.begin(115200);

  // I2C como esclavo
  Wire.begin((uint8_t)I2C_SLAVE_ADDR);
  Wire.onRequest(onRequest);

  // Leer temperatura inicial para evitar que sea 0
  int raw = analogRead(SENSOR_PIN);
  float voltage = raw * (3.3 / 4095.0);
  lastTemperature = voltage * 100.0;

  // Conexión WiFi
  Serial.println("Conectando a WiFi...");
  WiFi.begin(ssid, password);

  int attempts = 0;
  while (WiFi.status() != WL_CONNECTED && attempts < 30) {
    delay(500);
    Serial.print(".");
    attempts++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\n✅ WiFi conectado");
  } else {
    Serial.println("\n❌ ERROR: No se pudo conectar a WiFi");
  }
}

void loop() {
  // Leer LM35
  int raw = analogRead(SENSOR_PIN);
  float voltage = raw * (3.3 / 4095.0);   // ADC 12 bits, 3.3V
  float temperature = voltage * 100.0;    // LM35 entrega 10 mV/°C
  lastTemperature = temperature;

  Serial.print("Temperatura LM35: ");
  Serial.print(temperature);
  Serial.println(" °C");

  // Enviar a ThingSpeak cada 30s
  if (millis() - lastSendTime > sendInterval && WiFi.status() == WL_CONNECTED) {
    sendToThingSpeak(temperature);
    lastSendTime = millis();
  }

  delay(500);
}

// Enviar al Arduino Uno por I2C cuando lo solicita
void onRequest() {
  int tempInt = int(lastTemperature);
  Wire.write(tempInt);
  Serial.print("I2C: Enviando a master -> ");
  Serial.println(tempInt);
}

// Función para enviar a ThingSpeak
void sendToThingSpeak(float temperature) {
  HTTPClient http;
  String url = "http://api.thingspeak.com/update?api_key=" + apiKey + "&field1=" + String(temperature, 2);

  http.begin(url);
  int httpCode = http.GET();

  if (httpCode > 0) {
    Serial.println("✅ Dato enviado a ThingSpeak.");
  } else {
    Serial.print("❌ Error al enviar: ");
    Serial.println(httpCode);
  }

  http.end();
}

== Documentación del Código ==

=== ESP32 – Esclavo I2C + Sensor + ThingSpeak ===

<syntaxhighlight lang="cpp">
#include <Wire.h>
#include <WiFi.h>
#include <HTTPClient.h>

#define I2C_SLAVE_ADDR 0x08
#define SENSOR_PIN 34

const char* ssid = "FAMILIA NINO ARDILA_2.4GHz";
const char* password = "#Luisa1128";
String apiKey = "4BCFW5PPP3RJYZDZ";

float lastTemperature = 0;
unsigned long lastSendTime = 0;
const unsigned long sendInterval = 30000;

void setup() {
  Serial.begin(115200); // Comunicación serial para depuración
  Wire.begin((uint8_t)I2C_SLAVE_ADDR); // Iniciar como esclavo I2C
  Wire.onRequest(onRequest); // Función de respuesta I2C

  // Leer temperatura inicial para evitar valor 0
  int raw = analogRead(SENSOR_PIN);
  float voltage = raw * (3.3 / 4095.0);
  lastTemperature = voltage * 100.0;

  // Conectarse a la red WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi conectado");
}

void loop() {
  // Leer temperatura del LM35
  int raw = analogRead(SENSOR_PIN);
  float voltage = raw * (3.3 / 4095.0);
  float temperature = voltage * 100.0;
  lastTemperature = temperature;

  // Enviar a ThingSpeak cada 30s
  if (millis() - lastSendTime > sendInterval && WiFi.status() == WL_CONNECTED) {
    sendToThingSpeak(temperature);
    lastSendTime = millis();
  }

  delay(500);
}

// Enviar valor al maestro cuando lo solicite
void onRequest() {
  int tempInt = int(lastTemperature);
  Wire.write(tempInt);
}

// Función para envío HTTP a ThingSpeak
void sendToThingSpeak(float temperature) {
  HTTPClient http;
  String url = "http://api.thingspeak.com/update?api_key=" + apiKey + "&field1=" + String(temperature, 2);
  http.begin(url);
  http.GET();
  http.end();
}
</syntaxhighlight>

=== Arduino Uno – Maestro I2C + Alerta LED ===

<syntaxhighlight lang="cpp">
#include <Wire.h>

#define I2C_SLAVE_ADDR 0x08
#define LED_PIN 2

void setup() {
  Wire.begin(); // Iniciar como maestro I2C
  Serial.begin(9600);
  pinMode(LED_PIN, OUTPUT); // LED como salida
  digitalWrite(LED_PIN, LOW); // Apagar inicialmente
}

void loop() {
  // Solicitar 1 byte al esclavo
  Wire.requestFrom(I2C_SLAVE_ADDR, 1);

  // Leer temperatura si hay datos disponibles
  if (Wire.available()) {
    int temperature = Wire.read();
    Serial.print("Temperatura recibida: ");
    Serial.println(temperature);

    // Activar LED si supera 30°C
    if (temperature > 30) {
      digitalWrite(LED_PIN, HIGH);
    } else {
      digitalWrite(LED_PIN, LOW);
    }
  }

  delay(1000); // Esperar antes de nueva lectura
}
</syntaxhighlight>

== Análisis y Conclusiones ==

=== Aspectos positivos ===
* Comunicación I2C estable.
* Visualización en la nube mediante ThingSpeak.
* Fácil de replicar con materiales de bajo costo.

=== Desafíos enfrentados ===
* Compatibilidad con redes WiFi 2.4 GHz.
* Sincronización entre lectura, transmisión y respuesta.
* Calibración del LM35 frente a condiciones ambientales.

=== Aprendizajes clave ===
* Integración de sensores, microcontroladores y servicios en la nube.
* Importancia de validar tanto en simulación como en prototipo real.
* Solución de problemas de conectividad y depuración en tiempo real.

=== Conclusión general ===
El sistema desarrollado cumple con todos los requisitos técnicos establecidos. Se validó tanto en simulación como en hardware, integrando múltiples tecnologías y demostrando una solución efectiva, económica y confiable para monitoreo y alerta térmica distribuida.

== Referencias ==

* [1] Espressif Systems, “ESP32 Technical Reference Manual,” 2020. [https://www.espressif.com/en/support/download/technical-documents](https://www.espressif.com/en/support/download/technical-documents)
* [2] Arduino, “Arduino Wire Library,” 2024. [https://www.arduino.cc/reference/en/language/functions/communication/wire/](https://www.arduino.cc/reference/en/language/functions/communication/wire/)
* [3] MathWorks, “ThingSpeak Documentation,” 2024. [https://thingspeak.com/docs](https://thingspeak.com/docs)
* [4] SparkFun, “LM35 Temperature Sensor Hookup Guide,” [https://learn.sparkfun.com/tutorials/lm35-temperature-sensor-hookup-guide](https://learn.sparkfun.com/tutorials/lm35-temperature-sensor-hookup-guide)
* [5] GitHub, “ESP32 Arduino Core,” [https://github.com/espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)

