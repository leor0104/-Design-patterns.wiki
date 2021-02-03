Basándonos en la estructura del   patrón Decorator , decoremos nuestro helado. Apliquemos el patrón del decorador para resolver el problema de nuestra heladería y agreguemos un par de funciones para convertirlo en un ejemplo completo.
![](https://narbase.com/wp-content/uploads/2020/07/decorator-ice-cream-example-2.png)

Como puede ver, **ToppingDecortor** tiene el tipo **IceCream** como Componente, que es **IceCream** , también **HoneyToppingDecorator** y **NutsToppingDecorator** tienen una referencia al objeto de **IceCream** . Los decoradores tienen operaciones adicionales que realizar.

Aquí tenemos un completo programa de trabajo basado en el UML de la heladería después de aplicar el patrón decorador.

La   clase **IceCream** es una clase abstracta con la función abstracta  _getDescription ()_ , por lo que cualquier otra clase que la herede tiene que implementarla.

```Kotlin
 clase  abstracta IceCream {
     abstract  fun  getDescription (): String 
} clase VanillaIceCream : IceCream () {
     anular diversión getDescription () = "Helado de vainilla" 
} clase StrawberryIceCream : IceCream () {
     anular diversión getDescription () = "Helado de fresa" 
} class ChocolateIceCream : IceCream () {
     override fun getDescription () = "Helado de chocolate" 
}
```