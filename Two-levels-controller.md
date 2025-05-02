## Descripción Técnica del Proyecto

Este proyecto implementa un sistema automático de control de temperatura distribuido en dos capas, aplicando principios de Automatización y Control de Procesos y cumpliendo con estándares de diseño de ingeniería. El objetivo es brindar una solución funcional, validada mediante simulación y prototipado, que permita detectar condiciones térmicas críticas y reportarlas local y remotamente.

### Arquitectura del sistema

- **Capa 1: Captura y transmisión de datos**
  - Dispositivo: ESP32 DevKit V1
  - Sensor: LM35 analógico, conectado al pin GPIO34
  - Funciones:
    - Conversión analógica a digital
    - Publicación de temperatura en ThingSpeak (protocolo HTTP)
    - Respuesta como esclavo I2C ante solicitudes del maestro
- **Capa 2: Control y acción local**
  - Dispositivo: Arduino Uno
  - Funciones:
    - Solicitud de datos al esclavo (ESP32) vía I2C
    - Activación de LED de alerta cuando la temperatura supera los 30 °C

### Validación

- El prototipo fue validado en un entorno real usando dos microcontroladores conectados por bus I2C.
- Se realizaron pruebas de comunicación, lectura de datos en condiciones normales y respuesta a estímulos térmicos (calor directo al sensor).
- El ESP32 demostró conexión estable a red WiFi (2.4 GHz) y envío exitoso a ThingSpeak.
- Todas las etapas del proceso (medición, envío, control) fueron ejecutadas sin errores.

### Diseño e interconexión

- Se desarrolló un diagrama de bloques funcional con distinción de componentes hardware y módulos software.
- Se documentó el código con funciones separadas para adquisición, comunicación I2C y envío por HTTP.
- Las conexiones fueron validadas entre sensores, actuadores y pines de cada microcontrolador.

### Viabilidad

- El sistema usa sensores económicos (LM35), microcontroladores ampliamente disponibles y servicios gratuitos (ThingSpeak), lo que lo hace replicable y accesible para aplicaciones educativas, ambientales o domésticas.

---

Este diseño evidencia la aplicación del conocimiento visto en clase y se extiende mediante la integración de servicios IoT en la nube, fortaleciendo la apropiación de nuevas tecnologías y fomentando el trabajo colaborativo para el desarrollo de una solución funcional real y profesional.
