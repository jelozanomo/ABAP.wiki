Welcome to the ABAP wiki!

Esta wiki procesara toda la información respecto a la  creación, diseño e implementación de Dynpros en SAP ABAP.
para ello nombramos como primera pagina Explaining The User Dialog Programing Model como la explicación del modelo de la programación de diálogos o dynpros o se conocen también como SCREENS.

Para empezar imaginemos una pantalla de selección por cada dato que necesitamos consultar  o lo que podemos conocer cada llamado de transacciones en cualquiera de los módulos de SAP, no se seria algo tedioso o quizás algo solicitante tanto para el proceso, como para la persona y también para el software, por ellos SAP y su estándar trabajan para poder minimizar largas secuencias de pantalla y cumplir con el objetivo de implementar una vista detallada de cada transacción dentro de una misma pantalla. 

# **EL OBJETIVO ES REMPLAZAR SECUENCIAS DE PANTALLAS LARGAS Y ANIDADAS CON TRANSACCIONES DE PANTALLAS ÚNICAS E INTERACTUAR CON UNAN PANTALLA DE SELECCIÓN Y DE DATOS EN UNA SOLA.** 

debemos asimilar ese objetivo cada vez que deseemos crear un proceso de desarrollo como abapers!!.

debemos también antes de adentrarnos en análisis y desarrollo de dynpros, tener unos conceptos previos con el manejo de el diccionario de datos, eventos y algo de código ABAP, con el cual vamos a especificar lo mas mínimo posible de este tema.

RECORDEMOS LOS TIPOS DE PROGRAMAS EN SAP Y SU LENGUAJE ABAP.

Los cuales se dividen en 2 los Completos e incompletos.

**Completos**

**Programas tipo 1 Ejecutables o los que inician con la palabra _REPORT_**

**Programas tipo M o Module-pool estos deben tener un codigo de transaccion para poderse ejecutar**

**Incompletos**

**Programas tipo F o de grupos de función**

**Programas tipo J o grupos de interfaces**

**Progamas tipo K o grupos de clases**

**Programas tipo I o INCLUDES**

Los anteriores son programas que no se pueden ejecutar deben estar dentro o deben ser llamados  por otros programas tipo 1 o tipo M.

tambien debemos recordar para adentrarnos en tema de Dynpros los eventos:
**INICIALIZATION**

**STAR OF SELECTION **

**END-OF-SELECTION**

**TOP-PAGE**

**END-OF-PAGE**

**AT SELECTION-SCREEN**

Debemos recordar también el proceso por el cual se debe dar orden dentro de un programa abap mas explicitamente en el código, el cual por convención se dicta una organización dependiendo el sector o estructura del código.

Ejemplo de un programa que se llama ZDEMO, La organizacion en el codigo abap seria de la siguiente forma:

**--ZDEMOTOP -> Global definicion**

**--ZDEMO_E01 -> Eventos**

**--ZDEMO_F01 -> FORM O SUBROUTINAS**

**--ZDEMO_O01 -> MODULOS PBO**

**--ZDEMO_IO1 -> PAI MODULOS**


