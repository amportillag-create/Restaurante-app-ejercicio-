# Sistema de Restaurante

## Estudiante

**Nombre:** ADRIANA MARCELA PORTILLA GUAMÁN

## Descripción

Este proyecto consiste en un sistema de gestión de restaurante desarrollado en Python utilizando Programación Orientada a Objetos (POO). El sistema permite registrar productos, bebidas y clientes mediante un menú interactivo ejecutado desde la consola. La aplicación está organizada en módulos para facilitar su mantenimiento y aplicar buenas prácticas de programación.

## Estructura del proyecto

```
restaurante_app/
│
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   ├── bebida.py
│   └── cliente.py
│
├── servicios/
│   ├── __init__.py
│   └── restaurante.py
│
├── main.py
└── README.md
```

## Responsabilidad de cada clase

**Producto:** Representa un producto general del restaurante. Contiene los atributos código, nombre, categoría y precio, además del método `mostrar_informacion()` para presentar los datos del producto.

**Bebida:** Hereda de la clase Producto e incorpora un atributo específico llamado tamaño. Sobrescribe el método `mostrar_informacion()` para incluir la información adicional de la bebida.

**Cliente:** Representa la información de un cliente mediante su identificación, nombre y correo electrónico. También implementa el método `mostrar_informacion()`.

**Restaurante:** Es la clase encargada de administrar el sistema. Permite registrar y listar productos y clientes, además de validar que no existan códigos de productos ni identificaciones de clientes repetidas.

**main.py:** Es el punto de entrada del programa. Muestra el menú interactivo, solicita la información al usuario mediante la función `input()`, crea los objetos correspondientes y llama a los métodos de la clase Restaurante.

## Relación entre Producto y Bebida

La clase Bebida hereda de Producto porque una bebida representa un tipo específico de producto dentro del restaurante. Gracias a esta relación, tanto los objetos Producto como los objetos Bebida pueden almacenarse en una misma lista y utilizar el mismo método `mostrar_informacion()`, aplicando correctamente el principio de polimorfismo.

## Principios SOLID aplicados

### SRP (Single Responsibility Principle)

Cada clase tiene una única responsabilidad. Producto representa productos, Bebida representa una especialización de Producto, Cliente administra la información de los clientes, Restaurante gestiona las operaciones del sistema y main.py controla la interacción con el usuario.

### OCP (Open/Closed Principle)

La clase Bebida amplía la funcionalidad de Producto mediante herencia sin modificar el funcionamiento general del sistema, permitiendo agregar nuevos tipos de productos de forma sencilla.

### LSP (Liskov Substitution Principle)

Los objetos de la clase Bebida pueden utilizarse como objetos de tipo Producto sin alterar el comportamiento del programa. Esto permite que ambos tipos se administren en una misma colección y se procesen mediante el mismo método `mostrar_informacion()`.

## Instrucciones de ejecución

1. Abrir el proyecto en Visual Studio Code.
2. Abrir la terminal integrada.
3. Ejecutar el siguiente comando:

```bash
python main.py
```

Si el comando anterior no funciona, ejecutar:

```bash
python3 main.py
```

4. Seleccionar una opción del menú para registrar productos, bebidas o clientes.
5. Utilizar las opciones de listado para visualizar la información registrada.
6. Seleccionar la opción **6** para finalizar el programa.

## Reflexión

El desarrollo de este proyecto permitió fortalecer los conocimientos sobre Programación Orientada a Objetos y la aplicación de los principios SOLID. Además, se comprendió la importancia de organizar el código en módulos independientes, facilitando el mantenimiento, la reutilización y la ampliación del sistema mediante el uso de herencia y polimorfismo. Esta estructura hace que el programa sea más claro, ordenado y fácil de mejorar en futuros desarrollos.