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
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega