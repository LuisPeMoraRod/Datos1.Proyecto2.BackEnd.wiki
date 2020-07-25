CookTime es una aplicación tipo red social para chefs, cocineros aficionados y empresas cuya implementación se hará mediante la arquitectura cliente-servidor utilizando un REST API. El problema planteado consiste en crear una aplicación para unir la comunidad de chefs, que sirva como una red social para cocineros alrededor del mundo, con el fin de compartir recetas y tips gastronómicos. El problema se divide en dos partes: _Backend_, el cual será abarcado en esta sección y el _Frontend_ cuya descripción podrá ser accesada mediante el siguiente enlace: https://github.com/JuanIgnacioNavarro/P2D1Front.git.


El _Backend_ consiste en una aplicación escrita en Java que escucha conexiones entrantes por REST API la cual tendrá las siguientes funciones:

1. **Manejo de usuarios:** El servidor permite que la aplicación cliente autentique y registre usuarios mediante la solicitud del nombre, edad, contraseña y un correo electrónico con el cual se identificará a los usuarios ya que estos deben ser únicos. Una vez registrados, cada usuario podrá tener acceso a un perfil en el cual se podrá observar la foto de perfil, cantidad de seguidores y usuarios seguidos, así como una sección denominada "My Menu" en la cual podrán guardar sus recetas favoritas o aparecerán aquellas que son elaboración propia. Los usuarios serán guardados en un archivo JSON, el cual será cargado en un árbol binario de búsqueda (BST) cada vez que se inicie el servidor y las contraseñas serán protegidas mediante la encriptación _hash MD5_. Además, los usuario podrán tener la posibilidad de destacar en la aplicación al enviar una solicitud a los administradores para ser reconocidos como chefs; esto último, será asignado de forma manual por cada uno de los administradores mediante una interfaz de usuario sencilla cuyo código podrá encontrarse en el siguiente enlace: https://github.com/moniwm/AdministratorGUI.git.

**2. Gestión de _"My Menu"_:** es un board donde cada usuario puede compartir y publicar recetas propias o ajenas. Esto va
a ser una especie de muro que va a tener cada usuario y va a ser público para todos los usuarios al acceder al perfil. Este muro va a poder ordenarse según la fecha, puntuación y dificultad utilizando diferentes algoritmos de ordenamiento que serán explicados en la sección de 

**3. Creación de una empresa:**

**4. **Consultas: **