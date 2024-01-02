El Patrón Observer es un patrón de diseño de software que establece una dependencia del tipo uno a muchos entre objetos. Este patrón es especialmente útil en situaciones en las que múltiples objetos necesitan conocer y reaccionar a los cambios en el estado de otro objeto.

El Patrón Observer se basa en la idea de que un objeto conocido como el sujeto observable, mantiene una lista de observadores que son informados sobre cualquier cambio en su estado. Cuando el sujeto cambia, notifica a todos los observadores registrados y les proporciona los detalles necesarios para que puedan actualizar su estado o realizar cualquier acción necesaria en función de la notificación recibida.

Esto es muy útil en el desarrollo de software, ya que permite desacoplar los sujetos observables y los observadores, lo que significa que pueden cambiar y evolucionar de forma independiente sin afectarse mutuamente. Así mismo hace al software contar con mayor modularidad, ya que se puede agregar nuevos observadores sin modificar el código del sujeto observable. Esto facilita la extensibilidad del sistema y además es posible la reutilización de código, ya que los observadores se pueden reutilizar en diferentes contextos, ya que no dependen del sujeto observable específico.

## El Patrón Observer cuenta con los siguientes componentes:

## Sujeto Observable
Mantiene una lista de observadores y notifica a estos observadores cuando cambia su estado. Puede haber varios sujetos observables en una aplicación, y cada uno puede tener su propia lista de observadores.

El Sujeto es responsable de tres tareas principales:

### Mantener la lista de observadores:
El sujeto mantiene una lista de todos los observadores que están interesados en sus cambios de estado. Esta lista puede cambiar dinámicamente a medida que los observadores se registran o se dan de baja.

### Notificar a los observadores de los cambios de estado:
Cuando el estado del sujeto cambia, es su responsabilidad notificar a todos los observadores registrados. Esto se hace generalmente llamando a un método específico en los objetos observadores.

### Proporcionar una interfaz para la gestión de observadores:
El sujeto proporciona métodos que permiten a los observadores registrarse y darse de baja. Estos métodos se utilizan para añadir y eliminar observadores de la lista de observadores del sujeto.



## Observador
Es una interfaz o clase abstracta que define los métodos que deben ser implementados por los objetos que serán notificados cuando cambia el estado del sujeto observable.

Los observadores se registran en el sujeto para recibir notificaciones de cambio de estado. Cuando el sujeto cambia su estado, notifica a todos los observadores registrados llamando a un método específico en los objetos observadores. Este método se conoce como el método de actualización.

El método de actualización es donde los observadores implementan la lógica para manejar el cambio de estado. Por ejemplo, si el sujeto es un objeto de datos y los observadores son interfaces de usuario, entonces el método de actualización podría contener la lógica para actualizar la interfaz de usuario con los nuevos datos.




## Observador Concreto 
Es una implementación específica de la interfaz o clase abstracta Observador que se utiliza en el Patrón Observer. Los objetos de la clase Observador Concreto son los que realmente reciben y procesan las notificaciones del sujeto.

Cada Observador Concreto puede tener su propia lógica para manejar las notificaciones del sujeto. Por ejemplo, si el sujeto es un objeto de datos y los observadores son interfaces de usuario, entonces cada Observador Concreto podría contener la lógica para actualizar una parte específica de la interfaz de usuario con los nuevos datos.




## Sujeto Concreto
Es una implementación específica de la interfaz o clase abstracta Sujeto que se utiliza en el Patrón Observer. Los objetos de la clase Sujeto Concreto son los que mantienen la lista de observadores y envían las notificaciones.

### Implementa la interfaz Sujeto
Cada Sujeto Concreto debe implementar la interfaz Sujeto o la clase abstracta Sujeto. Esto asegura que el Sujeto Concreto tenga los métodos necesarios para gestionar la lista de observadores y enviar notificaciones.

### Mantiene la lista de observadores
El Sujeto Concreto mantiene una lista de todos los observadores que están interesados en sus cambios de estado. Esta lista puede cambiar dinámicamente a medida que los observadores se registran o se dan de baja.

### Notifica a los observadores de los cambios de estado
Cuando el estado del Sujeto Concreto cambia, es su responsabilidad notificar a todos los observadores registrados. Esto se hace generalmente llamando a un método específico en los objetos observadores.

A diferencia de la interfaz Sujeto, que solo define métodos, el Sujeto Concreto puede tener estado. Esto significa que el Sujeto Concreto puede tener variables y datos que cambian a lo largo del tiempo y que pueden afectar la forma en que el Sujeto Concreto notifica a los observadores.

