Durante la semana del 21 de octubre se agendó una reunión con el cliente para evaluar el estado y desarrollo del Software, del cual obtuvimos un feedbacK positivo, en el cual señaló unos pequeños cambios y ajustes a la hora de mostrar información en la cabecera DICOM y en el trabajo de esta, a continuación se encontrarán los concers identificados por el cliente:
* Transparencia Cabecera
* Cambiar Información
* Mostrar Cabecera solo imágenes sagitales
***
Estos concers, no son un impacto negativo en el avance y desarrollo del software, más bien son elementos que sirven para pulir y mejorar el producto.
* Transparencia Cabecera: Debemos quitar el fondo oscuro que presentaba la cabecera y dejar un fondo transparente, con el fin de poder visualizar mejor y en su totalidad la imagen, ya que anteriormente generaba molestias al visualizar la imagen DICOM
* Cambiar Información: Deberemos seleccionar la información recomendada por nuestro cliente, para que el radiólogo pueda visualizar información importante
* Mostrar Cabecera solo imágenes sagitales: Debemos habilitar la cabecera solo para imágenes Sagitales, ya que la vista Axial y Coronal no presentan información que mostrar
***
Nuestro Software si aborda los cambios recomendados por el cliente, debido a que solo son pequeños ajustes del avance ya entregado. Con esto estaríamos cambiando simplemente valores que ya están programados.
***
### TradeOffs y potenciales Riesgos
* Transparencia Cabecera: Visibilidad de la imagen v/s legibilidad de la cabecera, el posible riesgo sería la legibilidad comprometida, debido a que la visibilidad de las letras puede bajar
* Cambiar Información: Simplicidad de la cabecera v/s completitud de la información, el posible riesgo puede ser la falta de información crítica, ya que estamos eliminando datos a mostrar
* Mostrar Cabecera solo imágenes sagitales: Consistencia de la interfaz v/s relevancia de la información, un posible riesgo puede ser la confusión del usuario