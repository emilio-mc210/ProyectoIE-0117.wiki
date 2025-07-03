# Biblioteca `vrg`

Se escogió el uso de la biblioteca `vrg` porque facilita la implementación de flags y argumentos posicionales en el programa. 

En la función `main` del programa se debe utilizar `vrgcli()`, la cual obtiene las diferentes opciones ingresadas por el usuario (ya sean banderas o argumentos) y dentro de esta se utiliza `vrgarg()` que permite definir lo que se va a hacer con cada opción.

### Instalación

Se debe incluir el archivo header `vrg.h` en el directorio `src/` del proyecto.

Para poder descargarlo y más información: [vrg](https://github.com/rdentato/vrg?tab=readme-ov-file)

# Descripción del programa

El código `cli.c` es un programa de userspace que permite interacciones entre el char device creado con el módulo del kernel y el usuario. Es muy útil porque se evita el uso de comandos como `cat` y `echo` junto a operadores de redirección.

Además, se da el uso de las funciones `open()`,`read()`,`write()`y`close()` que son llamadas del sistema e interactúan directamente con el kernel. En este caso funcionan para realizar acciones con el char device y se definen en el código que crea el dispositivo (`chardev.c`) como se muestra a continuación:

```c
ssize_t dev_read(struct file *filep, char *buffer, size_t len, loff_t *offset);
ssize_t dev_write(struct file *filep, const char *buffer, size_t len, loff_t *offset);
int dev_open(struct inode *inode, struct file *filep);
int dev_release(struct inode *inode, struct file *filep);
```
Se pueden utilizar nombres propios de las funciones como `dev_read` o `dev_release` porque se utiliza el struct file_operations, que decide cual función se va a llamar dependiendo de la operación que se quiere realizar con el dispositivo. Para cualquier acción, se debe abrir el dispositivo y se debe hacer uso de un file descriptor (variable `fd`) que muestra si se logró abrir o no. Igualmente, cuando se realiza cualquier acción, es necesario cerrar el dispositivo para no provocar algún comportamiento inesperado con `close()`.

En el caso de leer el buffer, se debe usar `read()`, dejar espacio para el carácter nulo y comprobar si se quiere leer todo el buffer o solo la última entrada (depende del parámetro `last_only`) para después imprimir lo obtenido. Para escribir una entrada se necesita asignar memoria dinámica dependiendo del largo del mensaje (dejando espacio para `\0`) y se usa `write()` para escribir esta entrada. Para limpiar el buffer también se utiliza `write()` porque en el dispositivo se configuró para detectar "CLEAR" como una opción especial que libera todas las entradas. Finalmente, para contar las entradas que posee el dispositivo se debe leer por completo y buscar la cantidad de saltos de línea `\n`, por lo que se emplea `strtok()` para separar la cadena de caracteres con todas las entradas.

# Formas de uso
### Flags
El programa tiene la opción de utilizar las siguientes flags:
* `-h` Muestra ayuda de como utilizar el programa.
* `-l` Muestra el último mensaje del char device.
* `-r` Lee el char device, imprime todas las entradas.
* `--count` Cuenta la cantidad de entradas en el char device.
* `--clean` Limpia las entradas del char device.

### Argumentos posicionales
El programa solo acepta `1` argumento posicional opcional y que es el texto que se desea escribir en el dispositivo de caracteres, por lo que se pueden emplear flags y escribir en el buffer al mismo tiempo.

# Ejemplos de ejecución
```console
usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli Hola
Escribiendo: Hola
usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli Hola2 -r
Escribiendo: Hola2
Leyendo dispositivo:
Hola
Hola2

usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli --count
Número de entradas: 2

usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli -l
Ultimo mensaje:
Hola2

usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli --clean
Limpiando buffer

usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli -r
Leyendo dispositivo:

usr@usr-VirtualBox:~/ProyectoIE-0117$ ./cli -h
USAGE:
  cli [OPTION] [message] ...
  Programa de userspace v1.0

ARGUMENTS:
  [message]	The string to write on the char device

OPTION:
  -h       	Desplegar ayuda
  -l       	Mostrar ultimo mensaje
  --clean  	Limpiar el buffer
  -r       	Leer el char device
  --count  	Contar las entradas del device

```