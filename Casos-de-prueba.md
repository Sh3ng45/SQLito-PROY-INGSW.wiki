Los endpoints seleccionados para los casos de prueba fueron:

http://localhost:3000/upload, el cual corresponde al endpoint de carga de archivos DICOM.

http://localhost:3000/login, encargado del inicio de sesión de usuarios.

CARGA DE ARCHIVOS DICOM
![Imagen de WhatsApp 2024-10-07 a las 22 08 50_163635cb](https://github.com/user-attachments/assets/dfd9e610-a9f3-43b9-bb7b-ba88d5bdc3cf)

Para el endpoint de carga de archivos, nuestro caso de prueba consistió en cargar un archivo que fuera válido, es decir, un archivo .dcm en el formato correcto. Como prueba de frontera, utilizamos un archivo también con extensión .dcm, pero con un formato incorrecto, por lo que no debería haberse cargado exitosamente.




LOGEO DE USUARIOS
![logeo](https://github.com/user-attachments/assets/0e666171-0d3d-4b9b-8585-fef21eaf2eaa)


Para el endpoint de inicio de sesión, los casos de prueba incluyeron un usuario válido, donde esperábamos como respuesta un código 200 OK. El segundo caso de prueba fue un intento de inicio de sesión con un usuario no válido, por lo que la respuesta esperada era un 401 Unauthorized (usuario no autorizado).