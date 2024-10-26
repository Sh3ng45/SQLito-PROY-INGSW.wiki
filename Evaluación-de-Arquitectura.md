# Hito: Análisis de Concerns en el Visualizador DICOM

Para abordar los principales concerns de nuestro cliente, se identifican los siguientes puntos clave:

1. **Compatibilidad con el Nombre de Archivo en DICOM**
2. **Visualización y Transparencia de la Cabecera DICOM**
3. **Capacidad de Comparación de Sets de Imágenes en Paneles Independientes**

Estos concerns impactan directamente en atributos de calidad como **usabilidad**, **flexibilidad**, **rendimiento**, y **claridad**. A continuación, se explica cada concern, su impacto en las decisiones arquitectónicas, el análisis del diseño y los trade-offs necesarios.

---

### 1. Compatibilidad con el Nombre de Archivo en DICOM
   - **Explicación y Decisiones de Arquitectura**: El cliente se preocupa porque los archivos DICOM no se cargan si no siguen un formato específico de nombre, lo que limita la experiencia del usuario y requiere un ajuste manual del nombre para su visualización. Para abordar esta preocupación, la arquitectura debe incluir un módulo flexible de validación de nombres o un preprocesador que permita adaptar los nombres automáticamente, asegurando una carga sin interrupciones y sin dependencias de formato.
   - **Impacto en la Arquitectura**: Este concern afecta la **capa de procesamiento de archivos** en la arquitectura, ya que requiere una validación más flexible en el módulo de carga. Esto implica agregar una capa intermedia o un proceso de preprocesamiento que gestione la validación de nombres y garantice la compatibilidad de los archivos.
   - **Análisis del Diseño Actual**: Actualmente, el diseño depende de un formato específico para los nombres de archivo, lo cual podría resolverse añadiendo un módulo de validación que informe al usuario si el nombre no es compatible o, alternativamente, que realice el ajuste automático.
   - **Trade-offs y Riesgos**: Flexibilizar la validación de nombres de archivo añade complejidad y puede impactar ligeramente el rendimiento. Existe el riesgo de que se carguen archivos incorrectos si el sistema no aplica adecuadamente las validaciones necesarias.

### 2. Visualización y Transparencia de la Cabecera DICOM
   - **Explicación y Decisiones de Arquitectura**: El cliente solicita que la cabecera de las imágenes DICOM sea más informativa y transparente, incluyendo datos útiles como el médico y el hospital, pero sin obstruir la visualización de la imagen subyacente. Este concern impacta atributos de calidad como **usabilidad** y **claridad** en la interfaz. Para cumplir con este requerimiento, la arquitectura debe permitir opciones de transparencia y ajuste en la visibilidad de la cabecera, con un diseño de interfaz que muestre la información de forma clara y controlada.
   - **Impacto en la Arquitectura**: Este concern afecta la **capa de interfaz de usuario (UI)**, ya que se requiere que la cabecera sea una superposición controlable que no interfiera con la imagen principal. La arquitectura debe permitir que la capa de visualización sea adaptable, ofreciendo opciones de transparencia y personalización de la información de la cabecera.
   - **Análisis del Diseño Actual**: Si la cabecera actualmente es opaca o limitada en información, el diseño debería actualizarse para incluir un renderizado transparente y una superposición ajustable de metadatos. Esto podría requerir la integración de una capa de interfaz que permita control de transparencia.
   - **Trade-offs y Riesgos**: Mejorar la visibilidad y personalización de la cabecera puede añadir complejidad al sistema y ralentizar el rendimiento si no se optimiza correctamente. Además, la inclusión de más datos podría ocupar espacio en pantalla si no se maneja adecuadamente.

### 3. Capacidad de Comparación de Sets de Imágenes en Paneles Independientes
   - **Explicación y Decisiones de Arquitectura**: El cliente está preocupado por la capacidad limitada de comparación de imágenes y solicita la posibilidad de cargar sets de imágenes en paneles independientes, para así comparar vistas como sagital y axial. Este concern impacta la **flexibilidad** y **eficiencia** del sistema, permitiendo a los usuarios adaptar la interfaz a sus necesidades de análisis comparativo.
   - **Impacto en la Arquitectura**: Este concern afecta la **capa de presentación y gestión de paneles** en la arquitectura. Para lograr una comparación eficiente, cada panel debe poder gestionar de forma independiente su set de imágenes, lo que implica un manejo autónomo de memoria y un enfoque basado en eventos para actualizar cada panel según sea necesario.
   - **Análisis del Diseño Actual**: Si el diseño actual permite solo una visualización limitada, se requerirán mejoras que permitan múltiples paneles, cada uno cargando su set de imágenes. Esto implica decisiones arquitectónicas para gestionar de forma independiente cada set y optimizar el uso de memoria.
   - **Trade-offs y Riesgos**: Incluir paneles adicionales podría afectar el rendimiento, especialmente si la cantidad de sets es alta. Además, podría elevar los requisitos de hardware para soportar múltiples imágenes sin ralentizaciones.

---

Este análisis detalla cómo los concerns del cliente impactan diferentes partes de la arquitectura, las decisiones necesarias para abordar cada preocupación y los riesgos asociados con estos cambios.
