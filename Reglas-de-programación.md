# 1. Controladores
Las rutas deben estar asociadas a los métodos de los controladores.
Cada método de un controlador debe hacer una función independiente de las demás.
No repetir el código entre métodos, usar redirecciones en caso de que se deba hacer algo que ya está hecho.
utilizar nombres adecuados para cada método respecto a la función que tienen
# 2. Vistas
Siempre utilizar el layout
Deben ser blade.php
Utilizar el view data para acceder a atributos e informacion necesaria
Acceder a los atributos por medio de getters
No tener texto, pasar todo a lang .-.
# 3. Modelos
Deben ser el singular de la tabla en la base de datos. Ej modelo Comment tabla comments
Utilizar comentario al inicio para describir los atributos que tiene el modelo
Hacer los sets y gets correspondientes a los atributos
Funciones para los atributos no primitivos que describan que relacion es. Ej hasMany(Article::class)
Toda relacion implica un atributo no primitivo
Apoyarse de las migraciones para crear las tablas y los modelos, si es necesario añadirle una columna hay que modificar el schema.
Las migraciones deben ser revertibles, en caso de añadir algo hay que hacer lo contrario en el método down() del schema.
# 4. Rutas
Utilizar mismo formato para las rutas
Siempre llamar a un controlador y nunca una vista directamente, por mas pocas funcionalidades que tenga el método del controlador.
La ruta, el nombre del metodo del controlador, y el nombre de la ruta deben ser coherentes y estar asociados.