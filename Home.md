Paso 1: Instalar Docker

Primero, actualiza tu lista de paquetes.

Luego, instala algunos paquetes necesarios para usar HTTPS con apt.

Después, agrega la clave GPG de Docker para verificar las descargas.

Añade el repositorio de Docker a las fuentes APT.

Actualiza la lista de paquetes nuevamente para reconocer la adición.

Verifica que estás a punto de instalar desde el repositorio de Docker.

Finalmente, instala Docker.

Comprueba que Docker esté funcionando.

Paso 2: Ejecutar Docker sin Sudo (opcional)

Por defecto, solo el usuario root o usuarios en el grupo Docker pueden ejecutar el comando Docker.

Si quieres evitar escribir "sudo" cada vez, agrega tu usuario al grupo Docker.

Para aplicar los cambios, cierra sesión y vuelve a iniciarla, o escribe "su - ${USER}".

Confirma que tu usuario ahora está en el grupo Docker escribiendo "groups".

Si necesitas agregar otro usuario al grupo Docker, usa "sudo usermod -aG docker username".

¡Listo! Ahora puedes ejecutar comandos Docker sin necesidad de usar "sudo".