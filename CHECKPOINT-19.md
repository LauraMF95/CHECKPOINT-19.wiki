# HEROKU

## Definición:
Las aplicaciones necesitan infraestructura, y si se quiere ejecutar una aplicación moderna se necesitan de muchas partes que se integran entre sí. Nuestra aplicación es una mínima parte de esa infraestructura. Como desarrollador, conociendo esto, hay dos opciones: aprender a manejar toda esa infraestructura o encontrar a alguien o una plataforma que lo haga por nosotros.

Heroku es una plataforma de servicios en la nube (conocidos como PaaS o Platform as a Service) que permite manejar los servidores y sus configuraciones, escalamiento y la administración. Su popularidad ha crecido en los últimos años debido a su facilidad de uso y versatilidad para distintos proyectos. Heroku es uno de los PaaS más utilizados en la actualidad en entornos empresariales por su fuerte enfoque en resolver el despliegue de una aplicación. En otras palabras, a Heroku solo se le dice qué lenguaje de backend estamos utilizando o qué base de datos vamos a utilizar y únicamente nos tenemos que preocupar por el desarrollo de la aplicación.

## Comparativa:
Heroku no es la única plataforma que nos permite ejecutar el deployment de nuestros proyectos. A continuación expondremos junto con Heroku las 3 alternativas más populares para ejecutar el deployment de nuestra aplicación, junto con sus puntos fuertes y débiles y su uso más pormenorizado.

### HEROKU:
1. Puntos fuertes:
* Es una plataforma hecha por desarrolladores para desarrolladores.
* Heroku ayuda a los desarrolladores a concentrarse principalmente en su aplicación y su funcionamiento, aumentando así su productividad.
* Tiene un diseño y configuración simple pero muy eficiente.
* Heroku ayuda en la implementación rápida de aplicaciones, a proveer un proceso de integración continua muy fácil y eficiente. Simplemente crea tu aplicación, haz commit en git y ejecuta tu aplicación sin problemas.
* Heroku es agnóstico al lenguaje de programación, ofrece soporte para los principales lenguajes de programación, como Ruby, Java, PHP, Python, Node, Go, Scala y Clojure.
* Heroku ofrece un extenso y completo Marketplace, de donde puedes seleccionar entre más de 175 Add-ons (complementos), y agregar nuevas funcionalidades a tu aplicación de una forma sencilla, tales como envío de correos, gestión de los datos en bases de datos como MongoDB, gestión del login y monitoreo, entre otros.
* Nos evita la necesidad de dar mantenimiento a la infraestructura de nuestra app, haciéndolo ellos por nosotros.


2. Puntos débiles:
* Es de pago y su costo puede considerarse alto cuando nuestra aplicación necesita escalar por alto tráfico y demanda.
* No podemos personalizar y optimizar la infraestructura, ya que no tenemos acceso ni control sobre ella. Las Dynos son como una caja negra que no puedes acceder vía ssh como harías en otros proveedores.
* Como usuario te debes adaptar a sus estándares en cuanto al hardware, sistemas operativos, firewalls, etc.
* No es recomendada para proyectos de computación pesada o compleja por su limitada configurabilidad.
* Múltiples Dynos se ejecutan en contenedores de una misma instancia de AWS EC2; como consecuencia, en aplicaciones con mucho tráfico, es decir con una necesidad alta en infraestructura, se pueden detectar problemas de rendimiento.


3. Uso de Heroku si:
* Necesita compatibilidad con una amplia variedad de lenguajes de programación y marcos de trabajo, así como una plataforma flexible que se adapte a la perfección tanto a proyectos frontend como backend.
* Los amplios complementos y servicios de mercado son esenciales para su aplicación, ya que proporcionan un fácil acceso a bases de datos, herramientas de supervisión y mucho más para mejorar la funcionalidad y escalabilidad de su aplicación.
* Usted aprecia una plataforma que simplifica las complejidades del despliegue, gestión y escalado de aplicaciones, con los servicios gestionados de Heroku que le liberan para centrarse más en el desarrollo que en las operaciones.
* Un ecosistema sólido para el desarrollo y despliegue de aplicaciones es fundamental, y los dynos y buildpacks de Heroku ofrecen opciones personalizables y escalables para ejecutar aplicaciones de forma eficiente.
* Usted valora una plataforma con un fuerte énfasis en la productividad y la colaboración de los desarrolladores, con características como las aplicaciones de revisión y la integración perfecta con GitHub para una canalización mejorada de CI/CD.

### DIGITALOCEAN:
1. Puntos fuertes:
* Simplicidad: La interfaz intuitiva y la experiencia de usuario optimizada de DigitalOcean facilitan a los desarrolladores la navegación y la gestión de su infraestructura. La plataforma ofrece una curva de aprendizaje mínima, lo que la hace accesible tanto para usuarios nuevos como experimentados.
* Precios transparentes: DigitalOcean es conocida por sus precios sencillos y rentables, que permiten a los usuarios predecir los gastos sin cargos ocultos ni cálculos complejos. Esta transparencia resulta atractiva para nuevas empresas, pequeñas y medianas empresas, y desarrolladores individuales que necesitan previsibilidad presupuestaria.
* Orientación al desarrollador: DigitalOcean se ha creado pensando en los desarrolladores, por lo que ofrece una amplia documentación, tutoriales y una comunidad activa que fomenta el aprendizaje y la colaboración. Estos recursos permiten a los desarrolladores ampliar sus conocimientos y resolver problemas con mayor eficacia.
* Rendimiento y fiabilidad: La infraestructura de DigitalOcean ofrece servicios fiables y de alto rendimiento, garantizando que las aplicaciones y los sitios web funcionen sin problemas. El almacenamiento en unidades de estado sólido (SSD) de la plataforma y la red global de centros de datos contribuyen a una baja latencia y una alta disponibilidad para usuarios de todo el mundo.
* Escalabilidad: Los servicios de DigitalOcean están diseñados para crecer con las necesidades de los usuarios. Los desarrolladores pueden escalar fácilmente sus aplicaciones vertical u horizontalmente mientras aprovechan servicios adicionales como Managed Databases y Kubernetes para obtener aún más flexibilidad.
* Atención al cliente: DigitalOcean ofrece un servicio de atención al cliente ágil y competente, con varios canales para que los usuarios soliciten ayuda, como un sistema de tickets, foros comunitarios y redes sociales.
* Imágenes preconfiguradas: DigitalOcean proporciona imágenes preconfiguradas, como sistemas operativos, pilas de desarrollo y aplicaciones, lo que permite a los usuarios desplegar Droplets adaptados a sus requisitos específicos rápidamente.


2. Puntos débiles:
* Funciones avanzadas limitadas: En comparación con proveedores de nube más grandes como [AWS](https://appmaster.io/es/blog/que-es-aws-amazon-web-services), [Azure](https://appmaster.io/es/blog/que-es-microsoft-azure)o Google Cloud, DigitalOcean puede ofrecer un abanico diferente de funciones o servicios avanzados, lo que puede suponer una limitación para empresas con necesidades de infraestructura complejas.
* Ecosistema más pequeño: El mercado y las opciones de integración de DigitalOcean pueden no ser tan amplios como los ofrecidos por proveedores de nube más prominentes, lo que potencialmente limita las herramientas y servicios de terceros disponibles para los usuarios.
* Sin protección integrada en DDoS: A diferencia de algunos competidores, DigitalOcean no proporciona protección integrada contra la denegación de servicio distribuido (DDoS), lo que podría dejar a los usuarios más vulnerables a los ataques.
* Sin acuerdo de nivel de servicio (SLA) para el almacenamiento de objetos: El servicio de almacenamiento de objetos de DigitalOcean, Spaces, no viene con un SLA, a diferencia de ofertas similares de otros proveedores de nube. Esta falta de SLA puede preocupar a los usuarios que requieren tiempo de actividad y rendimiento garantizados para sus necesidades de almacenamiento.
* No hay copia de seguridad nativa de la base de datos: El servicio Managed Databases de DigitalOcean no ofrece una solución de copia de seguridad integrada, lo que obliga a los usuarios a crear y gestionar manualmente las copias de seguridad de sus bases de datos.
* Cobertura geográfica limitada: Aunque la red global de centros de datos de DigitalOcean se está expandiendo, su alcance sigue siendo limitado en comparación con los proveedores de nube más grandes. Esta limitación puede afectar a los usuarios que requieren centros de datos en regiones específicas que DigitalOcean no sirve actualmente.
* Opciones de asistencia: Aunque DigitalOcean ofrece un servicio de atención al cliente con gran capacidad de respuesta, su nivel de soporte básico puede ser más lento que el de algunos competidores. Los usuarios que necesiten tiempos de respuesta más rápidos deben optar por un plan de soporte de pago.
* Servicio privado: de pago.


3. Uso:
* Muy concreto: enfocado casi exclusivamente para empresarios independientes y Pymes.


### VERCEL:
1. Puntos fuertes:
* Despliegue sin fisuras: Vercel ofrece una experiencia de despliegue sin fisuras, especialmente para proyectos construidos con marcos frontend modernos como Next.js y React. Su integración con Git permite despliegues automáticos con cada envío de código, reduciendo la complejidad del proceso de despliegue.
* Red global de bordes: Vercel aprovecha una red global de bordes impulsada por AWS, garantizando un acceso de baja latencia a tus aplicaciones desde cualquier parte del mundo. Esto se traduce en tiempos de carga más rápidos y un mejor rendimiento para tus usuarios en diferentes regiones geográficas.
* Funciones sin servidor: Vercel ofrece soporte integrado para funciones sin servidor, lo que te permite desplegar fácilmente lógica del lado del servidor sin administrar la infraestructura del servidor. Esto permite una escalabilidad rentable y simplifica el desarrollo de API sin servidor y servicios backend.
* Generación de sitios estáticos: Vercel sobresale en la generación de sitios estáticos, ofreciendo un rendimiento optimizado tanto para sitios web estáticos como para aplicaciones web dinámicas. Su soporte para regeneración estática incremental asegura que las actualizaciones de contenido se reflejen al instante sin sacrificar el rendimiento.
* Colaboración e integraciones: Vercel ofrece características sólidas de colaboración, incluyendo gestión de equipos, despliegues de vista previa y gestión de variables de entorno. Además, se integra sin problemas con herramientas y servicios de desarrollo populares como GitHub, Bitbucket y Slack, mejorando la productividad y la eficiencia del flujo de trabajo.


2. Puntos débiles:
* Soporte limitado para el backend: Aunque Vercel sobresale en el desarrollo frontend y el despliegue sin servidor, puede que no sea la elección ideal para proyectos que requieren lógica de backend compleja o una gestión extensa de bases de datos. Su enfoque en el desarrollo frontend puede limitar la flexibilidad para ciertos tipos de aplicaciones.
* Consideraciones de costos: Aunque Vercel ofrece un generoso nivel gratuito, escalar a niveles de uso más altos puede conllevar costos adicionales. El precio puede convertirse en una preocupación para proyectos más grandes o aplicaciones con volúmenes de tráfico elevados, especialmente cuando se compara con soluciones de alojamiento autohospedadas o alternativas.
* Curva de aprendizaje: Aunque la plataforma de Vercel es fácil de usar y está bien documentada, puede haber una curva de aprendizaje para desarrolladores poco familiarizados con la arquitectura Jamstack o los conceptos sin servidor. La transición a Vercel puede requerir tiempo y esfuerzo para aprovechar al máximo sus características y optimizar los flujos de trabajo de despliegue.
* Personalización limitada: El enfoque de Vercel en la simplicidad y la automatización puede limitar las opciones de personalización para ciertos aspectos del despliegue y la configuración. Los desarrolladores que buscan un control detallado sobre los ajustes de infraestructura o las canalizaciones de despliegue específicas pueden encontrar restrictivo el enfoque de Vercel.
* Dependencia de la plataforma de Vercel: Dado que Vercel es una plataforma propietaria, existe un grado de dependencia en sus servicios e infraestructura. Esto puede suponer un riesgo en términos de bloqueo de proveedores, ya que migrar de Vercel a otro proveedor de alojamiento puede requerir un esfuerzo significativo y ajustes en la configuración de tu proyecto.


3. Uso de Vercel si:
* Trabajas en proyectos frontales con frameworks como Next.js o React, donde su red de borde y sus funciones sin servidor optimizan el rendimiento y la escalabilidad para la entrega de contenido dinámico y estático.
* El despliegue rápido y la integración continua/despliegue continuo (CI/CD) son fundamentales para su flujo de trabajo, y Vercel ofrece una integración perfecta con GitHub para realizar compilaciones y despliegues automáticos directamente desde su repositorio.
* Usted valora la experiencia y la productividad de los desarrolladores, y Vercel proporciona vistas previas instantáneas para cada envío, lo que simplifica los procesos de colaboración y retroalimentación entre los equipos de desarrollo.
* El rendimiento y la velocidad globales son primordiales, ya que la red de borde de Vercel garantiza que su aplicación se sirve desde la ubicación física más cercana a sus usuarios, reduciendo la latencia.
* Busca una plataforma que haga hincapié en la sencillez y la facilidad de uso sin sacrificar la funcionalidad, lo que le permitirá centrarse en el desarrollo mientras se ocupa de la infraestructura.

### RENDER:
1. Puntos fuertes:
* Servicio gratuito: posibilidad de uso sin tener que pagar.
* Precios accesibles: los precios son apropiados y se ofrecen en función del uso.
* Seguridad óptima: Esta herramienta de SaaS incluye muchas características de seguridad (protección anti DDoS, certificados TLS gratuitos, etc.).
* Fácil de usar: La solución en la nube es muy fácil de usar y amigable para los desarrolladores.


2. Puntos débiles:
* Soporte al cliente no disponible.
* Registro poco claro: La interfaz de registro no es lo suficientemente fácil de usar.
* Mala documentación: A veces, la documentación no se adapta a casos muy complejos.


3. Uso:
* Render es una excelente opción para desarrolladores y empresas que necesitan una solución de alojamiento de aplicaciones sin complicaciones. Ya sea que seas una startup, una empresa de SaaS o una plataforma de comercio electrónico, Render ofrece la escalabilidad y confiabilidad que necesitas. Con sus funciones de escalado automático y alta disponibilidad, tus aplicaciones manejarán los picos de tráfico sin problemas, asegurando una excelente experiencia de usuario. Además, la integración perfecta de Render con los populares sistemas de control de versiones de Git lo hace perfecto para flujos de trabajo de integración y implementación continua (CI/CD).


# **REDUX**

## Definición:
Redux es una librería de JavaScript que te permite manejar el estado de una aplicación. También podríamos decir que es un patrón de arquitectura de datos que permite manejar estados. Aunque comúnmente está asociada a React, Redux es un libreria JavaScript "agnóstica", por lo que es muy probable toparse con Redux en proyectos Angular o Vue.

## Uso y ejemplos:
En programación, se podría definir «estado» como el conjunto de todos los valores almacenados por la aplicación mediante propiedades o variables en cualquier momento de ejecución.

En frontend, el estado puede incluir las respuestas del servidor y la información cacheada, así como datos generados directamente en local que no se han guardado en servidor. A eso hay que añadirle el estado de la interfaz: rutas activas, tabs seleccionados, spinners, controles de paginación…

Las aplicaciones sencillas no necesitan darle demasiada importancia a la gestión del estado. Su estado se puede almacenar directamente en las propiedades de los componentes; sin embargo, el problema de la gestión de estados aparece cuando la aplicación comienza a crecer. Especialmente cuando los valores de un componente pueden afectar a valores de otros componentes en partes muy distantes de la aplicación. Se puede entrar en un ciclo de actualizaciones de estado (e interfaz) que hace difícil seguir el hilo de por qué has llegado a un estado concreto.

En el frontend moderno, tienes que juntar además la continua variación de datos (mutabilidad), con la incertidumbre de cuando se producen (asincronismo), y eso es una combinación peligrosa. Para apps pequeñas no es un problema, ya que todos los frameworks modernos (Angular, React, Vue) proporcionan sus propios mecanismos para almacenar el estado, al margen de Redux.

¿Cuando me interesa Redux entonces? Pues una señal clara de que necesitas ayuda con la gestión de estados es cuando tienes una app tan grande que en un momento dado pierdes el control del cuándo, cómo y por qué de tu estado.

Así pues, el propósito de Redux es hacer predecibles los cambios de estado, imponiendo ciertas restricciones sobre como y cuando pueden producirse las actualizaciones, consiguiendo que tu gestión de estado sea transparente y determinista.

## Beneficios:
* Proporciona una forma predecible de gestionar el estado de la aplicación: dado que todos los cambios en la aplicación deben pasar por un único objeto JavaScript, el almacén, es mucho más fácil ver y gestionar cómo se realizan los cambios en la aplicación.
* Facilidad para incorporar nuevas características a la app.
* Un nuevo abanico de herramientas de debugging (como el time travelling).
* Capacidad de reproducir un bug.
* Mejoras en el proceso de desarrollo, pudiendo reiniciar la ejecución a partir de un estado concreto.

## Desventajas:
* Gran cantidad de código repetitivo agregado a la aplicación: los reductores de Redux son responsables de la gran afluencia de código repetitivo. El código adicional puede provocar errores de codificación y generar una mayor complejidad de la aplicación. Además, más código significa que los desarrolladores deben dedicar más tiempo a realizar tareas de mantenimiento y configurar componentes. 
* Falta de flexibilidad de los datos: Se trata de un equilibrio entre la gestión predecible del estado y la flexibilidad de los datos. Como Redux es tan predecible, no ofrece mucha flexibilidad en el manejo de datos. Esta inflexibilidad es una ventaja porque hace que la depuración de una aplicación sea más fácil, pero dependiendo de las necesidades específicas de la aplicación, esta inflexibilidad puede funcionar en contra. 

## Conclusión:
Redux es una excelente herramienta de desarrollo para desarrolladores web, especialmente para aquellos que usan React. La gestión de estados es un aspecto complicado de gestionar para los desarrolladores, pero Redux hace que la gestión de estados sea mucho más sencilla que la mayoría de las otras opciones. 


# **HOC**

## Definición:
Un HOC, o Higher Order Component, es esencialmente una función que recibe un componente y devuelve otro componente, pero con funcionalidades adicionales o modificadas. Hay que pensar en los HOC como una forma de envolver un componente existente con nueva lógica, sin alterar el componente original.

## Ejemplos de uso:
Para entender mejor este concepto, consideremos una analogía. Imagina que tienes una receta de cocina. En lugar de crear un plato desde cero cada vez que lo necesitas, puedes utilizar una receta base y agregar ingredientes específicos para crear diferentes platos. De manera similar, los HOC son como recetas base que puedes usar para envolver componentes y agregar funcionalidad adicional.

Un ejemplo más técnico es que supongamos que estás construyendo una aplicación que muestra datos de usuarios en varios lugares. Tienes un componente UserList, que muestra una lista de usuarios, y otro componente UserProfile, que muestra los detalles de un usuario específico. Así pues, en lugar de duplicar la lógica para obtener y mostrar los datos de usuario en ambos componentes, se puede utilizar un HOC.

## Beneficios:
* Reutilización de código: uno de los beneficios más destacados de los HOC es la reutilización de código. Se puede encapsular la lógica común en un HOC y luego usarlo en varios componentes diferentes. Esto reduce la duplicación de código y facilita el mantenimiento de la aplicación.
* Abstracción de la lógica: el componente de orden superior suele eliminar las tareas repetitivas, como la obtención de datos o la autenticación. Esto hace que el código sea más legible.
* Composición: los HOC son altamente componibles. Varios comportamientos o características se pueden combinar en componentes individuales utilizando varios HOC, lo que proporciona un control granular sobre el comportamiento del componente y permite la creación de interfaces de usuario sofisticadas.

## Riesgos:
* No usar HOCs dentro del método render: el algoritmo de detección de diferencias de React (llamado reconciliación) utiliza la identidad del componente para determinar si debe actualizar el subárbol existente o desecharlo y montar uno nuevo. Si el componente devuelto por render es idéntico (===) al componente de la llamada a render previa, React actualiza el subárbol calculando las diferencias con el nuevo. Si no son iguales, el subárbol anterior es desmontado completamente, lo que causa que el estado de ese componente y de todos sus hijos se pierda. Normalmente no es necesario pensar acerca de esto, pero importa para los HOCs porque significa que no puedes aplicar un HOC a un componente dentro del método render de otro componente. Así pues, en aquellos casos extraños donde necesites aplicar un HOC de forma dinámica, puedes hacerlo en los métodos del ciclo de vida, o en su constructor.
* Los HOC nos restringen la composición ya que va a ser una composición estática: cuando aplicas un HOC a un componente, el componente original es envuelto en un componente contenedor, lo que quiere decir que el nuevo componente no tendrá ninguno de los métodos estáticos del componente original. Para solucionar esto debes copiar los métodos en el contenedor antes de devolverlo, pero hay que saber exactamente qué métodos necesitan ser copiados; o  exportar los métodos estáticos de forma separada del propio componente.
* Las Refs no son pasadas: Aunque la convención para los componentes de orden superior es pasar todos los props al componente envuelto, esto no funciona para las _refs_. Esto es porque _ref_ no es realmente un _prop_, al igual que key es manejado de forma especial por React. Si añades una _ref_ a un elemento cuyo componente es el resultado de un HOC, esa _ref_ se refiere a la instancia del componente contenedor más externo, no al componente envuelto. La solución a este problema es usar la API React.forwardRef (introducida con React 16.3).

## Conclusión:
Se utilizará HOC en el código React en estos casos:
* Autenticación: en el contexto de una aplicación que presenta múltiples rutas, donde ciertas rutas exigen la autenticación del usuario, un enfoque más eficiente implica la creación de un componente de orden superior (HOC) denominado withAuth. Este HOC, que encapsula la lógica de autenticación, verifica el estado de autenticación del usuario y lo redirecciona a la página de inicio de sesión si es necesario. Al emplear este withAuthHOC, se elimina la necesidad de duplicar la lógica de autenticación en componentes o rutas individuales, lo que garantiza un comportamiento de autenticación coherente y optimizado en toda la aplicación.
* Inicio de sesión: en escenarios donde se necesita una funcionalidad consistente, como verificaciones de autenticación o registro, en componentes específicos, la creación de componentes de orden superior (HOC) como withAuth centraliza withLogger y simplifica la implementación, lo que reduce la redundancia y garantiza un comportamiento uniforme.
* Estilo y tematización: para lograr un estilo y una temática eficiente en un sistema de diseño, hay que considerar el uso del componente de orden superior (HOC) withTheme. Este HOC proporciona elementos relacionados con la temática a los componentes, lo que garantiza un acceso y una aplicación sencillos de estilos consistentes según la temática especificada.