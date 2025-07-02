# Biblioteca `vrg`

Se escogió el uso de la biblioteca `vrg` porque facilita la implementación de flags y argumentos posicionales en el programa. 

En la función `main` del programa se debe utilizar `vrgcli()`, la cual obtiene las diferentes opciones ingresadas por el usuario (ya sean banderas o argumentos) y dentro de esta se utiliza `vrgarg()` que permite definir lo que se va a hacer con cada opción.

### Instalación

Se debe incluir el archivo header `vrg.h` en el código del proyecto.

Para poder descargarlo y más información: [vrg](https://github.com/rdentato/vrg?tab=readme-ov-file)

# Descripción del programa

El código `cli.c` es un programa de userspace que permite interacciones entre el char device creado con el módulo del kernel y el usuario. Es muy útil porque se evita el uso de comandos como `cat` y `echo` junto a operadores de redirección.

especifique. Para poder especificar el uso de una 

# Formas de uso
### Flags
El programa tiene la opción de utilizar las siguientes flags:
* `-h` Muestra ayuda de como utilizar el programa.
* `-l` Muestra el último mensaje del char device.
* `-r` Lee el char device, imprime todas las entradas.
* `--count` Cuenta la cantidad de entradas en el char device.
* `--clear` Limpia las entradas del char device.

### Argumentos posicionales
El programa solo acepta `1` argumento posicional opcional y que es el texto que se desea escribir en el dispositivo de caracteres.

# Ejemplos de ejecución
```
./cli Hola
./cli Hola2 -r
***

Hola
Hola2
./cli --count
2
```