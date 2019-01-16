## Diseño de Secuencias de Pantallas.

El diseño o programación de la secuencia de pantallas siguientes a la acción del usuario se debe establecer como el proceso de crear un camino a seguir, sin ser algo engorroso o confuso, y debe ser debidamente establecido en el diseño del requerimiento pensando expresamente en darle un claro y exitoso proceso a cada transacción.

Para determinar la secuencia de pantallas usted tiene varias instrucciones y formas de realizar entra las cuales es generar una secuencia estática o de forma dinámica.  

Para transacciones complejas, es posible que necesite utilizar varias pantallas, usted especifica la pantalla inicial cuando crea la pantalla y determinado la exigencia programa cual es la dynpro siguiente dependiendo la entrada del usuario. 

![](https://github.com/jelozanomo/ABAP-410/blob/master/SECUENCIA%20STATICA.png)
Para configurar una pantalla de forma estática se debe dirigir al campo de  pantalla siguiente en los atributos de la pantalla. 

En el caso de querer anular la pantalla siguiente durante el Runtime, debe usar la instrucción `SET SCREEN` especifican la pantalla que desee insertar en secuencia a la actual, la panatalla debe pertenecer al mismo programa.

![](https://github.com/jelozanomo/ABAP-410/blob/master/secuencia%20dinamica.png)
para configurar la secuencia Dinámica debe realizarlo en la PAI con las instrucciones como `SET SCREEN , LEAVE SCREEN, LEAVE TO SCREEN.`

Para interrumpir el procesamiento de la pantalla actual y pasar a una nueva pantalla o secuencias de pantallas, use la instrucción `CALL SCREEN`. 

`MODULE USER_COMMAND_0120 INPUT.`

   `CASE SY-UCOMM.`

   `WHEN 'STS0'.`

     `SET SCREEN 0.`

   `WHEN 'LS1'.`

     `LEAVE TO SCREEN 110.`

    `WHEN 'LTS0'.`

     `LEAVE TO SCREEN 0.`

   `WHEN 'LS'.`

     `LEAVE SCREEN.`

   `WHEN 'SS130'.`

     `SET SCREEN 130.`

   `WHEN 'SSLV'.`

     `SET SCREEN 140.`

     `LEAVE SCREEN.`

 `ENDCASE`.


### Ejemplo [SET SCREEN LEAVE SCREEN, LEAVEN TO SCREEN](https://github.com/jelozanomo/ABAP-410/blob/master/ZSCREEN_03_1.txt)

## Cursor Position on Screen

Cuando un sistema muestra una pantalla, coloca automáticamente el cursor en el primer campo de entrada, si desea que el cursor aparezca siempre en un campo diferente, ingrese el nombre del elemento correspondiente en el campo de posición del cursor de los atributos de la pantalla.

También puede indicar el campo donde se debe colocar el cursor en el evento **PBO**.

Indicar el campo en el evento PBO hace que su aplicación se mas flexible. Para especificar el campo en el que debe aparecer el cursor en el programa, use la siguiente sentencia:

`SET CURSOR FIELD <object_name> OFFSET <position>`.
El <objefct_name> puede ser un nombre único de un campo de entrada con letra mayúscula entre comillas simples o una variable que contenga el nombre del objeto.

Para colocar el cursor en una determinada posición dentro de un campo, use el parametro OFFSET y especifique la posición requerida en <position>.

`SET CURSOR FIELD 'TEXT' OFFSET 8.`

### Ejemplo [SET CURSOR](https://github.com/jelozanomo/ABAP-410/blob/master/ZSETCURSOR_03_1.txt)
