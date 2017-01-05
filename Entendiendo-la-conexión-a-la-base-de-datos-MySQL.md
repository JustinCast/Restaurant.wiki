La cadena de conexión con la base de datos tiene la siguiente estructura:<br>
`"jdbc:mysql://localhost/<db>?autoReconnect=true&useSSL=false", "<user>", "<password>"`

**Descripción**
- **jdbc:mysql**: Es el protocolo empleado por la librería JAR agregada al proyecto.
- **localhost**: Servidor. Se utiliza localhost cuando el servidor es la computadora actual, de lo contrario se puede introducir una dirección IP o el nombre del servidor.
- **\<db\>**: Nombre de la base de datos en el servidor que se desea obtener.
- **autoReconnect=true**: Valor booleano que determina si se reconectará en caso de que se pierda la conexión con el servidor.
- **userSSL=false**: Valor booleano que determina si se usará seguridad de certificados SSL en la conexión con la base de datos.
- **\<user\>**: Nombre de usuario para autenticarse en el servidor, por defecto es "root".
- **\<password\>**: Contraseña para la autenticación en el servidor.
<br><br>
**Importante:** Generalmente es necesario especificar el puerto de la conexión (en algunas ocasiones no), por defecto MySQL configura el **3306**, de lo contrario, debe consultarlo en la configuración del servidor.
<br><br><br>Miguel Rivas Méndez