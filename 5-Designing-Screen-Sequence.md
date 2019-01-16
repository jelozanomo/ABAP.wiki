## Diseño de Secuencias de Pantallas.

El diseño o programación de la secuencia de pantallas, siguiente a la acción de un usuario se debe establecer en como el proceso de ordenar un camino a seguir sin ser algo engorroso o confuso, y debe ser debidamente establecido en el diseño del requerimiento pensando expresamente en darle un claro y exitoso proceso a cada transacción.

para determinar la secuencia de pantallas usted tiene varias instrucciones y formas de realizar entra las cuales es generar una secuencia estática o de forma dinámica.  

para transacciones complejas, es posible que necesite utilizar varias pantallas, usted especifica la pantalla inicial cuando crea la pantalla y determinado el exigencia determina cual es la dynpro siguiente dependiendo la entrada del usuario. 

![](https://github.com/jelozanomo/ABAP-410/blob/master/SECUENCIA%20STATICA.png)
Para configurar una pantalla de forma estática se debe dirigir al campo de  pantalla siguiente en los atributos de la pantalla. 

Para anular esta pantalla siguiente durante el Runtime, debe usar la instrucción `SET SCREEN` especifican la pantalla que desee insertar en secuencia a la actual. 

![](https://github.com/jelozanomo/ABAP-410/blob/master/secuencia%20dinamica.png)
para configurar la secuencia Dinámica debe realizarlo en la PAI con las instrucciones como `SET SCREEN , LEAVE SCREEN, LEAVE TO SCREEN.`

