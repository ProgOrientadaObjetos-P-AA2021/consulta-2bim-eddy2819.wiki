## Principio de Interface segregation

El principio de separación ayuda a evitar forzar a una clase a implementar métodos que no usa. Esto evita problemas que pueden provocar errores inesperados y dependencias inesperadas. También te ayuda a reutilizar tu código de una manera más inteligente.

El principio de separación fue utilizado por primera vez por Robert C. Martin durante una sesión de consulta en Xerox. En ese momento, Xerox estaba diseñando una impresora multifunción. El software está diseñado para la impresora que ya está en funcionamiento y se adapta perfectamente a las necesidades originales de la impresora. Pero a medida que crece y, por tanto, cambia, se vuelve cada vez más difícil de mantener. Los cambios tuvieron un impacto general significativo en el sistema.

**"Los clientes no deben ser forzados a depender de métodos que no utilizan."**
— Robert C. Martin

Esta interfaz se utiliza para permitir que una clase la implemente y envíe y reciba mensajes cifrados, pero si necesita una clase que implemente solo métodos de cifrado y descifrado, entonces el mecanismo de comunicación ¿Mensajes no cifrados utilizados en diferentes escenas y capas para enviar y recibir? Estas clases no pueden implementar esta interfaz porque necesitan implementar más métodos de los que realmente usan. Por lo tanto, es aconsejable dividir esta interfaz en dos interfaces especiales separadas (recuerde el principio de responsabilidad única).

Pero ojo, porque la definición original no se refiere a los objetos que se conforman a la interfaz en sí, si no a aquellos que utilizan la interfaz. Lee el artículo hasta el final, ya que te lo explicaré con un par de ejemplos para que entiendas la diferencia a la perfección.

![ee](http://tech.tribalyte.eu/wp-content/uploads/2018/11/image1.png)


Este principio demuestra que los principios SOLID interactúan y se mejoran entre sí. Nos ayuda a resolver el problema que se suele presentar si no aplicamos bien el Principio de sustitución de Liskov al definir interfaces. Como consecuencia nos vemos obligados a lanzar una excepción en métodos que no usamos y que estamos obligados a tener porque implementamos un interface.

Este principio divide las interfaces que son muy grandes en otras más pequeñas y adaptadas al cliente, ya que las interfaces pesadas no escalan bien.
Un interface lo marca el cliente que lo consume, por lo tanto no debe tener métodos que no va a utilizar.

El problema del diseño es la clase. En realidad, se utiliza para la mayoría de las actividades. Cada vez que se ejecuta la tarea, se llama una clase con muchos métodos específicos para diferentes clientes. Este diseño da como resultado una complejidad y redundancia innecesarias porque cada tarea en cuestión conoce los métodos de otras tareas, incluso si esto es irrelevante. Este es exactamente el propósito de este principio.

Este principio ocurre naturalmente cuando el espacio del problema comienza a descomponerse definiendo cuidadosamente los roles que forman parte del dominio. Nuestro trabajo como desarrollador es comprender este espacio y explorar estas abstracciones. Lo mejor es que la mayor parte del trabajo ya está hecho. La mayoría de estas abstracciones ya existen. Tenemos que prestarles toda la atención. Escuche con atención si tiene la suerte de contar con un experto en esta área, y tenga cuidado si tiene la suerte. Puede haber abstracciones que podamos utilizar para dar a los expertos en este campo algo sinónimo.
![jjj](https://4.bp.blogspot.com/--NhUE02Lh8I/W-y-EwJmKFI/AAAAAAAACRY/qMB4KU1OJhE51uUgX0ypGoo43nWi8pmQQCLcBGAs/s1600/Segregacion%2Bde%2Binterfaces%2B2.png)

## Ejemplo:

![eee](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-eddy2819/blob/main/wiki_images/Captura%20de%20pantalla%20(17).png)


