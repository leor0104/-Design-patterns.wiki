# Patrón Mediator en Kotlin
En la programación orientada a objetos, siempre debemos intentar diseñar el sistema de tal manera que los componentes estén acoplados libremente y sean reutilizables. Este enfoque hace que nuestro código sea más fácil de mantener y probar.

En la vida real, sin embargo, a menudo necesitamos lidiar con un conjunto complejo de objetos dependientes. Aquí es cuando el Patrón de mediador puede resultar útil.

> Este patrón proporciona una clase mediadora que normalmente maneja todas las comunicaciones entre diferentes clases y admite un fácil mantenimiento del código mediante un acoplamiento flexible. El patrón de mediador se incluye en la categoría de patrón de comportamiento.

En caso de que tengamos muchos objetos que interactúan entre sí, terminamos con un código muy complejo y no mantenible. Por eso es un buen caso utilizar el patrón de diseño Mediator.

Muchas veces tenemos interacción entre objetos. Normalmente creamos una cantidad suficiente de objetos que permitan comunicarse entre sí con la intención de construir entidades que actúen juntas por un motivo específico.

Cuando algo le sucede a un objeto, otro tiene que hacer algo o cambiar su comportamiento.

Al construir un código complejo que permita que muchos objetos (2 o más) se comuniquen entre sí, terminará con un código espagueti, no mantenible, y enfrentará una pesadilla cada vez que quiera encontrar y corregir un error o mejorar el código.

Este problema aumenta si normalmente tiene una interacción compleja y de ida y vuelta.

La solución viene usando el patrón Mediator. Este patrón le permite mantener toda la lógica de la comunicación en un solo lugar (objeto) y cada objeto utilizado para interactuar con otros objetos, ahora interactúa solo con el que es consciente de cómo actuar en cada ocasión.

Entonces, podemos entender muy rápidamente que los objetos están desacoplados. El código es más simple de lo que solía ser. Eso es exactamente lo que intentamos lograr utilizando Programación Orientada a Objetos y patrones de diseño.
![](https://narbase.com/wp-content/uploads/2020/07/decorator-ice-cream-example-1.png)

Los clientes pueden solicitar muchas combinaciones (asumiendo que no se mezclan los sabores) como helado de vainilla con cobertura de miel, helado de chocolate con cobertura de miel y nueces, y más y más combinaciones.
Si ampliamos la clase de helado para crear una clase concreta para cada combinación, eso nos llevará a la explosión de clases.

Una solución flexible a este problema es encerrar el helado en otro objeto que pueda agregar la cobertura. El objeto que lo encierra se llama  decorador . El decorador agrega la cobertura y luego reenvía el pedido de helado al componente de helado, pero el decorador puede realizar sus acciones adicionales antes o después del reenvío. Luego, puede agregar otro decorador, otro aderezo, tanto como le guste al cliente. Por lo tanto, al hacer esto, asignamos responsabilidades adicionales al objeto de helado de manera dinámica, cuando el cliente solicita un topping, sin la necesidad de subclasificar el helado para cubrir todo tipo de helados y combinaciones de topping.

Entonces, si queremos tener un helado de vainilla con cobertura de miel y cobertura de nueces, podemos usar el decorador de cobertura de miel y el decorador de cobertura de nueces para lograrlo. Así que simplemente componemos los decoradores de cobertura con el helado de vainilla para producir los resultados deseados.

Las clases de decorador de topping de miel y decorador de topping de nueces son subclases de decorador de topping, que son una clase abstracta para que el helado lo decore, y el helado en sí es la clase abstracta para diferentes sabores de helado.

## Estructura del patrón Decorator

![](https://narbase.com/wp-content/uploads/2020/07/decorator-pattern-structure.png)

Los participantes del patrón Decorador que se muestra en el diagrama anterior son:

> **Component (Ice Cream):** Define la interfaz para los objetos cuyas responsabilidades se les pueden agregar de forma dinámica.

> **ConcreateComponent (Vanilla Ice cream, Strawberry Ice cream, Chocolate Ice cream):** Define un objeto al que se pueden adjuntar responsabilidades adicionales.

> **Decorator (Topping decorator):** El decorador mantiene una referencia a un objeto Componente y define una interfaz que se ajusta a la interfaz del Componente.

> **ConcreateDecorator (Honey topping decorator, Nuts topping decorator):** Agregar responsabilidades al componente.

El decorador reenvía solicitudes a su objeto Componente y puede realizar operaciones adicionales antes y después de reenviar la solicitud.
