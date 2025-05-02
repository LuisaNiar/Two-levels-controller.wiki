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

1. **Simulación inicial en Tinkercad** del comportamiento del sensor LM35 + LED con lógica básica.
2. **Programación del ESP32** para:
   - Lectura del LM35 (GPIO34)
   - Envío de datos a ThingSpeak
   - Respuesta como esclavo I2C
3. **Programación del Arduino Uno** como maestro I2C:
   - Solicita datos al ESP32
   - Activa el LED si `temp > 30 °C`
4. **Integración de hardware** entre ESP32 y Arduino Uno con GND común y conexiones SDA/SCL.
5. **Validación del prototipo** mediante mediciones reales y revisión en el monitor serial y en ThingSpeak.

---

## CODESYS

*No aplica en esta implementación, ya que se utilizó ESP32 y Arduino Uno con programación en Arduino IDE. La lógica Ladder solo se abordó en simulaciones externas previas.*

---

## OpenPLC

*No se utilizó OpenPLC directamente. La automatización se logró con microcontroladores programados directamente, cumpliendo las funciones de adquisición, decisión y actuación.*

---

## Físico

- El sistema fue montado en protoboard.
- El LM35 se conectó al ESP32 (VCC, GND, GPIO34).
- El ESP32 se alimentó por USB y envió datos por WiFi y por I2C.
- El Arduino Uno, también alimentado por USB, recibió los datos y activó el LED (pin 2).
- El GND del ESP32 y el Uno se conectaron para permitir comunicación I2C correcta.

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

## Problemas de conexión

- El ESP32 no se conectaba inicialmente a la red WiFi por usar una red de 5 GHz.
- La lectura del sensor LM35 se registraba como 0 al inicio.
- Hubo conflictos por no compartir GND entre los dos dispositivos.

---

## Solución improvisada

- Se cambió a la red WiFi de 2.4 GHz: `FAMILIA NINO ARDILA_2.4GHz`.
- Se forzó una lectura del LM35 en el `setup()` para evitar que `lastTemperature` comenzara en 0.
- Se unió el GND del ESP32 y el Arduino Uno para estabilizar la comunicación I2C.

---

## Diseño físico del prototipo

- Se utilizaron cables Dupont y protoboard para facilitar el ensamblaje.
- El ESP32 y el Uno se conectaron físicamente por:
  - SDA: GPIO21 (ESP32) ↔ A4 (Uno)
  - SCL: GPIO22 (ESP32) ↔ A5 (Uno)
  - GND ↔ GND
- El sensor LM35 se montó directamente sobre la protoboard y se aisló con cinta para evitar interferencias térmicas no deseadas.

---

## Análisis y Conclusiones

### Aspectos positivos
- Comunicación I2C estable.
- Visualización en la nube mediante ThingSpeak.
- Fácil de replicar con materiales de bajo costo.

### Desafíos enfrentados
- Compatibilidad con redes WiFi 2.4 GHz.
- Sincronización entre lectura, transmisión y respuesta.
- Calibración del LM35 frente a condiciones ambientales.

### Aprendizajes clave
- Integración de sensores, microcontroladores y servicios en la nube.
- Importancia de validar tanto en simulación como en prototipo real.
- Solución de problemas de conectividad y depuración en tiempo real.

### Conclusión
El sistema desarrollado cumple con todos los requisitos técnicos establecidos. Se validó tanto en simulación como en hardware, integrando múltiples tecnologías y demostrando una solución efectiva, económica y confiable para monitoreo y alerta térmica distribuida. El trabajo colaborativo, el uso de herramientas de simulación y la documentación detallada permitieron una ejecución exitosa del proyecto.
