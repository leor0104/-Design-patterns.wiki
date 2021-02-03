# Patrón Factory Method en Kotlin

El libro GoF define la intención del método de fábrica como:

> Defina una interfaz para crear un objeto, pero deje que las subclases decidan qué clase instanciar. El método de fábrica permite que una clase difiera la instanciación a subclases.

Supongamos que desea crear aplicaciones que presenten varios documentos al usuario que se puedan utilizar en una interfaz gráfica de usuario. Empiece por crear una aplicación que se ocupe de dibujar documentos. Luego, desea crear un documento de Word, pero todo su código base está acoplado con el documento de dibujo, por lo que debe agregarle cambios. Luego, desea crear otro tipo de documento y necesitará más cambios y pronto las cosas se complicarán.

Así que vamos a abstraer las clases **Aplication** y **Document** . La clase Aplication será responsable de administrar los documentos y crearlos según sea necesario, por ejemplo, cuando el usuario selecciona de un menú para abrir un documento o crear uno nuevo.

Y cada documento que se creará será una subclase de la clase abstracta **Document**. La instanciación de cada subclase de documento es específica de la aplicación. Esto significa que los documentos de dibujo se tratarán con la aplicación de dibujo y los documentos de Word se tratarán con la aplicación de Word, etc.

Cuando el cliente, que es la GUI, le pide a la clase de **Aplication** que cree un nuevo documento, la clase de aplicación no tiene idea de qué tipo de documento crear. Pero el cliente debe crear instancias de clases, pero solo conoce las clases abstractas, que no se pueden instanciar.

Pero aquí viene el patrón del Método de Fábrica para el rescate. Encapsula el conocimiento para crear la subclase de documento adecuada para cada aplicación específica y saca este conocimiento de la GUI.

