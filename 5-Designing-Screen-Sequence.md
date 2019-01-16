## Diseño de Secuencias de Pantallas.

El diseño o programación de la secuencia de pantallas siguientes a la acción del usuario se debe establecer como el proceso de crear un camino a seguir, sin ser algo engorroso o confuso, y debe ser debidamente establecido en el diseño del requerimiento pensando expresamente en darle un claro y exitoso proceso a cada transacción.

Para determinar la secuencia de pantallas usted tiene varias instrucciones y formas de realizar entra las cuales es generar una secuencia estática o de forma dinámica.  

Para transacciones complejas, es posible que necesite utilizar varias pantallas, usted especifica la pantalla inicial cuando crea la pantalla y determinado la exigencia determina cual es la dynpro siguiente dependiendo la entrada del usuario. 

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


