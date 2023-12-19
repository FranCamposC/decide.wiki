# decide-single-blasinfante

+ Grupo 3
+ Curso escolar: 2023/2024
+ Asignatura: Evolución y Gestión de la Configuración

## Miembros del equipo

| Miembros | Implicación | 
|----------|----------|
| [Arregui Diaz, Joaquín](https://github.com/Joaquin-Arregui)    | 1.65   |
| [Campos Campos, Francisco Antonio](https://github.com/FranCamposC)    | 1.65   | 
|  [Cobo Ariza, Jose Luis](https://github.com/JoseLuisCobo17)    | 1.65   | 
| [Herrera Lobo, Nicolás](https://github.com/nicoloboo02)   | 1.65   | 
| [Márquez Sierra, María](https://github.com/mariams73)    | 1.65   | 
| [Restoy Barrero, Joaquín](https://github.com/joaquin-restoy)    | 1.65   | 

## Enlaces de interés

[Repositorio de Código](https://github.com/FranCamposC/decide)

## Indicadores del proyecto

| Miembros | Horas | Commits | LoC | Test | Issues | Incremento  | 
|----------|----------|----------|----------|----------|----------|----------|
| [Arregui Diaz, Joaquín](https://github.com/Joaquin-Arregui)    | 20  |55   |602   |8   |5   |Implemento de votación por ranking, mejora de página de bienvenida y refactorización de vista de administrador   |
| [Campos Campos, Francisco Antonio](https://github.com/FranCamposC)    |  20  | 41   | 8   | 8   | 6   |Creación de gráficas de post procesado, mejora de página de bienvenida y refactorización de vista de administrador   | 
| [Cobo Ariza, Jose Luis](https://github.com/JoseLuisCobo17)    | 20   |38   |382  |8   |7   |Implemento de votación por ranking, mejora de página de bienvenida y refactorización de vista de administrador    |
| [Herrera Lobo, Nicolás](https://github.com/nicoloboo02)   | 20   |31   |607   |9   |8   | Despliegue en Docker, creación de página de bienvenida, workflow de actions y script de configuración   |
| [Márquez Sierra, María](https://github.com/mariams73)    | 20   | 32   | 276   | 6   | 7   | Despliegue en Render, exportar censo por csv y autentificado por redes sociales   |
| [Restoy Barrero, Joaquín](https://github.com/joaquin-restoy)    | 20   |19   |563   |11   |9   | Autentificado por redes sociales, votación si/no y opción multiple.    |

## Integración con otros equipos

Este grupo no se ha integrado con ningún otro.

## Resumen Ejecutivo
El proyecto se desarrolla en distintos aspectos como son la descripción del sistema, la visión global del proceso de desarrollo, el entorno de desarrollo y un ejercicio de propuesta de cambio. Cada uno de estos apartados se encuentran de una forma más detallada en las diferentes secciones del documento aunque ahora se sintetiza el trabajo realizado en el trabajo y sus datos fundamentales.

En nuestro sistema se han quedado intacta la parte fundamental del proyecto DECIDE, en el que está construido por Python y Django, un ORM para interactuar con las bases de datos, PostgreSQL para la gestión de la base de datos, Locust para la realización de pruebas y Docker para automatizar el despliegue, la escalabilidad y la operación.

de aplicaciones dentro de contenedores de software Esta función de Docker se ejecutará a partir del comando `docker-compose-up` desplegando la rama main. También, hemos desplegado el proyecto en Render para tener varias opciones de despliegue.

Los 9 módulos de DECIDE que son Base, Auth, Census, Voting, Booth, Mixnet, Store, Postproc y Visualizer se han mantenido como el principio pero se han añadido líneas de código para realizar las nuevas funcionalidades. Además, se han mantenido las relaciones:
+ Base y Auth
+ Base y Census
+ Base, Auth y Voting
+ Base, Auth y Booth
+ Base, Store y Mixnet
+ Base, Store y Visualizer
+ Census y Voting
+ Booth, Census y Voting
+ Booth y Store
+ Store, Mixnet y PostProc
+ PostProc y Voting
+ Votins y Visualizer


Por nuestra parte, hemos decidido realizar varias funcionalidades funcionales como son la votación por ranking, votación dicotómica, votación con respuesta múltiple para poder realizar diferentes tipos de votaciones. Además, para una mejor interacción del usuario hemos elaborado nuevas pantallas de inicio al igual que nuevas vistas de administrador. También desarrollamos el login por redes sociales independientemente del Login común , la exportación de censos por Excel para poder extraer los censos fuera del sistema y un script de inicialización para popular la base de datos para no hacerlo de forma manual

Para la visión global del proceso de desarrollo, existen varios aspectos a tener en cuenta. En la gestión de incidencias, hemos decidido asignar issue en la que señalamos la prioridad del incidente y a que parte afecta del proyecto. En la parte de gestión de código fuente, hemos usado “GitFlow” ya que el equipo estaba familiarizado con esta forma de trabajar. Además, de poder posponer los conflictos que surjan, nos da un código más limpio y un repositorio más visual. En el diseño de casos de prueba, no tenemos una técnica definida pero si hemos realizado un test por cada módulo que se haya tocado en la rama para pasarla en el workflow de integración. En la integración continua se ejecuta a la hora de realizar un Pull Requests en la rama develop. Luego, se pasarán las pruebas de los módulos como hemos mencionado anteriormente.

Finalmente, para la gestión de equipo, hemos hecho una modalidad parecida  a **peer review**. Concretamente, hemos asignado aleatoriamente un miembro del grupo para la revisión del código. Así conseguimos que todos los miembros del equipo conozcan todas las partes del proyecto.

Nuestro entorno de desarrollo lo acoge Visual Studio Code con el sistema operativo Ubuntu. Debido a los diferentes equipos que posee el equipo, algunos miembros han decidido usar una máquina virtual mientras que otros miembros han usado un Dual Boot. Para tener listo el proyecto instalamos todos los subsistemas que recoge “requirements.txt” a partir del comando `pip install -r requirements.txt`. Entre los subsistemas utilizados encontramos Django(v4.1), djangorestframework(v3.14.0), django-filter (v22.1), requests (v2.28.1), psycopg2(v2.9.4), coverage(v6.5.0), jsonnet(v0.18.0), django-nose (v1.4.6), django-rest-swagger (v2.2.0), selenium(v4.7.2) y pynose(v1.4.8).

Todos estos subsistemas agregan varios framework de alto nivel, así como varias bibliotecas para facilitar el trabajo del proyecto. Además, hemos añadido el script `start.py` que nos hace una población inicial de la base de datos para la facilidad del desarrollo.

Para la propuesta de un ejercicio, hemos decidido importar un censo desde Excel. Para ello, damos por hecho la configuración del entorno ya mencionada. Un miembro del equipo comunica la incidencia creando una issue, en este caso, se llamaría “Incremento-Importación_Censo_Excel(Census)”.

La issue tiene que asignar una persona del equipo y la etiqueta del tipo de prioridad. A partir de `git checkout -b` cambiaremos a una nueva rama llamada “feature/Importación_Censo_Excel” y se realizarán los cambios necesarios para  resolución del problema junto un test para la comprobación del correcto funcionamiento. Finalmente, junto con los commit atómicos, realizamos `git push` con una pull request hacia la rama develop.


## Descripción del sistema

Desde un punto de vista funcional, **DECIDE** permite a los usuarios registrarse y autenticarse, crear y participar en votaciones, y visualizar los resultados de las votaciones. Los administradores pueden crear nuevas votaciones, definir las opciones de voto y el periodo de votación, y gestionar los usuarios y sus votos.

Arquitectónicamente, **DECIDE** se basa en una arquitectura de microservicios, dividida en varios componentes independientes que se comunican entre sí a través de APIs REST. Estos componentes incluyen servicios de autenticación, votación, almacenamiento y recuento de votos. Cada componente se puede desarrollar, desplegar y escalar de forma independiente, lo que proporciona una mayor flexibilidad y robustez.

El sistema está construido con *Python* y *Django*, una popular framework de desarrollo web. Django proporciona características como un sistema de autenticación integrado, un ORM para interactuar con bases de datos, y un sistema de plantillas para generar páginas web dinámicas, el sistema también utiliza *PostgreSQL* para la gestión de la base de datos, para asegurar la calidad del código y la correcta funcionalidad del sistema, **DECIDE** incluye pruebas de estrés utilizando *Locust*, una herramienta de código abierto para realizar pruebas de carga en aplicaciones web. El sistema **DECIDE** puede ser desplegado en un entorno local utilizando *Docker*, una plataforma que permite automatizar el despliegue, la escalabilidad y la operación de aplicaciones dentro de contenedores de software.

**DECIDE** está formada por 9 módulos diferentes interrelacionados entre ellos para un funcionamiento más eficiente y seguro:
+ Base: El módulo Base es esencialmente el núcleo del sistema. Maneja la configuración inicial de la aplicación, incluyendo la configuración de la base de datos y la conexión a otros módulos. También puede contener la configuración de seguridad y cualquier otra configuración de nivel de aplicación.

+ Auth: El módulo Auth es responsable de todas las tareas relacionadas con la autenticación de usuarios. Esto incluye el registro de nuevos usuarios, la verificación de las credenciales de los usuarios existentes y el manejo de las sesiones de usuario. Este módulo utiliza técnicas de cifrado y seguridad para proteger la información sensible del usuario.

+ Census: Este módulo maneja el censo de votantes. Proporciona funcionalidades para añadir o eliminar votantes de un censo para una votación específica. Además, puede verificar si un usuario está en el censo y por lo tanto tiene derecho a votar en una votación específica.

+ Voting: Este módulo gestiona la creación y administración de votaciones. Permite a los administradores del sistema definir las opciones de voto, establecer el periodo de votación y abrir y cerrar la votación. Todos los datos relacionados con las votaciones se almacenan en una base de datos.

+ Booth: Este módulo proporciona la interfaz de usuario para la votación. Los usuarios pueden votar en las votaciones abiertas y ver las opciones de voto. Este módulo interactúa con el módulo *Voting* para obtener la información de la votación y con el módulo *Auth* para autenticar a los usuarios

+ Mixnet: Este módulo es responsable del recuento de los votos. Utiliza un proceso de mezcla y descifrado para garantizar la privacidad de los votos y la precisión del recuento. Este módulo interactúa con el módulo Store para obtener los votos y con el módulo *Postproc* para enviar los resultados del recuento.

+ Store: Este módulo maneja el almacenamiento de los votos y los resultados de las votaciones. Los votos y los resultados se almacenan en una base de datos para garantizar su seguridad y persistencia.

+ Postproc: Este módulo procesa los resultados de las votaciones después de que se hayan contado los votos. Puede calcular los resultados de diferentes tipos de votaciones y enviar los resultados procesados al módulo *Visualizer* para su presentación.

+ Visualizer: Este módulo presenta los resultados de las votaciones de manera visual. Puede generar diferentes tipos de visualizaciones, como gráficos de barras o tablas, a partir de los resultados procesados proporcionados por el módulo *Postproc

Cada módulo se desarrolla y se mantiene de forma independiente, pero todos interactúan entre sí para proporcionar la funcionalidad completa del sistema. Esta arquitectura modular hace que el sistema sea flexible y fácil de mantener y ampliar. Las relaciones entre los módulos son las siguientes:
+ Base y Auth: El módulo *Auth* depende del módulo *Base* para proporcionar la funcionalidad de autenticación de usuarios. Esto incluye el registro de nuevos usuarios, la verificación de las credenciales de los usuarios existentes y la gestión de las sesiones de usuario.

+ Base y Census: El módulo *Census* requiere del módulo *Base* para manejar todas las operaciones relacionadas con el censo de votantes. Esto incluye agregar o eliminar votantes de un censo para una votación específica.

+ Base, Auth y Voting: El módulo *Voting* depende del módulo *Auth* para autenticar a los usuarios antes de permitirles votar. También depende del módulo *Base* para proporcionar la funcionalidad de creación y administración de votaciones.

+ Base, Auth y Booth: El módulo *Booth* requiere del módulo *Auth* para autenticar a los usuarios antes de permitirles votar. También depende del módulo *Base* para proporcionar la interfaz de usuario para la votación.

+ Base, Store y Mixnet: El módulo *Mixnet* depende del módulo *Store* para recuperar los votos almacenados. También requiere del módulo *Base* para proporcionar la funcionalidad de recuento y mezcla de votos.

+ Base, Store y Postproc: El módulo *Postproc* depende del módulo *Store* para recuperar los votos y los resultados de las votaciones. También requiere del módulo *Base* para proporcionar la funcionalidad de procesamiento de los resultados de las votaciones.

+ Base, Store y Visualizer: El módulo *Visualizer* depende del módulo *Store* para recuperar los resultados de las votaciones. También requiere del módulo *Base* para proporcionar la funcionalidad de presentación de los resultados de las votaciones.

+ Census y Voting: El módulo *Census* requiere de *Voting* para gestionar los censos de las votaciones.

+ Booth, Census y Voting: El módulo *Booth* requiere de *Voting*, para crear una cabina de votación y también requiere de *Census* para determinar qué usuarios están autorizados a votar o no en esa cabina.

+ Booth y Store: El módulo *Store* usa al módulo *Booth* para añadir votos de las diferentes votaciones.

+ Store, Mixnet y Postproc: Estos tres módulos trabajan en conjunto para hacer el recuento de votos. El *Store* reúne todos los votos de una votación, a continuación, *Mixnet* desencripta los votos para poder realizar el recuento, y finalmente, *Postproc* realiza el postprocesado correspondiente a la nueva lista de votos.

+ PostProc y Voting: El módulo *PostProc*, al finalizar el postprocesado de una votación le asigna las puntuaciones correspondientes a dicha votación.

+ Voting y Visualizar: El módulo *Visualizer* requiere de *Voting* para obtener las puntuaciones de una votación y procesar esta puntuación para mostrársela al usuario.

Por último, hablaremos de los incrementos funcionales que hemos añadido a DECIDE:
+ Votación por ranking: En el modelo de Question se ha añadido una propiedad, llamada type, en la cual podemos seleccionar el tipo de pregunta que queremos crear, una de ellas es RANKING. En las votaciones por ranking, las preguntas deben tener al menos 3 opciones posibles entre las cuales debes elegir las 3 opciones que prefieres. Puedes elegir solo las 3 primeras y no puedes tener ninguna posición repetida. Al finalizar la votación, en el postprocesado se les asignan a las opciones en el primer puesto, 3 puntos; a las opciones en el segundo puesto, 2 puntos; a las opciones en el tercer puesto, 1 punto; y al resto, 0 puntos.

+ Votación dicotómica: En el modelo de Question se ha añadido una propiedad, llamada type, en la cual podemos seleccionar el tipo de pregunta que queremos crear, una de ellas es BINARY. En las votaciones dicotómicas o binarias, el sistema automáticamente te crea las opciones Sí y No. Tras esto, la votación se procesa como una votación Normal.

+ Votación con respuesta múltiple: En el modelo de Question se ha añadido una propiedad, llamada type, en la cual podemos seleccionar el tipo de pregunta que queremos crear, una de ellas es MULTIPLE. Las votaciones con respuesta múltiple le permiten al usuario elegir más de una respuesta posible. Tras esto, cada usuario guarda una lista de votos, la cual se postprocesa como una votación Normal.

+ Pantallas de inicio: Se ha creado una Interfaz de usuario para mejorar la ‘user experience’ y poder obtener un listado de todas tus votaciones abiertas y poder votar de forma rápida y cómoda.

+ Login por redes sociales: Se ha añadido al Login, además del Login común por usuario y contraseña, un Login por redes sociales. Esto nos permite mejorar la ‘user experience’ al permitir un logeo más rápido y cómodo.

+ Exportar censos por Excel: Esta funcionalidad nos permite exportar de forma eficiente nuevos censos a través de un archivo Excel, lo cual nos permitirá, en caso de necesidad, obtener los censos fuera del sistema.

+ Vistas de administrador: Esta funcionalidad se ha basado en crear diferentes interfaces de usuario para poder gestionar la creación, edición, listado y eliminación de censos, preguntas y votaciones. Esto nos permitiría manejar estos modelos sin la necesidad de entrar en la vista de administrador y mejorar y agilizar la creación de estos, por ejemplo, poder crear varios censos para una misma votación en un solo paso, empezar, terminar y realizar el recuento de las votaciones con un solo botón, entre muchas otras más.

+ Script de inicialización: Esta funcionalidad nos permite ejecutar un script el cual nos populará la base de datos para la base de datos con datos, para así no tener que hacerlo de forma manual.



## Visión global del proceso de desarrollo

En esta sección del documento, vamos a dar un vistazo a los distintos procesos que hemos ido realizando para poder llevar el proyecto de la mejor manera posible. Este va a constar de 6 apartados:

### Proceso de gestión de incidencias 
  
El Proceso de gestión de incidencias se centra en abordar eventos adversos que afectan el desarrollo o funcionamiento del software. Se definen cuatro tipos de incidencias en el proyecto: incremento, conflicto, error y bug, cada uno con sus propios procedimientos de resolución y clasificación de prioridades (baja, media y alta).

Las incidencias de tipo incremento corresponden a incrementos funcionales durante el desarrollo del proyecto y se subdividen según los módulos afectados. Las de tipo conflicto surgen al fusionar ramas y requieren la intervención del revisor y del creador de la funcionalidad. Las de tipo error no están relacionadas con el código, sino con el proyecto en sí, y siguen pasos específicos para su solución. Las incidencias de tipo bug se detectan después de fusionar cambios en la rama principal.

El método de resolución sigue tres estados: Detectada, En Resolución y Cerrada, gestionados a través de GitHub Project. Cada incidencia se asigna a una columna según su estado. Los procedimientos de resolución varían según el tipo de incidencia: análisis de módulos, creación de incidencias, descripciones detalladas y cierre para incrementos; detección, creación, resolución y cierre para conflictos; detección, creación, explicación paso a paso y mantenimiento en "Detectada" para errores; y detección, creación, solución en una rama hotfix y cierre para bugs.

### Proceso de gestión de código

En cuanto a la gestión de código, el equipo optó por la estrategia de ramificación *GitFlow* para gestionar el desarrollo, a pesar de reconocer que, para un equipo de 6 personas, la cantidad de conflictos anticipada no sería significativa. Aunque se reconoce que existen estrategias más adecuadas para equipos de este tamaño, la elección de GitFlow se basó en la familiaridad del equipo con dicha metodología. Esta familiaridad se traduce en una mayor velocidad para abordar el código, aprovechando las ventajas inherentes de GitFlow, como la postergación de conflictos, un código más ordenado y una visualización mejorada del repositorio.

La selección de GitFlow también permite la realización efectiva de pruebas de las implementaciones mediante revisiones gracias a las Pull Requests. Esto contribuye a garantizar el correcto funcionamiento de las nuevas adiciones al código antes de la fusión con la rama principal. A pesar de que se reconoce que existen estrategias más ajustadas al tamaño del equipo, la elección de GitFlow se fundamenta en la eficiencia que aporta la familiaridad del equipo con esta metodología, así como en las ventajas específicas que ofrece para la gestión del código y las revisiones.

### Proceso de gestión de pruebas
  
La estrategia de casos de prueba no ha sido consistente debido a su implementación tardía, con numerosos merges realizados sin seguir esta práctica. La propuesta original era exigir la inclusión de al menos un test por cada módulo modificado al realizar un merge en la rama "develop". Este enfoque tenía como objetivo garantizar que, al realizar una pull request, se activara en el flujo de trabajo de integración continua, un tema que se discutirá más adelante.

Aunque la implementación de esta estrategia ha sido irregular, la intención era clara: fomentar la inclusión de pruebas unitarias asociadas a cada cambio en la rama "develop". La incorporación de tests en el desarrollo es crucial para mantener la calidad del código y asegurar su funcionalidad. La discusión futura abordará el workflow de integración continua, proporcionando más información sobre cómo se abordan estas pruebas y su integración en el proceso de desarrollo. A pesar de los desafíos iniciales, la intención de fortalecer la calidad del código mediante la inclusión de pruebas sigue siendo un objetivo clave en el enfoque de desarrollo del equipo.

### Proceso de gestión de la integración continua

El workflow de Integración Continua diseñado se activa durante la creación de Pull Requests (PR) destinadas a la rama "develop". Este enfoque específico en las PR permite una integración continua eficiente y la verificación de cambios antes de fusionarse con la rama principal. En el proceso de creación de la PR, se introduce la práctica de asignar labels que identifican los módulos afectados por los cambios propuestos. Esta etiquetación no solo proporciona una clara visualización de las áreas impactadas, sino que también facilita la automatización del workflow al asociar cada módulo con las pruebas correspondientes.

Una vez que la PR se ha creado, el workflow de Integración Continua entra en acción. Su función principal es ejecutar pruebas específicas solo para los módulos que han experimentado cambios, optimizando así el tiempo y los recursos dedicados a la verificación del código. Este enfoque selectivo en las pruebas garantiza una evaluación exhaustiva de las áreas directamente afectadas, asegurando la integridad funcional del código modificado.

La asignación de labels no solo sirve como indicador visual, sino que también actúa como un disparador para el workflow de pruebas. Este proceso automatizado es esencial para agilizar la revisión de código y proporcionar retroalimentación instantánea sobre la calidad de las modificaciones propuestas. Además, al centrarse únicamente en los módulos modificados, se logra una eficiencia significativa en la ejecución de las pruebas, acelerando el ciclo de desarrollo.

Todo esto sumado a que, una vez creada la Pull Request, cada commit realizado sobre esta genera una nueva iteración del workflow, nos deja con un workflow que nos permite tener un gran control sobre las pruebas y modificaciones realizadas de cada incremento funcional.

### Gestión del Despliegue

  
La aplicación se despliega fácilmente en Docker mediante el comando "docker-compose up" desde la rama principal del repositorio. Al mismo tiempo, se ha realizado el despliegue en render estando siempre la aplicación desplegada en la url indicada anteriormente.

### Gestión del Equipo

En el ámbito de la gestión de equipo, nos enfocamos principalmente en la práctica de "peer review" con una adaptación particular. En lugar de asignar parejas específicas para las revisiones, hemos implementado un enfoque en el que una persona aleatoria del equipo asume la responsabilidad de la revisión. Este enfoque, a diferencia de asignar revisiones a parejas fijas, brinda la flexibilidad de que cualquier miembro del equipo pueda revisar el trabajo de los demás, promoviendo así un conocimiento más amplio y completo del proyecto en su totalidad.

La elección aleatoria del revisor tiene el beneficio adicional de evitar el "efecto autobús". Al no depender de un único revisor de manera constante, se minimiza el riesgo de interrupciones significativas en el flujo de trabajo en caso de que una persona clave esté temporalmente indisponible. Este enfoque no solo distribuye la carga de revisión de manera equitativa, sino que también fomenta la diversificación del conocimiento del proyecto, permitiendo que cada miembro del equipo participe activamente en la comprensión y mejora del código en diferentes áreas.

El único proceso que no participa directamente a la hora de aplicar un incremento sería la Gestión del Despliegue. A continuación voy a indicar en que participaría cada uno a la hora de implementar un cambio:

+ Gestión de Incidencias: Creación de la incidencia al momento de implementar el incremento
+ Gestión de Código: Creación de la rama a la hora de ir a realizar la funcionalidad.
+ Gestión de Pruebas: Han de realizarse pruebas respecto a la funcionalidad creada.
+ Gestión de la Integración Continua: Realización del workflow al crear la Pull Requests y tener que pasar este los tests de la funcionalidad creada.
+ Gestión del Equipo: Revisión de la Pull Request por alguien aparte de la función realizada.
## Entorno de desarrollo

El entorno de desarrollo que hemos usado ha sido Visual Studio Code, la mayoría de los compañeros ya estaba familiarizado con este entorno lo que ha hecho que el aprendizaje en esta parte haya sido más ágil. Todos hemos instalado Visual Studio Code en Ubuntu 22.04, ya sea en forma de máquina virtual usando VirtualBox 7.0.10 o 7.0.12(como ha sido de la mitad de los compañeros del equipo) o haciendo un Dual Boot en el arranque de forma que te diese a elegir entre Windows o Ubuntu según las necesidades en cada momento (como la otra mitad). Ambas mitades están contentas con su decisión y volverían a escogerla en caso de necesitar Ubuntu. Cabe recalcar que la aplicación ha funcionado mejor en el Dual Boot por temas obvios, ya que funciona mejor en un sistema instalado en el disco duro que en una maquina virtual con el entorno virtualizado en otro entorno.


En cuanto a lo necesario que tuvimos que instalar, todo esta recogido en el documento que se encuentra dentro del proyecto y se llama **requirements.txt**; este documento alberga todos los subsistemas que se deben instalar previo al proyecto de forma que una vez que instalemos todo mediante el comando `pip install -r requirements.tx` el proyecto y nuestro equipo esté listo para lanzar el proyecto en nuestro local, sin ningún problema, dentro de este apartado hablaremos más adelante de las versiones que usamos y para que las usamos.

Para usar, trabajar en remoto hemos usado un repositorio común del que hemos sacado ramas, para hacer funcionalidades y luego mergearlas o mezclarlas en una rama *master*, usando integración continua, como ya hemos explicado anteriormente en este documento.

Los subsistemas que hemos necesitado y se recogen dentro del requirements.txt son los siguientes:

1. Django(v4.1)
	 + Funcionalidad: Framework web de alto nivel que fomenta el desarrollo rápido y limpio.
	 + Uso: Gestión de la estructura y lógica del servidor web.
	 + 
2. pycryptodome (v3.15.0)
	+ Funcionalidad: Biblioteca de criptografía que implementa diversas funciones criptográficas.
	+ Uso: Seguridad y cifrado de datos sensibles.
3. djangorestframework (v3.14.0)
	+ Funcionalidad: Conjunto de herramientas para construir servicios web API.
	+ Uso: Desarrollo de API RESTful en Django.
4. django-cors-headers (v3.13.0)
	+ Funcionalidad: Middleware para manejar solicitudes CORS (Cross-Origin Resource Sharing) en Django.
	+ Uso: Permitir o restringir solicitudes desde dominios diferentes al servidor
5. requests (v2.28.1)
	+ Funcionalidad: Biblioteca para realizar solicitudes HTTP.
	+ Uso: Realizar peticiones a recursos web externos.
6. django-filter (v22.1)
	+ Funcionalidad: Herramienta para filtrar consultas en Django.
	+ Uso: Facilitar la filtración de datos en consultas Django.
7. psycopg2 (v2.9.4)
	+ Funcionalidad: Adaptador de base de datos PostgreSQL para Python.
	+ Uso: Conectar y comunicarse con bases de datos PostgreSQL.
8. coverage (v6.5.0)
	+ Funcionalidad: Herramienta de medición de cobertura de código para Python
	+ Uso: Evaluar la eficacia de las pruebas mediante la cobertura de código.
9. jsonnet (v0.18.0)
	+ Funcionalidad: Lenguaje de configuración y plantillas JSON.
	+ Uso: Configuración dinámica y generación de datos estructurados
10. django-nose (v1.4.6)
	+ Funcionalidad: Extensión de pruebas para Django
	+ Uso: Mejorar y extender las capacidades de prueba en entornos Django.
11. django-rest-swagger (v2.2.0)
	+ Funcionalidad: Generación automática de documentación interactiva para API REST en Django.
	+ Uso: Crear y visualizar documentación de API de manera sencilla
12. selenium (v4.7.2)
	+ Funcionalidad: Herramienta de automatización del navegador.
	+ Uso: Automatización de pruebas funcionales en navegadores web.
13. pynose (v1.4.8)
	+ Funcionalidad: Plugin para nose que permite ejecutar pruebas basadas en pruebas unitarias de Python.
	+ Uso: Extender y mejorar las capacidades de prueba en entornos Python.

Todos estos subsistemas o plugins nos han servido para facilitarnos la tarea, por ejemplo, con la realización de prueba, de esta forma nos aseguramos también de que la solución funciona correctamente o a saber cuántas líneas de código estábamos testeando. 

Una de las mas importantes de las que hemos instalado es Django, ya que es un framework de trabajo que nos ha facilitado mucho la tarea y nos ha ayudado a hacer muchas de las cosas que hemos implementado, incluyendo las pruebas.

También uno de los incrementos funcionales que hemos añadido ha sido la inclusión de la clase “start.py” que nos hace una población inicial de la base de datos para que no tengamos que tocar nada y poder usar la aplicación desde el principio con datos iniciales ya creados, como usuarios, votaciones o preguntas. 

Al principio del proyecto, nuestra base en Django era muy mala, pero nos vamos del proyecto con la sensación de haber aprendido mucho acerca de este framework usando principalmente el libro Django 4 by Example, el cual nos ha servido mucho y nos ha ayudado a mejorar nuestra lógica de programación en Django entre otras muchas cosas.

Finalmente, y como resumen del documento aclaramos que deberemos instalar en cada equipo nuevo donde queramos arrancar el proyecto, en primer lugar recomendamos encarecidamente hacerlo en Ubuntu, luego instalar el requirements.txt y por ultimo usar el método start.py para poblar la base de datos.

## Ejercicio de propuesta de cambio

La propuesta de cambio será **importación de censo desde Excel**.

El entorno se dará por hecho que será en Ubuntu utilizando Visual Studio Code, toda la configuración personal con git ya está realizada y los requirements necesarios ya están instalados.

Primero quien quiera proponer el cambio se lo comunicará al resto del equipo informando de que módulo o módulos se modificarían con este cambio, el resto del equipo indicarían su opinión y la prioridad que debería de tener, si se descarta no se realizará la propuesta, en caso de ser aprobada se seguirá adelante.

En segundo lugar se crearán las incidencias correspondientes, es decir, una issue por cada incidencias, utilizando la interfaz de Github:

Todas tendrán el mismo nombre con la diferencia que tendrán entre paréntesis el modulo correspondiente, por ejemplo en este caso se crearía una issue con el nombre de Incremento-Importación_Censo_Excel(Census), en el caso que fuera necesario modificar más de un módulo, en un caso hipotético el módulo Voting se crearía otra incidencia con el nombre Incremento-Importación_Censo_Excel(Voting). Se asignaría la persona responsable de la tarea, se incluiría la label indicando el tipo de prioridad que tendría y se añadiría al proyecto.


El siguiente paso sería crear una rama, a partir de la rama develop, para la realización de la tarea, los miembros del equipo la crean de varias maneras:
+ Utilizando Github como se muestra en la siguiente imagen:

+ Utilizando un comando cuando están en una terminal en el directorio del proyecto git mientras se encuentran en la rama develop, los cuales pueden ser:
	`git checkout -b feature/Importación_Censo_Excel`
	`git switch -c feature/Importación_Censo_Excel`

A continuación, se desarrollaría la tarea implementando y realizando los cambios necesarios, junto con test procurando que el coverage no disminuya o que no lo haga en gran medida y con la libertad de realizar test de vistas si lo quieren. 
Se tratará de realizar commits atómicos siguiendo la plantilla de commits del equipo, para ello se hará `git add` a los archivos que queremos añadir al commit y git commit, tenemos que tener en cuenta que primero debemos especificar la plantilla de commits con el comando `git config –global commit.template` y ponemos la ruta de nuestra plantilla de commits.
Si surge alguna incidencia de tipo error se comprobará si ya esta creada y se seguirán los pasos para solucionarla de no ser así se crearía una incidencia de tipo error siguiendo los pasos pertinentes. Una vez realizado todos los cambios pertinentes con sus respectivos commits se hará un git push.

El siguiente paso será crear una pull request, para ello, en Github vamos a la pestaña PullRequest del repositorio.


Al hacer click en New Pull Request, elegimos la rama develop como destino y seleccionamos nuestra rama feature/Importacion_Censos_Excel.
Tras esto a esta Pull Request se le deberán de asociar en el apartado "labels" los módulos que se hayan tocado en la rama, para que de esta forma el workflow de Integración Continua pase los tests de esos módulos.

En el caso de que este todo correcto se informará al equipo para que alguien externo a la tarea la revise y compruebe, si da su aprobación se hará el merge de la rama, en caso negativo le explicará su motivo y se tratará de solucionar. Una vez mergeada la rama, se cerrará la pull request.

## Conclusiones y trabajo a futuro 

A modo de conclusión podemos indicar que el equipo trabajo principalmente en el módulo de Voting pero realizando cambios también en los módulos de Census, Booth, Visualizer, Authenticatión y Store.

Aunque se abandonó una tarea no hubo más casos y el resto de tareas se completaron satisfactoriamente realizando más modificaciones de las que se tenían previsto, tampoco se presentaron grandes dificultades relacionadas con los conflictos utilizando la metodología de Gitflow y el uso de workflow ayudó a controlar, en cierta medida,  la subida de código erróneo.

Algunos cambios que se proponen para futuros proyectos serían:

+ Notificación por correo electrónico: Cuando se añada un usuario al censo y la votación este activa se le notificará al usuario mediante un correo electrónico que tiene una nueva votación disponible

+ Autentificación por dos factores: Se realizará una autentificación por dos factores para aumentar la seguridad

+ Interfaz con varios idiomas: Implementación para que la aplicación este disponible en varios idiomas aumentando la accesibilidad.

+ Automatización del comienzo y fin de votación: Se selecciona las fechas de inicio y fin de la votación comenzando y finalizando esta de manera automática.