# INTRODUCCIÓN AL DOCUMENTO
Bienvenido a la wiki de nuestro programa.

Este programa es principalmente un indexador generico de csv, programado entorno al concepto de alojamiento dinamico de memoria para permitir que funcione con archivos de todos los tamaños y formatos, y lo más importante, ha sido programado sin el uso de librerias externas, usando unicamente #stdlib.h y #stdio.h

Al iniciar el programa, se nos enseñará una serie de archivos que están preparados para su uso. El programa podría trabajar con un numero indefinido de archivos de la web de red electrica española, pero 9 nos ha parecido un numero suficiente.

![image](https://github.com/aigora/tw_E10X_2022_2023-johnny_bravo_rizz/assets/131250012/ff460c82-0b99-4e63-9bdb-43b635d32cdc)

Tras elegir el archivo, se indexará de manera automatica, y se nos ofrecerán una serie de opciones para trabajar con los datos


![image](https://github.com/aigora/tw_E10X_2022_2023-johnny_bravo_rizz/assets/131250012/939478ce-b601-4af3-b40e-899c13246552)

Si queremos trabajar con un intervalo mensual o una fecha concreta se nos ofrecerán las opciones que tenemos disponibles en funcion del archivo, y al escribirlas, podremos trabajar con ellas, sin necesidad de conocer su posicion relativa en la tabla.
![image](https://github.com/aigora/tw_E10X_2022_2023-johnny_bravo_rizz/assets/131250012/3ecaf61e-c1d4-4739-82b5-c9d663da81e8)
 
Tras seleccionar la fecha correctamente, podremos también trabajar con cualquiera de las filas del archivo, y como se explicará más adelante, aplicarle una serie de funciones que hemos desarrollado


# Explicación del código
## 1. getNumberFromName()
Esta funcion es el pilar de la manera en la que se ejecuta nuestro código, y mediante consultar los datos de la estructura datosATrabajar (se explica en el apartado de la funcion main) es capaz de buscar en el archivo la fila o columna y devolverlas multiplicadas por un numero primo (29 si es una columna 31 si es fila) para que podamos diferenciar sus returns
```
int getNumberFromName (struct datosMatriz *datosATrabajar, char* peticion){
// Declaramos valores para los forloops
int filas, columnas, letra, sizeOfVector;
// Inicialización de los valores que alojarán lo que buscamos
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
// Si no se ha encontrado un match en los titulos, se prueba con el vector vectorFilaFechas, y se devolverá la columna multiplicada por un primo (29)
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
return 0;	

}
```
## 2. getVectorByName()
Esta función servirá para obtener un vector fila o columna, dependiendo del dato con el que trabaje, de números sobre los que trabajar. Junto a getSpliceOfVector() es una de las maneras en las que se extraerán los datos de la matriz principal. Mediante la funcion getNumberFromName, buscará la localización de la fila/columna, y indexará los datos en el vector que se le introduzca en formato double, returneando el valor de la fila/columna que haya obtenido

```
int getVectorByName (struct datosMatriz *datosATrabajar, char* peticion, double* vectorPeticion){
int sizeOfVector, alojamientoVector, deseo;
// deseo almacena el return de la función getVectorByName, y saca un error si se ha devuelto un valor 0
deseo = getNumberFromName(datosATrabajar, peticion);
if (!deseo){
	printf("\nPrueba otra vez por favor\n");
	return 0;
}
// Si la división por modulo de deseo entre 31 da 0, es que se ha devuelto una fila	
if (!(deseo%31)){
	int filaDeseada = deseo/31;
	printf("\nFila deseada: %i. \nSu vector es el siguiente:\n\n", filaDeseada);
	// Se obtiene el tamaño del vector completo consultando la estructura datosATrabajar
	sizeOfVector = datosATrabajar->numColumnas;	
	for(alojamientoVector = 1; alojamientoVector < sizeOfVector; alojamientoVector++){	
		vectorPeticion[alojamientoVector - 1] = strtof(datosATrabajar->matriz[filaDeseada][alojamientoVector], NULL);
		printf("posicion %i: %.6f \n",alojamientoVector - 1,vectorPeticion[alojamientoVector - 1]);
	}
	// Parte de luis
	return filaDeseada;
}

// Si la división por modulo de deseo entre 29 da 0, es que se ha devuelto una columna	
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
// En caso de que no sea ninguna, se devuelve un erro de ortografía
else{
	printf("\nNo se ha encontrado un match, por favor prueba de nuevo\n");
	return -1;
}
}

```
## 3. getSpliceOfVector()
Esta funcion permitirá almacenar en un vector segmentos de la totalidad del vector fila, dandole el inicio del splice y el fin, returneando la fila también y almacenandolo en un vector dado de formato double*
```
int getSpliceOfVector (struct datosMatriz *datosATrabajar, char* inicioSplice, char* finSplice, char* filaSpliced, double* vectorSpliced){
	// declaramos los puntos de inicio y fin del splice con la función getNumberFromName
	int fechaInicio = getNumberFromName(datosATrabajar, inicioSplice)/29;
	int fechaFinal = getNumberFromName(datosATrabajar, finSplice)/29;
	// Sacamos la fila que vamos a splicear
	int intfilaSpliced = getNumberFromName(datosATrabajar, filaSpliced)/31;
	int fila;
	// transferimos los contenidos de la matriz al vector splice
	printf("Fila %i entre las columnas %i y %i",intfilaSpliced,fechaInicio,fechaFinal);
	printf("\nVector deseado:\n");
	for (fila = fechaInicio; fila <= fechaFinal; fila++){
		vectorSpliced[fila - fechaInicio] = strtof(datosATrabajar->matriz[intfilaSpliced][fila], NULL);
		printf("Posicion %i: %.6f\n",fila - fechaInicio,vectorSpliced[fila - fechaInicio]);
	}
// devolvemos el valor de la fila spliceada para procesamiento posterior con el menú
return intfilaSpliced;
}
```
## 3. getExactValueFromMatrix()
Esta función sirve para obtener un único valor numérico de un lugar de la matriz a partir de los nombres.
```
double getExactValueFromMatrix(struct datosMatriz *datosATrabajar, char* tituloDeseado, char* fechaDeseada){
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
}
```
## 4. sortVector()
Esta funcion adapta una variacion del algoritmo bublesort para ordenar los datos de un vector de cualquier tamaño o de mayor a menor o de menor a mayor junto con las fechas de dichos datos
```
void sortVector (struct datosMatriz *datosATrabajar, double* vectorAOrdenar, char mayorOMenor)
{
int i, j, letra; 
double temporalStore;
char buffer;
char temporalDateStore[30];
// Comprobación del vector antes de la ordenación
printf("Before sort: \n");
for (i= 0; i < datosATrabajar->numColumnas - 1; i++){
	datosATrabajar->vectorFila[i] = datosATrabajar->vectorFilaFechas[i];
	printf("%s ", datosATrabajar->vectorFila[i]);
	printf("%.6f\n", vectorAOrdenar[i]);
}
printf("\n");
// Implementación de un algoritmo de ordenacion que ordena tanto el contenido de la fila como una copia de sus posiciones en fechas
if (mayorOMenor == '<'){
	for (i= 0; i < datosATrabajar->numColumnas-2; i++){
		for (j= 0; j < datosATrabajar->numColumnas-2-i;j++){
			// En el caso de que sea uno mayor que el otro, se permutan las posiciones
			if (vectorAOrdenar[j] > vectorAOrdenar[j+1]){
				temporalStore = vectorAOrdenar[j];
				vectorAOrdenar[j] = vectorAOrdenar[j+1];
				vectorAOrdenar[j+1] = temporalStore;
				// Se realiza de manera analoga la permutacion para la copia del vectorFilaFechas en vectorColumna, sirviendo este como buffer
				datosATrabajar->vectorColumna[j] = datosATrabajar->vectorFila[j];
				datosATrabajar->vectorFila[j] = datosATrabajar->vectorFila[j+1];
				datosATrabajar->vectorFila[j+1]= datosATrabajar->vectorColumna[j];
			}
		}
	}
}
else if (mayorOMenor == '>'){
	for (i= 0; i < datosATrabajar->numColumnas-2; i++){
		for (j= 0; j < datosATrabajar->numColumnas-2-i;j++){
			// En el caso de que sea uno mayor que el otro, se permutan las posiciones
			if (vectorAOrdenar[j] < vectorAOrdenar[j+1]){
				temporalStore = vectorAOrdenar[j];
				vectorAOrdenar[j] = vectorAOrdenar[j+1];
				vectorAOrdenar[j+1] = temporalStore;
				// Se realiza de manera analoga la permutacion para la copia del vectorFilaFechas en vectorColumna, sirviendo este como buffer
				datosATrabajar->vectorColumna[j] = datosATrabajar->vectorFila[j];
				datosATrabajar->vectorFila[j] = datosATrabajar->vectorFila[j+1];
				datosATrabajar->vectorFila[j+1]= datosATrabajar->vectorColumna[j];
			}
		}
	}
}
// Se saca un error si se pone mal el signo de mayor o menor
else{
	printf("That is not one of the two options sugested\n");
	return;
}
// Comprobación de los datos con sus fechas correspondientes 
printf("After sort: \n");
for (i= 0; i < datosATrabajar->numColumnas-1; i++){
	printf("%s  %.6f \n", datosATrabajar->vectorFila[i],vectorAOrdenar[i]);
}
}
 ```

Estas funciones que hemos tratado son necesarias para el desarrollo del trabajo y son usadas constantemente a lo largo del mismo, principalmente haremos uso de getVectorByName pero todas son de extrema importancia. A continuación se encuentra la explicación de las funciones que sirven para trabajar con los valores numéricos obtenidos.

Media y varianza, dos datos que al tratar con muchos números son extremamente necesarios en todos los casos
```
float media(struct datosMatriz *datosATrabajar, double* Vector)//funcion calculo de una media
{
  int i;/*valor unico*/
  float j = Vector[0], resultado;/*sumatorio de los valores*/
  for(i=0; i<datosATrabajar->longitudIntervalo ; i++)
  {
	j=j+Vector[i];
  }
  resultado =(float)(j)/(float)(datosATrabajar->longitudIntervalo);/*n es el tamaño del vector , osea , el numero de valores, se divide entre el sumatorio para obtener resultado , o sea la media*/
  return resultado;
}
```
### 
```
float varianza(struct datosMatriz *datosATrabajar, double* Vector)
{
  double* vectorFila;
  int i;
  float resultado , sum=0;
  for(i=0 ; i<datosATrabajar->longitudIntervalo ; i++)
  {
    sum = sum + ((Vector[i]-media(datosATrabajar, Vector)) * (Vector[i]-media(datosATrabajar, Vector)));//sumatorio del valor menos la media al cuadrado
  }
  resultado = sum / datosATrabajar->longitudIntervalo;//se divide lo anterior para conseguir resultado osea la varianza desesada
  return resultado;
}
```

Energía total, un dato que siempre que se trate de gasto energético es de extrema importancia
```
float engtot(struct datosMatriz *datosATrabajar,double* Vector) //energia total generada a lo largo del tiempo
{
  int i;
  float resultado = Vector[0];
  for(i=1 ; i<datosATrabajar->longitudIntervalo ; i++)
  {
    resultado = resultado +  Vector[i]; //simplemente un sumatorio de la energia para encontrar la energia total
  }
  return resultado;
}
```

Recta de regresión y predicciones futuras, pensamos que seria bastante útil hacer uso de la varianza para hacer una posible estimación del gasto energético en un futuro.
```
void regresion(struct datosMatriz *datosATrabajar, double* Vector)//calcula la recta de regresion de una fila de datos usando la media la varianza y la covarianza(hay que hacer la covarianza aun) para usando esa recta hacer una estimacion de lo que podria ser un valor futuro
{//en regresion hay que introducir tres datos , el primer vector (y) es el valor energÃ©tico , el segundo vector son los dias o fechas en los que ocurren esos valores , las fechas se hacen como numeros enteros para facilitar los calculos .
  double vectorFecha[datosATrabajar->longitudIntervalo] ;
  int r=0;
  for(r=0; r<datosATrabajar->longitudIntervalo; r++)
  {
  	vectorFecha[r]=r+1; //aqui se crea el vector de la fecha , cada nuevo valor de r corresponde a un mes , se numera los meses (mas 1 , 2 , ...) para facilitar los calculos , mas tarde se usa en otros calculos asique por conveniencia evitamos el valor 0 ya que no se puede dividir por cero
  }
  float b, x;
  //aqui calculo la covarianza poruque por ahora solo la usamos en esta funcion y es complicado hacerlo con una funcion ya que tiene dos vectores, aqui uno de esos vectores no es variable asique es mas facil
  int i;
  float covarianza , sum=0;//la covarianza no tiene funcion porque solo se usa aqui , porloque hacemos el calculo de la covarianza para obtener la recta de regresion
  for(i=0 ; i<datosATrabajar->longitudIntervalo ; i++)
  {
    sum = sum + ((Vector[i]-media(datosATrabajar, Vector)) * (vectorFecha[i]-media1(vectorFecha)));
  }
  covarianza = sum / datosATrabajar->longitudIntervalo; 
  
  b = (covarianza)/(varianza1(vectorFecha)); 
  printf("La recta de regresion tiene la forma : y= %f + %f * (x-%f) , ahora , dame un numero entero positivo , ese numero representara la cantidad de meses despues del ultimo mes registrado y hara una estimacion para ese mes. Pero cuanto mayor sea el numero , mayor sera el error\n", media(datosATrabajar, Vector), b, media1(vectorFecha));
  int num_meses;
  scanf("%i",&num_meses);
  float error ,estimacion;
  
  estimacion = media(datosATrabajar, Vector) + b * (((datosATrabajar->longitudIntervalo)+num_meses)-media(datosATrabajar, vectorFecha));  
  error = covarianza / (varianza(datosATrabajar, Vector) * varianza1(vectorFecha));
  printf("Podemos hacer una estimacion para los primeros meses despues de los medidos: despues de %i meses , estimamos:%f . El coeficiente de correlacion lineal (precision) de estos datos es: %f \n",num_meses, estimacion, error);
}
```

Gráfica, ya que estamos tratando con un gran número de datos, pensamos que seria bastante cómodo si pudiésemos ver la diferencia de consumo de una forma más visual
```
void grafica(struct datosMatriz *datosATrabajar, double* Vector){//funcion para expresar de forma grÃ¡fica los resultados numÃ©ricos
	int i, longitud;	
	double maximo, minimo;	
	
	int j, division;
    obtenerMaximoMinimo(&datosATrabajar, Vector, &maximo, &minimo);
    if (minimo<0){
    	minimo = minimo*(-1);
	}
	division = minimo/50;
	longitud = sizeof(Vector) / sizeof (Vector[0]);
	for (i=0; i<datosATrabajar->longitudIntervalo; i++){
		if (Vector[i] < 0){
			Vector[i] = Vector[i]*(-1);
		}
	//de esta forma hacemos que cada '-', que es de lo que esta formada la grafica represente 1/40 parte del valor minimo
		int nveces = Vector[i]/division;
		for(j=0; j<nveces; j++){ //bucle para imprimir la grafica
			printf("-");
			
			if(j==(nveces-1)){//cuando el vector se acaba hay que aÃ±adir un \0
				printf("\n");
			}
		}
	}
}
```
Función para imprimir en un archivo el vector que hayas utilizado

```
void imprimirVectorEnArchivo(struct datosMatriz *datosATrabajar, double* Vector, const char* nombreArchivo) {
    FILE* archivo = fopen(nombreArchivo, "w");
    if (archivo == NULL) {
	    //en caso de que el archivo no se pueda abrir informarÃ¡ del error
        printf("No se pudo abrir el archivo.\n");
        return;
    }
    
    fprintf(archivo, "El vector es: ");
    int i;
    int longitud = sizeof(Vector) / sizeof (Vector[0]);
    for (i = 0; i < datosATrabajar->longitudIntervalo; i++) {
	    //recorre el vector
        fprintf(archivo, "%f ", Vector[i]);
	    //lo imprime en el archivo
    }
    fprintf(archivo, "\n");
    
    fclose(archivo);
//cerramos el archivo
	       printf("\nEl vector se ha escrito correctamente en el archivo.\n");
	//informamos que se ha impreso correctamente el vector
}
```
Máximo y mínimo, siempre es útil poder comparar el mayor gasto con el menor
```
void obtenerMaximoMinimo(struct datosMatriz *datosATrabajar, double* Vector, double *maximo, double *minimo) {
    *maximo = Vector[0];
    *minimo = Vector[0];
    int i;

    for (i = 1; i < datosATrabajar->longitudIntervalo; i++) {
        if (Vector[i] > *maximo) {
            *maximo = Vector[i];
        }
        if (Vector[i] < *minimo) {
            *minimo = Vector[i];
        }
    }
}
```
