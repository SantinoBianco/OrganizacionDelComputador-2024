# Organización del Computador — gráficos en Assembly ARM64

Laboratorio académico de **Organización del Computador (2024)** con código en **Assembly AArch64 (ARM de 64 bits)**, preparado para ejecutarse en una **Raspberry Pi 3 emulada con QEMU**.

El trabajo dibuja directamente en un **framebuffer de 640 × 480 píxeles y 32 bits por píxel**. El código contiene dos ejercicios: una escena dibujada con figuras geométricas y una variante con un bucle de animación.

> El repositorio conserva el nombre de la materia. El código del proyecto está en `Laboratorio2_Bianco_Cordoba_Reyna/`.

## Conceptos utilizados

- Assembly AArch64, registros e instrucciones.
- Acceso y escritura a memoria mediante direcciones.
- Representación de píxeles y framebuffer.
- Rutinas para dibujar formas (rectángulos, círculos y otros elementos de la escena).
- Compilación cruzada y emulación con QEMU.

## Estructura del repositorio

```text
OrganizacionDelComputador-2024/
└── Laboratorio2_Bianco_Cordoba_Reyna/
    ├── ejercicio-1/
    │   ├── app.s            # Código de dibujo de la primera escena
    │   ├── start.s          # Inicialización del framebuffer
    │   ├── Makefile
    │   ├── memmap
    │   └── README.md
    └── ejercicio-2/
        ├── app.s            # Versión con loop de animación
        ├── start.s
        ├── Makefile
        ├── memmap
        └── README.md
```

En el código de `app.s` aparecen rutinas y dibujos de elementos como **cielo, carretera, nubes, ruedas y líneas**. En el segundo ejercicio se encuentra un bloque `loop_animation`. Ambos directorios cuentan con documentación propia y los archivos necesarios para generar la imagen `kernel8.img` del programa.

- [Código del ejercicio 1](./Laboratorio2_Bianco_Cordoba_Reyna/ejercicio-1/app.s)
- [Código del ejercicio 2](./Laboratorio2_Bianco_Cordoba_Reyna/ejercicio-2/app.s)

## Cómo compilar y ejecutar

Necesitás **Linux o un entorno equivalente** con:

- `make`;
- ensamblador y herramientas binutils AArch64 (`aarch64-linux-gnu-as`, `ld`, `objcopy`, `objdump`);
- `qemu-system-aarch64` con soporte para la máquina `raspi3b`.

En Ubuntu/Debian, una instalación habitual es:

```bash
sudo apt update
sudo apt install make binutils-aarch64-linux-gnu gcc-aarch64-linux-gnu qemu-system-arm
```

### 1. Clonar

```bash
git clone https://github.com/SantinoBianco/OrganizacionDelComputador-2024.git
cd OrganizacionDelComputador-2024
```

### 2. Ejecutar el primer ejercicio

```bash
cd Laboratorio2_Bianco_Cordoba_Reyna/ejercicio-1
make runQEMU
```

El `Makefile` ensambla los archivos `.s`, genera `kernel8.elf` y `kernel8.img`, y lanza QEMU con una Raspberry Pi 3B emulada.

Para compilar sin lanzar el emulador:

```bash
make
```

Para limpiar los artefactos de compilación:

```bash
make clean
```

### 3. Ejecutar el segundo ejercicio

En otra terminal, o luego de cerrar QEMU del primer ejercicio:

```bash
# Desde la raíz del repositorio:
cd Laboratorio2_Bianco_Cordoba_Reyna/ejercicio-2
make runQEMU
```

El segundo ejercicio utiliza la misma cadena de herramientas y está organizado alrededor de un bucle de animación.

### Notas para ejecutar

- Los Makefiles usan explícitamente la máquina QEMU **`raspi3b`** y una conexión de prueba por socket Unix `/tmp/qtest.sock`. No conviene iniciar los dos emuladores al mismo tiempo sin revisar esa configuración.
- Ambos READMEs originales también explican el uso de Docker y un **GPIO Manager**, pero el Makefile apunta a `bin/gpiom` y **ese ejecutable no está incluido en las carpetas del repositorio**. Por lo tanto, `make runGPIOM` no debería considerarse un paso automático garantizado.
- El Dockerfile se basa en una versión antigua de Debian, por lo que podría requerir ajustes en entornos actuales.
- Las instrucciones se derivan de los Makefiles originales; la ejecución gráfica no fue verificada recientemente.

## Qué demuestra este laboratorio

Conocimientos de **arquitectura de computadoras**, desarrollo en lenguaje ensamblador, **manejo de registros y memoria**, programación cercana al hardware y emulación de una plataforma ARM64.

---

**Proyecto académico grupal — FAMAF, Universidad Nacional de Córdoba.** Para detalles adicionales sobre el framebuffer y el entorno, consultá el [README del ejercicio 1](./Laboratorio2_Bianco_Cordoba_Reyna/ejercicio-1/README.md) y el [README del ejercicio 2](./Laboratorio2_Bianco_Cordoba_Reyna/ejercicio-2/README.md).
