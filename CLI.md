# Biblioteca `vrg`
Se debe descargar el archivo vrg.h de https://github.com/rdentato/vrg y colocarse en el directorio src/ para poder compilar.

# Descripción del programa

El código `cli.c` es un programa de userspace que permite interacciones entre el char device creado con el módulo del kernel y el usuario. Es muy útil porque se evita el uso de comandos como `cat` y `echo`.

Se utiliza la biblioteca `vrg` porque facilita la implementación de flags y argumentos posicionales. En el `main` del programa se utiliza la función `nombre de funcion`, la cual permite "buscar" y dentro de esta se utiliza `la otra funcion` que permite "atrapar" los argumentos o banderas, según se especifique. Para poder especificar el uso de una 

# Formas de uso
### Flags
El programa tiene la opción de utilizar las siguientes flags:

* `-h` Muestra ayuda de como utilizar el programa.
* `-l` Muestra el último mensaje del char device.
* `-r` Lee el char device, imprime todas las entradas.
* `--count` Cuenta la cantidad de entradas en el char device.
* `--clear` Limpia las entradas del char device.

### Argumentos posicionales
* agregar un argumento es querer que eso se escriba en el char device.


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