# DOOM en ESP32-S3 — Port con Arduino Framework

> **Proyecto Final — Sistemas Embebidos**  
> Tecnologico de Estudios Superiores | Ingenieria en Sistemas Computacionales  

## Equipo de Desarrollo

| Integrante          | Rol / Actividades asignadas |
|---------------------|-----------------------------|
| Jesus Armando Martinez | Desarrollo principal: port del motor PrBoom a Arduino framework, driver SPI del display ILI9341, implementacion de flash mapping para WADs, sistema de video (`i_video_arduino.c`), acceso a sistema (`i_system_arduino.c`), punto de entrada FreeRTOS (`main.cpp`), configuracion de PlatformIO y tabla de particiones |
| Pablo               | Recoleccion y adquisicion de materiales: ESP32-S3-N16R8, pantalla ILI9341, botones, cables y protoboard |
| Ana Maria           | Documentacion: redaccion del README, descripcion tecnica del proyecto y guia de instalacion |
| Ygael               | Documentacion: apoyo en la redaccion del README y revision de la guia de uso |
| Abraham             | Pruebas y verificacion: testing del firmware en hardware real, validacion de conexiones, reporte de errores |

---

---

## Descripcion General

Port funcional del videojuego **DOOM (1993)** corriendo en un microcontrolador **ESP32-S3** usando el framework de Arduino y el motor open source **PrBoom**. El objetivo del proyecto fue demostrar que hardware embebido de bajo costo puede ejecutar un motor de videojuego 3D clasico con las optimizaciones correctas.

El juego corre a resolusion nativa de **320x240** en una pantalla TFT ILI9341, con control mediante botones fisicos.

**¿Por que Arduino y no ESP-IDF?**  
El ESP-IDF nativo causaba reinicios en bucle (`TG0WDT_SYS_RST`) en el modulo YD-ESP32-S3. Migrar a Arduino framework resolvio el problema de compatibilidad del bootloader sin sacrificar acceso a las APIs de bajo nivel del ESP32 (PSRAM, flash mapping, FreeRTOS).

---

## Hardware Requerido

| Componente         | Especificacion                        |
|--------------------|---------------------------------------|
| Microcontrolador   | ESP32-S3-N16R8 (16MB Flash, 8MB PSRAM)|
| Pantalla           | ILI9341 320x240 TFT (SPI)             |
| Botones            | 6-8 push buttons (normales abiertos)  |
| Cables             | Dupont macho-hembra                   |
| Protoboard         | Opcional                              |

---

## Diagrama de Conexiones

### Display ILI9341

```
ILI9341 Pin    ->   ESP32-S3 GPIO
-----------         -------------
VCC            ->   3.3V
GND            ->   GND
CS             ->   GPIO 10
RESET          ->   GPIO 9
DC / RS        ->   GPIO 8
MOSI / SDA     ->   GPIO 11
SCK / CLK      ->   GPIO 12
LED / BLK      ->   GPIO 2  (o directo a 3.3V)
MISO           ->   No conectar
```

### Botones (GPIO -> GND, pull-up interno activo)

```
Funcion    GPIO    Descripcion
--------   ----    -----------
UP         1       Avanzar
DOWN       3       Retroceder
LEFT       14      Girar a la izquierda
RIGHT      21      Girar a la derecha
FIRE       47      Disparar
USE        48      Abrir puertas / Usar
ENTER      45      Menu / Iniciar
STRAFE     13      Movimiento lateral
```

> **IMPORTANTE:** Los pines de botones no deben coincidir con los del display (8, 9, 10, 11, 12).

---

## Estructura del Proyecto

```
doom_arduino/
├── platformio.ini              # Configuracion de PlatformIO
├── partitions.csv              # Tabla de particiones flash (16MB)
├── flash_wads.bat              # Script Windows para subir WADs
├── flash_wads.py               # Script Python para subir WADs
├── prboom-plus.wad             # Recursos del motor (incluido)
├── src/
│   ├── main.cpp                # Punto de entrada (setup/loop Arduino)
│   ├── spi_lcd_arduino.cpp     # Driver ILI9341 via Hardware SPI
│   ├── i_video_arduino.c       # Sistema de video y lectura de botones
│   └── i_system_arduino.c      # Flash mapping y funciones de sistema
└── lib/
    ├── prboom/                 # Motor DOOM — PrBoom (sin modificar)
    │   ├── *.c / *.h
    │   └── library.json
    └── prboom-esp32-compat/    # Capa de compatibilidad ESP32
        ├── *.c / *.h
        └── library.json
```

---

## Mapa de Particiones Flash

| Particion | Offset     | Tamanio   | Contenido             |
|-----------|------------|-----------|-----------------------|
| nvs       | 0x9000     | 20 KB     | Variables NVS         |
| otadata   | 0xE000     | 8 KB      | OTA metadata          |
| app0      | 0x10000    | 1 MB      | Firmware compilado    |
| iwad      | 0x120000   | 14.5 MB   | doom2.wad (IWAD)      |
| pwad      | 0xFA0000   | 384 KB    | prboom-plus.wad (PWAD)|

---

## Instalacion y Uso

### Requisitos de Software

- [Visual Studio Code](https://code.visualstudio.com/)
- Extension **PlatformIO** para VS Code
- Python 3.x (para scripts de flash)

### 1. Clonar el repositorio

```bash
git clone https://github.com/jesusmtzrbl/doom-esp32-s3-arduino.git
cd doom-esp32-s3-arduino
```

### 2. Obtener doom2.wad

Necesitas una copia legal de `doom2.wad` (~14 MB). Puedes comprarlo en Steam o GOG.  
Coloca el archivo en la raiz del proyecto.

### 3. Compilar el firmware

Abrir el proyecto en VS Code con PlatformIO instalado y hacer click en **Build**, o desde terminal:

```bash
pio run
```

Resultado esperado:
```
RAM:   [====      ]  40.9% (used 133892 bytes from 327680 bytes)
Flash: [========  ]  81.1% (used 849941 bytes from 1048576 bytes)
========================= [SUCCESS] =========================
```

### 4. Flashear el firmware

```bash
pio run --target upload --upload-port COM10
```

### 5. Flashear los archivos WAD

**Opcion A — Script automatico (Windows):**
```
Doble click en flash_wads.bat
```

**Opcion B — Comandos manuales:**

```bash
# doom2.wad (~1 minuto de espera)
python %USERPROFILE%\.platformio\packages\tool-esptoolpy\esptool.py ^
    --chip esp32s3 --port COM10 --baud 921600 ^
    write_flash 0x120000 doom2.wad

# prboom-plus.wad
python %USERPROFILE%\.platformio\packages\tool-esptoolpy\esptool.py ^
    --chip esp32s3 --port COM10 --baud 921600 ^
    write_flash 0xFA0000 prboom-plus.wad
```

> Cambia `COM10` por el puerto que aparece en tu Administrador de dispositivos.

### 6. Jugar

1. Presiona **RESET** en el ESP32-S3
2. Espera a que cargue (unos segundos)
3. Presiona **ENTER** (GPIO 45) para iniciar el juego

---

## Monitor Serial

Para ver el log de arranque:

```bash
pio device monitor --port COM10 --baud 115200
```

Salida esperada al iniciar:
```
=== DOOM ESP32-S3 Arduino ===
Step 1: Disabling watchdogs...
Step 2: Watchdogs disabled
Step 3: Creating DOOM task...
Step 4: DOOM task created
DOOM task starting...
Initializing display in DOOM task...
ILI9341 initialized!
Display ready!
```

---

## Aspectos Tecnicos Destacados

### Arquitectura de Tareas (FreeRTOS)

El motor DOOM corre en una tarea dedicada de FreeRTOS con **32 KB de stack** en el nucleo 1, necesario para cargar las texturas del juego en memoria. Los watchdogs se deshabilitan para permitir el procesamiento intensivo sin interrupciones.

### Acceso a Flash mediante Memory Mapping

Los archivos WAD se almacenan directamente en la flash del ESP32 y se acceden via `spi_flash_mmap()`, que mapea regiones de flash al espacio de memoria virtual. Esto elimina la necesidad de un sistema de archivos (SPIFFS/LittleFS) y reduce el overhead.

### Driver SPI por Hardware

El display ILI9341 se maneja con **Hardware SPI a 40 MHz** usando `SPIClass(HSPI)`. La conversion de paleta indexada de 8 bits a RGB565 se realiza en CPU por linea antes del envio, optimizando el uso de memoria de la pantalla.

### Paleta de Colores

DOOM usa internamente una paleta de 256 colores en formato RGB888. Se convierte a **RGB565** (formato nativo del ILI9341) en `I_SetPalette()` sin byte-swap, ya que los bytes se envian MSB primero directamente por SPI.

---

## Solucion de Problemas Comunes

| Problema | Causa probable | Solucion |
|----------|---------------|----------|
| Pantalla negra | Pines incorrectos o sin voltaje en BLK | Verificar cableado y que GPIO 2 este en HIGH |
| Colores incorrectos | Byte-swap en paleta | Usar `(r<<11)\|(g<<5)\|b` sin swap |
| Juego lento | SPI en modo software | Usar `SPIClass(HSPI)` a 40MHz |
| Error "WAD not found" | WAD en direccion incorrecta | Flashear a exactamente 0x120000 |
| Botones sin respuesta | Conflicto de pines con display | Usar GPIOs 1,3,13,14,21,45,47,48 |
| ESP32 en bootloop | Stack insuficiente | Aumentar stack a 32768 bytes |
| Pantalla gris/ruido | Conflicto de pines | Verificar que botones no usen GPIOs 8-12 |

---

## Creditos y Referencias

- **id Software** — Creadores originales de DOOM (1993)
- **PrBoom** — Motor open source de DOOM: [prboom.sourceforge.net](http://prboom.sourceforge.net)
- **esp32-doom** — Port original para ESP-IDF por [nicowillis](https://github.com/nicowillis/esp32-doom)
- **Arduino-ESP32** — Framework Arduino para ESP32: [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)

---

## Licencia

El codigo fuente de este port (archivos en `src/`) se publica bajo **MIT License**.  
El motor PrBoom (`lib/prboom/`) esta bajo **GPL v2**.  
DOOM es propiedad de **id Software / Bethesda**. Se requiere una copia legal del juego.
