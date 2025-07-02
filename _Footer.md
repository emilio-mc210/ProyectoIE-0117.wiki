
# Funcionamiento general del Módulo

El modulo presentado sigue la estructura estándar de los módulos del kernel de Linux y define dos funciones principales, una función de inicialización del modulo y otra de limpieza del modulo. EStas funciones son registradas en el kernel mediante las macros 'module_init' y 'module_exit' que determinan el comportamiento del sistema al cargar o descargar el módulo. 

## Función de inicialización 
EStá función es llamada automáticamente por el kernel cuando el módulo es cargado en el sistema utilizando el comando `insmod`.
El obetivo principal es preparar el modulo para su funcionamineto, lo que implica reservar recursos, registrar el dispositivo e inicializar estructuras de datos internas. 
En este caso la finalidad principal de está función es atribuir la inicialización a la función init_chardev() para que se encargue de realizar la inicialización. 

```c
static int __init mymodule_init(void) {
    return init_chardev();
}
```
Se utiliza el macro __init el cual le indica al compilador y al kernel que la función solo s eutilizará durante la fase de carga del módulo. Una vez ejecutada la función, puede ser descartada para optimizar recursos. 


## Función de Limpieza 

