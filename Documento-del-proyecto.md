El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en otro sitio accesible y que tenga posibilidad de verse el último momento de edicación. Puede usar el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. En todo caso, debe ser un documento elaborado en formato [wiki]. 

Será un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Tenga en cuenta los siguientes aspectos: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve | H (X)/M(Y)/L(Z) |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto
  * Dificultad: señalar el grado de dificultad en cada caso. Además, en los totales, poner cuántos se han hecho de cada grado de dificultad entre paréntesis. 

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## Trabajo realizado por cada miembro
En esta sección se detalla de manera individualizada la contribución de cada integrante del equipo al desarrollo del proyecto AstronomiaHub.
### María del Pino Pérez Domínguez

### Óscar Menéndez Márquez

### Iván Fernández Limárquez

### Lucía Ponce García de Sola

### David Valencia Toscano

### Eloy Sancho Cebrero

### Cynthia Castaño Juan

### Julio García Barrena

### Iana Miranda Caramé

### Macarena Pereira Campos

### Laura Pérez Franco

### Alejandro Soult Toscano


# Resumen Ejecutivo

## UVLHub: Plataforma de Gestión y Compartición de Datasets Científicos

**Contexto y Motivación**

El presente proyecto aborda el desarrollo de **UVLHub**, una plataforma web especializada en la gestión, publicación y compartición de datasets científicos. La aplicación surge de la necesidad de proporcionar a la comunidad científica, particularmente en campos como la astronomía y ciencias espaciales, una infraestructura centralizada para almacenar, versionar y distribuir conjuntos de datos de investigación, garantizando su preservación a largo plazo mediante integración con repositorios institucionales reconocidos internacionalmente como Zenodo.

La astronomía moderna genera volúmenes masivos de datos procedentes de telescopios terrestres y espaciales, observatorios automatizados, misiones espaciales y simulaciones computacionales. Estos datasets astronómicos incluyen observaciones fotométricas, espectroscópicas, catálogos estelares, mediciones de exoplanetas, datos de radioastronomía y cartografías del cielo profundo. La naturaleza colaborativa e internacional de la investigación astronómica, junto con proyectos de gran envergadura como surveys del cielo y redes de telescopios sincronizados, hace imprescindible contar con plataformas robustas que faciliten el intercambio, la citabilidad y la reutilización de estos valiosos recursos observacionales.

En el panorama actual de la ciencia abierta, la reproducibilidad, trazabilidad y el acceso abierto a datos de investigación se han convertido en pilares fundamentales para el avance científico. La dispersión de datasets en múltiples plataformas heterogéneas, la ausencia de estándares de metadatos unificados y la falta de identificadores persistentes que garanticen la citabilidad académica dificultan significativamente la colaboración científica y la verificación de resultados. UVLHub responde directamente a estas problemáticas combinando las mejores prácticas internacionales de gestión de datos FAIR (Findable, Accessible, Interoperable, Reusable) con un enfoque especializado en la estructuración sistemática de datasets científicos complejos mediante metadatos enriquecidos y validación rigurosa.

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


## Descripción del sistema (1.500 palabras aproximadamente)

Astronomiahub es una plataforma web colaborativa orientada a la gestión, almacenamiento, consulta y publicación de datos astronómicos y modelos científicos. El sistema nace como un fork del proyecto UVLHub, adaptando y extendiendo su arquitectura para responder a las necesidades específicas de la comunidad astronómica, con especial énfasis en la interoperabilidad, la ciencia abierta y la facilidad de despliegue y mantenimiento.

A continuación, se describe el sistema desde un punto de vista funcional y arquitectónico, detallando sus componentes, su relación con otros subsistemas y los cambios desarrollados respecto al proyecto original.

**Descripción funcional**

1. **Objetivo general**
El objetivo principal de Astronomiahub es proporcionar un entorno centralizado donde los usuarios puedan:

Subir, almacenar y compartir datasets astronómicos y modelos científicos.
Consultar, filtrar y descargar datos de interés.
Publicar datasets en repositorios de ciencia abierta (como Zenodo) para obtener DOI y facilitar la citación.
Gestionar usuarios, permisos y roles para fomentar la colaboración y la curación de datos.

2. **Flujos funcionales principales**
2.1. Gestión de usuarios
El sistema permite el registro y autenticación de usuarios, así como la gestión de perfiles y roles. Los usuarios pueden ser administradores, curadores o usuarios estándar, cada uno con diferentes permisos sobre la plataforma. Los administradores gestionan la configuración global y los curadores validan y enriquecen los datasets subidos por otros usuarios.

2.2. Subida y gestión de datasets
Los usuarios pueden crear nuevos datasets, asociarles metadatos (título, autores, descripción, palabras clave, fecha de observación, etc.) y subir archivos en distintos formatos (JSON, CSV, FITS, etc.). Cada dataset puede contener múltiples archivos y observaciones astronómicas, permitiendo una organización flexible y detallada de la información.

2.3. Visualización y exploración de datos
La plataforma ofrece herramientas de búsqueda y filtrado avanzadas para explorar los datasets disponibles. Los usuarios pueden visualizar detalles de cada dataset, acceder a los archivos individuales (hubfiles), consultar los metadatos asociados y descargar los datos en distintos formatos.

2.4. Publicación y preservación
Astronomiahub integra mecanismos para la publicación automática de datasets en Zenodo, permitiendo la obtención de un DOI y la sincronización de metadatos y archivos con repositorios de ciencia abierta. Esto facilita la preservación a largo plazo y la citación académica de los datos.

2.5. Métricas y seguimiento
El sistema registra estadísticas de uso, como número de descargas, visualizaciones y datasets publicados, proporcionando métricas útiles tanto para los usuarios como para los administradores y curadores.

2.6. Testing y calidad
Se han implementado pruebas unitarias y de integración para garantizar la calidad y robustez del sistema, así como flujos de integración continua para facilitar el desarrollo colaborativo.

**Descripción arquitectónica y técnica**
1. **Arquitectura general**
Astronomiahub sigue una arquitectura modular basada en el framework Flask (Python), que facilita la separación de responsabilidades y la escalabilidad del sistema. La estructura de carpetas refleja esta modularidad, agrupando los distintos dominios funcionales en módulos independientes.

1.1. Backend
Framework principal: Flask, que proporciona la base para la gestión de rutas, controladores y lógica de negocio.
ORM: SQLAlchemy, utilizado para la gestión de la persistencia de datos y la abstracción de la base de datos relacional (MariaDB/MySQL).
Migraciones: Alembic, para la gestión de cambios en el esquema de la base de datos.
Servicios externos: Integración con Zenodo para la publicación de datasets y obtención de DOI; integración con FlamaPy para el análisis de modelos científicos.

1.2. Frontend
Plantillas: Jinja2, que permite la generación dinámica de páginas HTML a partir de los datos proporcionados por el backend.
Estilos: Bootstrap y CSS personalizado para una interfaz moderna y responsiva.
Interactividad: JavaScript para la gestión de formularios, validaciones y componentes interactivos.

1.3. Persistencia y almacenamiento
Base de datos: MariaDB/MySQL, gestionada mediante SQLAlchemy y Alembic.
Almacenamiento de archivos: Los archivos subidos por los usuarios se almacenan en el sistema de archivos del servidor, organizados por usuario y dataset.

1.4. Despliegue y orquestación
Contenedores: Docker, utilizado para encapsular la aplicación y sus dependencias, facilitando el despliegue en distintos entornos.
Orquestación: Docker Compose, con archivos específicos para desarrollo, producción y despliegue con SSL.
Scripts de utilidades: Scripts bash para la inicialización de la base de datos, actualización de contenedores, renovación de certificados SSL, etc.

2. **Componentes principales y su relación**

2.1. Módulos funcionales
app/modules/dataset: Gestión de datasets, incluyendo creación, edición, visualización y publicación.
app/modules/hubfile: Gestión de archivos individuales asociados a datasets.
app/modules/auth: Gestión de usuarios, autenticación y roles.
app/modules/zenodo: Integración con el servicio Zenodo para la publicación de datasets.
app/modules/profile: Gestión de perfiles de usuario y preferencias.
app/modules/public: Vistas públicas y exploración de datasets.
app/modules/admin: Funcionalidades administrativas y de gestión global.

2.2. Relación entre componentes
Los usuarios pueden crear y gestionar datasets, que a su vez contienen hubfiles y observaciones.
Los datasets pueden ser publicados en Zenodo para obtener un DOI.
El frontend consume los endpoints del backend y renderiza la información mediante plantillas y componentes interactivos.
Los scripts y utilidades facilitan la gestión y el despliegue del sistema en distintos entornos.

2.3. Seguridad y control de acceso
El sistema implementa control de acceso basado en roles, asegurando que solo los usuarios autorizados puedan realizar determinadas acciones (por ejemplo, solo los curadores pueden validar datasets, solo los administradores pueden modificar la configuración global).

2.4. Testing y calidad
Se han implementado pruebas unitarias y de integración utilizando Pytest y Selenium.
Se han definido workflows de integración continua para la ejecución automática de tests y la verificación de la calidad del código.

**Cambios desarrollados respecto al proyecto original (UVLHub)**

A continuación se enumeran explícitamente los cambios desarrollados en Astronomiahub respecto al proyecto original UVLHub, basados en el análisis de issues, pull requests y commits:

1. **Corrección de errores (bugfixes)**

Solución de errores en el formulario de edición de curadores de datasets, permitiendo una gestión más robusta de los permisos y roles.
Corrección de errores de renderizado en la visualización de datasets sin etiquetas (tags), mejorando la experiencia de usuario y evitando fallos en la interfaz.
Arreglos en la configuración de Docker y docker-compose para permitir el despliegue en producción, incluyendo soporte para SSL y compatibilidad con distintos entornos.
Mejoras en la robustez del despliegue Docker, facilitando la actualización y el mantenimiento del sistema.

2. **Mejoras de configuración y despliegue**

Adaptación y corrección de los archivos Docker y docker-compose para facilitar el despliegue en entornos de desarrollo, producción y con SSL.
Creación de scripts específicos para la inicialización de la base de datos, la actualización de contenedores y la gestión de certificados SSL.
Documentación detallada de los pasos de despliegue y configuración, facilitando la replicabilidad y el mantenimiento del sistema.

3. **Refactorizaciones y organización**

Reestructuración de la documentación y las tareas para clarificar el flujo de trabajo y la colaboración entre desarrolladores.
Mejor organización de las tareas y asignación de prioridades y dificultades, facilitando la gestión del proyecto y la planificación de nuevas funcionalidades.

4. **Ampliación de la documentación**

Inclusión de resúmenes ejecutivos y visión global del proceso de desarrollo, facilitando la comprensión del sistema por parte de nuevos colaboradores y usuarios.
Documentación de los cambios realizados, las decisiones de diseño y los flujos de trabajo implementados.

5. **Testing y verificación**

Implementación de nuevas pruebas unitarias y de integración para verificar el correcto funcionamiento de las nuevas funcionalidades y correcciones.
Issues dedicadas a la verificación y pruebas de nuevas funcionalidades, como la creación y edición de datasets.

4.6. **Mejoras menores y planificación**

Ajustes en la gestión de etiquetas y prioridades en las issues, facilitando la organización y el seguimiento de las tareas.
Planificación de tareas no previstas inicialmente para responder a necesidades emergentes durante el desarrollo.
 

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega