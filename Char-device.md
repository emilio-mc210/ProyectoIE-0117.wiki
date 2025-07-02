# Funcionamiento del Char Device
Este módulo de kernel implementa un char device que permite la interración entre el espacio de usuario y el espacio de kernel por medio de funciones que permiten que se realicen operaciones de lectura y escritura. Para el funcionamiento del char device, el módulo implementa un buffer circular que almacena mensajes ingresados por el usuario y proporciona comando específicos. 
## Inicialización del dispositivo
El dispositovo se inicializa mediante la funcion `init_chardev()`, la cual registra dinámicamente el número mayor (major number) usando `register_chrdev()`.Luego, se crea una clase de dispositivo con `class_create()`. Una vez creado, se utiliza `device_create()` para crear una entrada en `/dev/` con el nombre de dispositivo, esto permite que el usuario pueda acceder a `/dev/chardev`.

Dentro de esta función, se inicializa el buffer circular mediante la inicialización de todas las posiciones y configurando los punteros `head`, `tail` y `count` a cero. Además, se emplea un spinlock para proteger el acceso al buffer. 
## Estructura y manejo del Buffer Circular
Se emplea un buffer circular para almacenar mensajes escritas por el usuario. Este cuenta con capacidad máxima definida por `MAX_ENTRIES` y cada entrada con un tamaño limitado de `ENTRY_SIZE`. El buffer sigue una lógica FIFO (_First In, First Out_).

Este se declara mediante una estructura (struct) que permite agrupar todos los elementos relacionados con el buffer circular en una sola unidad lógica y facilita el acceso a estos.

Los componentes de la estructura del buffer son:
* `entries[MAX_ENTRIES]`: arreglo de punteros a las entradas almacenadas.
* `head`: índice de la entrada más antigua.
* `count`: cantidad actual de entradas almacenadas.
* `lock`: variable de tipo spinlock_t que se utiliza como mecanismo de sincronización para proteger el acceso concurrente al buffer. 

## Operaciones en el Dispositivo 
Las operaciones de entrada y salida sobre un char devide son gestionadas mediante la estructura `struct file_operations`, la cual define cómo responder a acciones como abrir, leer, escribir o cerrar el dispositivo. 

```c
static struct file operations fops = {
 .open = dev_open,
 .release = dev_release,
 .read = dev_read,
 .write = dev_write
};
```
Cada campo de la estructura apunta a una función implementada por el módulo, se invoca automaticamente cuando el usuario realiza una operación equivalente sobre el archivo. Entonces, con esta estructura, el sistema sabe como responder a llamadas como `open()`, `read()`, `write()` y `close()`.
### Apertura del dispositivo
## Limpieza del Dispositivo
Cuando se busca eliminar el módulo del kernel, se llama a la funcion `cleanup_chardev()`, la cual libera toda la memoria dinámica utilizada por el buffer, destruye la entrada de dispotivio `/dev/`, se elimia la clase del sistema y se desregistra el número mayor que se había asignado en un inicio. 


