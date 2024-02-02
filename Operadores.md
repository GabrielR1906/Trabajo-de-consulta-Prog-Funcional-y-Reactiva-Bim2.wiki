# Operadores
La programación reactiva es un paradigma de programación que se centra en el manejo de flujos de datos y la propagación de cambios. Este enfoque permite que las aplicaciones respondan de manera más eficiente y robusta a los cambios en los datos.

Para esto los Observables y los Observadores son elementos fundamentales, porque nos permiten gestionar y reaccionar a los cambios en estos flujos de datos.

Los operadores son funciones que permiten manipular los flujos de datos. Estos operadores pueden ser de diferentes tipos, como operadores de creación, transformación, filtrado, combinación, multicasting, manejo de errores, utilitarios, etc. Cada uno de estos operadores tiene una función específica y se utiliza dependiendo de las necesidades del flujo de datos.

### Características de los Operadores:
* Propagación de cambios: Cuando una variable de datos cambia, todas las dependencias de esa variable son notificadas y actualizadas automáticamente.

* Asincronía: Los flujos de eventos pueden ocurrir en cualquier momento, y los observables pueden emitir eventos en un hilo y ser observados en otro.

* Tolerancia a fallos: Si ocurre un error en un flujo de eventos, puede ser manejado y aislado sin afectar al resto del sistema.