# Hito: Análisis de Concerns en el Visualizador DICOM

## Identificación de 3 Concerns Importantes del Cliente

Para abordar los principales concerns de nuestro cliente en el contexto de un visualizador DICOM, se identifican los siguientes puntos clave:

1. **Compatibilidad con el Nombre de Archivo en DICOM**
2. **Visualización y Transparencia de la Cabecera DICOM**
3. **Capacidad de Comparación de Sets de Imágenes en Paneles Independientes**

Estos concerns impactan directamente en atributos de calidad como **usabilidad**, **flexibilidad**, **rendimiento**, y **seguridad**. A continuación, se explica cada concern, su impacto en las decisiones arquitectónicas, el análisis del diseño y los trade-offs necesarios.

---

### 1. Compatibilidad con el Nombre de Archivo en DICOM
   - **Explicación y Decisiones de Arquitectura**: El cliente se preocupa porque los archivos DICOM no se cargan si no siguen un formato específico de nombre, limitando la experiencia de usuario. Para abordar esta preocupación, la arquitectura debe incluir un módulo flexible de validación de nombres o un preprocesador que permita adaptar los nombres automáticamente, asegurando una carga sin interrupciones.
   - **Análisis del Diseño Actual**: Actualmente, el diseño es estricto respecto a los nombres, lo cual podría resolverse con un módulo de validación que informe al usuario o que ajuste el nombre automáticamente.
   - **Trade-offs y Riesgos**: Flexibilizar el formato del nombre de archivo puede añadir complejidad y carga de procesamiento. Existe el riesgo de que archivos incorrectos se carguen si el sistema no valida adecuadamente los archivos permitidos.

### 2. Visualización y Transparencia de la Cabecera DICOM
   - **Explicación y Decisiones de Arquitectura**: El cliente solicita una cabecera más informativa y transparente, que incluya datos útiles como el médico y hospital, sin obstruir la visualización de la imagen. Este concern impacta atributos de calidad como **usabilidad** y **claridad** en la interfaz. Para cumplir con este requerimiento, la arquitectura debe permitir opciones de transparencia y ajuste en la visibilidad de la cabecera.
   - **Análisis del Diseño Actual**: Si la cabecera actualmente es opaca o con poca información, el diseño debería actualizarse para incluir un renderizado transparente y una superposición ajustable de metadatos. Esto podría requerir la integración de una capa de interfaz que permita control de transparencia.
   - **Trade-offs y Riesgos**: Aumentar la visibilidad y personalización de la cabecera puede añadir complejidad al sistema y ralentizar el rendimiento si no se optimiza correctamente. Además, la inclusión de más datos podría ocupar espacio en pantalla si no se maneja adecuadamente.

### 3. Capacidad de Comparación de Sets de Imágenes en Paneles Independientes
   - **Explicación y Decisiones de Arquitectura**: El cliente está preocupado por la capacidad limitada de comparación de imágenes y solicita la posibilidad de cargar sets de imágenes en paneles independientes para comparar vistas como sagital y axial. Este concern impacta la **flexibilidad** y **eficiencia** del sistema, ya que permite a los usuarios adaptar la interfaz a sus necesidades de análisis comparativo.
   - **Análisis del Diseño Actual**: Si el diseño actual permite solo una visualización limitada, se requerirán mejoras que permitan múltiples paneles, cada uno cargando su set de imágenes. Esto implica decisiones arquitectónicas para gestionar de forma independiente cada set y optimizar el uso de memoria.
   - **Trade-offs y Riesgos**: Incluir paneles adicionales podría afectar el rendimiento, especialmente si la cantidad de sets es alta. Además, podría elevar los requisitos de hardware para soportar múltiples imágenes sin ralentizaciones.

---

## Conclusión

Cada uno de estos concerns y sus respectivas soluciones implica un balance entre usabilidad, rendimiento y complejidad arquitectónica, como destaca ATAM. Los trade-offs necesarios para mejorar la experiencia del usuario en términos de flexibilidad y facilidad de uso deben sopesarse con los riesgos potenciales en rendimiento y seguridad, asegurando una experiencia óptima en el visualizador DICOM sin comprometer la estabilidad del sistema.
