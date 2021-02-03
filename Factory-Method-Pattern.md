# Patrón Factory Method en Kotlin

El libro GoF (The Gang of Four) define la intención del Factory Method como:

> Defina una interfaz para crear un objeto, pero deje que las subclases decidan qué clase instanciar. El método de fábrica permite que una clase difiera la instanciación a subclases.

## Estructura del patrón Factory
![](https://narbase.com/wp-content/uploads/2020/06/FactoryMethodPatternStructure.png)

Los jugadores del patrón Factory Method que muestra el diagrama anterior son:

> **Producto (documento):** Define la interfaz de objetos que crea el método de fábrica.

> **ConcreateProduct (DrawingDocument, WordDocument):** Implemente la interfaz del producto.

> **Creador (aplication):** Declara el método de fábrica en el que devuelve un objeto de tipo Producto.

> **ConcreatCreator (DrawingApplication, WordApplication):** Reemplace el método de fábrica para devolver una instancia de ConcreateProduct.

El Creador difiere la definición del método de fábrica a sus subclases para que el método de fábrica devuelva una instancia del ConcreateProduct apropiado.

