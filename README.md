Actividad UD05.1 - Regex, XML y XSD
Qué he hecho

En esta práctica he creado un archivo XML con información de usuarios y un archivo XSD para validar que los datos cumplan ciertas reglas de formato. Esto me ha permitido comprobar cómo se estructuran correctamente los datos y cómo aplicar restricciones mediante expresiones regulares.

Archivos del repositorio

usuarios.xml

usuarios.xsd

README.md

Estructura del XML

El XML tiene un elemento raíz llamado usuarios, que contiene varios elementos usuario.

Cada usuario incluye los siguientes campos:

nombreCompleto

email

telefono

codigoPostal

nombreUsuario

contrasena

Además, cada usuario tiene un atributo id para identificarlo de manera única.

Restricciones que he usado
Email

Se ha definido un patrón para validar que los correos tengan un formato estándar:

Texto antes del @

Una arroba @

Dominio

Extensión

Patrón:

[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
Teléfono

El teléfono debe tener 9 cifras y comenzar por 6, 7, 8 o 9, siguiendo el formato español.

Patrón:

[6789][0-9]{8}
Código Postal

El código postal tiene 5 cifras, y los dos primeros números deben estar entre 01 y 52, correspondientes a las provincias de España.

Patrón:

(0[1-9]|[1-4][0-9]|5[0-2])[0-9]{3}
Nombre de usuario

El nombre de usuario debe:

Empezar con una letra minúscula

Solo contener letras minúsculas, números, puntos o guiones bajos

Tener entre 4 y 20 caracteres

Patrón:

[a-z][a-z0-9._]{3,19}
Contraseña

La contraseña debe cumplir los siguientes requisitos:

Mínimo 8 caracteres

Al menos una letra mayúscula

Al menos una letra minúscula

Al menos un número

Al menos un carácter especial

En el XSD se valida mediante varios patrones combinados.

Validación

El XML se relaciona con el XSD mediante la siguiente línea:

xsi:noNamespaceSchemaLocation="usuarios.xsd"

Esto permite comprobar la validez del XML en VS Code usando una extensión de XML/XSD.