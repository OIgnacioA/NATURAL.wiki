# Conceptos Fundamentales de Natural AG


### 1\. Entorno de Desarrollo y Estructura Lógica 

El desarrollo en Natural AG se fundamenta en una estructura modular y un entorno de desarrollo integrado (IDE) robusto.

  * **NaturalONE:** Representa el **Integrated Development Environment (IDE)** de vanguardia para el desarrollo de aplicaciones Natural. Proporciona un entorno unificado para la codificación, compilación, depuración y ejecución de programas Natural, optimizando el ciclo de vida del desarrollo de software.

  * **Objeto Programa Natural:** Constituye la unidad ejecutable fundamental en Natural. Se materializa como un archivo fuente con extensiones **.NSP** (en el entorno NaturalONE) o **.NAT** (en sistemas mainframe heredados). Cada programa encapsula una secuencia de instrucciones lógicas destinadas a ejecutar una funcionalidad específica de la aplicación.

  * **Librería Natural (Library):** Actúa como un contenedor lógico para la organización de objetos de desarrollo Natural interrelacionados. Las librerías facilitan la gestión de versiones, la reutilización de código y la segmentación de aplicaciones complejas, agrupando programas, subprogramas, Data Definition Areas (DDAs) y otros artefactos de desarrollo.

  * **Subprograma (Subprogram/Subroutine):** Es un módulo de código procedimental diseñado para ser invocado desde otros programas o subprogramas. Fomenta la modularidad y la reutilización de código. La transferencia de datos entre el programa invocador y el subprograma se gestiona mediante el constructo **`DEFINE DATA PARAMETER`**.

    ```natural
    /* Programa Principal */
    DEFINE DATA LOCAL
      1 #VALOR-ENTRADA (N5)
      1 #RESULTADO-CALCULO (N5)
    END-DEFINE
    #VALOR-ENTRADA := 10
    CALLNAT 'SUBPRG01' #VALOR-ENTRADA #RESULTADO-CALCULO
    DISPLAY 'El resultado es:' #RESULTADO-CALCULO
    END

    /* Subprograma: SUBPRG01.NSP */
    DEFINE DATA PARAMETER
      1 P-ENTRADA (N5) BY VALUE
      1 P-SALIDA (N5) BY VALUE RESULT
    END-DEFINE
    P-SALIDA := P-ENTRADA * 2
    END-SUBROUTINE
    ```

  * **Data Definition Area (DDA) / Local Data Area (LDA):** Define el alcance y la estructura de las variables locales dentro de un programa o subprograma específico. Estas áreas de datos aseguran el encapsulamiento de la información y previenen conflictos de nombres entre diferentes módulos.

  * **Global Data Area (GDA):** Permite la declaración de variables con un ámbito global, lo que significa que son accesibles y compartibles por múltiples programas dentro de la misma sesión de Natural. Su uso debe ser estratégico para evitar acoplamientos excesivos y mantener la claridad arquitectónica.

  * **Parameter Data Area (PDA):** Se utiliza exclusivamente para formalizar la interfaz de un subprograma, definiendo los parámetros de entrada y salida que se transmiten entre el programa invocador y el subprograma invocado.

-----

### 2\. Tipos de Datos Fundamentales

Natural es un lenguaje de programación **fuertemente tipado**, lo que exige la declaración explícita del tipo y la longitud de cada variable. Esta característica contribuye a la integridad de los datos y a la optimización del rendimiento.

  * **A (Alphanumeric):** Empleado para la manipulación de cadenas de caracteres.

    ```natural
    DEFINE DATA LOCAL
      1 #NOMBRE (A20) /* Declara una variable alfanumérica de 20 caracteres */
    END-DEFINE
    #NOMBRE := 'Juan Perez'
    ```

  * **N (Numeric):** Utilizado para representar valores numéricos con o sin posiciones decimales.

    ```natural
    DEFINE DATA LOCAL
      1 #EDAD (N3)    /* Declara un número entero de 3 dígitos */
      1 #PRECIO (N5.2) /* Declara un número con 5 dígitos antes y 2 después del decimal */
    END-DEFINE
    #EDAD := 30
    #PRECIO := 123.45
    ```

  * **P (Packed Decimal):** Un tipo de dato numérico optimizado para operaciones aritméticas de alta precisión y eficiencia en el almacenamiento, especialmente en entornos transaccionales donde la exactitud es crítica.

    ```natural
    DEFINE DATA LOCAL
      1 #TOTAL-VENTAS (P10.2) /* Número decimal empaquetado de 10 dígitos, 2 decimales */
    END-DEFINE
    #TOTAL-VENTAS := 9876543.21
    ```

  * **I (Integer):** Representa números enteros en diferentes tamaños de almacenamiento, lo que permite optimizar el uso de memoria. Los subtipos incluyen **`I1`** (1 byte), **`I2`** (2 bytes) y **`I4`** (4 bytes).

    ```natural
    DEFINE DATA LOCAL
      1 #CONTADOR (I2) /* Entero de 2 bytes */
    END-DEFINE
    #CONTADOR := 1500
    ```

  * **B (Binary):** Utilizado para almacenar datos binarios crudos, como imágenes o secuencias de bytes.

    ```natural
    DEFINE DATA LOCAL
      1 #DATOS-BINARIOS (B100) /* Bloque binario de 100 bytes */
    END-DEFINE
    ```

  * **L (Logical):** Representa valores booleanos (Verdadero/Falso).

    ```natural
    DEFINE DATA LOCAL
      1 #ACTIVO (L) /* Variable lógica */
    END-DEFINE
    #ACTIVO := TRUE
    ```

  * **D (Date):** Diseñado para almacenar y manipular valores de fecha en el formato canónico **`YYYY-MM-DD`**.

    ```natural
    DEFINE DATA LOCAL
      1 #FECHA-NACIMIENTO (D) /* Variable de fecha */
    END-DEFINE
    #FECHA-NACIMIENTO := D'1985-04-12'
    ```

  * **T (Time):** Se utiliza para almacenar y manipular valores de tiempo en el formato **`HH:MM:SS`**.

    ```natural
    DEFINE DATA LOCAL
      1 #HORA-REGISTRO (T) /* Variable de tiempo */
    END-DEFINE
    #HORA-REGISTRO := T'14:30:00'
    ```

  * **C (Control):** Un tipo de dato interno, utilizado primariamente por el sistema Natural para fines de control de pantalla y procesamiento de terminales. Su uso directo en la lógica de negocio es infrecuente para desarrolladores principiantes.




-----



## 3\. Declaración y Gestión de Datos (DEFINE DATA) 

La sección `DEFINE DATA` es mandatoria y se ubica al inicio de todo programa o subprograma Natural, estableciendo el ámbito y la estructura de las variables empleadas.

  * **`DEFINE DATA LOCAL`**: Delimita variables con **ámbito local**; su visibilidad y persistencia se restringen al bloque de código donde son declaradas (programa o subprograma).

    ```natural
    DEFINE DATA LOCAL
      1 #NOMBRE-CLIENTE (A50)      /* Variable alfanumérica local */
      1 #NUMERO-PEDIDO (N8)        /* Variable numérica local */
    END-DEFINE
    ```

  * **`DEFINE DATA PARAMETER`**: Utilizado en subprogramas para definir los **parámetros de entrada y salida**. Facilita el paso de datos entre módulos, promoviendo la modularidad y la reutilización.

    ```natural
    /* En un subprograma */
    DEFINE DATA PARAMETER
      1 P-ID-PRODUCTO  (N5) BY VALUE    /* Parámetro de entrada: ID de producto */
      1 P-DESCRIPCION  (A100) BY VALUE RESULT /* Parámetro de salida: Descripción */
    END-DEFINE
    ```

  * **`DEFINE DATA GLOBAL`**: Permite declarar variables con **ámbito global** dentro de una sesión de Natural. Estas variables son accesibles por cualquier programa o subprograma ejecutado en la misma sesión, lo que requiere una gestión cuidadosa para evitar efectos secundarios no deseados y mantener la integridad del estado.

    ```natural
    /* En un GDA (Global Data Area) */
    DEFINE DATA GLOBAL
      1 G-USUARIO-LOGUEADO (A20)    /* Variable global para el usuario actual */
      1 G-ULTIMA-TRANSACCION (D)   /* Variable global para la fecha de última transacción */
    END-DEFINE
    ```

  * **`DEFINE DATA INDEPENDENT`**: Declara variables con **persistencia a través de múltiples llamadas a subprogramas** dentro de la misma sesión, pero con un ámbito más restringido que las `GLOBAL` data areas. Su estado se mantiene entre invocaciones, útil para datos que no necesitan ser globales pero persisten en una secuencia de ejecución.

    ```natural
    DEFINE DATA INDEPENDENT
      1 I-CONTADOR-SESION (N3)      /* Contador que persiste entre llamadas a subprogramas */
    END-DEFINE
    ```

  * **Arrays (Tablas)**: Facilitan la definición de **estructuras de datos repetitivas** o colecciones, permitiendo el acceso a elementos individuales mediante índices.

      * `1 #ARRAY-VAR (A10/1:5)`: Declaración de un array unidimensional de 5 elementos, donde cada elemento es alfanumérico de 10 caracteres.

        ```natural
        DEFINE DATA LOCAL
          1 #CODIGOS-PRODUCTO (A10/1:5) /* Array de 5 códigos de producto */
        END-DEFINE
        #CODIGOS-PRODUCTO (1) := 'PRD001'
        #CODIGOS-PRODUCTO (2) := 'PRD002'
        ```

      * `1 #MATRIZ (N3/1:3,1:3)`: Declaración de una matriz bidimensional (3x3) de elementos numéricos de 3 dígitos.

        ```natural
        DEFINE DATA LOCAL
          1 #DISTANCIAS (N3/1:3,1:3) /* Matriz 3x3 para distancias */
        END-DEFINE
        #DISTANCIAS (1,1) := 0
        #DISTANCIAS (1,2) := 15
        ```

-----

## 4\. Estructuras de Control de Flujo 

Las estructuras de control de flujo son esenciales para determinar la secuencia de ejecución de las instrucciones de un programa, permitiendo la implementación de lógica condicional y repetitiva.

  * **`IF...END-IF`**: Implementa una **sentencia condicional** estándar, ejecutando un bloque de código si una expresión booleana es verdadera. Incluye la cláusula `ELSE` opcional para el caso de falsedad.

    ```natural
    IF #CANTIDAD-STOCK LT 10
      THEN
        DISPLAY 'Stock bajo para el producto.'
        PERFORM ENVIAR-ALERTA-STOCK
      ELSE
        DISPLAY 'Stock suficiente.'
    END-IF
    ```

  * **`SELECT ON MULTIPLE`**: Proporciona una estructura para manejar **múltiples condiciones excluyentes**, similar a una sentencia `CASE` o `SWITCH`. Evalúa una expresión contra una serie de valores o rangos definidos por `VALUE`. La cláusula `NONE` se ejecuta si ninguna condición anterior se cumple.

    ```natural
    SELECT ON MULTIPLE #OPCION-MENU
      VALUE 1
        PERFORM PROCESAR-OPCION-1
      VALUE 2 THRU 5
        PERFORM PROCESAR-RANGO-2-5
      NONE
        DISPLAY 'Opción inválida.'
    END-SELECT
    ```

  * **`FOR`**: Un **bucle iterativo** con un contador explícito, diseñado para ejecutar un bloque de código un número predefinido de veces.

    ```natural
    FOR #I FROM 1 TO 10 STEP 2
      DISPLAY 'Iteración número:' #I
    END-FOR
    ```

  * **`PERFORM`**: Permite la **invocación de subprogramas** (externos o secciones internas del mismo programa) para ejecutar bloques de código reutilizables.

    ```natural
    PERFORM VALIDAR-DATOS-ENTRADA     /* Llama a una sección interna o subprograma */
    CALLNAT 'CALCULAR-PRECIO-FINAL'  /* Invocación explícita de un subprograma externo */
    ```

  * **`LOOP...END-LOOP`**: Define un **bucle genérico** que se ejecuta continuamente hasta que se encuentra una sentencia `ESCAPE`. Es comúnmente utilizado en conjunción con operaciones de acceso a bases de datos como `READ` o `FIND`.

    ```natural
    LOOP
      FIND (1) EMPLOYEES WITH NAME = #BUSCAR-NOMBRE
        IF NO RECORDS FOUND
          ESCAPE BOTTOM /* Sale del LOOP si no se encuentran registros */
        END-IF
        DISPLAY EMPLOYEES.NAME EMPLOYEES.AGE
    END-LOOP
    ```

  * **`ESCAPE`**: Controla la terminación de la ejecución de bucles o estructuras de control.

      * **`ESCAPE TOP`**: Interrumpe la iteración actual de un bucle y **continúa con la siguiente iteración**.
      * **`ESCAPE BOTTOM`**: Termina la ejecución del bucle o bloque de control y **continúa con la sentencia subsiguiente** a la estructura.

    <!-- end list -->

    ```natural
    FOR #J FROM 1 TO 5
      IF #J = 3 THEN
        ESCAPE TOP /* Saltar la iteración 3 */
      END-IF
      DISPLAY 'Procesando J = ' #J
    END-FOR

    LOOP
      IF #CONDICION-FINAL THEN
        ESCAPE BOTTOM /* Termina el LOOP completamente */
      END-IF
      /* Lógica de procesamiento */
    END-LOOP
    ```

  * **`STOP`**: Provoca la **finalización inmediata de la ejecución del programa** Natural actual y devuelve el control al entorno que lo invocó (por ejemplo, el menú de Natural o el sistema operativo).

    ```natural
    IF #ERROR-CRITICO THEN
      DISPLAY 'Error fatal. Terminando el programa.'
      STOP
    END-IF
    ```

  * **`TERMINATE`**: **Finaliza la sesión de Natural completa**, cerrando todos los recursos y devolviendo el control al sistema operativo o al entorno de la línea de comandos. A diferencia de `STOP`, `TERMINATE` concluye la interacción con Natural por completo.

    ```natural
    IF #FIN-SESION-SOLICITADO THEN
      DISPLAY 'Cerrando sesión Natural.'
      TERMINATE
    END-IF
    ```




-----

## 5\. Interacción con Adabas (Acceso a Datos) 

La fortaleza de Natural reside en su integración nativa y optimizada con **Adabas**, un sistema de gestión de bases de datos no relacional (NoSQL) basado en listas invertidas. Esta sinergia permite un acceso a datos de alto rendimiento y una manipulación eficiente de la información.

  * **`FIND`**: Es la sentencia DML (Data Manipulation Language) principal para la **recuperación de registros** desde un fichero Adabas. Permite la selección de registros basados en criterios complejos, utilizando campos superíndice (superdescriptor), subíndice (subdescriptor) y fonéticos (phonetic descriptor) para optimizar el rendimiento de la búsqueda.

    ```natural
    /* Búsqueda por valor exacto en un campo descriptor */
    FIND EMPLOYEES WITH NAME = 'SMITH'

    /* Búsqueda con criterio de rango y ordenamiento */
    FIND EMPLOYEES WITH AGE > 30 SORTED BY NAME

    /* Recuperación de un número limitado de registros, con inicio opcional */
    FIND EMPLOYEES WITH ADJACENT 10  /* Recupera los primeros 10 registros */
    FIND NUMBER 1 TO 5 EMPLOYEES    /* Recupera los primeros 5 registros */

    /* Búsqueda por ISN (Internal Sequence Number) */
    FIND EMPLOYEES WITH ISN = 12345
    ```

  * **`READ`**: Permite la **lectura secuencial de registros** de un fichero Adabas. Se puede utilizar para procesar un conjunto de resultados previamente determinado por una sentencia `FIND`, o para recorrer un fichero completo basándose en un orden de descriptor específico.

    ```natural
    /* Lectura secuencial ordenada por un descriptor */
    READ EMPLOYEES BY NAME

    /* Lectura de registros seleccionados por un FIND previo */
    FIND EMPLOYEES WITH DEPARTMENT = 'IT'
      READ (1) EMPLOYEES /* La sentencia READ procesa los registros encontrados */
        DISPLAY EMPLOYEES.NAME EMPLOYEES.DEPARTMENT
    END-READ
    ```

  * **`GET`**: Permite la **recuperación directa de un registro** específico en Adabas utilizando su **`ISN`** (Internal Sequence Number). Esta operación es altamente eficiente ya que accede directamente a la ubicación física del registro.

    ```natural
    GET EMPLOYEES ISN 67890 /* Recupera el registro con ISN 67890 */
    DISPLAY EMPLOYEES.NAME
    ```

  * **`STORE`**: Se utiliza para **insertar un nuevo registro** en un fichero Adabas. Los datos para el nuevo registro son proporcionados por las variables del programa que corresponden a los campos definidos en la `VIEW` asociada.

    ```natural
    DEFINE DATA LOCAL
      1 #NEW-NAME     (A30) INIT <'Alice Johnson'>
      1 #NEW-AGE      (N3)  INIT <25>
    END-DEFINE

    MOVE #NEW-NAME TO EMPLOYEES.NAME
    MOVE #NEW-AGE  TO EMPLOYEES.AGE
    STORE EMPLOYEES
    IF *ISN THEN
      DISPLAY 'Registro insertado con ISN:' *ISN
    ELSE
      DISPLAY 'Fallo al insertar registro.'
    END-IF
    ```

  * **`UPDATE`**: Modifica los campos de un **registro existente** en un fichero Adabas. La identificación del registro a actualizar se basa en el registro actualmente procesado (generalmente después de un `FIND` o `READ`).

    ```natural
    FIND (1) EMPLOYEES WITH NAME = 'SMITH'
      IF RECORDS FOUND
        EMPLOYEES.AGE := EMPLOYEES.AGE + 1
        UPDATE EMPLOYEES
        DISPLAY 'Edad de Smith actualizada a:' EMPLOYEES.AGE
      ELSE
        DISPLAY 'Registro de Smith no encontrado.'
      END-IF
    END-FIND
    ```

  * **`DELETE`**: Permite la **eliminación de un registro** específico de un fichero Adabas. Al igual que `UPDATE`, opera sobre el registro que está siendo procesado actualmente.

    ```natural
    FIND (1) EMPLOYEES WITH NAME = 'JOHN DOE'
      IF RECORDS FOUND
        DELETE EMPLOYEES
        DISPLAY 'Registro de John Doe eliminado.'
      ELSE
        DISPLAY 'Registro de John Doe no encontrado.'
      END-IF
    END-FIND
    ```

  * **`ADABAS FULFILL`**: Una cláusula opcional que asegura que todos los campos definidos en la `VIEW` asociada a un fichero Adabas sean **completamente populados** durante una operación `FIND` o `READ`, incluso si esos campos no son explícitamente referenciados en la sentencia. Esto puede afectar el rendimiento si se procesan muchos campos innecesarios.

  * **`ISN (Internal Sequence Number)`**: Es un **identificador único, interno y permanente** que Adabas asigna a cada registro cuando este es almacenado. No es un valor que deba ser manipulado directamente por la lógica de negocio, pero es fundamental para las operaciones de acceso directo y para el seguimiento de registros dentro de la base de datos.

  * **`VIEW`**: Una `VIEW` en Natural es una **definición lógica** que mapea campos de uno o más ficheros Adabas a variables de Natural. Permite a los programas interactuar con los datos de Adabas de una manera estructurada y orientada al esquema, abstracta de la estructura física subyacente. Se definen a través de NaturalONE.

  * **`DDM (Data Definition Module)`**: El `DDM` es el **archivo que describe la estructura de un fichero Adabas** desde la perspectiva de Natural. Actúa como el puente entre la base de datos Adabas y el programa Natural, conteniendo la definición de la `VIEW` y la correlación entre los campos de Adabas y los nombres de variables Natural.

-----

## 6\. Entrada/Salida (I/O) y Presentación 

Las sentencias de entrada/salida en Natural están diseñadas para facilitar la interacción con el usuario y la generación de reportes y pantallas.

  * **`INPUT`**: Utilizada para **recopilar datos del usuario** desde la terminal o a través de un mapa de pantalla. Permite la validación de entrada y la interacción dinámica.

    ```natural
    /* Entrada de datos simple */
    INPUT 'Ingrese el código de producto:' #PRODUCT-CODE (N5)

    /* Entrada de datos utilizando un mapa de pantalla predefinido */
    INPUT USING MAP 'ORDEN_ENTRY_MAP'
    ```

  * **`DISPLAY`**: Muestra **información en la pantalla** de la terminal. Ofrece opciones de formato para controlar la apariencia de la salida.

    ```natural
    DISPLAY 'Procesamiento completado para el cliente:' #CLIENT-NAME
    DISPLAY 'Total de elementos:' #ITEM-COUNT (TL=15) /* TL=Text Length para ancho de columna */
    DISPLAY 'Fecha del informe:' *DATN (EM=DD.MM.YYYY) /* EM=Edit Mask para formato de fecha */
    ```

  * **`WRITE`**: Genera **salida para informes impresos** o archivos de spool. A menudo se utiliza dentro de bucles `READ` o `FIND` para listar detalles de registros.

    ```natural
    WRITE 'Reporte de Ventas por Región'
    WRITE 'Región:' #REGION-NAME 'Total Ventas:' #SALES-TOTAL
    ```

  * **`WRITE TITLE` / `WRITE TRAILER`**: Permiten definir **encabezados (`TITLE`) y pies de página (`TRAILER`)** que se repiten en cada página de un informe generado por `WRITE`. Estos bloques son fundamentales para la estructura y legibilidad de los informes.

    ```natural
    /* Definición del encabezado del informe */
    WRITE TITLE
      1T 'Reporte Detallado de Empleados'
      1T 'Fecha:' *DATN (EM=DD/MM/YYYY)
    END-TITLE

    /* Definición del pie de página del informe */
    WRITE TRAILER
      1T 'Página:' *PAGE-NUMBER
    END-TRAILER
    ```

  * **`PRINT`**: Dirige la salida generada a un **dispositivo de impresora** o a un archivo de spool, permitiendo la impresión física de informes o documentos.

    ```natural
    PRINT
      WRITE 'Contenido a imprimir...'
    END-PRINT
    ```

  * **Mapas (Maps)**: Son **plantillas de pantalla** diseñadas visualmente en NaturalONE. Encapsulan la disposición de los elementos de entrada y salida (campos de texto, botones, etc.) y su vinculación con las variables del programa. Son cruciales para desarrollar interfaces de usuario interactivas y estéticas en aplicaciones Natural.





---

### 7. Manejo de Errores y Mensajes

* **`ON ERROR`:** Bloque para manejar errores específicos de Adabas o Natural.
* **`ESCAPE ROUTINE`:** Para manejar interrupciones del usuario (ej. tecla `PF3`).
* **`SET CONTROL ERR`:** Configura el manejo de errores.
* **`REINPUT`:** Vuelve a la última sentencia `INPUT` después de un error o validación.
* **Mensajes de Sistema:** Natural genera mensajes de error con códigos. Consulta la documentación para entenderlos.




-----

## 8\. Funciones Intrínsecas (Built-in Functions) 

Natural proporciona un conjunto exhaustivo de funciones intrínsecas para la manipulación y transformación de datos, optimizando el desarrollo de lógica de negocio y minimizando la necesidad de implementaciones personalizadas para operaciones comunes.

  * **Operaciones Aritméticas (`ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`)**: Ejecutan las operaciones matemáticas básicas sobre valores numéricos. Aunque Natural soporta operadores infix (`+`, `-`, `*`, `/`), estas sentencias explícitas son robustas y útiles en contextos específicos, como la asignación directa del resultado a una variable.

    ```natural
    DEFINE DATA LOCAL
      1 #VALOR1 (N5) INIT <100>
      1 #VALOR2 (N5) INIT <25>
      1 #RESULTADO (N5)
    END-DEFINE

    ADD #VALOR1 TO #VALOR2 GIVING #RESULTADO /* #RESULTADO = 125 */
    SUBTRACT #VALOR2 FROM #VALOR1 GIVING #RESULTADO /* #RESULTADO = 75 */
    MULTIPLY #VALOR1 BY #VALOR2 GIVING #RESULTADO /* #RESULTADO = 2500 */
    DIVIDE #VALOR1 BY #VALOR2 GIVING #RESULTADO /* #RESULTADO = 4 */
    ```

  * **`MOVE`**: Una sentencia fundamental para la **asignación de valores** de una expresión o literal a una variable. Realiza conversiones de tipo implícitas cuando es posible y apropiado.

    ```natural
    DEFINE DATA LOCAL
      1 #MENSAJE-TEXTO (A30)
      1 #CONTADOR-NUM (N5)
    END-DEFINE

    MOVE 'Proceso Iniciado' TO #MENSAJE-TEXTO
    MOVE 100 TO #CONTADOR-NUM
    ```

  * **`COMPRESS`**: Utilizada para **concatenar y formatear cadenas alfanuméricas**, eliminando espacios redundantes o insertando delimitadores. Es una herramienta poderosa para construir cadenas de salida o claves compuestas.

    ```natural
    DEFINE DATA LOCAL
      1 #APELLIDO1 (A20) INIT <'García'>
      1 #APELLIDO2 (A20) INIT <'López'>
      1 #NOMBRE-COMPLETO (A50)
    END-DEFINE

    /* Concatena con un espacio por defecto */
    COMPRESS #APELLIDO1 #APELLIDO2 INTO #NOMBRE-COMPLETO
    DISPLAY #NOMBRE-COMPLETO /* Salida: 'García López' */

    /* Concatena sin espacios entre las variables */
    COMPRESS #APELLIDO1 #APELLIDO2 INTO #NOMBRE-COMPLETO WITH NO GAP
    DISPLAY #NOMBRE-COMPLETO /* Salida: 'GarcíaLópez' */

    /* Concatena con un delimitador específico */
    COMPRESS #APELLIDO1 ':' #APELLIDO2 INTO #NOMBRE-COMPLETO WITH DELIMITER '.'
    DISPLAY #NOMBRE-COMPLETO /* Salida: 'García.López' */
    ```

  * **`EXAMINE`**: Permite **inspeccionar y buscar patrones** dentro de una cadena de caracteres, facilitando la validación, extracción o modificación de subcadenas. Puede reportar la posición de ocurrencias o contar su frecuencia.

    ```natural
    DEFINE DATA LOCAL
      1 #CADENA-ORIGEN (A50) INIT <'El producto PROD-XYZ tiene un costo alto.'>
      1 #POSICION (N3)
    END-DEFINE

    EXAMINE #CADENA-ORIGEN FOR 'PROD' GIVING POSITION #POSICION
    DISPLAY 'La palabra PROD se encuentra en la posición:' #POSICION /* Salida: 12 */
    ```

  * **`SUBSTRING`**: Extrae una **porción (subcadena)** de una cadena alfanumérica, especificando la posición inicial y la longitud.

    ```natural
    DEFINE DATA LOCAL
      1 #URL (A100) INIT <'http://www.ejemplo.com/recurso/index.html'>
      1 #DOMINIO (A20)
    END-DEFINE

    #DOMINIO := SUBSTRING (#URL FROM 12 FOR 10) /* Extrae 'ejemplo.com' */
    DISPLAY #DOMINIO
    ```

  * **`DATE`**, **`TIME`**: Funciones que devuelven la **fecha y hora actuales del sistema** Natural. Son cruciales para el estampado de tiempo (timestamping) de eventos, auditorías y lógica basada en el tiempo.

    ```natural
    DEFINE DATA LOCAL
      1 #FECHA-ACTUAL (D)
      1 #HORA-ACTUAL (T)
    END-DEFINE

    #FECHA-ACTUAL := DATE
    #HORA-ACTUAL := TIME
    DISPLAY 'Fecha actual:' #FECHA-ACTUAL 'Hora actual:' #HORA-ACTUAL
    ```

  * **`EDITED`**: Formatea un valor numérico para su **presentación como cadena alfanumérica**, aplicando una máscara de edición. Es indispensable para la salida formateada en informes o pantallas.

    ```natural
    DEFINE DATA LOCAL
      1 #MONTO (N9.2) INIT <12345.67>
      1 #MONTO-FORMAT (A20)
    END-DEFINE

    #MONTO-FORMAT := EDITED (#MONTO, '(Z,ZZZ,ZZ9.99)') /* Formato de moneda */
    DISPLAY 'Monto formateado:' #MONTO-FORMAT /* Salida: '   12,345.67' */
    ```

  * **`VAL`**: Convierte una **cadena alfanumérica que representa un número a su valor numérico** correspondiente. Útil para procesar entradas de usuario que son texto pero deben ser tratadas como números.

    ```natural
    DEFINE DATA LOCAL
      1 #CADENA-NUM (A10) INIT <'12345'>
      1 #VALOR-NUMERICO (N8)
    END-DEFINE

    #VALOR-NUMERICO := VAL (#CADENA-NUM)
    DISPLAY 'Valor numérico:' #VALOR-NUMERICO /* Salida: 12345 */
    ```

  * **`STRING`**: Convierte un **valor numérico a su representación como cadena alfanumérica**. Es el complemento de `VAL`, a menudo usado cuando se necesita concatenar números con texto.

    ```natural
    DEFINE DATA LOCAL
      1 #CODIGO-ID (N5) INIT <98765>
      1 #CODIGO-STR (A10)
    END-DEFINE

    #CODIGO-STR := STRING (#CODIGO-ID)
    DISPLAY 'Código como cadena:' #CODIGO-STR /* Salida: '98765' */
    ```

-----

## 9\. Sentencias Útiles Misceláneas ✨

Esta sección cubre un conjunto de sentencias Natural que, aunque no se categorizan en las secciones anteriores, son fundamentales para la gestión de recursos, la depuración y la automatización.

  * **`RESET`**: Restablece el valor de una o más variables a su **valor inicial predeterminado** (cero para numéricas, espacios para alfanuméricas, `FALSE` para lógicas, etc.) o al valor especificado en su definición `INIT`.

    ```natural
    DEFINE DATA LOCAL
      1 #CONTADOR (N3) INIT <1>
      1 #ESTADO (L)    INIT <TRUE>
      1 #NOMBRE (A20)  INIT <'Inicial'>
    END-DEFINE

    /* ... algunas operaciones ... */

    RESET #CONTADOR #ESTADO #NOMBRE
    DISPLAY #CONTADOR #ESTADO #NOMBRE /* #CONTADOR=0, #ESTADO=FALSE, #NOMBRE='                    ' */

    RESET INITIAL #CONTADOR #ESTADO #NOMBRE
    DISPLAY #CONTADOR #ESTADO #NOMBRE /* #CONTADOR=1, #ESTADO=TRUE, #NOMBRE='Inicial             ' */
    ```

  * **`REDEFINE`**: Permite que una **misma área de memoria sea interpretada con diferentes formatos o estructuras**. Es útil para el procesamiento de datos complejos, como registros con formatos variables o para acceder a subcampos de una estructura.

    ```natural
    DEFINE DATA LOCAL
      1 #FECHA-NUMERICO (N8) INIT <20250714>
      1 REDEFINE #FECHA-NUMERICO
        2 #FECHA-ESTRUCT (A8)
          3 #FECHA-ANO (A4)
          3 #FECHA-MES (A2)
          3 #FECHA-DIA (A2)
    END-DEFINE

    DISPLAY #FECHA-ESTRUCT. #FECHA-ANO #FECHA-MES #FECHA-DIA
    /* Salida: 20250714    2025  07  14 */
    ```

  * **`DEFINE PRINTER`**: Configura las **propiedades y características de una impresora** lógica o física para la salida de informes y documentos, incluyendo el nombre del dispositivo, el tipo de formato y la cantidad de copias.

    ```natural
    DEFINE PRINTER (P1) OUTPUT 'REP_VENTAS.LST' COPIES 1
    /* Configura la impresora lógica P1 para generar un archivo de salida REP_VENTAS.LST */
    ```

  * **`CALLNAT`**: Invoca un **subprograma Natural**. Es el mecanismo estándar para la ejecución modular de código y la reutilización de funciones, facilitando la arquitectura de aplicaciones.

    ```natural
    /* Programa principal */
    DEFINE DATA LOCAL
      1 #CODIGO (N5) INIT <123>
      1 #DESCRIPCION (A50)
    END-DEFINE

    CALLNAT 'OBTENER-PRODUCTO-DESCRIPCION' #CODIGO #DESCRIPCION
    DISPLAY 'Descripción del producto:' #DESCRIPCION

    /* En 'OBTENER-PRODUCTO-DESCRIPCION.NSP' */
    DEFINE DATA PARAMETER
      1 P-CODIGO (N5) BY VALUE
      1 P-DESCRIPCION (A50) BY VALUE RESULT
    END-DEFINE
    /* Lógica para obtener la descripción basada en P-CODIGO */
    P-DESCRIPCION := 'Producto Ejemplo ' || STRING(P-CODIGO)
    END-SUBROUTINE
    ```

  * **`FETCH`**: Carga un programa o subprograma en la **memoria de trabajo** de Natural. Es útil para optimizar el rendimiento en escenarios donde un módulo se invoca repetidamente, precargándolo para evitar latencias.

    ```natural
    FETCH 'UTIL-FECHAS' /* Carga el subprograma UTIL-FECHAS en memoria */
    /* ... luego se pueden hacer múltiples CALLNAT 'UTIL-FECHAS' ... */
    ```

  * **`SYSOUT`**: Permite la **salida de información a la consola del sistema** o al log de Natural. Es una herramienta invaluable para la depuración y el rastreo de la ejecución del programa.

    ```natural
    SYSOUT 'Debugging: Valor de #VARIABLE-X es ' #VARIABLE-X
    ```

  * **`STACK TOP`**, **`STACK BOTTOM`**: Estas sentencias manipulan el **stack de entrada de Natural**, que es una cola de comandos y datos predefinidos. Se utilizan para automatizar la entrada de datos, por ejemplo, para pruebas unitarias o para simular la interacción del usuario.

      * `STACK TOP`: Inserta datos en la parte superior del stack, procesándose primero.
      * `STACK BOTTOM`: Inserta datos en la parte inferior del stack, procesándose después de los elementos existentes.

    <!-- end list -->

    ```natural
    /* Simulación de entrada de usuario para un programa INPUT */
    STACK TOP 'VALOR_SIMULADO'
    STACK TOP 'OTRO_VALOR'
    /* Cuando el programa llegue a INPUT, tomará 'OTRO_VALOR' primero, luego 'VALOR_SIMULADO' */
    ```


