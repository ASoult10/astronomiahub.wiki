El presente documento recoge de manera estructurada y sintética el trabajo realizado en el proyecto AstronomiaHub, desarrollado en el marco de la asignatura correspondiente durante el curso académico vigente. Su objetivo es ofrecer una visión global, rigurosa y coherente del sistema construido, del proceso de desarrollo seguido y de las contribuciones individuales y colectivas del equipo, en relación con los contenidos y metodologías abordados en clase.

A lo largo del documento se describen los principales aspectos del proyecto, incluyendo los indicadores de esfuerzo y productividad, la organización y coordinación del trabajo en equipo, la integración con otros grupos, así como una descripción funcional y arquitectónica detallada del sistema. Asimismo, se presentan las decisiones técnicas adoptadas, las herramientas empleadas, la estrategia de calidad y testing, y el proceso de despliegue y evolución del software.

## Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Castaño Juan, Cynthia](https://github.com/cyncasjua) | 53 | 53 | +1000 | 25 | II | Creación de API Key | M |
[Miranda Caramé, Iana](https://github.com/ianamiranda) | 50 | 27 | +800 | 29 | 7 | Rate Limiting en Login | L |
[García Barrena, Julio](https://github.com/juliogarciabarrena) | 50 | 13 | +1100 | 12 | 8 | Autenticación doble factor | H |
[Pereira Campos, Macarena](https://github.com/macpercam15) | 52 | 28 | +1200 | 41 | 10 | Creación de roles para distintos permisos en la app | M |
[Pérez Franco, Laura](https://github.com/Lauperfra) | 50 | 17 | +700 | 18 | 13 | Recuperación de contraseña | L |
[Fernandez Limarquez, Iván](https://github.com/Izshin) | 51| 20| +1000| 31| 5| Sistema de recomendación de datasets | H |
[Pérez Domínguez, María del Pino](https://github.com/mpino24) | 50 | 41| +800 | 15| 5 | Comentarios en datasets| L |
[Ponce García de Sola, Lucía](https://github.com/luciaponce-us) | 50 | 30 | +1990 | 83 | 5 | Ver perfiles de usuario | L |
[Menéndez Márquez, Óscar](https://github.com/oscarmenendezz) | 50 | +10 | +700 | 5 | 5 | Importar modelos de github o zip| H |
[Sancho Cebrero, Eloy](https://github.com/Eloy-SC) | 50 | 15 | +500 | 17 | 6 | Búsqueda avanzada de datasets | M |
[Valencia Toscano, David](https://github.com/Davidvt04) | 55 | 82 | +700 | 25| 10 | Área personal para guardar modelos | M |
[Soult Toscano, Alejandro](https://github.com/asoult10) | 55 | 79 | +800 | 29 | 7 | Gestión de sesiones de usuarios | H |
**TOTAL** | **616** | **415** | **+11290** | **330** | **82** | Trabajo total del equipo | H (4) / M (4) / L (4)

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto
  * Dificultad: señalar el grado de dificultad en cada caso. Además, en los totales, poner cuántos se han hecho de cada grado de dificultad entre paréntesis. 

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por los que lo ha hecho, así como el lugar en el que se ha dado la integración:

* [AstronomiaHub-1]
* [AstronomiaHub-2]

La integración entre ambos equipos se ha llevado a cabo mediante un monorrepositorio, de modo que los doce miembros del proyecto han trabajado sobre un único repositorio de código, compartiendo asimismo un mismo tablero Kanban. Este enfoque ha requerido una coordinación constante tanto en la gestión del código como en la planificación y seguimiento de tareas.


Las actividades de carácter grupal se han distribuido de manera equilibrada entre los dos equipos, garantizando una participación activa y conjunta en el conjunto global del proyecto. La comunicación entre equipos se ha desarrollado de forma abierta y bidireccional, manteniendo un contacto continuo entre todos los miembros con el objetivo de asegurar una coordinación eficaz y alineada con los objetivos comunes.

Además, la tarea de Admin Roles de AstronomiaHub-2 ha dependido de otras actividades de AstronomiaHub-1, como por ejemplo de la WI relacionada con los datasets realizada por un integrante de AstronomiaHub-1.

## Trabajo realizado por cada miembro
En esta sección se detalla de manera individualizada la contribución de cada integrante del equipo al desarrollo del proyecto AstronomiaHub.
### María del Pino Pérez Domínguez
Además de mi Work Item, he estado trabajando junto con David en la issue grupal New Datasets.
### Óscar Menéndez Márquez
Yo he hecho mi workitem (#70) ademas de los test obligatorios asociados a el. Ademas trabajé en la documentación del proyecto y ayude con la base de datos en una incidencia
### Iván Fernández Limárquez
Yo he hecho mi work item, arreglado problemas medium que reportaba bandit relacionados a los timeout y he redactado el resumen ejecutivo, cambié un poco los seeder para que se pudiera probar mi work item.
### Lucía Ponce García de Sola
He realizado mi work item ([#6](https://github.com/ASoult10/astronomiahub/issues/6)), View User Profile y sus tests asociados ([#53](https://github.com/ASoult10/astronomiahub/issues/53)), tanto unitarios como E2E con Selenium. Además, he realizado los tests del WI obligatorio New Datasets ([#50](https://github.com/ASoult10/astronomiahub/issues/50)), encontrando algunas incidencias. Solucioné un total de 2 incidencias: Una sobre el renderizado de datasets sin tags ([#55](https://github.com/ASoult10/astronomiahub/issues/55)) y otra sobre el borrado de archivos de un dataset ([#81](https://github.com/ASoult10/astronomiahub/issues/81)).

### David Valencia Toscano
Durante el desarrollo de AstronomiaHub, he participado en diversas tareas adicionales a mi WI, entre las que destacan el desarrollo de la issue grupal New Datasets junto con mi compañera María y la preparación, configuración y corrección de los workflows de CI/CD, con especial énfasis en el workflow de Bandit, así como en la automatización de la creación de releases y tags, junto con mi compañero Eloy.

En el contexto de la issue grupal, asumí parte del trabajo en sustitución de mi compañera Lucía, como consecuencia de una redistribución de las asignaciones del equipo.

Más allá de las contribuciones estrictamente técnicas, quiero resaltar mi labor de coordinación del equipo AstronomiaHub-1, así como el mantenimiento de una comunicación constante con el equipo AstronomiaHub-2, especialmente en la puesta en común de avances y la resolución de problemas en colaboración con Alejandro.
### Eloy Sancho Cebrero
He realizado mi Work Item de búsqueda avanzada de datasets (incluyendo las pruebas correspondientes) y he participado tanto en arreglo y creación de workflows CI/CD como en el despliegue de AstronomiaHub en Docker.
### Cynthia Castaño Juan
Además de mi workitem de creación de API keys, he implementado el CD en desarrollo y la parte del CI (formatters y arreglos). Además me ocupé de escribir el readme y de editar el video del funcionamiento de la web de astronomiahub2.
### Julio García Barrena
Además de la implementación de mi work item de autenticación de doble factor, con sus respectivas pruebas y mejoras de interfaz, resolví fallos puntuales en la ejecución de CI y en la funcionalidad de edición de perfil. A esto último lo complementé con unos tests de regresión de locust, selenium y pytest. También me dediqué a investigar con dedicación junto a Iana y Eloy el mecanismo de despliegue de docker, más concretamente la versión con SSL.

### Iana Miranda Caramé
Me encargué del work item del rate limit de login que consistía en limitar la cantidad de loggins con credenciales inválidas de manera que se evitaran posibles brechas de seguridad así como una sobrecarga del servidor.

Además de esto, he desarrollado junto con Laura la funcionalidad del Work Item Mandatory Fakenodo, incluyendo la creación del servicio simulado y una interfaz gráfica para probarlo de manera sencilla e interactiva. Respecto a esta tarea también hice los tests respectivos de Selenium y Locust (interfaz y carga).

De manera adicional me dediqué a documentar parte del proyecto, en concreto la descripción del sistema, así como a investigar con dedicación junto a Julio y Eloy el mecanismo de despliegue de docker, más concretamente la versión de producción
### Macarena Pereira Campos
Además de la implementación de mi work item de roles para la aplicación, he colaborado en la implementación de CD y me he encargado de redactar la Visión Global de la documentación. Asimismo, me he ocupado de corregir pequeños bugfixes de la aplicación.

### Laura Pérez Franco
He desarrollado el Work Item #82 – Recover My Password, implementando la funcionalidad de recuperación de contraseña mediante envío de correos electrónicos con generación de tokens temporales, así como sus correspondientes pruebas unitarias y de Selenium.

Además, he desarrollado junto con Iana la funcionalidad del Work Item Mandatory Fakenodo, incluyendo la creación del servicio simulado y su integración en el sistema para sustituir el uso de Zenodo durante el desarrollo y las pruebas.
Por último, he realizado las pruebas unitarias de Fakenodo.

### Alejandro Soult Toscano
Además de lo mencionado en la tabla superior, me he ocupado de gestionar el repositorio en GitHub, de crear las primeras issues planificadas obtenidas de uvlhub. Además, me he encargado de la gestión de plantillas, nombrado de ramas, y organización del equipo AstronomiaHub2. Igualmente, me he ocupado de crear y arrancar los dos despliegues en la plataforma Render, y de sus respectivas bases de datos en Filess.io, resolviendo y gestionando a su vez los problemas asociados. Por último, me he encargado de ayudar a los integrantes de mi equipo en casos de dudas o problemas.

# Resumen Ejecutivo

## AstronomiaHub: Plataforma de Gestión y Compartición de Datasets Astronómicos

**Contexto y Motivación**

El presente proyecto aborda el desarrollo de **Astronomiahub** basada en UVLHub, una plataforma web especializada en la gestión, publicación y compartición de datasets científicos de astronomia. La aplicación surge de la necesidad de proporcionar a la comunidad científica de campos como la astronomía y ciencias espaciales, una infraestructura centralizada para almacenar, versionar y distribuir conjuntos de datos de investigación, garantizando su preservación a largo plazo mediante integración con repositorios institucionales reconocidos internacionalmente como Zenodo.

La astronomía moderna genera volúmenes masivos de datos procedentes de telescopios terrestres y espaciales, observatorios automatizados, misiones espaciales y simulaciones computacionales. Estos datasets astronómicos incluyen observaciones fotométricas, espectroscópicas, catálogos estelares, mediciones de exoplanetas, datos de radioastronomía y cartografías del cielo profundo. La naturaleza colaborativa e internacional de la investigación astronómica, junto con proyectos de gran envergadura como surveys del cielo y redes de telescopios sincronizados, hace imprescindible contar con plataformas robustas que faciliten el intercambio, la citabilidad y la reutilización de estos valiosos recursos observacionales.

En el panorama actual de la ciencia abierta, la reproducibilidad, trazabilidad y el acceso abierto a datos de investigación se han convertido en pilares fundamentales para el avance científico. La dispersión de datasets en múltiples plataformas heterogéneas, la ausencia de estándares de metadatos unificados y la falta de identificadores persistentes que garanticen la citabilidad académica dificultan significativamente la colaboración científica y la verificación de resultados. AstronomiaHub responde directamente a estas problemáticas combinando las mejores prácticas internacionales de gestión de datos FAIR (Findable, Accessible, Interoperable, Reusable) con un enfoque especializado en la estructuración sistemática de datasets científicos complejos mediante metadatos enriquecidos y validación rigurosa.

**Arquitectura Tecnológica**

El sistema implementa una arquitectura modular robusta basada en el patrón MVC (Model-View-Controller) con Flask 3.1 como framework web principal y Python 3.12 como lenguaje de programación. Esta elección tecnológica responde a la amplia adopción de Python en comunidades científicas y su ecosistema maduro de bibliotecas especializadas. La capa de persistencia se gestiona mediante SQLAlchemy como ORM (Object-Relational Mapping), proporcionando abstracción sobre MariaDB y garantizando integridad referencial mediante constraints y transacciones ACID.

La arquitectura se estructura en módulos independientes completamente desacoplados que implementan diferentes áreas funcionales del sistema: autenticación y autorización con gestión de roles y permisos, gestión completa del ciclo de vida de datasets, sistema de exploración con búsqueda avanzada, API REST con versionado, gestión de webhooks para integraciones externas, sistema de tokens para acceso programático e integración bidireccional con Zenodo/Fakenodo. Cada módulo encapsula sus propios modelos de dominio, vistas (templates Jinja2), controladores (blueprints de Flask), servicios de lógica de negocio, repositorios para acceso a datos y suite completa de tests, siguiendo rigurosamente principios SOLID y patrones de arquitectura limpia que facilitan el mantenimiento evolutivo, las pruebas automatizadas y la escalabilidad tanto vertical como horizontal del sistema.

**Funcionalidades Principales**

1. **Gestión de Datasets**: Los usuarios pueden subir conjuntos de datos astronómicos con metadatos enriquecidos (título, descripción, tipo de publicación, autores con ORCID y afiliaciones, palabras clave). El sistema valida que los datos pertenecen al dominio astronómico mediante el modelo **Observation**, que requiere campos específicos de astronomía: **coordenadas celestes** (RA y DEC validados mediante expresiones regulares que verifican formato hh:mm:ss.sss para ascensión recta y +/-dd:mm:ss.sss para declinación), **fecha de observación**, **nombre del objeto celeste**, **magnitud** (brillo aparente del objeto), **filtro utilizado** (UBVRI, Sloan, u otros filtros fotométricos estándar), y notas adicionales sobre la observación. La validación estructural del modelo Observation garantiza que solo se acepten datasets con información astronómica legítima, rechazando datos que no contengan coordenadas celestes válidas, fechas de observación u objetos identificables. Los archivos JSON se suben a una carpeta temporal del usuario, se verifica que tengan extensión .json y posteriormente se mueven a la carpeta definitiva del dataset calculando checksums SHA-256 y tamaño para cada archivo, creando registros Hubfile que vinculan los archivos al dataset.

2. **Integración con Zenodo**: Deposición automática de datasets obteniendo DOIs permanentes para citabilidad académica. Implementa el ciclo completo: creación, carga con reintentos, publicación y recuperación de metadatos. Incluye Fakenodo para entornos de desarrollo.

3. **API REST**: API completa con autenticación mediante API keys, scopes granulares, rate limiting y documentación automática. Endpoints para consulta, búsqueda avanzada, estadísticas y descarga de archivos.

4. **Sistema de Recomendaciones**: Algoritmos basados en contenido que sugieren datasets relevantes según interacciones previas, similitud de metadatos y popularidad.

5. **Motor de Búsqueda**: Búsqueda full-text sobre metadatos, filtrado multicriteria y ordenación personalizable con visualizaciones estadísticas.

**Calidad y Testing**

Estrategia multinivel con tests unitarios (pytest), integración, end-to-end con Selenium y tests de carga con Locust. Cobertura superior al 70% en módulos críticos. Análisis estático con Bandit resolviendo todas las vulnerabilidades de severidad media y alta, incluyendo timeouts en llamadas HTTP.

**Despliegue y DevOps**

Infraestructura CI/CD con GitHub Actions ejecutando tests automáticamente. Configuración Docker completa con docker-compose para múltiples entornos. Migraciones con Alembic y seeders automatizados para datos de prueba.


## Descripción del sistema

AstronomiaHub es una plataforma web colaborativa orientada a la gestión, almacenamiento, consulta y publicación de datos astronómicos y modelos científicos. El sistema nace como un fork del proyecto UVLHub, reutilizando su base arquitectónica y funcional, pero adaptándola y extendiéndola para responder a las necesidades específicas del dominio astronómico.

Mientras que UVLHub está centrado en la gestión de modelos de variabilidad del software, AstronomiaHub reorienta el sistema hacia la gestión de datasets científicos astronómicos, incorporando metadatos propios de este dominio y flujos de trabajo alineados con las prácticas habituales de la investigación científica. A continuación, se describe el sistema desde un punto de vista funcional y arquitectónico, detallando sus componentes principales, su relación con otros subsistemas y los cambios desarrollados respecto al proyecto original.

### Descripción funcional

Desde el punto de vista funcional, AstronomiaHub proporciona un entorno centralizado en el que investigadores, estudiantes y otros usuarios pueden subir, gestionar, explorar y publicar datasets astronómicos, facilitando su reutilización y citación académica.

El sistema permite a los usuarios crear datasets, asociarles metadatos descriptivos y científicos, subir archivos de datos y ponerlos a disposición de la comunidad. Asimismo, ofrece herramientas para consultar, filtrar y descargar la información almacenada, así como mecanismos para publicar los datasets en repositorios de ciencia abierta, como Zenodo, obteniendo identificadores persistentes (DOI).

**Gestión de usuarios y roles**

AstronomiaHub incorpora un sistema de gestión de usuarios con control de acceso basado en roles. Los usuarios pueden registrarse y autenticarse en la plataforma, gestionar su perfil y acceder a las funcionalidades según los permisos asignados. Se distinguen principalmente tres tipos de roles:

- Usuarios estándar, que pueden crear y gestionar sus propios datasets.

- Curadores ("curator"), encargados de validar y enriquecer datasets subidos por otros usuarios, garantizando su calidad y coherencia.

- Administradores ("admin"), responsables de la configuración global del sistema y de la gestión avanzada de usuarios y permisos.

Este modelo fomenta la colaboración y la curación de datos, aspectos fundamentales en plataformas de ciencia abierta.

**Gestión de datasets y archivos**

El núcleo funcional del sistema es la gestión de datasets astronómicos. Los usuarios pueden crear nuevos datasets y asociarles metadatos como título, descripción, autores, palabras clave y fechas de observación. Cada dataset puede contener múltiples archivos (denominados hubfiles), permitiendo una organización flexible de la información.

El sistema admite distintos formatos de archivo habituales en el ámbito científico, como JSON, CSV o FITS, y mantiene una estructura clara de almacenamiento organizada por usuario y dataset. Esta organización facilita tanto la gestión interna como la futura preservación de los datos.

**Exploración, visualización y descarga de datos**

AstronomiaHub ofrece funcionalidades de búsqueda y filtrado avanzado que permiten explorar los datasets disponibles en la plataforma. Los usuarios pueden consultar listados de datasets, acceder a vistas detalladas de cada uno de ellos y examinar los metadatos asociados. Desde estas vistas, es posible acceder a los archivos individuales, descargarlos y reutilizarlos en otros contextos de investigación o análisis. De este modo, la plataforma no solo actúa como repositorio, sino también como herramienta de descubrimiento de datos científicos.

**Publicación y preservación en ciencia abierta**

Uno de los aspectos clave del sistema es su integración con repositorios de ciencia abierta, en particular Zenodo. AstronomiaHub permite la publicación automática de datasets, sincronizando archivos y metadatos y obteniendo un DOI que garantiza la citabilidad académica y la preservación a largo plazo de los datos.

Para facilitar el desarrollo y las pruebas, el sistema incorpora el módulo fakenodo, que simula el comportamiento de Zenodo. Esto permite validar la funcionalidad de publicación y preservación sin necesidad de interactuar con el entorno real de Zenodo, evitando así el consumo de recursos y posibles errores en producción durante la fase de pruebas.

**Métricas y calidad**

El sistema registra métricas básicas de uso, como descargas y datasets publicados, proporcionando información útil tanto para los usuarios como para los administradores. Además, se han implementado mecanismos de testing e integración continua para garantizar la calidad y robustez del sistema a lo largo de su evolución.

### Descripción arquitectónica y técnica

**Backend**

El backend del sistema está implementado utilizando Flask como framework web principal. Flask proporciona la infraestructura necesaria para la gestión de rutas, controladores y lógica de negocio. La persistencia de datos se gestiona mediante SQLAlchemy, que actúa como ORM y abstrae el acceso a una base de datos relacional MariaDB/MySQL.

Para la gestión de cambios en el esquema de la base de datos se utiliza Alembic, lo que permite mantener un control versionado de las migraciones. El sistema también integra servicios externos, como Zenodo para la publicación de datasets y FlamaPy para el análisis de modelos científicos cuando es necesario.

**Frontend**

El frontend se basa en plantillas Jinja2, que permiten generar dinámicamente páginas HTML a partir de los datos proporcionados por el backend. La interfaz de usuario utiliza Bootstrap junto con CSS personalizado para ofrecer una experiencia moderna y responsiva. La interactividad se complementa con JavaScript para validaciones de formularios y componentes dinámicos.

**Persistencia y almacenamiento**

Los metadatos se almacenan en la base de datos relacional, mientras que los archivos subidos por los usuarios se guardan en el sistema de archivos del servidor, organizados de forma jerárquica por usuario y dataset. Esta separación permite un acceso eficiente a los datos y facilita su gestión y copia de seguridad.

**Despliegue y orquestación**

AstronomiaHub está preparado para su despliegue mediante Docker, lo que permite encapsular la aplicación y sus dependencias en contenedores reproducibles. El proyecto incluye además scripts de utilidad para tareas habituales como la inicialización de la base de datos, la actualización de contenedores y la gestión de certificados, simplificando el mantenimiento del sistema.

### Componentes principales y relaciones

El sistema se estructura en módulos funcionales bien definidos, entre los que destacan los módulos de gestión de datasets, archivos (hubfiles), autenticación, perfiles de usuario, vistas públicas, administración e integración con Zenodo. Estos módulos interactúan entre sí de forma coordinada: los usuarios crean datasets, los datasets contienen archivos, y estos pueden ser publicados en repositorios externos.

El frontend consume los endpoints del backend y presenta la información al usuario mediante vistas y componentes interactivos, mientras que los scripts y herramientas auxiliares facilitan el despliegue y la operación del sistema en distintos entornos.

La seguridad se gestiona mediante un control de acceso basado en roles, asegurando que solo los usuarios autorizados puedan realizar determinadas acciones críticas.

### Cambios desarrollados respecto a UVLHub

AstronomiaHub introduce una serie de cambios significativos respecto al proyecto original UVLHub. En primer lugar, se ha producido una adaptación del dominio, sustituyendo la gestión de modelos de variabilidad por la gestión de datasets astronómicos y sus metadatos específicos.

Además, se han realizado múltiples correcciones de errores, como la mejora en la gestión de curadores, la corrección de problemas de renderizado en datasets sin etiquetas y la estabilización del despliegue mediante Docker. Se han introducido también mejoras en la configuración y despliegue, adaptando los archivos Docker y docker-compose y creando scripts específicos para facilitar la inicialización y el mantenimiento del sistema.

El proyecto ha experimentado una reorganización y refactorización tanto del código como de la documentación, clarificando el flujo de trabajo y mejorando la gestión de tareas e issues. Asimismo, se ha ampliado notablemente la documentación, incorporando resúmenes y descripciones globales del sistema.

Por último, se ha reforzado la estrategia de testing y verificación, incorporando nuevas pruebas unitarias e integración continua para asegurar la calidad del software y la correcta evolución del sistema.

### Justificación técnica: ignorancia de ciertos códigos Flake8

En nuestro pipeline de CI se ha decidido **ignorar ciertos códigos de Flake8** al ejecutar el linting:

flake8 app rosemary core --ignore=F821,F841,F811,E122,E501,F541,E712,W504


La intención es permitir excepciones justificadas que no comprometan la robustez del código de producción, revisando periódicamente si estas reglas deben ajustarse.

#### Motivo de cada código ignorado

- **F821 – undefined name**: Se ignora en contextos donde se usan imports condicionales o referencias dinámicas que Flake8 no puede detectar correctamente.

- **F841 – local variable assigned but never used**: Algunas variables se definen solo para pruebas, debug o documentación interna y no afectan al código de producción.

- **F811 – redefinition of unused name**: Se permite redefinir funciones o variables en pruebas o scripts de ejemplo sin impacto en producción.

- **E122 – continuation line under-indented**: Ignorado en casos donde la alineación particular de listas o argumentos mejora la legibilidad del código.

- **E501 – line too long**: Se permite superar la longitud máxima en URLs, strings largos o ejemplos donde dividir líneas reduce la claridad.

- **F541 – f-string is missing placeholders**: Se ignora en f-strings usadas como plantillas o para formateo dinámico en pruebas, donde aún no hay variables.

- **E712 – comparison to True/False should be 'if cond is True'**: Se permite el uso explícito `== True` o `== False` en condiciones donde mejora la comprensión del flujo lógico.

- **W504 – line break after binary operator**: Se ignora para priorizar la consistencia visual de expresiones largas, siguiendo la guía interna de estilo del proyecto.


## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
El desarrollo de AstronomiaHub se ha llevado a cabo siguiendo un proceso iterativo e incremental, alineado con los principios de las metodologías ágiles y adaptado al contexto académico del proyecto. Desde el inicio, el objetivo principal ha sido construir una plataforma funcional, extensible y de calidad, manteniendo un equilibrio entre la entrega continua de valor, la coordinación entre equipos y la aplicación de buenas prácticas de ingeniería del software.
El proyecto parte de un fork de UVLHub, lo que ha condicionado el proceso de desarrollo desde una perspectiva evolutiva. En lugar de partir de cero, el equipo ha tenido que comprender una base de código existente, adaptarla a un nuevo dominio (astronomía) y extenderla con nuevas funcionalidades. Esto ha implicado una fase inicial de análisis técnico y funcional, en la que se revisó la arquitectura existente, los módulos principales y los flujos de trabajo del sistema original, identificando qué componentes podían reutilizarse directamente y cuáles requerían modificaciones profundas.

### Organización del trabajo y planificación
El trabajo se ha organizado mediante un tablero Kanban compartido en GitHub Projects, utilizado por ambos equipos (AstronomiaHub-1 y AstronomiaHub-2) al trabajar sobre un único monorrepositorio. Este enfoque ha facilitado la visibilidad global del estado del proyecto, permitiendo identificar rápidamente tareas pendientes, en progreso o finalizadas, así como dependencias entre work items de distintos miembros y equipos.
Las funcionalidades se han desglosado en issues claramente definidas, asociadas a work ítems, testing u otras tareas no planificadas. Cada issue incluía una descripción del objetivo, criterios de aceptación y, cuando era necesario, referencias a partes concretas del código o la documentación. Esto ha permitido repartir el trabajo de forma equilibrada y minimizar solapamientos, a la vez que facilitaba el seguimiento del progreso y la revisión posterior.
El uso de ramas ha seguido una estrategia sencilla pero efectiva. Cada cambio se desarrollaba en una rama específica creada a partir de trunk, manteniendo main como rama estable destinada a versiones verificadas. Este flujo ha permitido integrar cambios de manera progresiva, reduciendo conflictos y asegurando que el código en producción pasara siempre por el pipeline de integración continua.

### Desarrollo e implementación técnica
Durante la fase de implementación, cada miembro ha trabajado en su work item de forma relativamente autónoma, pero siempre bajo un marco común de estándares.
A nivel de control de versiones, GitHub ha sido la herramienta central. Los commits se han realizado con mensajes descriptivos, reflejando el propósito del cambio y facilitando la trazabilidad. Las pull requests han servido como mecanismo de revisión informal, permitiendo detectar errores tempranos, discutir decisiones técnicas y mantener una coherencia global en el código.

### Integración continua y aseguramiento de la calidad
Uno de los pilares del proceso de desarrollo ha sido la integración continua. Cada push a ramas relevantes activaba automáticamente los workflows de GitHub Actions, ejecutando tests, análisis estático y comprobaciones de formato. Herramientas como pytest y Bandit han permitido detectar errores funcionales y vulnerabilidades de seguridad antes de que los cambios llegaran a ramas estables.
Este enfoque ha fomentado una cultura de calidad desde el desarrollo, obligando a que los cambios cumplieran unos mínimos técnicos antes de ser integrados. Además, la resolución de advertencias y errores reportados por estas herramientas ha contribuido a mejorar la robustez general del sistema, como se refleja en la corrección de vulnerabilidades medias relacionadas con timeouts y llamadas HTTP.

### Despliegue continuo y puesta en producción
El proceso de despliegue se ha automatizado mediante pipelines de CD, que permiten llevar los cambios desde el repositorio hasta los entornos desplegados en Render de forma controlada.
Cada despliegue implicaba la construcción de nuevas imágenes y la verificación de que la aplicación arrancaba correctamente. Este proceso ha reducido significativamente los errores derivados de configuraciones inconsistentes y ha facilitado la evolución continua del sistema.

### Ejercicio de propuesta de cambio
#### Ejercicio para AstronomíaHub 1:
##### Aviso visual para datasets no publicados

###### Propuesta de cambio
Se propone añadir un aviso visual en la vista de detalle de un dataset que indique claramente cuando este todavía no ha sido publicado y, por tanto, no dispone de DOI. El objetivo es mejorar la usabilidad de AstronomiaHub informando al usuario del estado de publicación del dataset de forma clara y directa.

###### Descripción del cambio
Actualmente, cuando un dataset no ha sido publicado, la vista no muestra ninguna información explícita sobre este estado. El cambio consiste en mostrar un mensaje de advertencia en la página de visualización del dataset indicando que el dataset aún no ha sido publicado y que debe publicarse para obtener un DOI.

###### Archivos afectados
- `templates/dataset/view_dataset.html`

###### Proceso de trabajo seguido
1. Creación de una **issue** en el repositorio describiendo el cambio y los criterios de aceptación.
2. Asignación de la issue a varios miembros del equipo.
3. Creación de una **rama específica** para el cambio a partir de `trunk`.
4. Implementación del aviso visual en el template correspondiente.
5. Ejecución de la aplicación en local para verificar el correcto funcionamiento.
6. Realización de **commit** con un mensaje descriptivo del cambio.
7. **Push** de la rama al repositorio remoto.
8. **Merge a trunk**
8. Verificación automática del pipeline de **CI/CD**.
9. **Merge a main** una vez comprobado que el pipeline es correcto.
10. Verificación automática del pipeline de **CI/CD**.

#### Ejercicio para AstronomíaHub 2:
##### Visualización del rol del usuario tras iniciar sesión

###### Propuesta de cambio
Se propone mostrar en la página principal de AstronomiaHub un mensaje informativo que indique el correo electrónico del usuario autenticado y su rol dentro del sistema, con el fin de mejorar la claridad sobre el estado de sesión y los permisos del usuario.

###### Descripción del cambio
Actualmente, tras iniciar sesión, el usuario no dispone de información visible que indique con qué rol ha accedido a la plataforma. El cambio consiste en añadir un pequeño bloque informativo en la página principal que muestre el correo del usuario y su rol (por ejemplo, usuario, invitado o curador).

###### Archivos afectados
- `public/templates/index.html`

###### Proceso de trabajo seguido
1. Creación de una **issue** en el repositorio describiendo el cambio y los criterios de aceptación.
2. Asignación de la issue a varios miembros del equipo.
3. Creación de una **rama específica** para el cambio a partir de `trunk`.
4. Implementación del aviso visual en el template correspondiente.
5. Ejecución de la aplicación en local para verificar el correcto funcionamiento.
6. Realización de **commit** con un mensaje descriptivo del cambio.
7. **Push** de la rama al repositorio remoto.
8. **Merge a trunk**
8. Verificación automática del pipeline de **CI/CD**.
9. **Merge a main** una vez comprobado que el pipeline es correcto.
10. Verificación automática del pipeline de **CI/CD**.

### Conclusiones
En el desarrollo de AstronomiaHub hemos trabajado de manera colaborativa, aprendiendo a coordinarnos como equipo y a repartir las tareas de forma eficaz. Durante el proyecto hemos creado una plataforma funcional para gestionar y compartir datasets astronómicos, mientras mejorábamos nuestra comunicación, planificación y resolución de problemas. Esta experiencia nos ha permitido aplicar lo aprendido en clase, consolidar nuestras habilidades prácticas y reflexionar sobre cómo seguir mejorando y evolucionando el sistema en el futuro.