# El patrón Factory Method en Kotlin
El patrón Factory es un patrón de diseño que pertenece a la categoría de los patrones creacionales y nos ayuda a crear distintos objetos sin exponer la lógica de su creación gracias a la implementación de una interfaz común.
## Estructura del patrón Factory
La estructura del patrón Factory comprende las siguientes clases:

**Clase Factory:** Nos crea el producto que necesitamos.

**Clase Producto Concreto:** Implementa la interfaz Producto y desarrolla su método con la lógica correspondiente.

**Interfaz del Producto:** Contiene los métodos comunes que van a reunir los productos concretos