# flamenquin-hub
* grupo 3
* Curso escolar: 2024/2025
* Asignatura: Evolución y gestión de la configuración

## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| [García de Tejada Delgado, José](https://github.com/JoseGTD) | 10 |
| [Graván Bru, Víctor](https://github.com/vicgrabru) | 9 |
| [Guedes Preciados, Daniel](https://github.com/Danguepre) | 9 |
| [Montalbán Martín, Raúl](https://github.com/raumonmar1) | 8 |
| [Ruiz Garrido, Javier](https://github.com/Javiruizg) | 9 |

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[García de Tejada Delgado, José](https://github.com/JoseGTD) | 55 | 22 | 1763 | 6 | [#14](https://github.com/flamenquin-hub-single/uvlhub/issues/14), [#26](https://github.com/flamenquin-hub-single/uvlhub/issues/26), [#28](https://github.com/flamenquin-hub-single/uvlhub/issues/28), [#38](https://github.com/flamenquin-hub-single/uvlhub/issues/38), [#45](https://github.com/flamenquin-hub-single/uvlhub/issues/45), [#46](https://github.com/flamenquin-hub-single/uvlhub/issues/46) | Upload, analyse and repair UVL, Fakenodo
[Graván Bru, Víctor](https://github.com/vicgrabru) | 43 | 42 | 786 | 6 | [#3](https://github.com/flamenquin-hub-single/uvlhub/issues/3), [#6](https://github.com/flamenquin-hub-single/uvlhub/issues/6), [#10](https://github.com/flamenquin-hub-single/uvlhub/issues/10), [#16](https://github.com/flamenquin-hub-single/uvlhub/issues/16), [#18](https://github.com/flamenquin-hub-single/uvlhub/issues/18), [#24](https://github.com/flamenquin-hub-single/uvlhub/issues/24), [#46](https://github.com/flamenquin-hub-single/uvlhub/issues/46) | Export dataset bibtex
[Guedes Preciados, Daniel](https://github.com/Danguepre) | 45 | 12 | 853  | 10 | [#4](https://github.com/flamenquin-hub-single/uvlhub/issues/4), [#6](https://github.com/flamenquin-hub-single/uvlhub/issues/6), [#10](https://github.com/flamenquin-hub-single/uvlhub/issues/10), [#16](https://github.com/flamenquin-hub-single/uvlhub/issues/16), [#24](https://github.com/flamenquin-hub-single/uvlhub/issues/24), [#46](https://github.com/flamenquin-hub-single/uvlhub/issues/46) | Advanced filtering
[Montalbán Martín, Raúl](https://github.com/raumonmar1) | 50 | 18 | 972 | 6 | [#2](https://github.com/flamenquin-hub-single/uvlhub/issues/2), [#6](https://github.com/flamenquin-hub-single/uvlhub/issues/6), [#20](https://github.com/flamenquin-hub-single/uvlhub/issues/20), [#22](https://github.com/flamenquin-hub-single/uvlhub/issues/22), [#28](https://github.com/flamenquin-hub-single/uvlhub/issues/28), [#31](https://github.com/flamenquin-hub-single/uvlhub/issues/31), [#41](https://github.com/flamenquin-hub-single/uvlhub/issues/41), [#46](https://github.com/flamenquin-hub-single/uvlhub/issues/46) | Download in different formats
[Ruiz Garrido, Javier](https://github.com/Javiruizg) | 48 | 29 | 877 | 6 | [#5](https://github.com/flamenquin-hub-single/uvlhub/issues/5), [#6](https://github.com/flamenquin-hub-single/uvlhub/issues/6), [#10](https://github.com/flamenquin-hub-single/uvlhub/issues/10), [#23](https://github.com/flamenquin-hub-single/uvlhub/issues/23), [#41](https://github.com/flamenquin-hub-single/uvlhub/issues/41), [#45](https://github.com/flamenquin-hub-single/uvlhub/issues/45), [#46](https://github.com/flamenquin-hub-single/uvlhub/issues/46) | Sync with github
**TOTAL** | 241 | 123 | 5251 | 34 | 20 | 6

## Resumen ejecutivo
El proyecto UVLHub tiene como objetivo principal la creación de un repositorio centralizado para organizar y gestionar archivos con extensión .uvl. Estos archivos, en formato Universal Verification Language (UVL), permiten definir y verificar el comportamiento de sistemas en desarrollo, facilitando su análisis, reparación y exportación.

Entre las mejoras implementadas se destacan nuevas funcionalidades que optimizan la experiencia del usuario. Estas incluyen la sincronización con GitHub para subir datasets y modelos, una herramienta avanzada para analizar y reparar archivos UVL, la incorporación de filtros avanzados para mejorar la búsqueda, la descarga de datasets en múltiples formatos y la posibilidad de exportar datasets a BibTeX, integrándose así con herramientas de citación académica.

La arquitectura del sistema está diseñada para ser modular, escalable y eficiente. El backend, desarrollado en Flask (Python), expone APIs RESTful que manejan la lógica de negocio. La base de datos se gestiona mediante MariaDB, garantizando un almacenamiento eficiente y rápido. Además, el sistema cuenta con integraciones externas clave, como Zenodo API para la gestión de datasets, Flamapy para análisis de variabilidad y Rosemary CLI, una herramienta que permite interactuar directamente con las APIs del sistema.

El desarrollo del proyecto se organizó siguiendo metodologías ágiles mediante la gestión de issues en GitHub. Las tareas se clasificaron en estados claros (ToDo, In Progress, In Review, In Develop, Done), permitiendo un seguimiento eficiente del progreso. Se aplicó un flujo de trabajo basado en ramas, donde main se utiliza para producción y develop para integración. Se adoptó la convención de conventional commits, y cada pull request fue revisada y aprobada por al menos dos miembros del equipo antes de ser integrada.

En cuanto a calidad del software, se incorporaron pruebas automatizadas y se configuraron workflows en GitHub Actions para ejecutar pruebas unitarias y de cobertura, garantizando la estabilidad e integración continua del sistema.

Como conclusión, el proyecto UVLHub ha logrado desarrollar un sistema robusto, eficiente y escalable para la gestión de archivos UVL haciendo uso de técnicas y prácticas de desarrollo e integración continuo. 



## Descripción del sistema
El sistema creado se especializa en gestionar y procesar datasets, brindando nuevas capacidades que mejoran la experiencia del usuario y aumentan la eficiencia en las operaciones. Estas son las nuevas funcionalidades incluidas:

- Sincronizar con github: Los datasets y modelos podrán ser subidos desde uvlhub a github.
- Subir, analizar y reparar UVL: Herramienta para subir, analizar y reparar los modelos UVL.
- Filtros avanzados: Implementación de filtros personalizados aplicados a los datasets con el fin de buscar en función de los archivos .uvl que contiene cada uno.
- Descargar en diferentes formatos: Ahora los datasets podrán ser descargados en diferentes formatos.
- Exportar dataset a bibtex: Los datasets podrán ser exportados a bibtex.
- Fakenodo: Una api falsa para reemplazar el endpoint de las peticiones a Zenodo

Este sistema está diseñado con una arquitectura modular que organiza sus componentes en diferentes capas y subsistemas interconectados:

- Capa de Backend: Esta capa está desarrollada en Python utilizando el framework Flask, que se encarga de exponer APIs RESTful para permitir la comunicación entre los distintos componentes del sistema. Además, maneja toda la lógica de negocio, asegurando que las solicitudes sean procesadas correctamente y se realicen las operaciones necesarias.

- Base de Datos: Para el almacenamiento y gestión de datos, se utiliza MariaDB, un sistema de gestión de bases de datos relacional basado en MySQL. Esta base de datos se encarga de almacenar toda la información relevante para el sistema, garantizando un acceso rápido y eficiente.

- Integraciones Externas: El sistema también interactúa con varias herramientas y servicios externos para ampliar su funcionalidad:

    - Zenodo API: Facilita la gestión y carga de conjuntos de datos (datasets) en el repositorio Zenodo, permitiendo la integración y actualización de datos de manera sencilla.
    - Flamapy: Esta herramienta se utiliza para el análisis y modelado de variabilidad, proporcionando un entorno para trabajar con configuraciones variables y modelos en sistemas complejos.
    - Rosemary CLI: Es una herramienta de línea de comandos que permite interactuar con las APIs del sistema de manera directa, facilitando tareas de gestión y automatización.

Esta arquitectura modular permite que cada componente del sistema se enfoque en tareas específicas, promoviendo la escalabilidad, mantenibilidad y flexibilidad en el desarrollo y operación del sistema.


## Visión global del proceso de desarrollo

### Metodología y Organización del Trabajo
Utlizamos un tablero en el que se clasifica cada issue y se gestiona, garantizando una estructura clara para identificar prioridades y estados. Los estados principales del tablero fueron:

- ToDo: Tareas programadas pero aún no iniciadas.
- In Progress: Tareas en desarrollo.
- In Review: Tareas que necesitan ser revisadas y aprobadas.
- In develop: Tareas en la rama de desarrollo.
- Done: Tareas finalizadas y issues cerradas.

Además, se usarán las siguientes etiquetas de github para clasificar las issues:
- bug: para las issues relacionadas con errores que haya que arreglar.
- enhancement: para las issues relacionadas con implementar un WI.
- documentation: para las issues de documentación.
- misc: para las issues que no pertenecen a ninguna de las otras categorías.
Las issues tendrán la etiqueta de “unassigned” hasta que se asignen a alguien.

### Gestión del Código y Control de Versiones
Seguimos conventional commits y además usamos un workflow que compruebe la validez del mensaje de commit. Estas han sido las directrices a seguir por el equipo de desarrollo en cuanto a commits:
- Los commits seguirán la estructura [feat/fix/docs/style/refactor/test/chore] (funcion): [descripción del commit]
- Nunca hacer commit directamente a main, y solo hacer commit directo a develop cuando sea cambios pequeños que no afecten al codigo (commits tipo chore o docs)

El versionado del repositorio principal siguió el formato X.Y.Z:

- X: nuevas funcionalidades o grandes cambios
- Y: aumenta cuando hay cambios menores en funcionalidad
- Z: aumenta cuando hay cambios menores, pero no cambia la funcionalidad

La política de ramas a seguir por el equipo de desarrollo ha sido la siguiente:

- Rama main para desplegar
- Rama develop para ir haciendo merge antes de subir a main
- Cada pull request debe ser revisada y aceptada por 2 personas que no sean la que haya creado la pull request (excepto cambios pequeños, y las de develop a main siempre requieren revisión de 2 personas)


### Pruebas e Integración Continua
El proyecto incluyó nuevas pruebas automatizadas para garantizar la calidad del software, asegurando que en los workflows se ejecutarán las pruebas de cobertura además de las pruebas unitarias, añadiendo más información sobre la calidad del código y mejorando por tanto la integración continua.


### Herramientas Utilizadas
- Editor: Visual Studio Code.
- Automatización: Workflows de GitHub Actions.
- Despliegue: Render.
- Comunicación: WhatsApp y Discord.


### Entorno de desarrollo

El entorno de desarrollo contempla los instrumentos de software que se han utilizado durante el desarrollo de las features asociadas al proyecto. El entorno de desarrollo se compone de los siguientes elementos:
- Ubuntu 24.04.1 LTS: Sistema operativo principal de desarrollo. La instalación del mismo no ha seguido ninguna consigna especial; Un miembro lo ha instalado en un disco duro externo, mientras que el resto han realizado una partición de disco en el disco duro de su sistema operativo personal.
- Github: Sistema de gestión de versionado basado en Git. Esta pieza de software se ha configurado localmente con el uso de SSH y el repositorio principal de trabajo del grupo de desarrollo ha estado localizado en el propio Github.
- Vscode: IDE principal de desarrollo del grupo; La instalación ha sido libre, principalmente yendo a la propia página de vscode y descargando el paquete comprimido para Debian/Ubuntu
- Nvim 0.10.2: Editor de texto secundario basado en vim. Su instalación se realiza desde la propia terminal de ubuntu (snap install nvim); Uno de los miembros del equipo de desarrollo lo ha usado como herramienta de edición de código principal
- Firefox 133.0.3: Entorno de pruebas del frontend. Su instalación se puede realizar desde terminal o descargando el paquete relacionado desde la página oficial de firefox, se ha usado como buscador web para el desarrollo del proyecto.
- Chrome 131.0.6778.139: Entorno de pruebas del frontend junto con Firefox. Su instalación se ha realizado desde la propia wiki de egc. Junto con firefox, se ha usado como buscador web para el desarrollo del proyecto, y como principal web para los tests de selenium.
- Python 3.12: Lenguaje de programación principal del proyecto (backend). Se ha instalado desde terminal y se ha utilizado para instalar las dependencias necesarias e interpretar el código del proyecto.
- Render: Servicio gratuito de despliegue de servicios web, se ha utilizado para configurar los despliegues de uvlhub y fakenodo (en servicios web separados) Y para continuar la integración continua (despliegue automático ante cambios al repositorio).
- Filess: Servicio gratuito de hosteo de bases de datos. Se ha utilizado para hostear la base de datos del despliegue en render, utilizando el tutorial de la propia wiki de uvlhub.
- Docker: Servicio de dockerizado de sistemas de software para su fácil despliegue en distintos sistemas hardware y/o servicios. Se ha hecho uso del mismo para el despliegue de uvlhub en render.


### Ejercicio de propuesta de cambio
Primero se crea la issue en github en la que se detalle el cambio, según la plantilla, se establecen las etiquetas de prioridad y de tipo del cambio y se añadide a la plantilla de proyect ofrecida por github. Después se crea la rama, se hace un git pull desde local y nos movemos a la rama creada con el comando git checkout nombre-de-la-rama. Tras esto, se realiza el cambio en el html cambiando el texto, y se realiza el commit y se pushea con los comandos:
- git add . 
- git commit -m "Mensaje de commit".  
- git push origin mi-rama.

Se crea la pull request para fusionar los cambios de la rama creada a la rama develop, esta es revisada para detectar posibles fallos antes de llevar los cambios a la rama develop, y se repite este paso para llevar los cambios desde develop a main.
A través de estos pasos tendríamos que pasar la issue creada al comienzo del estado ToDo a in progress cuando se estaba realizando, posteriormente a in review, cuando la pull request estaba siendo realizada, después a in develop cuando se encontraba en esta rama y por último a Done cuando esta se encontrase en main
Tras esto se actualizaría la release dándole una nueva versión al producto

## Conclusiones
La implementación de un flujo de trabajo basado en CI/CD ha sido clave para garantizar la integración y entrega continua del software, asegurando un desarrollo eficiente y estable. La combinación de workflows automatizados en GitHub Actions, pruebas automatizadas y despliegues en Render ha permitido detectar errores de manera temprana y mantener la calidad del código en cada etapa. Además, la estricta gestión de versiones y las convenciones de commits han facilitado un control transparente y organizado del proceso, optimizando la colaboración dentro del equipo.

## Enlaces de interés:
* [repositorio de código](https://github.com/flamenquin-hub-single/uvlhub) 
* [sistema desplegado](https://uvlhub-josgardel8.onrender.com/) 


## Información necesaria WIs
### Sync with github

Este WI tiene 2 consideraciones necesarias a explicar para su correcto funcionamiento:

Para lanzar en local la aplicación se requerirá de permisos de administrador para su correcto funcionamiento, esto solamente requerirá de añadir sudo y la ruta del entorno virtual delante del comando que lanza flask, quedando de la siguiente forma:
sudo venv/bin/flask run --host=0.0.0.0 --reload --debug 
(considerando que el nombre del entorno virtual sea venv)

Esto es debido a que se utiliza una ruta absoluta: /app/uvl_git/{username} que requiere permisos de administrador. De esta forma el Work Item funcionará en local de forma totalmente correcta. Si no se ejecuta flask con permisos de administrador, no se podrá comprobar un correcto funcionamiento de las partes más importantes del Work Item, pese a que si funcionaría el resto de la aplicación sin problema alguno.
Destacar que en la aplicación desplegada no ocurre ningún problema y su funcionamiento es totalmente correcto sin tener que realizar ninguna consideración previa como en este caso para lanzarlo en local.

La segunda consideración a tener en cuenta es que debido a las restricciones de las OAuth applications de github, solo hay una URL disponible para que tu aplicación pueda sincronizarse con github, lo que significa que solo va a funcionar en local o en el despliegue según la URL que tengas añadida. La URL puede cambiarse tantas veces como se quiera y tiene un efecto inmediato por lo que no es un gran problema. Aquí dejo las instrucciones para cambiar la URL: 

Paso previo: El día de la entrega se transferirá el ownership de esta OAuth application, por lo que desde EGCETSII se tendrá que aceptar, ya que github no permite hacer la transferencia sin que el destinatario acepte.

1) Acceder a la organización EGCETSII
2) Entrar en el apartado settings de la organización
3) Dentro de developer settings, en OAuth apps, debería aparecer UVLHUB
4) En homepage URL, añadir la URL. Debe asegurarse que termine en /gitlogin que es la ruta que redireccionará al logueo con github. 
5) En Authorization callback URL, añadirá la misma URL pero esta vez que la ruta sea la del home de uvlhub

Esto es un ejemplo de ruta para lanzarlo en localhost:

Homepage URL: http://localhost:5000/gitlogin
Authorization callback URL: [http://localhost:5000](http://localhost:5000/gitlogin)/

¡Ojo! con esta URL de ejemplo, no funcionaría si accedemos a uvlhub desde http://127.0.0.1:5000.