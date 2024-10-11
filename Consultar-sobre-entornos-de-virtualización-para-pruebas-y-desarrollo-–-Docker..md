Para entender la plataforma de código abierto denominado Docker, primero debemos saber su historia y tener en cuenta que es.

Historia de Docker

Salomón Hykes comenzó Docker como un proyecto interno dentro dotCloud, empresa enfocado a una plataforma como un servicio (PaaS), con las contribuciones iniciales de otros ingenieros de dotCloud, incluyendo Andrea Luzzardi y Francois-Xavier Bourlet. Jeff Lindsay también participó como colaborador
independiente. Docker representa una evolución de la tecnología patentada de dotCloud, que es a su vez construida sobre proyectos de código abierto anteriores como Cloudlets. Docker fue liberado como código abierto en marzo de 2013. El 13 de marzo de 2014, con el lanzamiento de la versión 0.9, Docker dejó de utilizar LXC como el entorno de ejecución por defecto y lo reemplazó con su propia biblioteca, libcontainer, escrito en Go (lenguaje de programación). El 13 de abril de 2015, el proyecto tenía más de 20.700 estrellas de GitHub (haciéndolo uno de los proyectos con más estrellas de GitHub, en 20a posición), más de 4.700 bifurcaciones ("forks"), y casi 900 colaboradores.

¿ Que es Docker?

Docker es una plataforma de software que le permite crear, probar e implementar aplicaciones rápidamente. Docker empaqueta software en unidades estandarizadas llamadas [contenedores] que incluyen todo lo necesario para que el software se ejecute, incluidas bibliotecas, herramientas de sistema, código y tiempo de ejecución. Con Docker, puede implementar y ajustar la escala de aplicaciones rápidamente en cualquier entorno con la certeza de saber que su código se ejecutará. La ejecución de Docker en AWS les ofrece a desarrolladores y administradores una manera muy confiable y económica de crear, enviar y ejecutar aplicaciones distribuidas en cualquier escala y también nos proporciona una capa adicional de abstracción y automatización de Virtualización a nivel de sistema operativo en Linux.

![image](https://github.com/user-attachments/assets/5c85432d-185a-4f4c-81cf-4482f075d677)


¿Como funciona Docker? 

Docker le proporciona una manera estándar de ejecutar su código. Docker es un sistema operativo para contenedores. De manera similar a cómo una [máquina virtual](https://aws.amazon.com/es/ec2/) virtualiza (elimina la necesidad de administrar directamente) el hardware del servidor, los contenedores virtualizan el sistema operativo de un servidor. Docker se instala en cada servidor y proporciona comandos sencillos que puede utilizar para crear, iniciar o detener contenedores, los contenedores son un paquete ligero, autónomo y ejecutable de una pieza de software que incluye todo lo necesario para ejecutarlo: código, tiempo de ejecución, herramientas del sistema, bibliotecas del sistema, configuraciones.

![image](https://github.com/user-attachments/assets/d6e23d72-8c22-436f-887f-1a4967ef960c)

¿Porque usar Docker para la atomización Y Virtualización de pruebas? 

El uso de Docker para la automatización de pruebas web puede proporcionar varias ventajas, como una configuración más rápida y sencilla. Puede crear y ejecutar varios contenedores con diferentes entornos de prueba rápidamente, sin tener que configurar cada uno individualmente. También es posible reutilizar y compartir contenedores o imágenes existentes desde Docker Hub u otras fuentes. Además, el uso de Docker puede hacer que las pruebas sean más fiables y reproducibles al garantizar que se ejecuten en las mismas condiciones cada vez, independientemente de dónde o cuándo se ejecuten. También es posible aislar las pruebas de factores externos que puedan afectar a sus resultados. Además, Docker permite realizar pruebas más flexibles y escalables al ejecutarlas en paralelo en diferentes navegadores, plataformas y configuraciones con la ayuda de herramientas como Docker Compose o Kubernetes. Escalar o reducir verticalmente los recursos de prueba también es fácil agregando o quitando contenedores bajo demanda, de esta forma Docker ayuda con en el entorno de PRUEBAS y CODIGOS.

![image](https://github.com/user-attachments/assets/984154cd-869a-48e9-bfea-502ce890902c)


¿Por que usar Docker dentro de un Entorno de Desarrollo?

El mundo del desarrollo ha vivido una gran evolución en su corta historia. En sus inicios, se instalaban los servicios habituales para llevar a cabo un proyecto web en PHP, como puede ser Apache y Mysql. Posteriormente llegaron los development environment, con sus diferentes variantes, WAMP, MAMP y LAMP. Estos supusieron un gran paso hacia delante, facilitando la administración del entorno de forma mas amigable. Vagrant fue el precursor de este flujo de trabajo, a través del cual, nos permitía interactuar con una máquina virtual de forma automática, algo que debemos en tener en cuenta mediante los entornos de desarrollo se dio inicio con los contenedores, Docker ha sido de gran ayuda para los desarrolladores de todo el mundo para crear pruebas y desarrollo de muchos servicios, y también para el desarrollo de varios sistemas operativos.

![image](https://github.com/user-attachments/assets/4421a758-8c6a-403d-a3c3-7b497917a88b)

Bibliografía

Mahiques, J. (2021, julio 20). ¿Qué es Docker y cómo usarlo en un entorno de desarrollo? acceseo. https://www.acceseo.com/usando-docker-en-un-entorno-de-desarrollo.html

Conasa. (s/f). Entorno de desarrollo con Docker. Grupocibernos.com. Recuperado el 11 de octubre de 2024, de https://conasa.grupocibernos.com/blog/entorno-de-desarrollo-con-docker

(S/f). Amazon.com. Recuperado el 11 de octubre de 2024, de https://aws.amazon.com/es/docker/

De las estadías profesionales y contar con los créditos necesarios para obtener el grado de Ingeniería en Informática, P. C. C. la A. (n.d.). “Implementación de Docker en la gestión del entorno de desarrollo.” Edu.Mx. Retrieved October 11, 2024, from http://repositorio.upsin.edu.mx/formatos/TesinaLiliaMariaTirado3453.pdf



