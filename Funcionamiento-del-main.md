El archivo main tira de todas las funciones descritas con anterioridad, y se divide en dos fragmentos fundamentales, el indexado de los datos del archivo en la matriz matrizDatos y el menú de manipulación de dichos datos
# INDEXADO DE DATOS
## 1. Decision del archivo a elegir
El programa está programado de tal manera que se puede utilizar cualquira de los ficheros en la web de la red electrica en formato csv. En este caso, se han seleccionado 9 al azar pero podrían ser los que hiciera falta.
Se les aplican correcciones de lineas antes y despues de datos para eliminar rellenos y filas sin datos y conseguir dimensiones exactas.
```
	// Variables para customización del archivo a abrir
	char inputArchivo[40];
	int filasAntesDatos, filasDespuesDatos;
	printf("\nBienvenido/a al indexador de csv del grupo johnny bravo rizz. \n\nEsta aplicacion esta programada de tal manera que puede leer cualquier csv que se le ofrezca, siempre y cuando\nse ajusten ciertos parametros. \n\nHemos preparado 3 archivos de demostracion, por favor elige cual deseas (introduce el numero):\n");
	printf("1.SALDOS POR FRONTERAS - FISICO_01-05-2022_29-05-2023\n");
	printf("2.ESTRUCTURA DE LA GENERACION POR TECNOLOGIAS_01-01-2021_31-12-2022\n");
	printf("3.EMISIONES Y FACTOR DE EMISION DE CO2 EQ. DE LA GENERACION_22-05-2023_29-05-2023\n");
	printf("4.balance-electrico_02-2021_12-2022\n");
	printf("5.balance-electrico_2011_2014\n");
	printf("6.EVOLUCION DE LA RED DE TRANSPORTE (km DE CIRCUITO)_01-01-2019_31-12-2023\n");
	printf("7.SALDOS POR FRONTERAS - FISICO_01-06-2018_29-02-2020\n");
	printf("8.EVOLUCION DE LA GENERACION RENOVABLE Y NO RENOVABLE_01-07-2022_18-06-2023\n");
	printf("9.ENERGIA GESTIONADA EN LOS SERVICIOS DE AJUSTE_01-07-2018_29-02-2020 (1)\n");
	
	
	
	// VALORES DE AJUSTE DEPENDIENTES DE ARCHIVO DE ORIGEN
	fgets(inputArchivo,sizeof(inputArchivo),stdin);
	FILE *dimensionsScout;
	switch (inputArchivo[0])
	{
		case '1':
			filasAntesDatos = 4;
			filasDespuesDatos = 11;
			dimensionsScout = fopen("Archivo1.csv", "r");
			break;
		case '2':
			filasAntesDatos = 4;
			filasDespuesDatos = 11;
			dimensionsScout = fopen("Archivo2.csv", "r");
			break;
		case '3':
			filasAntesDatos = 4;
			filasDespuesDatos = 12;
			dimensionsScout = fopen("Archivo3.csv", "r");
			break;
		case '4':
			filasAntesDatos = 4;
			filasDespuesDatos = 23;
			dimensionsScout = fopen("Archivo4.csv", "r");
			break;
		case '5':
			filasAntesDatos = 4;
			filasDespuesDatos = 23;
			dimensionsScout = fopen("Archivo5.csv", "r");
			break;
		case '6':
			filasAntesDatos = 4;
			filasDespuesDatos = 7;
			dimensionsScout = fopen("Archivo6.csv", "r");
			break;
		case '7':
			filasAntesDatos = 4;
			filasDespuesDatos = 10;
			dimensionsScout = fopen("Archivo7.csv", "r");
			break;
		case '8':
			filasAntesDatos = 4;
			filasDespuesDatos = 12;
			dimensionsScout = fopen("Archivo8.csv", "r");
			break;	
		case '9':
			filasAntesDatos = 4;
			filasDespuesDatos = 7;
			dimensionsScout = fopen("Archivo9.csv", "r");
			break;	
		default:
			printf("Not one of the options, please restart the program");
			return 0;
	}
```
## 2. DETERMINACION DE LAS DIMENSIONES DE LA MATRIZ
Los datos del archivo, para facilitar su uso, se almacenan en una matriz de strings, pero debido a que las dimensiones de dicha matriz varían segun el archivo, se realiza un proceso de medicion en el que se determina el numero de columnas contando las comas en la fila de fechas y el numero de filas mediante un bucle de fgets que finaliza cuando la funcion devuelva EOF
```
    // variables para iniciar la lectura
    // Aqui se almacena toda la linea, maximo 1024 caracteres
    int sizeBuffer = 1024;
    // Declaración dinamica del vector buffer que almacenará la fila de la matriz
    char* pruebaDimensiones = (char*)malloc(sizeof(char*)*sizeBuffer);
    if (dimensionsScout == NULL)
    {
        printf("Archivo no valido");
        exit(1);
    }
    // Se sacan filas hasta que se alcanza la primera fila con datos
    int columna;
	for (columna = 0; columna < filasAntesDatos + 1; columna++){
        fgets(pruebaDimensiones, 1024, dimensionsScout);
    }
	int lastWasComma = 0;
    int isCommaInWord = 0;
    int columnNumber = 1;
    int transportVariable = 0;
    // Despues, se prueba a ver cuantas columnas de datos hay contando las comas
    // Se asume que delante de cada dato hay una coma, sin contar el titulo
    int letra;
    for (letra = 0; pruebaDimensiones[letra] != '\0'; letra++){
        if (pruebaDimensiones[letra] == ','){
            if (lastWasComma){
                break;
            }
            columnNumber++;
            lastWasComma = 1;
        }
        else{
            lastWasComma = 0;
        }
    }
    int rowNumber = 1;
    // A partir de la linea 5 (donde empiezan los datos) se pone a intentar leer lineas hasta que está vacio y para
    while (fgets(pruebaDimensiones, 1024, dimensionsScout)){
        // A cada fila que lee no nula, se le añade uno a rowNumber
	rowNumber++;
	int i;
	for (i = 0; pruebaDimensiones[i] != '\0'; i++){
		pruebaDimensiones[i] = '\0';
	}
    }
    if (filasDespuesDatos){
	// Se aplica esta correccion para omitir las filas posteriores a los datos (suelen contener notas o aclaraciones)
    	rowNumber = rowNumber - filasDespuesDatos;
	}
    fclose(dimensionsScout);
    free(pruebaDimensiones);
```
## 3.Declaracion de la matriz con malloc
Una vez que se poseen las dimensiones, se declara la matriz, aunque realmente se declara un vector de punteros triples (char***) que corresponden a las filas, cada puntero se asigna a un vector de punteros dobles (char**) que sería cada columna, y dentro de cada columna, se declara cada puntero como un vector de puntero char (char*) que se rellenará con los contenidos de la celda.
```
    char*** matrizDatos = (char***)malloc(sizeof(char**)*rowNumber);
    // Este tensor es absolutamente variable, y se adapta a los contenidos del archivo 
    int filas = 0;
    for (filas = 0; filas < rowNumber; filas++){
        // para cada uno de los vectores de fila, declaramos otro vector que almacena los punteros
        // de los vectores de cada una de las columnas (o datos individuales es lo mismo)
        matrizDatos[filas] = (char**)malloc(columnNumber*sizeof(char*));
        int columnas = 0;
        for (columnas = 0; columnas < columnNumber; columnas++){
            // para cada una de las columnas, creamos un vector que almacena el numero máximo de caracteres
            matrizDatos[filas][columnas] = (char*)malloc(80*sizeof(char));
            // Esto inicializa cada una de las celdas y les mete un valor para que no estén vacias y se corrompa su contenido
            int inicializacionMatriz;
	    for (inicializacionMatriz = 0; inicializacionMatriz < 80; inicializacionMatriz++){
	        matrizDatos[filas][columnas][inicializacionMatriz] = '\0';
	    }
            }
        }
```
# INDEXADO DE LOS DATOS
## 1.Inicio del indexado
Antes de comenzar el indexado, se vuelve a abrir el archivo en modo lectura que se ha seleccionado, y se inicializan una serie de variables que servirán para separar los caracteres dentro del proceso de indexado
```
    char almacenFila[1024];
    FILE *elementSeparation;
    switch (inputArchivo[0])
	{
		case '1':
			elementSeparation = fopen("Archivo1.csv", "r");
			break;
		case '2':
			elementSeparation = fopen("Archivo2.csv", "r");
			break;
		case '3':
			elementSeparation = fopen("Archivo3.csv", "r");
			break;
		case '4':
			elementSeparation = fopen("Archivo4.csv", "r");
			break;
		case '5':
			elementSeparation = fopen("Archivo5.csv", "r");
			break;
		case '6':
			elementSeparation = fopen("Archivo6.csv", "r");
			break;
		case '7':
			elementSeparation = fopen("Archivo7.csv", "r");
			break;
		case '8':
			elementSeparation = fopen("Archivo8.csv", "r");
			break;
		case '9':
			elementSeparation = fopen("Archivo9.csv", "r");
			break;
	}
    char element[80];
    // Variables pseudobooleanas que sirven para comprobar cosas dentro del indexado
    int letraElement = 0;  
    int column = 0 ;
    int filaReal = 0; 
    int fila = 0;
    int floatElement = 0;
    rowNumber += 4;
    int isFirstComma = 1;
    // Se va mirando fila por fila lo que hay y se va almacenando en celdas de la matriz "matrizDatos"
    
```
## 2.PROCESO DE INDEXADO
Tras realizar las comprobaicones iniciales, se comienza a llamar en un for loop hasta rowNumber(numero de filas de la matriz y con ello de filas utiles) a la funcion fgets para almacenarla en el vector char almacenFila.
```
    for (fila = 0; fila < rowNumber; fila++) {
        column = 0;
        // Se almacena el contenido de la fila en almacenFila
        fgets(almacenFila, 1024, elementSeparation);
		letraElement = 0; 
        letra = 0;
        // Iteramos hasta el final de la linea (hasta que sale \0)
```
Dentro de cada fila, se realiza una comprobacion caracter a caracter, diferenciandose 3 casos fundamentales:
- Si el caracter es ',': Se comprueba si está dentro de un numero decimal con la variable floatElement, y si esta variable tiene valor 0 (está fuera de un float), se copia el array element dentro de la celda que le corresponda y se vacía para posterior uso
- Si el caracter es '"': Se hace flip a la variable floatElement para simbolizar que se ha entrado o salido de un numero decimal
- Si el caracter no es ninguna de las dos: Se almacena en el array element, a la espera de una coma para almacenarlo en la matriz. En el caso de detectarse un valor fuera de ASCII (en nuestro caso serán siempre tildes), se corrige a su valor correspondiente sin tilde.

```
              for (letra = 0; almacenFila[letra] != '\0'; letra++){
            // si hay una doble coma, se considera que estás dentro de un decimal y la coma de dentro no la interpreta como separación de elementos sino como coma decimal
            if (almacenFila[letra] == '"'){
            floatElement = !floatElement;
            continue;
            }
        if (almacenFila[letra] == ','){
            if (!floatElement){
                // Se ejecuta si pilla una coma fuera de un decimal
                if (fila >= filasAntesDatos){
                    element[letraElement] = '\0';
                    // a partir de la fila correspondiente a filasAntesDatos, se va almacenando cosas en las celdas
                    // Se corrige la fila para corresponder con la posicion en la matriz
		    		filaReal = fila - filasAntesDatos;
                    int a = 0;
                    for (a = 0; element[a] != '\0'; a++){
                        matrizDatos[filaReal][column][a] = element[a];
                        }
                    column++;
                    }
                letraElement = 0;
            }
            else{
                // esto es si es una coma decimal lo trata como un digito normal
                element[letraElement] = '.';
                letraElement++;
                continue;
                }
	// Vaciado del buffer element para evitar traspasos de datos erroneos
            int b = 0;
            for (b = 0; element[b] != '\0'; b++){
                element[b] = '\0';
            }
        }
        if (almacenFila[letra] != ','){
            // Si no es una coma almacena el digito en element
            // element es un array que sirve como buffer para el contenido de las celdas, cuando se transfiere se vacia
            if (column == 0){
            // Esto es un poco overkill xq no hay tantos acentos pero quiero programar algo que funcione para todos los programas 
	            char fixedChar;
		    switch (almacenFila[letra])
		    {
			case 'á':
				fixedChar = 'a';
				break;
			case 'é':
				fixedChar = 'e';
				break;
			case 'í':
				fixedChar = 'i';
				break;
			case 'ó':
				fixedChar = 'o';
				break;
			case 'ú':
				fixedChar = 'u';
				break;
			case 'Á':
				fixedChar = 'A';
				break;
			case 'É':
				fixedChar = 'E';
				break;
			case 'Í':
				fixedChar = 'I';
				break;
			case 'Ó':
				fixedChar = 'O';
				break;
			case 'Ú':
				fixedChar = 'U';
				break;
			case 'ü':
				fixedChar = 'u';
				break;
			case 'Ü':
				fixedChar = 'U';
				break;
			default:
				fixedChar = almacenFila[letra];
				break;
		}
		// La corrección se aplica unicamente en la primera columna de cada fila
		element[letraElement] = fixedChar;
	}
		else{
		    element[letraElement] = almacenFila[letra];
		}
		// contador de la letra que se está llenando
		letraElement++;
		}
        }
        element[letraElement - 1] = '\0';
        // Este se ejecuta para el último elemento xq no hay una coma al final de la linea
        if (fila >= filasAntesDatos){
	int c = 0;
        for (c = 0; element[c] != '\0'; c++){
            matrizDatos[filaReal][column][c] = element[c];
            element[c] = '\0';
            }
	}
}
// Esta es la comprobación de que los datos se han guardado bien
fclose(elementSeparation);    

```
# MENÚ
## 1.Preparación de los datos para el menú
Una vez que la matriz se ha indexado correctamente, se utilizará la estructura datosATrabajar para almacenar los datos relevantes, principalmente por comodidad a la hora de acceder a ellos dentro de las funciones correspondientes de manipulacion de vectores y así no tener que llamar a las variables de manera individual en cada funcion

Esta estructura poseerá la siguiente lista de componentes
```
    int numColumnas; // Numero de columnas de la matriz
    int numFilas; // Numero de filas de la matriz
    char ***matriz; // Copia de la matriz indexada
    char **vectorFilaFechas; // Vector que almacenará unicamente la primera fila, que contiene las fechas
    char **vectorColumnaTitulos; // Vector que almacenará la primera columna, que contiene los titulos
    char **vectorFila;
    char **vectorColumna;
// Estos dos vectores se utilizan principalmente para el manejo de datos dentro de las funciones, y sirven de buffer que evita redeclarar vectores de manera innecesaria
    int longitudIntervalo; // Longitud del intervalo que se solicitará en el menú
```
Estos datos se declararán de manera dinámica acorde a la filosofia de este programa, por lo que la longitud de los vectores y dimensiones de la matriz copia serán siempre dinámicos
```
rowNumber -= filasAntesDatos;
// Declaramos una estructura donde meteremos informacion util sobre la matrizzz
struct datosMatriz datosATrabajar;
// Almacenamos la matriz misma y sus dimensiones dentro de la estructura
datosATrabajar.matriz = matrizDatos;
datosATrabajar.numColumnas = columnNumber;
datosATrabajar.numFilas = rowNumber;
// Declaramos los vectores en funcion del tamaño de la tabla con malloc
// El vector vectorColumnaTitulos almacenará los titulos de las diferentes filas en un vector char
datosATrabajar.vectorColumnaTitulos = (char**)malloc(sizeof(char*)*rowNumber);
// El vector vectorColumna se llenará con datos char y servirá para ayudar con calculos y manipulación de datos
datosATrabajar.vectorColumna = (char**)malloc(sizeof(char*)*(rowNumber-1));
int tituloFila = 0;
for (tituloFila = 0; tituloFila < rowNumber; tituloFila++){
    // Declaramos los punteros de memoria para cada array de caracteres, y los llenamos con el titulo de la fila correspondiente
    datosATrabajar.vectorColumnaTitulos[tituloFila] = (char*)malloc(sizeof(char)*80);
    int letra = 0;
    for (letra = 0; letra<80; letra++){
        datosATrabajar.vectorColumnaTitulos[tituloFila][letra] = '\0';
    }
	for (letra = 0; matrizDatos[tituloFila][0][letra] != '\0'; letra++){
        datosATrabajar.vectorColumnaTitulos[tituloFila][letra] = matrizDatos[tituloFila][0][letra];
    }
};
// El vector vectorFilaFechas almacenará la fila de fechas en un vector char
datosATrabajar.vectorFilaFechas = (char**)malloc(sizeof(char*)*(columnNumber-1));
// El vector vectorFila servirá principalmente de buffer para datos
datosATrabajar.vectorFila = (char**)malloc(sizeof(char*)*(columnNumber-1));
int fechaColumna = 1;
for (fechaColumna = 1; fechaColumna < columnNumber; fechaColumna++){
    datosATrabajar.vectorFilaFechas[fechaColumna - 1] = (char*)malloc(sizeof(char)*80);
    int letra = 0;
// Vaciamos los vectores para evitar corrupcion de los datos
    for (letra = 0; letra < 80; letra++){
        datosATrabajar.vectorFilaFechas[fechaColumna - 1][letra] = '\0';
    }
    for (letra = 0; matrizDatos[0][fechaColumna][letra] != '\0'; letra++){
        datosATrabajar.vectorFilaFechas[fechaColumna - 1][letra] = matrizDatos[0][fechaColumna][letra];
    }
};
```
## 2. USO DEL MENÚ
Una vez preparados los datos, se puede comenzar a enunciar el menú. El menú será fundamentalmente una serie de while loops anidados bajo una serie de condiciones.
Se declaran una serie de vectores y vectores que servirán para operarlo 
```
// Variables para los inputs
int opcion1 = 0;
int opcion;
int opcion2; 
char inputPeriodSelect[40], inputDataSelect[40], inputOperationSelect[40], inputFuncionalidadSelect[40], inputAnual[40];
// Estos vectores servirán para almacenar las funcionalidades de nuestro grupo de manera clara y concisa
int numeroTareas = 6;
```
El vector vectorFuncionalidades almacena todas las funcionalidades de nuestro programa (salvo ordenacion de vectores, que se explica posteriormente)
```
char vectorFuncionalidades[6][60] = {"Media","Varianza","Valor maximo y minimo", "Estimaciones futuras","Grafico","energia total"};
printf("\n\nBienvenido al menu del equipo Jhonny Bravo Rizz!\n");
```
El primero de los bucles solamente terminará si se cierra el programa, y será el que pregunte qué es lo que desea hacer el usuario con los datos
```
while(1)
{
    // Reinicio de las variables y selección de la manera que se desean tratar los datos
    opcion1 = 0;
    opcion2 = 1;
    printf("\n\nComo deseas trabajar con los datos? (Escribe el numero)\n");
    printf("1.Intervalo Mensual 2.Total 3.Dato Exacto \n4.Fecha concreta 5.Imprimir todo el fichero 6.Modificar datos 7. Cerrar el programa\n");
    fgets(inputPeriodSelect, sizeof(inputPeriodSelect), stdin);
    inputPeriodSelect[strcspn(inputPeriodSelect, "\n")] = '\0';
    // Variables de input posteriores y conversion del input de char a int
    char* inputYear[40], inputYearInicio[40], inputYearFinal[40];
    int yearInicio, yearFinal, sizeIntervalo;
    int opcion = inputPeriodSelect[0] - '0';
    switch(opcion){
```
### 2.1. Obtencion de vectores segmento
El usuario introducirá un mes inicial y un mes final de los ofrecidos en la lista, y con dichos datos, se traducirán a numero con la funcion getNumberFromName (explicada en funciones), y restandolos se obtendrá la longitud del intervalo deseado, que se almacenará en la estructura datosATrabajar para posterior uso. 
```
    	case 1:
    	{
    		char inputYearInicio[40], inputYearFinal[40]; 
		// Intervalo mensual
    		printf("\nIntroduce el mes inicial:\n|| ");
    		int mes;
		// Se muestran todas las opciones para que elija el usuario
    		for (mes = 0; mes < (datosATrabajar.numColumnas - 1); mes++){
				printf("%s || ",datosATrabajar.vectorFilaFechas[mes]);
				if (!((mes-1)%5) && (mes-1) && ((mes+1) != (datosATrabajar.numColumnas - 1))){
					printf("\n|| ");
				}
			}
			printf("\n\n");
    		fgets(inputYearInicio, sizeof(inputYearInicio), stdin);
    		inputYearInicio[strcspn(inputYearInicio, "\n")] = '\0';
		// Se obtiene la posicion de la fecha inicial
    		yearInicio = getNumberFromName(&datosATrabajar, inputYearInicio)/29;
    		printf("\n\nIntroduce el mes final: \n|| ");
    		for (mes = 0; mes < (datosATrabajar.numColumnas - 1); mes++){
				printf("%s || ",datosATrabajar.vectorFilaFechas[mes]);
				if (!((mes-1)%5) && (mes-1) && ((mes+1) != (datosATrabajar.numColumnas - 1))){
					printf("\n|| ");
				}
			}
			printf("\n\n");
		fgets(inputYearFinal, sizeof(inputYearFinal), stdin);
    		inputYearFinal[strcspn(inputYearFinal, "\n")] = '\0';
		// Se obtiene la posicion de la fecha final
		yearFinal = getNumberFromName(&datosATrabajar, inputYearFinal)/29;
		// Se calcula el tamaño del vector intervalo y se almacena en la estructura
		sizeIntervalo = yearFinal - yearInicio + 1;
		datosATrabajar.longitudIntervalo = sizeIntervalo;
		if (sizeIntervalo <= 1 || !yearFinal || !yearInicio){
			// Error si alguna de las fechas está mal hecha o el intervalo está al revés
			printf("\nLas fechas no son las correctas o el intervalo tiene longitud negativa\n ");
			continue;
			}
			break;
		}
```
### 2.2. Obtencion de vectores fila completa
Si el usuario desea la totalidad del vector fila, se asume que la longitud del intervalo es numColumnas - 1
```
    	case 2:
    	{
    		// Se asume un intervalo total y se almacena en la estructura
    		sizeIntervalo = datosATrabajar.numColumnas - 1;
    		datosATrabajar.longitudIntervalo = sizeIntervalo;
    		break;
		}
```
### 2.3. Obtención de valor concreto
Se le preguntará al usuario de qué fila y columna desea el dato, luego se conseguirá el dato con la funcion getExactValueFromMatrix, y en el caso de que alguna de los dos inputs no se corresponda con una opcion, se devuelve un error y se vuelve al primer menú
```
    	case 3:
    	{
		// Se pide la fila que desea
    		printf("\nIntroduce la fila deseada:\n");
	    	int tipoElectricidad2;
			for (tipoElectricidad2 = 1; tipoElectricidad2 < datosATrabajar.numFilas; tipoElectricidad2++){
				printf("| %s ",datosATrabajar.vectorColumnaTitulos[tipoElectricidad2]);
			if ((tipoElectricidad2-1)%5 == 0 && (tipoElectricidad2-1) && (tipoElectricidad2+1 != datosATrabajar.numFilas) ){
					printf("|\n");
				}
			}
			printf("|\n\n");
	    	fgets(inputDataSelect, sizeof(inputDataSelect), stdin);
		inputDataSelect[strcspn(inputDataSelect, "\n")] = '\0';
    	printf("\nIntroduce la fecha deseada:\n|| ");
    	int mes;
		for (mes = 0; mes < (datosATrabajar.numColumnas - 1); mes++){
			printf("%s || ",datosATrabajar.vectorFilaFechas[mes]);
			if (!((mes-1)%5) && (mes-1) && ((mes+1) != (datosATrabajar.numColumnas - 1))){
				printf("\n|| ");
			}
		}
		printf("\n\n");
		fgets(inputYearInicio, sizeof(inputYearInicio), stdin);
    		inputYearInicio[strcspn(inputYearInicio, "\n")] = '\0';
    		// Se almacenan ambos imputs en la funcion y se espera el return
		printf("\n prUEBA: %s %s",inputDataSelect,inputYearInicio);
		double validacionExacto = getExactValueFromMatrix(&datosATrabajar,inputDataSelect,inputYearInicio);
    		if (validacionExacto){
				printf("\nEl valor deseado de la columna %s y fila %s es %.6f",inputYearInicio,inputDataSelect ,getExactValueFromMatrix(&datosATrabajar,inputDataSelect,inputYearInicio));
				}
			else{
			// Si el valor es 0, algo ha salido mal
				printf("El espacio vale 0, está vacío o uno de los parametros no es correcto");
			}
			// Reinicio de las variables input
			int i;
			for (i = 0; i < 40; i++){
				inputDataSelect[i] = '\0';
				inputYearInicio[i] = '\0';
			}
			continue;
		}
```
### 2.4. Obtención de vector columna
En este caso, se le pedirá la fecha correspondiente a la columna que desee, y se obtendrá con getVectorByName. Para esta opcion, debido a que al funcion sortVector ordena junto a las fechas de los datos, dicha funcion no se muestra, pues carece de sentido ordenar cronologicamente datos de la misma fecha.
```
		case 4:{
			// Se pide la fecha pedida, se asume valor de intervalo 1 y se almacena el tamaño del vector en la estructura
    		printf("\nIntroduce la fecha deseada:\n|| ");
			int mes;
			for (mes = 0; mes < (datosATrabajar.numColumnas - 1); mes++){
				printf("%s || ",datosATrabajar.vectorFilaFechas[mes]);
				if (!((mes-1)%5) && (mes-1) && ((mes+1) != (datosATrabajar.numColumnas - 1))){
					printf("\n|| ");
				}
			}
			printf("\n\n");
    		fgets(inputYearInicio, sizeof(inputYearInicio), stdin);
    		inputYearInicio[strcspn(inputYearInicio, "\n")] = '\0';
    		sizeIntervalo = 1;
    		datosATrabajar.longitudIntervalo = datosATrabajar.numFilas-2;
			break;
		}
```
### 2.5. Print en pantalla de todo el archivo
En este caso, se imprimirá en pantalla solamente las partes relevantes (en este caso, los contenidos de datosATrabajar.matrizDatos), con cada fila separada y con las posiciones dentro de la matriz de cada uno de los valores.
```
		case 5:{
			printf("\n Las filas se encuentran separadas, con las posiciones de cada dato en el fichero al lado\n\n");
			int prueba2=0;
			int prueba = 0;
			printf("\n");
			for (prueba2 = 0; prueba2 < rowNumber; prueba2++){
			    for (prueba = 0; prueba < columnNumber; prueba++){
			        printf("%s", matrizDatos[prueba2][prueba]);
			        printf(" fila %i columna %i\n", prueba2 + 1,prueba + 1);
			    }
			printf("\n\n");
			}
			continue;
		}
```
### 2.6. Modificación de los datos del archivo
Esta parte comienza abriendo el archivo elegido al principio para lectura
```
	    case 6:{
			FILE *fileRead;
			switch (inputArchivo[0])
				{
				case '1':
					fileRead = fopen("Archivo1.csv", "r");
					break;
				case '2':
					fileRead = fopen("Archivo2.csv", "r");
					break;
				case '3':
					fileRead = fopen("Archivo3.csv", "r");
					break;
				case '4':
					fileRead = fopen("Archivo4.csv", "r");
					break;
				case '5':
					fileRead = fopen("Archivo5.csv", "r");
					break;
				case '6':
					fileRead = fopen("Archivo6.csv", "r");
					break;
				case '7':
					fileRead = fopen("Archivo7.csv", "r");
					break;
				case '8':
					fileRead = fopen("Archivo8.csv", "r");
					break;
				case '9':
					fileRead = fopen("Archivo9.csv", "r");
					break;
			}
```
A continuación, se pregunta al usuario si desea plasmar las modificaciones en el mismo archivo o generar una copia. En el caso de modificar el archivo, se crea un archivo temporal que sustituirá al original, y si desea uno nuevo, se le pregunta el nombre y se crea el archivo en formato .csv
```
	    	char input[10];
	    	FILE *fileWrite;
	    	printf("\n Deseas modificar el archivo (1) o imprimir los cambios en un nuevo fichero(2)?\n");
	    	fgets(input, sizeof(input), stdin);
	    	if (input[0] == '1'){
				fileWrite = fopen("temp.csv", "w");
				}
			else if (input[0] == '2'){
				printf("\nIntroduce el nombre del nuevo fichero: ");
				char filename[100];
				fgets(filename, sizeof(filename), stdin);
				int iteracion;
				for (iteracion = 0; filename[iteracion]!='\0'; iteracion++){
					continue;
				}
				filename[iteracion-1] = '\0';
			    strcat(filename, ".csv"); 
			    fileWrite = fopen(filename, "w");
			    if (fileWrite == NULL) {
			        printf("Error creating the file.\n");
			        return 1;
    			}
				}
			    
			else{
				printf("\nUno de los parametros no es correcto\n");
				continue;
```
Una vez que se han creado los archivos, se pide al usuario el dato exacto que desea modificar pidiendo la fila y columna de dicho dato, con la comprobación si ambas son correctas, y devolviendo un error en el caso de no serlo, y eliminando el archivo temporal en el caso de que esto pase
```
// Se pide la fila que desea
    		printf("\nIntroduce la fila deseada:\n");
	    	int tipoElectricidad2;
			for (tipoElectricidad2 = 1; tipoElectricidad2 < datosATrabajar.numFilas; tipoElectricidad2++){
				printf("| %s ",datosATrabajar.vectorColumnaTitulos[tipoElectricidad2]);
			if ((tipoElectricidad2-1)%5 == 0 && (tipoElectricidad2-1) && (tipoElectricidad2+1 != datosATrabajar.numFilas) ){
					printf("|\n");
				}
			}
			printf("|\n\n");
			fgets(inputDataSelect, sizeof(inputDataSelect), stdin);
			inputDataSelect[strcspn(inputDataSelect, "\n")] = '\0';
			printf("\nIntroduce la fecha deseada:\n|| ");
			int mes;
			for (mes = 0; mes < (datosATrabajar.numColumnas - 1); mes++){
				printf("%s || ",datosATrabajar.vectorFilaFechas[mes]);
				if (!((mes-1)%5) && (mes-1) && ((mes+1) != (datosATrabajar.numColumnas - 1))){
					printf("\n|| ");
					}
				}
			printf("\n\n");
			fgets(inputYearInicio, sizeof(inputYearInicio), stdin);
			inputYearInicio[strcspn(inputYearInicio, "\n")] = '\0';
			// Se almacenan ambos imputs en la funcion y se espera el return
			int columnaDeseada = getNumberFromName(&datosATrabajar, inputYearInicio)/29;
			int filaDeseada = getNumberFromName(&datosATrabajar, inputDataSelect)/31;
			double validacionExacto = getExactValueFromMatrix(&datosATrabajar,inputDataSelect,inputYearInicio);
			if(!columnaDeseada || !filaDeseada){
				printf("Uno de los parametros no es correcto");
				if (input[0] == '1'){
					remove("temp.csv");
				}
				continue;	
			}
			int pruebaDecimales = 1;
```
Si la funcion ha devuelto un valor, se le enseña al usuario, y se le pregunta cual desea que sea el valor que lo sustituirá. En el caso de que el usuario quiera que el valor sea 0, deberá escribir el caracter '-'. 
```
			if (validacionExacto){

				printf("\nEl valor deseado de la columna %s y fila %s es %.6f\n",inputYearInicio,inputDataSelect ,getExactValueFromMatrix(&datosATrabajar,inputDataSelect,inputYearInicio));
				printf("\nIntroduce el nuevo valor que deseas que posea(separa decimales con un punto, y si deseas que el valor sea 0, escribe '-'): ");
				char numero[30];
				fgets(numero,sizeof(numero),stdin);
				printf("\n iNPTU: %s", numero);
				double inputANumero = atof(numero);
				if (numero[0] == '-'){
					inputANumero = 0;
				}
				else if (!inputANumero){
					printf("\nIntroduce un NUMERO distinto de 0 (leer enunciado en caso de querer 0)");
					continue;
				}
				char fila[1024];
				//while(fgets(fila,sizeof(fila),fileRead)){
				int columna;
				int numFila = 0;
```
Una vez que se ha conseguido el valor, se comienza a leer el archivo de lectura, y se copian las filas hasta que se llegue a la fila deseada, en la cual se van plasmando los contenidos de la matriz de la estructura entre comillas y con una coma antes, hasta que se llega al dato que se ha cambiado, que se introduce de la misma manera. Una vez llegado al final de la linea, se escribe un "\n" en el archivo
```
				while(fgets(fila,sizeof(fila),fileRead)){
				printf("\n%s\n", fila);
				if (numFila == filaDeseada + filasAntesDatos){
					fprintf(fileWrite, "%s", datosATrabajar.matriz[filaDeseada][0]);	
					for(columna = 1; columna < datosATrabajar.numColumnas - 1; columna++){
						if(columna == columnaDeseada){
							fprintf(fileWrite, ",\"%.6f\"", inputANumero);
						}
						else{
							fprintf(fileWrite, ",\"%.6f\"", strtof(datosATrabajar.matriz[filaDeseada][columna],NULL));
						}
					}
					fprintf(fileWrite,"\n");
				}
				else{
					fprintf(fileWrite, "%s", fila);				
					}
				numFila++;
				}
				fclose(fileRead);
				fclose(fileWrite);
```
Una vez terminada la copia, si se ha decidido eliminar el archivo original, se elimina y se cambia el nombre del temporal al del archivo correspondiente
```
				if (input[0] == '1'){
					switch (inputArchivo[0])
						{
						case '1':
							if (remove("Archivo1.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo1.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '2':
							if (remove("Archivo2.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo2.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '3':
							if (remove("Archivo3.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo3.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '4':
							if (remove("Archivo4.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo4.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '5':
							if (remove("Archivo5.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo5.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '6':
							if (remove("Archivo6.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo6.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '7':
							if (remove("Archivo7.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo7.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '8':
							if (remove("Archivo8.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo8.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						case '9':
							if (remove("Archivo9.csv") != 0) {
								printf("Error deleting file");
								return 1;
							}
							if (rename("temp.csv", "Archivo9.csv") != 0) {
								printf("Error renaming file");
								return 1;
							}
							break;
						}
				}
```
Para finalizar los cambios, se cierra el programa, y al reiniciar, los cambios podrán volver a ser indexados para su posterior trato
```
				printf("Modificacion del archivo con exito, por favor reinicie el programa\n");
				return 0;
			}
				// Reinicio de las variables input
			int i;
			for (i = 0; i < 40; i++){
				inputDataSelect[i] = '\0';
				inputYearInicio[i] = '\0';
			}
			continue;
		}
		case 7:{
	    return 0;
	    }
	    default:{
	    	printf("\nIntentalo otra vez");
			continue;
		}
```
## 3. Obtencion de los vectores segmento o fila
Si la longitud del intervalo no es 1 (se ha elegido dos veces la misma fecha) o es menor que una (las fechas están en el orden incorrecto), se enseñan al usuario las posibles fechas a elegir, y de la que se elija, se ejecuta spliceVector() (longitud < numColumnas - 1) o getVectorByNum() (longitud == numColumnas - 1). 
```
	}
	if(sizeIntervalo != 1){
		// Solo se pide fila si no se ha elegido una fecha con anterioridad
		printf("\nIntroduce la fila deseada:\n");
    	int tipoElectricidad2;
		for (tipoElectricidad2 = 1; tipoElectricidad2 < datosATrabajar.numFilas; tipoElectricidad2++){
			printf("| %s ",datosATrabajar.vectorColumnaTitulos[tipoElectricidad2]);
			if ((tipoElectricidad2-1)%5 == 0 && (tipoElectricidad2-1) && (tipoElectricidad2+1 != datosATrabajar.numFilas) ){
				printf("|\n");
			}
		}
		printf("|\n\n");
		fgets(inputDataSelect, sizeof(inputDataSelect), stdin);
	        inputDataSelect[strcspn(inputDataSelect, "\n")] = '\0';
		// Si se escribe exit, se vuelve al principio
		if (inputDataSelect[0] == 'E' && inputDataSelect[1] == 'x' && inputDataSelect[2] == 'i' && inputDataSelect[3] == 't'){
			int i;
			for (i = 0; i < 40; i++){
				inputDataSelect[i] = '\0';
			}
			continue;
		}
		if (sizeIntervalo != datosATrabajar.numColumnas - 1){
		// Se ejecuta la funcion getSpliceOfVector si la longitud no es igual ni a la total ni a 1
		vectorFila = (double*)malloc(sizeof(double)*sizeIntervalo);
		opcion1 = getSpliceOfVector(&datosATrabajar, inputYearInicio, inputYearFinal, inputDataSelect, vectorFila);
		}
		else{
		// Si la longitud es igual a la total, se ejecuta getVectorByName
		vectorFila = (double*)malloc(sizeof(double)*(datosATrabajar.numColumnas - 1));
		opcion1 = getVectorByName(&datosATrabajar, inputDataSelect, vectorFila);
		}
		if(!opcion1)
		{
			// En caso de que no se haya encontrado un match con el input de la fila, se manda un error y se vuelve al principio
			printf("\n ese tipo de energia no es valido, intenta otra vez");
			int i;
			for (i = 0; i < 40; i++){
				inputDataSelect[i] = '\0';
			}
			continue;
		}
	}
	else{
	// Esto se ejecuta si se ha pedido una fecha, y se prueba si se encuentra match
	vectorFila = (double*)malloc(sizeof(double)*(datosATrabajar.numFilas)); 
	opcion1 = getVectorByName(&datosATrabajar, inputYearInicio, vectorFila);
	if (!opcion1){
		printf("\nEsa fecha no es valida");
		continue;
	}
	}
```
## 4. Eleccion de la tarea
Una vez que se posee el vector deseado, se pregunta al usuario que tarea desea realizar con el vector, y en el caso de que se haya equivocado, que escriba Back en el terminal. Cada funcion está explicada de manera independiente en el apartado de funciones
```
	while(opcion2)
	{ 
		printf("\n\nElige una tarea(Escribe el numero): (Para volver atras, escribe Back) \n");
    		int tarea;
		// Se muestran todos los contenidos de vectorFuncionalidades
		for (tarea = 1; tarea <= numeroTareas; tarea++){
			printf("%i. %s ",tarea,vectorFuncionalidades[tarea-1]);
			if ((tarea-1)%5 == 0 && (tarea-1) ){
				printf("\n");
			}
		};
		// Se ordena por fecha solo cuando se ha sacado un vector de fila
		if (sizeIntervalo != 1){
			printf("%i. Ordenar vector", numeroTareas + 1);
		}
		printf("\n");
		fgets(inputFuncionalidadSelect, sizeof(inputFuncionalidadSelect), stdin);
    		inputFuncionalidadSelect[strcspn(inputFuncionalidadSelect, "\n")] = '\0';
    		// En el caso en el que se escriba Back, se vuelve al paso anterior
		if (inputFuncionalidadSelect[0] == 'B' && inputFuncionalidadSelect[1] == 'a' && inputFuncionalidadSelect[2] == 'c' && inputFuncionalidadSelect[3] == 'k'){
		int i;
		for (i = 0; i < 40; i++){
			inputDataSelect[i] = '\0';
			inputFuncionalidadSelect[i] = '\0';
		}
		break;
		}
    	int opcion2 = inputFuncionalidadSelect[0] - '0';
		if(opcion2> numeroTareas + 2|| opcion2<1)
		// Si se ha seleccionado una cantidad erronea, se vuelve al principio
    	{
	    	printf("\n Esta opcion no es valida, por favor vuelve a intentarlo");
	    	continue;
		}
		else{
			// Switch de las funcionalidades del programa
		  		switch(opcion2)
	    		{
	   	        	case 1:
	    	    	{
	    	    		// MEDIA
	            		printf("la media es : %f\n",media(&datosATrabajar, vectorFila));
					imprimirVectorEnArchivo(&datosATrabajar, vectorFila, "vector_trabajo.txt");
	       				break;
	        		}
          			case 2:
         	   		{
         	   			// Varianza
         	   			  printf("la varianza es: %f",varianza(&datosATrabajar, vectorFila));
						imprimirVectorEnArchivo(&datosATrabajar, vectorFila, "vector_trabajo.txt");
          	    	  break;
          			}
          			case 3:
          			{
          				// maximo y minimo
          				double maximo, minimo;
          				obtenerMaximoMinimo(&datosATrabajar, vectorFila, &maximo, &minimo);
          	    		printf("el maximo es:%f y el minimo es:%f \n",maximo,minimo);
						imprimirVectorEnArchivo(&datosATrabajar, vectorFila, "vector_trabajo.txt");
           		  		break;
		   			}
		   			case 4:
	    	    	{
	    	    			// estimaciones futuras
	    	    		regresion(&datosATrabajar,vectorFila);
					imprimirVectorEnArchivo(&datosATrabajar, vectorFila, "vector_trabajo.txt");
	       				break;
	        		}
	    	    	case 5:
	    			{
	    				// GRAFICO
	     	    		grafica(&datosATrabajar,vectorFila);
						imprimirVectorEnArchivo(&datosATrabajar, vectorFila, "vector_trabajo.txt");
						break;
					}
						
	       				
	       				case 6:
	    	    	{
	    	    	//energia total
				printf("la energia total es:%f",engtot(&datosATrabajar,vectorFila));
					imprimirVectorEnArchivo(&datosATrabajar, vectorFila, "vector_trabajo.txt");
	    	    		
	       				break;
	         		}
	         		case 7:
	    			{
	    				if (datosATrabajar.longitudIntervalo == 1){
	    					printf("Choose another option\n");				 
							continue;
						}
						printf("\nQuieres ordenarlos de menor a mayor (1) o de mayor a menor (2)?");
						char input123[10];
						fgets(input123,sizeof(input123),stdin);
						printf("\n");
						if(input123[0] == '1'){
	    				sortVector(&datosATrabajar, vectorFila, '>',inputYearInicio);
	     	   			}
	     	   			else if(input123[0] == '2'){
						sortVector(&datosATrabajar, vectorFila, '<',inputYearInicio);	
						}
						else{
						printf("Not one of the options");
						continue;
						}	
						
						int i;
						for(i = 0; input123[i] != '\0'; i++){
							input123[i] = '\0';
						}
						break;
	         			}
	         		default:
	         		{	
					printf("Choose another option\n");				 
					continue;
					}
						 
    	    	}
		}
```
Al final de cada iteración, se vacian los arrays de input para evitar inputs erroneos
```
int i;
for (i = 0; i < 40; i++){
			inputDataSelect[i] = '\0';
			inputOperationSelect[i] = '\0';
			inputFuncionalidadSelect[i] = '\0';
			inputPeriodSelect[i] = '\0';
			inputAnual[i] = '\0';
			inputYearInicio[i] = '\0';
			inputYearFinal[i] = '\0';
		}
break;
}
free(vectorFila);
}
return 0;
}
```