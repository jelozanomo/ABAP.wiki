Al introducirse en la prorgamacion de pantallas o se debe tener un claro el concepto asimilado de panatalas o SCREENS, 
para ello basta con indicar que:

**Una SCREEN son objetos que se pueden definir libremente y que se usan para mostrar o ingresar información a través de campos de entrada y salida**

se asimilan como a forma de dialogo entre un usuario y programa ABAP.
Las pantallas nos permiten ingresar y mostrar datos, se pueden usar pantallas en combinación de programas ABAP, Para usar la consistencia de los datos trabajados ya con la se11 o el mismo Diccionario de datos.

considere la siguiente ilustración una pantalla de selección  y una pantalla de salida, cuando se inicial el programa, sistema carga el programa y genera un espacio de memoria para los datos, luego se muestra la pantalla inicial, la cual el **usuario** identifica los datos a usar y ejecuta por medio de un botón la selección, este solicita los datos a la base de datos y los almacena en la estructura creada en la definición en sector del TOP, la lógica del flujo llama la segunda pantalla y activa todos los módulos siguientes identificados antes de la salida, los datos de la estructura de la estructura de destino se mueven a los campos con nombres idénticos en la dynpro creada  lo cual se conoce como procesos después de la salida.

**ATRIBUTOS DE ELEMENTOS DE PANTALLA**
Los elementos de pantalla están dotados de unos atributos, dependiendo el tipo de elemento creado en la dynpro este se le podrán modificar sus atributos de los cuales son de modificación estática o dinámica. 

los elementos de texto, campos de I/O, iconos de estado, checkboxes, radiobutton, cuadros de grupos y los botones tiene atributos generales, de diccionario, de programa y de visualización. 

los elementos como los tabstrip, tablecontrol, subscreen tienen atributos generales y otros especiales.

**LAS PANTALLAS TIENEN ATRIBUTOS**

Cuando creas la pantalla de cualquiera de las 2 formas se deben especificar ciertos atributos según la necesidad que se tenga, dentro de los atributos de una pantalla se encuentran los siguientes: 

* Atributos de administración (programa, numero de screen, breve descripción, grupo de screen, status, lenguaje).
* Atributos de type de screen.
* Size  (Static y Dynamic).
* Secuencia (siguiente pantalla).
* Settings (cursor position, hold data).


Una pantalla consta de una imagen de pantalla que contiene elementos que asu vez tiene atributos, de igual manera con tiene una lógica de flujo.

La _Lógica de flujo_ es un programa que contiene de forma modula rizada de como se ejecutara esa pantalla. 
las pantallas tiene en si varios componentes los atributos de pantalla, los elementos de pantalla -sus atributos y la lógica de flujo. 


 