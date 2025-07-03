# Descripción

Este proyecto implementa un **módulo del kernel de Linux** que registra un **dispositivo de caracteres (char device)** y un **programa en espacio de usuario** que interactúa con él mediante operaciones estándar como lectura, escritura.

**Para más información:**
* [Modulo](https://github.com/emilio-mc210/ProyectoIE-0117/wiki/M%C3%B3dulo)
* [Char device](https://github.com/emilio-mc210/ProyectoIE-0117/wiki/Char-device)
* [Programa de userspace](https://github.com/emilio-mc210/ProyectoIE-0117/wiki/CLI)

## Estructura del proyecto

├── Makefile  
├── src/  
│ ├── modulo.c  
│ ├── chardev.c  
│ ├── chardev.h  
│ ├── last.c  
│ ├── last.h  
│ ├── cli.c  
│ └── vrg.h  

- `modulo.c`: Código fuente del módulo del kernel.
- `chardev.c` `chardev.h` `last.c` `last.h`: Código fuente del dispositivo de caracteres y funcionalidades del mismo.
- `cli.c`: Contiene el código del programa en espacio de usuario para comunicarse con el char device.
- `vrg.h`: Biblioteca necesaria para la compilación del programa en user space. Documentación de la biblioteca: [vrg.h](https://github.com/rdentato/vrg?tab=readme-ov-file)

# Advertencias

Este proyecto es solo para propósitos educativos. Ejecutar código en el espacio del kernel puede comprometer la estabilidad del sistema.
Asegúrese de remover el módulo correctamente para evitar efectos indeseados.

Se recomienda el uso de una máquina virtual para la ejecución del código del repositorio. 

# Referencias 
[1] Peter Jay Salzman, Michael Burian, Ori Pomerantz, "The Linux Kernel Module Programming Guide", 2021. [En línea]. Disponible: https://sysprog21.github.io/lkmpg/

[2] Linux kernel source code (v6.11). [En línea]. Disponible: https://elixir.bootlin.com/linux/v6.11/source/include/linux/fs.h#L2022 .

[3] Jonathan Corbet, Alessandro Rubini, Greg Kroah-Hartman, "Linux Device Drivers", 3rd Edition, 2005. [En línea]. Disponible: https://lwn.net/Kernel/LDD3/
