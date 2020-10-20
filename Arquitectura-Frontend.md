# Capas
## Presentation Layer
La única responsabilidad de esta capa es presentar y delegar. En otras palabras, presenta la interfaz de usuario y delega las acciones del usuario a la capa Core, a través de la capa de Aplicación. Sabe qué mostrar y qué hacer, pero no sabe cómo deben manejarse las interacciones del usuario.
Internamente en esta capa se aplicará el patrón Container/Presentational para el manejo de componentes.
> ### Patrón Container/Presentational
> ### **Contenedores**
> Estos componentes principales son los encargados de obtener datos, preparar los datos necesarios para los presentadores, aplicarles lógica de negocio y guardarlos cuando corresponda. Además de esto, el contenedor puede estar preparado para recibir eventos de los presentadores.

> Por lo tanto, tendremos una vista muy sencilla y un controlador más complejo. La vista será la composición de los componentes presentadores.
> ### **Presentadores**
> La función de estos subcomponentes es mostrar el contenido que le envía el componente container y controlar la funcionalidad propia del subcomponente. Además, estos subcomponentes pueden estar preparados para recibir parámetros del componente padre que le indican cómo tiene que comportarse.

> Es importante entender que estos subcomponentes tienen que ser totalmente independientes y no conocer ninguna lógica de la aplicación, de tal manera que estos podrían ser utilizados en cualquier aplicación sin tener que adaptar nada.

> Muy importante no realizar llamadas a servicios en los presentadores ya que de esta manera el componente dejará de cumplir este patrón y no será reutilizable.
## Application Layer
La capa de Aplicación desacopla la capa de presentación de la capa Core y también tiene sus propias responsabilidades definidas. Esta capa expone los flujos de estado y la interfaz de los componentes en la capa de presentación, desempeñando el papel de fachada.

## Core Layer
Aquí es donde se implementa la lógica de la aplicación principal. Toda la manipulación de datos y la comunicación con el mundo exterior ocurren aquí. La definición de estado, acciones y reductores de NgRx se realizan en esta capa.


