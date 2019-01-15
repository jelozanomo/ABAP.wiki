Para crear una pantalla debe realizar los siguientes pasos: 

![](https://github.com/jelozanomo/ABAP-410/blob/master/scree.png?raw=true)

* Atributos generales de la pantalla
* Diseño de pantalla con los elementos de pantalla necesidad.
* Establecer atributos de elementos de pantalla
* Logica de flujo.

Para crear una pantalla a partir de la lista de objetos en el Navegador de objetos, realiza los siguientes pasos:

1. Crea un nuevo objeto de desarrollo con el tipo Pantalla. Abra el menú contextual de un programa de diálogo y seleccione Crear → Pantalla. En el cuadro de diálogo, ingrese un número, por ejemplo, 100, en el campo Número de pantalla y presione Entrar. El Object Navigator abre el Screen Painter.

2. Ingrese los atributos obligatorios de la pantalla, tales como: texto corto y tipo de pantalla. El tipo de pantalla predeterminado es Normal

3. Especifique el número de la siguiente pantalla en el campo Pantalla siguiente. Si ingresa 0 (o no ingresa ningún valor), el sistema reanuda el procesamiento desde el punto donde estaba la pantalla.

![](https://github.com/jelozanomo/ABAP-410/blob/master/screen1.png?raw=true)

## Segunda Forma

En el código del programa ABAP, por medio de la instrucción, ` SET SCREEN _##_`
ó `CALL SCREEN _##_`  y haciendo doble click en el numero. 

## LAYOUT SCREEN PAINTER
Por medio de la opción **layout** puede crear elementos de pantalla de forma gráfica, los cuales pueden diseñar campos I/O con referencia a los datos o campos del diccionario ABAP.

![](https://github.com/jelozanomo/ABAP-410/blob/master/SCREEN2.png?raw=true)

De igual manera puede diseñar campos en una dynpro con campos definidos en su programa ABAP.

## Creación de un diseño de pantalla

Por medio de layout o Screen painter  puede insertar diferentes tipos de elementos de pantalla con solo seleccionar, posicionar y definición de atributos, El editor gráfico o conocido como Screen Painter permite por medio de una barra de elementos en la margen izquierda la selección del elemento. 

![](https://github.com/jelozanomo/ABAP-410/blob/master/screen3.png?raw=true)

Puede crear los siguientes elementos de pantalla:
* Campos de texto
* Campos de I/O
* Casillas de seleccion
* Botón de Selección 
* Boto o pulsador
* Tabstrip
* Marco
* Area Subscreen
* Control table
* Control Custom
* Icon Status.

## Configurar los Atributos de los elementos de pantalla

Cada elemento creado en el screen painter se almacena en un "Tabla" cada nombre y atributo de cada elemento, los cuales puede ver en el pestaña de Lista elem de cada dynpro creada. 

![](https://github.com/jelozanomo/ABAP-410/blob/master/SCREEN4.png?raw=true)

Para establecer cada uno de los atributos de cada elemento el screen Painter proporciona una herramienta (F2), que permite definir claramente y por cada tipo de elemento sus atributos.

![](https://github.com/jelozanomo/ABAP-410/blob/master/screen5.PNG?raw=true)

## LOGICA DE FLUJO DE PANTALLAS

En la lógica del flujo de pantallas se deben reconocer dos conceptos muy importantes **Process Before Output (PBO) y Process After Input (PAI)** Eventos de la lógica de flujo.  

En la lógica de flujo determinas cada parte del código por medio de la modularización, que es la definición de módulos o sentencias de código  ABAP en cada unos de los eventos PBO O PAI, con la siguiente sintaxis `MODULE <nombre_module>`.

Puede crear un modulo con doble click en el nombre del modulo `<nombre_module>` e indicando en que sección del programa desea incluirlo. 

Puede crear también por medio del object navigator (SE80), click derecho Crear -> módulos PBO O PAI,e indicar sección del programa desea incluirlo.

![](https://github.com/jelozanomo/ABAP-410/blob/master/screen61.PNG?raw=true)

## Procces Before Output (PBO)

Cuando se llegue al paso de definir la lógica del flujo de programa deberá establecer todos los procesos antes de la salida.

se establece el `SET PF-STATUS 'STATUS_0110' ` y el  `SET TITLEBAR 'xxx'.`

## Procces After Input (PAI)

Luego de haber definido cada proceso PBO deberá establecer los procesos después de la entrada (PAI).
Ejemplo:

`MODULE USER_COMMAND_0110 INPUT.`

 ` CASE SY-UCOMM.`

   `WHEN 'BACK'.`

     `SET SCREEN 0.`

   `WHEN 'UP'.`

     `LEAVE TO SCREEN 0.`

   `WHEN 'LTS'.`

     `LEAVE TO SCREEN 120.`

` ENDCASE.`

`ENDMODULE.`

## Visibilidad de Datos

Para que una pantalla y su programa ABAP puedan comunicarse, los campos de la pantalla y los campos correspondientes en el programa deben tener nombres idénticos.

Los campos reconocidos por el sistema en la lista de elementos se utilizan para admitir la visualización de datos en la pantalla  y también para transportar datos modificados por el usuario.

Esto ocurre automaticamente cuando obtiene las definiciones de campo  del diccionario ABAP o del programa en el editor de diseño. 

Durante el procesamiento de la pantalla, comparan los campos con nombre de DYNP y ABAP.

Una vez que el sistema ha procesado todos los módulos en el bloque de procesamiento de PBO, el sistema copia los contenidos de los campos en el área de Trabajo de ABAP, a sus campos correspondientes  en el área de trabajo de la pantalla.
la pantalla y su programa ABAP asociado se comunican solo si los campos en pantalla y los campos correspondientes en el programa tiene nombres idénticos. 

Antes de que el sistema procese el primer modulo del bloque de procesamiento PAI, el sistema copia el contenido de los campos en el área de trabajo de la pantalla a sus campos correspondientes en el área de trabajo ABAP. 


