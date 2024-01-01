# Manifiesto Reactivo
El Manifiesto Reactivo es un documento que fue publicado en septiembre de 2014 y que establece los principios fundamentales de los sistemas reactivos en respuesta a los requerimientos de las aplicaciones han cambiado drásticamente en los últimos años y para ello se necesita un enfoque coherente para la arquitectura de sistemas. Los sistemas reactivos se describen como más robustos, flexibles y mejor posicionados para cumplir con las demandas modernas.
El Manifiesto Reactivo establece que los sistemas reactivos deben ser:

## Responsivos
Este principio establece que los sistemas deben responder de manera oportuna en la medida de lo posible. La responsividad fundamental para la usabilidad y la utilidad de un sistema. Un sistema responsivo es aquel que puede manejar rápidamente las solicitudes y proporcionar respuestas en un tiempo predecible. Esto significa que los usuarios pueden confiar en el sistema para proporcionar resultados consistentes y predecibles.

También significa que los problemas pueden ser detectados rápidamente y tratados de manera efectiva. Un sistema responsivo puede adaptarse rápidamente a los cambios y puede manejar eficazmente las situaciones de error.

Los sistemas responsivos se enfocan en proveer tiempos de respuesta rápidos y consistentes, estableciendo límites superiores confiables para así proporcionar una calidad de servicio consistente. Este comportamiento consistente, a su vez, simplifica el tratamiento de errores, aporta seguridad al usuario final y fomenta una mayor interacción.

Un sistema responsivo es aquel que puede proporcionar un servicio de alta calidad, manejar eficazmente los errores y adaptarse rápidamente a los cambios, todo ello mientras proporciona tiempos de respuesta rápidos y predecibles.


## Resilientes
Este principio establece que los sistemas deben permanecer responsivos frente a fallos. Cualquier sistema que no sea resiliente dejará de ser responsivo después de un fallo. La resiliencia es alcanzada con replicación, contención, aislamiento y delegación.

[Los fallos son contenidos dentro de cada componente, aislando cada componente de los demás, y de este modo asegurando que las partes del sistema pueden fallar y recuperarse sin comprometer el sistema como un todo. La recuperación de cada componente es delegada a otro (externo) y la alta disponibilidad es asegurada por replicación donde sea necesario.

Un sistema resiliente es aquel que puede manejar eficazmente los errores y adaptarse rápidamente a los cambios, todo ello mientras proporciona tiempos de respuesta rápidos y predecibles.


## Elásticos
Este principio establece que los sistemas deben mantenerse responsivos bajo variaciones en la carga de trabajo.Los Sistemas Reactivos pueden reaccionar a cambios en la frecuencia de peticiones incrementando o reduciendo los recursos asignados para servir dichas peticiones. Esto significa que si la carga de trabajo aumenta el sistema puede asignar más recursos para manejar esta carga adicional. De manera similar, si la carga de trabajo disminuye, el sistema puede liberar los recursos que ya no son necesarios.

La elasticidad permite que los sistemas se adapten dinámicamente a las fluctuaciones en la demanda, proporcionando un rendimiento consistente y eficiente incluso en condiciones de carga variable. Esto es especialmente importante en los entornos modernos de computación en la nube, donde los recursos pueden ser costosos y es importante poder escalar hacia arriba y hacia abajo de manera eficiente a medida que cambian las necesidades.

Un sistema elástico es aquel que puede adaptarse dinámicamente a las fluctuaciones en la demanda, escalando hacia arriba y hacia abajo de manera eficiente a medida que cambian las necesidades, todo ello mientras proporciona tiempos de respuesta rápidos y predecibles.


## Orientados a Mensajes
Este principio establece que los Sistemas Reactivos confían en el intercambio de mensajes asíncronos para establecer límites entre componentes. Esto asegura el bajo acoplamiento, aislamiento y transparencia de ubicación. El bajo acoplamiento significa que los componentes del sistema son independientes entre sí, lo que permite que se puedan modificar, evolucionar y escalar de manera independiente. El aislamiento garantiza que los componentes del sistema pueden fallar y recuperarse sin afectar a otros componentes. La transparencia de ubicación permite que los componentes del sistema puedan interactuar entre sí sin importar dónde estén ubicados.

Además, la orientación a mensajes proporciona los medios para delegar fallos como mensajes. Esto significa que cuando ocurre un fallo, este se comunica a otros componentes del sistema a través de mensajes, lo que permite que el sistema pueda responder de manera adecuada al fallo.

Un sistema orientado a mensajes es aquel que utiliza el intercambio de mensajes asíncronos para interactuar con sus componentes, lo que permite un bajo acoplamiento, aislamiento y transparencia de ubicación, y proporciona los medios para manejar los fallos de manera efectiva.



