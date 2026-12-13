# Café & Aroma – Sistema de gestión y control de ventas

Sistema de consola en Java para administrar una cafetería: productos, clientes, pedidos, ventas y empleados. Está pensado para el negocio (cajero o encargado), no para el cliente final. Proyecto del grupo G12 de la materia Programación Orientada a Objetos (ESPOL).

**Integrantes:** _[escribir los nombres del grupo]_

## Qué hace

El programa tiene un menú principal con cinco módulos. Cada módulo ofrece las cuatro operaciones del CRUD (crear, leer, modificar y eliminar).

| Módulo | Operaciones |
| --- | --- |
| Productos (incluye el inventario) | Registrar, ver inventario, buscar por nombre, modificar precio y stock, eliminar |
| Clientes | Registrar, ver, buscar por ID, modificar, eliminar |
| Pedidos | Crear un pedido, ver pendientes, consultar, agregar producto, quitar producto, cancelar |
| Ventas | Cobrar un pedido, ver historial, consultar, cambiar el cliente de una venta, anular, ver total vendido |
| Empleados | Registrar, ver, buscar por ID, modificar, eliminar |

Reglas del negocio:

- Un **pedido** es un ticket pendiente que todavía se puede modificar. Una **venta** es un pedido ya cobrado.
- Al agregar un producto a un pedido, el stock baja. Al cancelar un pedido o anular una venta, el stock se devuelve al inventario.
- Un pedido puede asociarse a un cliente o quedar como "Consumidor final".

## Cómo ejecutarlo

Requisitos: JDK 21 y NetBeans (o cualquier IDE de Java).

**Con NetBeans**

1. Abrir el proyecto `Proyecto_Cafeteria_G12`.
2. En las propiedades del proyecto, en Sources, poner Source/Binary Format en 21.
3. Hacer Clean and Build y ejecutar. La clase principal es `Proyecto_Cafeteria_G12`.

**Desde la terminal**

```
javac -encoding UTF-8 -d out src/proyecto_cafeteria_g12/*.java
java -Dfile.encoding=UTF-8 -cp out proyecto_cafeteria_g12.Proyecto_Cafeteria_G12
```

La primera vez, el programa carga datos de ejemplo: cuatro productos, dos clientes y dos empleados.

## Estructura del proyecto

Paquete `proyecto_cafeteria_g12`:

| Clase | Descripción |
| --- | --- |
| `Producto` | Clase abstracta con nombre, categoría, precio y stock |
| `Bebidas`, `Alimento` | Subclases de `Producto` (herencia) |
| `Servicio` | Interfaz con el método `preparar()`, implementada por `Bebidas` y `Alimento` (polimorfismo) |
| `Cliente`, `Empleado` | Datos de las personas |
| `Pedido`, `DetallePedido` | Un pedido y cada línea de producto con su cantidad y subtotal |
| `Inventario` | Lista de productos y su CRUD |
| `GestorCliente`, `GestorEmpleado`, `GestorPedidos`, `GestorVentas` | Lista y CRUD de cada módulo |
| `Proyecto_Cafeteria_G12` | Clase principal: menú y submenús de cada módulo |

Conceptos de POO aplicados: clase abstracta, herencia, interfaz, polimorfismo, encapsulamiento (atributos privados con getters y setters que validan) y colecciones con `ArrayList`.

## Manejo de excepciones (taller 3)

- `StockInsuficienteException`: excepción personalizada *checked*. Se lanza al pedir más unidades de las que hay en stock.
- `DatoInvalidoException`: excepción personalizada *unchecked*. Se lanza con cantidades menores o iguales a 0, precios menores o iguales a 0 o stock negativo.
- `NumberFormatException`: se captura cuando el usuario escribe letras donde se espera un número. El programa avisa y vuelve a pedir el dato.
- Se usan `try/catch`, `finally` (cierra el `Scanner` y los archivos) y `throws`. Los errores se muestran en la consola y en un cuadro de diálogo.

## Archivos .DAT (taller 4)

- Las clases del modelo implementan `Serializable`.
- Todos los datos se guardan en un solo archivo, `cafeteria.dat`, en la carpeta del proyecto. Se guarda automáticamente al volver a un menú.
- Al abrir el programa, los datos se cargan solos desde ese archivo. Si el archivo no existe, se cargan los datos de ejemplo.
- Las clases `DatosCafeteria` y `Persistencia` se encargan de guardar y cargar.
- Para empezar de cero, borrar `cafeteria.dat`.

## Notas

- Si se cambia una clase después de haber guardado datos, el archivo viejo puede dar error al cargarse. En ese caso, borrar `cafeteria.dat`.
- El proyecto todavía no tiene inicio de sesión (login).
