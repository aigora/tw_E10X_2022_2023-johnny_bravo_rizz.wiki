Bienvenido a la wiki de nuestro programa, empezaremos explicando como se usa este mismo.


Al ejecutar el programa, lo primero que nos pedirá va a ser que elijamos con que archivo queremos trabajar y para seleccionarlo tendremos que escribir 1, 2 o 3 dependiendo del archivo.

![image](https://github.com/aigora/tw_E10X_2022_2023-johnny_bravo_rizz/assets/131250012/d14d0543-28a2-495b-804c-986458ae7a78)

Despues de esto nos preguntará con que datos queremos trabajar y para seleccionar cualquiera de estas formas deberemos escribir el número asignado.
![image](https://github.com/aigora/tw_E10X_2022_2023-johnny_bravo_rizz/assets/131250012/cf186cf1-a77e-4d07-ad6c-68a276ace7ee)

Si queremos trabajar con un intervalo mensual o una fecha concreta necesitamos escribir la misma, no el número asignado.
![image](https://github.com/aigora/tw_E10X_2022_2023-johnny_bravo_rizz/assets/131250012/3ecaf61e-c1d4-4739-82b5-c9d663da81e8)
 
Tras seleccionar la fecha correctamente hay que escribir exportación, importación o saldo dependiendo del tipo de dato con el que deseemos trabajar para finalmente, elegir que es lo que queremos hacer con los datos escogidos.

**Explicación del código**

Cabe recalcar que el por qué del código esta explicado dentro del mismo.

La siguiente función es la que usamos para obtener un dato numérico con el que queremos trabajar.

`int getNumberFromName (struct datosMatriz *datosATrabajar, char* peticion){
// Declaramos valores para los forloops
int filas, columnas, letra, sizeOfVector;
// InicializaciÃ³n de los valores que alojarÃ¡n lo que buscamos
int columnaDeseada = 0;
int filaDeseada = 0;
// Iteramos el vector vectorColumnaTitulos a ver si hay algun match, y si lo hay, lo returneamos multiplicado por un primo (31) para diferenciarlo de las columnas
for (filas = 0; filas < datosATrabajar->numFilas; filas++){
	letra = 0;
	while (datosATrabajar->vectorColumnaTitulos[filas][letra] != '\0' && peticion[letra] != '\0') {
	        if (datosATrabajar->vectorColumnaTitulos[filas][letra] != peticion[letra]) {
				break;  // Strings are not equal
	        }
	        letra++;
	    }
	    if ((datosATrabajar->vectorColumnaTitulos[filas][letra] == '\0'|| datosATrabajar->vectorColumnaTitulos[filas][letra] == '\n') && (peticion[letra] == '\0' || peticion[letra] == '\n')) {
			filaDeseada = filas;
			return (filaDeseada)*31;;  // Strings are equal
	    }  // Strings are not equal
	}
// Si no se ha encontrado un match en los titulos, se prueba con el vector vectorFilaFechas, y se devolverÃ¡ la columna multiplicada por un primo (29)
if (!filaDeseada){
	for (columnas = 0; columnas < datosATrabajar->numColumnas - 1; columnas++){
	letra = 0;
	while (datosATrabajar->vectorFilaFechas[columnas][letra] != '\0' && peticion[letra] != '\0') {
	        if (datosATrabajar->vectorFilaFechas[columnas][letra] != peticion[letra]) {
				break;  // Strings are not equal
	        }
	        letra++;
	    }
	    if ((datosATrabajar->vectorFilaFechas[columnas][letra] == '\0'|| datosATrabajar->vectorFilaFechas[columnas][letra] == '\n') && (peticion[letra] == '\0' || peticion[letra] == '\n')) {
	        columnaDeseada = columnas;
			return (columnaDeseada + 1)*29;  // Strings are equal
	    }  // Strings are not equal
	}
}
// Si no se ha resuelto la funcion en este punto, es que no hay match y se devuelve un error
printf("\n No hay ninguna fila o columna con ese nombre  \n");
return 0;	
`

Esta función servirá para obtener un vector fila o columna, dependiendo del dato con el que trabaje, de números sobre los que trabajar.

`int getVectorByName (struct datosMatriz *datosATrabajar, char* peticion, double* vectorPeticion){
int sizeOfVector, alojamientoVector, deseo;
// deseo almacena el return de la funciÃ³n getVectorByName, y saca un error si se ha devuelto un valor 0
deseo = getNumberFromName(datosATrabajar, peticion);
if (!deseo){
	printf("\nPrueba otra vez por favor\n");
	return 0;
}
// Si la divisiÃ³n por modulo de deseo entre 31 da 0, es que se ha devuelto una fila	
if (!(deseo%31)){
	int filaDeseada = deseo/31;
	printf("Fila deseada: %i\n\n", filaDeseada);
	// Se obtiene el tamaÃ±o del vector completo consultando la estructura datosATrabajar
	sizeOfVector = datosATrabajar->numColumnas;	
	for(alojamientoVector = 1; alojamientoVector < sizeOfVector; alojamientoVector++){	
		vectorPeticion[alojamientoVector - 1] = strtof(datosATrabajar->matriz[filaDeseada][alojamientoVector], NULL);
		printf("%.6f %i\n",vectorPeticion[alojamientoVector - 1], alojamientoVector);
	}
	// Parte de luis
	return filaDeseada;
}

// Si la divisiÃ³n por modulo de deseo entre 29 da 0, es que se ha devuelto una columna	
else if (!(deseo%29)){
	int columnaDeseada = deseo/29;
	printf("Columna deseada: %i\n\n", columnaDeseada);
	// Se resta uno al numero de filas para ignorar la fila de fechas
	sizeOfVector = datosATrabajar->numFilas - 1;
	for(alojamientoVector = 1; alojamientoVector < sizeOfVector; alojamientoVector++){	
		vectorPeticion[alojamientoVector - 1] = strtof(datosATrabajar->matriz[alojamientoVector][columnaDeseada], NULL);
		printf("%.6f %i\n",vectorPeticion[alojamientoVector - 1], alojamientoVector);
	}
}
// En caso de que no sea ninguna, se devuelve un erro de ortografÃ­a
else{
	printf("\nNo se ha encontrado un match, por favor prueba de nuevo\n");
	return -1;
}
}`

Esta función sin embargo sirve para obtener un único valor númerico.

`double getExactValueFromMatrix(struct datosMatriz *datosATrabajar, char* tituloDeseado, char* fechaDeseada){
int filas, columnas, letra;
// Se intenta sacar la columna de la matriz
int columnaDeseada = getNumberFromName(datosATrabajar, fechaDeseada)/29;
if (columnaDeseada){
	// Si el valor no es 0, se intenta sacar la fila
	int filaDeseada = getNumberFromName(datosATrabajar, tituloDeseado)/31;
	if (filaDeseada){
		// Si ambos valores no son nulos, se devuelve el contenido de la matriz pasado por strtof()
		return strtof(datosATrabajar->matriz[filaDeseada][columnaDeseada], NULL);
	}
	}
return 0;
}`

Esta es la función que usamos para obtener una parte de la matriz de datos en forma de vector fila.

`int getSpliceOfVector (struct datosMatriz *datosATrabajar, char* inicioSplice, char* finSplice, char* filaSpliced, double* vectorSpliced){
	// declaramos los puntos de inicio y fin del splice con la funciÃ³n getNumberFromName
	int fechaInicio = getNumberFromName(datosATrabajar, inicioSplice)/29;
	int fechaFinal = getNumberFromName(datosATrabajar, finSplice)/29;
	// Sacamos la fila que vamos a splicear
	int intfilaSpliced = getNumberFromName(datosATrabajar, filaSpliced)/31;
	int fila;
	// transferimos los contenidos de la matriz al vector splice
	for (fila = fechaInicio; fila <= fechaFinal; fila++){
		vectorSpliced[fila - fechaInicio] = strtof(datosATrabajar->matriz[intfilaSpliced][fila], NULL);
		printf("\n%.6f %i\n",vectorSpliced[fila - fechaInicio], fila);
	}
// devolvemos el valor de la fila spliceada para procesamiento posterior con el menÃº
return intfilaSpliced;
}`

