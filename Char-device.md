# Funcionamiento del Char Device
Este módulo de kernel implementa un char device que permite la interacción entre el espacio de usuario y el espacio de kernel por medio de funciones que permiten que se realicen operaciones de lectura y escritura. Para el funcionamiento del char device, el módulo implementa un buffer circular que almacena mensajes ingresados por el usuario y proporciona comando específicos. 

## Inicialización del dispositivo
El dispositivo se inicializa mediante la funcion `init_chardev()`, la cual registra dinámicamente el número mayor (major number) usando `register_chrdev()`. Luego, se crea una clase de dispositivo con `class_create()`. Una vez creado, se utiliza `device_create()` para crear una entrada en `/dev/` con el nombre de dispositivo, esto permite que el usuario pueda acceder a `/dev/chardev`.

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
Las operaciones de entrada y salida sobre un char device son gestionadas mediante la estructura `struct file_operations`, la cual define cómo responder a acciones como abrir, leer, escribir o cerrar el dispositivo, esta se muestra a continuación

```c
static struct file_operations fops = {
 .open = dev_open,
 .release = dev_release,
 .read = dev_read,
 .write = dev_write
};
```
Cada campo de la estructura apunta a una función implementada por el módulo, se invoca automáticamente cuando el usuario realiza una operación equivalente sobre el archivo. Entonces, con esta estructura, el sistema sabe como responder a llamadas como `open()`, `read()`, `write()` y `close()`.
### Apertura del dispositivo
La función `dev_open()` se ejecuta cuando un proceso abre el dispositivo. Registra alguna información útil que incluye el número mayor y menor del dispositivo.

### Cierre del dispositivo
La función `dev_release()`se llama cuando un proceso busca cerrar el char device. Similar a la función anterior registra información sobre el cierre del dispositivo. 

### Lectura 
La función `dev_read()` permite leer los mensajes almacenados en el buffer circular. Dentro de esta función se explican dos modos de lectura; el modo estándar que se da cuando el usuario ejecuta `./cli-r` y muestra al usuario todas las entradas dentro del buffer  y el modo LAST, que muestra solo la entrada más reciente. 

La lectura utiliza funciones como `copy_to_user()` para transferir los datos desde el kernel hacia el espacio de usuario. El contenido del buffer se almacena temporalmente en memoria con `kmalloc` y se libera una vez que finaliza la operación.

### Escritura en el buffer
Para escribir un mensaje dentro del buffer se implementa la función `dev_write()`. Para asegurarse de que el mensaje sea válido asegurándose que el tamaño del mensaje debe ser mayor que 0 y menor o igual al macro `ENTRY_SIZE`.

Si la entrada es válida, se copia desde el espacio de usuario con `copy_from_user()` y se almacena dinámicamente en el buffer. Si el buffer alcanzó su tamaño máximo, se elimina la entrada más antigua y se sobrescribe.

### Limpieza del buffer
Este proceso se define en la función `clear_chardev()` y se llama dentro de `dev_write()` cuando se detecta el comando **CLEAR**. Esta se asegura de liberar la memoria que ocupaban las entradas dentro del buffer reinicia los índices de `head` y `tail`  y pone el contador en cero. 
## Limpieza del dispositivo
Cuando se busca eliminar el módulo del kernel, se llama a la función `cleanup_chardev()`, la cual libera toda la memoria dinámica utilizada por el buffer, destruye la entrada de dispositivo `/dev/`, se elimina la clase del sistema y se desregistra el número mayor que se había asignado en un inicio. 