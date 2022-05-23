La implementación de las tres (3) estrategias de generación de datos (pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio) en nuestro equipo se distribuyeron entre ciento veinte (120) escenarios de las diferentes funcionalidades de pruebas, donde generamos cuatro (4) grupos de escenarios que agrupan las funcionalidades y donde cada uno cuenta treinta (30) escenarios de pruebas, los cuales se implementan de diferentes formas y se detallan a continuación: 


### 1. Escenarios asociados a las funcionalidades de crear nuevo post y configurar navegación 

La estrategia utilizada para probar las funcionalidades de crear un nuevo post, y configurar navegación consistió en integrar a treinta (30) escenarios de pruebas la generación de datos a-priori, aleatorios y pseudoaleatorios con la siguiente distribución: 

* Escenarios implementados con pool de datos a-priori: 9 

Estos utilizaron datos cargados desde arreglos que previamente fueron ingresados con el propósito de probar un conjunto de datos en escenarios positivos y negativos.  

* Escenarios implementados con datos aleatorios: 15 

Estos fueron implementados en el runtime haciendo el uso de la librería faker y sus diferentes métodos para generar diferentes tipos de datos que permitieran la pruebas con enfoque positivo y negativo. 

* Escenarios implementados con pool de datos seudo aleatorios: 6 

Estos fueron implementados desde arreglos haciendo el uso de la librería faker con el propósito de generar diferentes tipos de datos que permitieran la pruebas con enfoque positivo y negativo. 

 
### 2. Escenarios asociados a la funcionalidad de editar perfil y navegación 

La estrategia utilizada para probar las funcionalidades de Editar perfil consistió en integrar a treinta (30) escenarios de pruebas la generación de pool de datos a-priori, pool de datos aleatorio dinámico y escenarios aleatorios con la siguiente distribución: 

Los escenarios se realizaron mediante la generación de data pools a priori de manera manual y la generación aleatoria de datos por medio de la herramienta de FakerJS, que fueron almacenados para los data pools aleatorio dinámicos y los escenarios dinámicos fueron elaborados implementando los métodos de esta librería en el runtime. 

* Escenarios implementados con datos a-priori: 10 

Estos utilizaron datos cargados desde arreglos que previamente fueron ingresados con el propósito de probar un conjunto de datos en escenarios positivos y negativos. 

* Escenarios implementados con pool de datos seudo aleatorios: 10 

Estos fueron implementados desde arreglos haciendo el uso de la librería faker con el propósito de generar diferentes tipos de datos que permitieran la pruebas con enfoque positivo y negativo. 

* Escenarios implementados con datos aleatorios: 10

Estos fueron implementados en el runtime haciendo el uso de la librería faker y sus diferentes métodos para generar diferentes tipos de datos que permitieran la pruebas con enfoque positivo y negativo. 

### 3. Escenarios asociados a las funcionalidades de crear página y miembro 
Estos fueron implementados en el runtime haciendo el uso de la librería faker y sus diferentes métodos para generar diferentes tipos de datos que permitieran la pruebas con enfoque positivo y negativo, también se genero una estructura JSON con datos aleatorios desde https://www.mockaroo.com, que sirvieron de entrada de datos psudoaleatorios.
* Escenarios implementados con datos aleatorios: 10 
* Escenarios implementados con pool de datos seudo aleatorios: 4 
* Escenarios implementados con datos a-priori: 16 

por cada escenario se creo un objeto que simulaba un DTO (data transfer object) , para alimentar las entradas de cada prueba

 

### 4. Escenarios asociados a las funcionalidades de iniciar sesión como administrador, recuperar contraseña, crear y editar tag  

La estrategia utilizada para probar las funcionalidades de iniciar sesión como administrador, recuperar contraseña, crear y editar tag consistió en integrar a treinta (30) escenarios de pruebas la generación de datos a-priori y aleatorios con la siguiente distribución: 

* Escenarios implementados con pool de datos a-priori: 14 

Estos utilizaron datos cargados desde arreglos que previamente fueron ingresados con el propósito de probar un conjunto de datos en escenarios positivos y negativos.  

* Escenarios implementados con datos aleatorios: 30 

Estos fueron implementados en el runtime haciendo el uso de la librería faker y sus diferentes métodos para generar diferentes tipos de data que permitieran la pruebas con enfoque positivo y negativo. 