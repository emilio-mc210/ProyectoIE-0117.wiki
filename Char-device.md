# Funcionamiento del Char Device
Este módulo de kernel implementa un char device que permite la interración entre el espacio de usuario y el espacio de kernel por medio de funciones que permiten que se realicen operaciones de lectura y escritura. Para el funcionamiento del char device, el módulo implementa un buffer circular que almacena mensajes ingresados por el usuario y proporciona comando específicos. 
## Inicialización del dispositivo
El dispositovo se inicializa mediante la funcion `init_chardev()`, la cual registra dinámicamente el número mayor (major number) usando `register_chrdev()`