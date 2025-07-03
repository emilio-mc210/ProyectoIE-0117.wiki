# Funcionamiento general del Módulo

Este módulo sigue la estructura estándar de los módulos del kernel de Linux y define dos funciones principales, una función de inicialización del módulo y otra de limpieza del módulo. Estas funciones son registradas en el kernel mediante las macros `module_init` y `module_exit` que determinan el comportamiento del sistema al cargar o descargar el módulo. 

## Función de inicialización 
La función `mymodule_init(void)` es llamada automáticamente por el kernel cuando el módulo es cargado en el sistema utilizando el comando `insmod`.
El objetivo principal es preparar el modulo para su funcionamiento, lo que implica reservar recursos, registrar el dispositivo e inicializar estructuras de datos internas. 
En este caso la finalidad principal de esta función es atribuir la inicialización a la función `init_chardev()` para que se encargue de realizar la inicialización del módulo. 

Se utiliza el macro `__init` el cual le indica al compilador y al kernel que la función solo se utilizará durante la fase de carga del módulo. Una vez ejecutada la función, puede ser descartada para optimizar recursos. 


## Función de Limpieza 
La función `mymodule_exit(void)` es llamada por el kernel automáticamente cuando el módulo es descargado del sistema. Cuando se utiliza el comando `rmmod`. Su propósito es liberar todos los recursos que fueron reservados durante la inicialización o ejecución del módulo, lo cual incluye desregistrar dispositivos, liberar memoria asignada y eliminar estructuras de datos. Al igual que la función de inicialización, la función de limpieza atribuye la limpieza del módulo a una función externa, en este caso `cleanup_chardev()`. 

Se usa el macro `__exit` para indicar que está función solo será utilizada durante la descarga del módulo. La función es de tipo `void`, por lo que no devuelve ningún valor al kernel. Se asume que las operaciones de limpieza no deberían fallar y en caso de errores internos, estos deben ser gestionados internamente o mediante mensajes de depuración `(printk)`, pero no propagados al sistema.

## Registro del Módulo
Los macros `module_init()` y `module_exit()` indican al kernel qué funciones deben de ejecutarse en los eventos de inicialización y limpieza respectivamente.

## Declaración de Licencia
`MODULE_LICENSE("GPL")` informa al kernel que el módulo se distribuye bajo la licencia **GPL (General Public License)**. Esto es necesario para que el kernel permita que el módulo acceda a ciertas interfaces internas, evitando marcarlo como "**tainted**", lo que puede limitar su funcionamiento y dificultar el soporte.

Además, garantiza que el código del módulo cumpla con los principios de software libre y abierto compatibles con el kernel de Linux.


