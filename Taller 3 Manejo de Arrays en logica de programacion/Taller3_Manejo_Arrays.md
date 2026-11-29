# Taller: Manejo de Arrays en Lógica de Programación

**Estudiante:** Joseph Matius Contreras Malaver
**Asignatura:** Lógica de Programación
**Tema:** Arreglos (vectores y matrices)
**Fecha:** 14/11/2026

---

## Parte 1: Resumen sobre arreglos
RTA
Un arreglo es una estructura de datos que almacenan multiples elementos del mismo tipo bajo un solo nombre accesibles mediante indices.un arreglo permite manejar varios valores bajo un mismo identificador facilitando el acceso y la  manipulacion de datis de manera eficiente,los arreglos se clasifican segun la cantidad de dimensiones que poseen.

las principales caracteristicas son:
Almacenamiento ordenado:Esta se encarga de guardar los elementos en posiciones consecutivas de la memoria.
Acceso rapido:Esta se encarga en q cada elemento pueda acceder directamente mediante su indice.
Mismo tipo de datos:Todos los elementos deben ser del mismo tipo ya sea como entero, caracter o booleanos.
Tamaño fijo:El tamaño del arreglo se define al crearlo y no puede cambiarse posteriormente.

la diferencia entre vector y matriz:
La diferencia principal es el acceso vector>un indice , matriz->dos indices.
Un vector es una lista ordenada de numero dispuesta en una sola columna,los vectores usan un solo indice para acceder a sus elementos.
mientras que la matriz es una tabla bidimensional organizada en filas y columnas,las matrices utilizan dos indices para identificar fila y columna
---

## Parte 2: Ejercicios resueltos

### Nivel básico (vectores)

#### Ejercicio 1: Llenar y mostrar un vector

*Enunciado: Leer 8 números enteros en un vector y mostrarlos en pantalla en el mismo orden en que fueron ingresados.*

**Pseudocódigo:**
Algoritmo llenarmostrarvector
	
	Definir i,x, vector Como Entero
	Dimensionar vector[8]
	Para i = 1 Hasta 8 Con Paso 1 Hacer
		Escribir "ingresa el numero"
		Leer vector[i]
	FinPara
	x = 8
	Para i = 1 Hasta 8 Con Paso 1 Hacer
		Escribir vector[i]
		x=x-1
	FinPara
	
FinAlgoritmo


    **Prueba de escritorio:** 
	Datos ingresados:10,20,30,40,50,60,70,80

	i   vector(i) asi sale en pantalla
	1    10    "ingresa el numero" 
	2    20    "ingresa el numero"
	3    30    "ingresa el numero"   
	4    40    "ingresa el numero"
	5    50    "ingresa el numero"
	6    60    "ingresa el numero"
	7    70    "ingresa el numero"
	8    80    "ingresa el numero"
    -     -     "Los numero ingresados son"
	1    10      "10"
	2    20      "20"
 	3    30      "30"
	4    40      "40"
	5    50      "50"
	6    60      "60"
	7    70      "70"
	8    80      "80"


#### Ejercicio 2: Suma de un vector

*Enunciado: Leer 6 números reales en un vector y calcular la suma de todos sus elementos. Mostrar el resultado.*

**Pseudocódigo:**

lgoritmo sumavector

	Definir numeros, suma, i Como Entero
	Dimensionar numeros(6)
	
	suma<- 0
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "digite el numero ",i,":"
		Leer numeros(i);
		suma <- suma+ numeros(i)
	FinPara
	Escribir "los ingresados son"
	Escribir suma
	
FinAlgoritmo

**Prueba de escritorio:**
Datos de entrada:1,2,3,4,5,6
i  numeros(i) asi sale en pantalla
1     1       "digite el numero 1"
2     2       "digite el numero 2"
3     3       "digite el numero 3"
4     4       "digite el numero 4"
5     5       "digite el numero 5" 
6     6       "digite el numero 6"
-     -       "los datos ingresados"
1     1         "1"  
2     2         "2"
3     3         "3"
4     4         "4"
5     5         "5"
6     6         "6"

la suma de los datos ingresasdos son:21

#### Ejercicio 3: Contar números pares

*Enunciado: Leer 10 números enteros en un vector y contar cuántos son pares y cuántos son impares. Mostrar ambos resultados.*

**Pseudocódigo:**
Algoritmo contarpares
	
    Definir nume, i Como Entero
	Definir numepar Como Entero
	Definir numeimpar Como Entero
	Dimensionar numeros(10)
	
	Para  i <- 1 Hasta 10 Con Paso 1 Hacer
		Escribir "digite el numero",i,":"
		Leer nume
		si nume %2 = 0 Entonces
			numepar <- numepar + 1
		SiNo
			numeimpar <- numeimpar + 1
		FinSi
	FinPara
	Escribir "cantidad de pares" ,numepar
	Escribir "cantidad de impares" , numeimpar
	
FinAlgoritmo


**Prueba de escritorio:**
datos de entrada: 2,4,5,7,9,10,16,20,24,45
i  nume(i) asi aparece en pantalla
1   2       "digite el numero 1"   
2   4       "digite el numero 2"
3   5       "digite el numero 3"
4   7       "digite el numero 4"
5   9       "digite el numero 5"
6   10      "digite el numero 6"
7   16      "digite el numero 7"
8   20      "digite el numero 8"
9   24      "digite el numero 9"
10  45      "digite el numero 10"
-   -       "datos ingresados
1   2        "2"
2   4        "4"
3   5        "5"
4   7        "7"
5   9        "9"
6   10       "10"
7   16       "16"
8   20       "20"
9   24       "24"
10  45       "45"
cantidad de pares:6
cantidad de impares:4


#### Ejercicio 4: Promedio de un vector

*Enunciado: Leer 5 notas (reales) en un vector y calcular su promedio. Mostrar el promedio.*

**Pseudocódigo:**

Algoritmo promediovector
	
	 notas Como Real
	Definir suma,promedio Como Real
	Definir i Como Entero
	
	Dimensionar notas(5)
	
	suma<- 0
	
	para i <- 1 Hasta  5 Hacer
		Escribir "ingrese la nota",i,":"
		Leer notas(i)
		suma <- suma + notas(i)
	FinPara
	
	promedio <- suma/ 5
	
	Escribir "el promedio de las notas es",promedio
FinAlgoritmo

**Prueba de escritorio:** 
Datos de entrada:4.0,3.0,3.0,4.0,5.0
i nota suma 
1  4.0  4
2  3.0  7
3  3.0  11
4  4.0  15
5  5.0  20
asi aparece en pantalla:
el promedio de las notas es: 3.8 


#### Ejercicio 5: Mostrar en orden inverso

*Enunciado: Leer 7 números enteros en un vector y mostrarlos en pantalla en orden inverso (del último al primero).*

**Pseudocódigo:**
Algoritmo orden_inverso
	
	Definir numeros, i Como Entero;
	Dimension numeros[7];
	Para i <- 1 Hasta 7 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	Escribir "Los numeros en orden inverso son:";
	Para i <- 7 Hasta 1 Con Paso -1 Hacer
		Escribir numeros[i];
	FinPara

FinAlgoritmo

**Prueba de escritorio:** 
(Datos de entrada: 10, 20, 30, 40, 50, 60, 70

Iteración	i	como sale en pantalla	    Lee	  Arreglo numeros
1	        1   "Digite el numero 1:"	    10	[10,-,-,-,-,-,-]
2	        2	"Digite el numero 2:"	    20	[10, 20, -, -, -, -, -]
3	        3	"Digite el numero 3:"	    30	[10, 20, 30, -, -, -, -]
4	        4	"Digite el numero 4:"	    40	[10, 20, 30, 40, -, -, -]
5	        5	"Digite el numero 5:"	    50	[10, 20, 30, 40, 50, -, -]
6	        6	"Digite el numero 6:"	    60	[10, 20, 30, 40, 50, 60, -] 
7	        7	"Digite el numero 7:"	    70	[10, 20, 30, 40, 50, 60, 70])

Iteración	i	Escribe numeros[i]	Salida acumulada
1	        7	  70	   70
2	        6	  60	   70,60
3	        5	  50	   70,60, 50
4	        4	  40	   70,60, 50, 40
5	        3	  30	   70,60, 50, 40, 30
6	        2	  20	   70,60, 50, 40, 30, 20
7	        1	  10	   70,60, 50, 40, 30, 20, 10

Asi sale en pantalla
Digite el numero 1: 10
Digite el numero 2: 20
Digite el numero 3: 30
Digite el numero 4: 40
Digite el numero 5: 50
Digite el numero 6: 60
Digite el numero 7: 70
Los numeros en orden inverso son:
70
60
50
40
30
20
10



### Nivel intermedio (vectores con lógica)

#### Ejercicio 6: Buscar el menor

*Enunciado: Leer 8 números enteros en un vector y determinar cuál es el menor y en qué posición se encuentra.*

**Pseudocódigo:**

```text
Algoritmo menor_vector

	Definir numeros, i, menor, posicion Como Entero;
	Dimension numeros[8];
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	menor <- numeros[1];
	posicion <- 1;
	Para i <- 2 Hasta 8 Con Paso 1 Hacer
		Si numeros[i] < menor Entonces
			menor <- numeros[i];
			posicion <- i;
		FinSi
	FinPara
	Escribir "El numero menor es ", menor, " en la posicion ", posicion;

FinAlgoritmo
```

**Prueba de escritorio:** (Datos de entrada: 15,3,42,27,3,9,60
Iteración	i	como sale en la pantalla   Lee	Estado del arreglo 
1	        1	"Digite el numero 1:"	   15	[15]
2	        2	"Digite el numero 2:"	   3	[15, 3]
3	        3	"Digite el numero 3:"	   42	[15, 3, 42]
4	        4	"Digite el numero 4:"	   8	[15, 3, 42, 8]
5	        5	"Digite el numero 5:"	   7	[15, 3, 42, 8, 27]
6	        6	"Digite el numero 6:"	3	[15, 3, 42, 8, 27, 3,]
7	        7	"Digite el numero 7:"	9	[15, 3, 42, 8, 27, 3, 9,]
8	        8	"Digite el numero 8:"	60	[15, 3, 42, 8, 27, 3, 9, 60])

Asi aparece en pantalla
Digite el numero 1: 15
Digite el numero 2: 3
Digite el numero 3: 42
Digite el numero 4: 8
Digite el numero 5: 27
Digite el numero 6: 3
Digite el numero 7: 9
Digite el numero 8: 60
El numero menor es 3 en la posicion 2

#### Ejercicio 7: Contar un valor específico

*Enunciado: Leer 10 números enteros en un vector, luego leer un número adicional y determinar cuántas veces aparece ese número en el vector.*

**Pseudocódigo:**

```text
Algoritmo contar_valor
	
	Definir numeros, i, buscado, contador Como Entero;
	Dimension numeros[10];
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	Escribir "Digite el numero a buscar:";
	Leer buscado;
	contador <- 0;
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Si numeros[i] = buscado Entonces
			contador <- contador + 1;
		FinSi
	FinPara
	Escribir "El numero ", buscado, " aparece ", contador, " veces";

FinAlgoritmo
```
**Prueba de escritorio:** (Datos igresados:7,4,7,9,7,2,5,7,1
i	numeros[i]	¿numeros[i] = buscado?	contador
1	    7	                Sí	           1
2	    4	                No	           1
3	    7	                Sí	           2
4	    9	                No	           2 
5	    7	                Sí	           3
6	    2	                No	           3
7	    7	                Sí	           4
8	    5 	                No	           4
9	    7	                Sí	           5
10	    1	                No	           5 )

Asi sale en pantalla:
El numero 7 aparece 5 veces

#### Ejercicio 8: Vector de factoriales

*Enunciado: Leer 5 números enteros en un vector y calcular el factorial de cada uno, almacenándolos en otro vector. Mostrar ambos vectores.*

**Pseudocódigo:**

```text
Algoritmo vector_factoriales
	
	Definir numeros, i, j Como Entero;
	Definir factoriales Como Real;
	Dimension numeros[5], factoriales[5];
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		factoriales[i] <- 1;
		Para j <- 2 Hasta numeros[i] Con Paso 1 Hacer
			factoriales[i] <- factoriales[i] * j;
		FinPara
	FinPara
	Escribir "Vector de numeros:";
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir numeros[i];
	FinPara
	Escribir "Vector de factoriales:";
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir factoriales[i];
	FinPara

FinAlgoritmo

```

**Prueba de escritorio:** (escribe aquí tu prueba con valores concretos)

#### Ejercicio 9: Invertir un vector

*Enunciado: Leer 6 números enteros en un vector y crear un nuevo vector con los elementos en orden inverso. Mostrar ambos vectores.*

**Pseudocódigo:**

```text
Algoritmo invertir_vector
	Definir original, invertido, i Como Entero;
	Dimension original[6], invertido[6];
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer original[i];
	FinPara
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		invertido[i] <- original[7 - i];
	FinPara
	Escribir "Vector original:";
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir original[i];
	FinPara
	Escribir "Vector invertido:";
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir invertido[i];
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** (escribe aquí tu prueba con valores concretos)

#### Ejercicio 10: Suma de vectores

*Enunciado: Leer dos vectores de 5 elementos cada uno y crear un tercer vector que contenga la suma de los elementos correspondientes. Mostrar el vector resultante.*

**Pseudocódigo:**

```text
Algoritmo suma_vectores
	
	Definir A, B, C, i Como Entero;
	Dimension A[5], B[5], C[5];
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite A[", i, "]:";
		Leer A[i];
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite B[", i, "]:";
		Leer B[i];
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		C[i] <- A[i] + B[i];
	FinPara
	Escribir "Vector resultante:";
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir C[i];
	FinPara

FinAlgoritmo
```

**Prueba de escritorio:** (escribe aquí tu prueba con valores concretos)

---

### Nivel avanzado (matrices)

#### Ejercicio 11: Llenar y mostrar una matriz

*Enunciado: Leer una matriz de 3x3 (9 números enteros) y mostrarla en pantalla en forma de tabla.*

**Pseudocódigo:**

```text
Algoritmo llenar_mostrar_matriz
	
	Definir tabla, i, j Como Entero;
	Dimension tabla[3,3];
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, ",", j, "]:";
			Leer tabla[i,j];
		FinPara
	FinPara
	Escribir "La matriz ingresada es:";
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir Sin Saltar tabla[i,j], " ";
		FinPara
		Escribir "";
	FinPara

FinAlgoritmo
```

**Prueba de escritorio:** (escribe aquí tu prueba con valores concretos)

#### Ejercicio 12: Suma de filas y columnas

*Enunciado: Leer una matriz de 4x4 y calcular la suma de cada fila y la suma de cada columna. Mostrar los resultados.*

**Pseudocódigo:**

```text
Algoritmo suma_filas_columnas
	
	Definir matriz, i, j, sumaFila, sumaColumna Como Entero;
	Dimension matriz[4,4];
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, ",", j, "]:";
			Leer matriz[i,j];
		FinPara
	FinPara
	Escribir "Suma de cada fila:";
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		sumaFila <- 0;
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			sumaFila <- sumaFila + matriz[i,j];
		FinPara
		Escribir "Fila ", i, ": ", sumaFila;
	FinPara
	Escribir "Suma de cada columna:";
	Para j <- 1 Hasta 4 Con Paso 1 Hacer
		sumaColumna <- 0;
		Para i <- 1 Hasta 4 Con Paso 1 Hacer
			sumaColumna <- sumaColumna + matriz[i,j];
		FinPara
		Escribir "Columna ", j, ": ", sumaColumna;
	FinPara

FinAlgoritmo
```

**Prueba de escritorio:** (escribe aquí tu prueba con valores concretos)

#### Ejercicio 13: Buscar un valor en una matriz

*Enunciado: Leer una matriz de 3x3, luego leer un número adicional y determinar si ese número se encuentra en la matriz y en qué posición (fila, columna).*

**Pseudocódigo:**

```text
Algoritmo buscar_en_matriz
	Definir matriz Como Entero;
    Definir i, j, buscado, encontrado Como Entero;
    Dimension matriz[3,3];
	
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
        Para j <- 1 Hasta 3 Con Paso 1 Hacer
            Escribir Sin Saltar "Digite el valor [", i, ",", j, "]: ";
            Leer matriz[i,j];
        FinPara
    FinPara
	
    Escribir "Digite el numero a buscar:";
    Leer buscado;
	
    encontrado <- 0;
	
    Para i <- 1 Hasta 3 Con Paso 1 Hacer
        Para j <- 1 Hasta 3 Con Paso 1 Hacer
            Si matriz[i,j] = buscado Entonces
                Escribir "El numero ", buscado, " esta en fila ", i, ", columna ", j;
                encontrado <- 1;
            FinSi
        FinPara
    FinPara
	
    Si encontrado = 0 Entonces
        Escribir "El numero ", buscado, " no se encuentra en la matriz";
    FinSi
FinAlgoritmo

```

**Prueba de escritorio:** (Datos de entrada:
[ 8  5  1 ]
[ 3  7  2 ]
[ 5  4  6 ] 
i (fila)	j (columna)	 matriz[i,j]	¿= buscado? 	encontrado
1	            1	          8	              No	       0
1	            2	          5	              Sí	       1
1	            3	          1	              No	       1
2	            1	          3	              No	       1
2	            2             7	              No	       1
2	            3	          2	              No	       1
3	            1	          5	              Sí	       1
3	            2	          4	              No	       1
3	            3	          6	              No	       1
Asi sale en pantalla:
El numero 5 esta en fila 1, columna 2
El numero 5 esta en fila 3, columna)

#### Ejercicio 14: Transponer una matriz

*Enunciado: Leer una matriz de 3x3 y crear su matriz transpuesta (intercambiar filas por columnas). Mostrar ambas matrices.*

**Pseudocódigo:**

```text
(Algoritmo matriz_transpuesta
    
	Definir matriz, transpuesta Como Entero;
    Definir i, j Como Entero;
    Dimension matriz[3,3];
    Dimension transpuesta[3,3];

    Para i <- 1 Hasta 3 Con Paso 1 Hacer
        Para j <- 1 Hasta 3 Con Paso 1 Hacer
            Escribir Sin Saltar "Digite el valor [", i, ",", j, "]: ";
            Leer matriz[i,j];
        FinPara
    FinPara

    Para i <- 1 Hasta 3 Con Paso 1 Hacer
        Para j <- 1 Hasta 3 Con Paso 1 Hacer
            transpuesta[j,i] <- matriz[i,j];
        FinPara
    FinPara

    Escribir "Matriz original:";
    Para i <- 1 Hasta 3 Con Paso 1 Hacer
        Para j <- 1 Hasta 3 Con Paso 1 Hacer
            Escribir Sin Saltar matriz[i,j], "  ";
        FinPara
        Escribir "";
    FinPara

    Escribir "Matriz transpuesta:";
    Para i <- 1 Hasta 3 Con Paso 1 Hacer
        Para j <- 1 Hasta 3 Con Paso 1 Hacer
            Escribir Sin Saltar transpuesta[i,j], "  ";
        FinPara
        Escribir "";
    FinPara

FinAlgoritmo)
```

**Prueba de escritorio:** (Datos de entrada:
[ 1  2  3 ]
[ 4  5  6 ]
[ 7  8  9 ]
i	j	matriz[i,j]	   Se guarda en	      transpuesta queda
1	1	      1	     transpuesta[1,1]	   [1]
1	2	      2	     transpuesta[2,1]	   [1, / 2 ]
1	3	      3	     transpuesta[3,1]	   [1,  / 2, / 3, ]
2	1	      4	     transpuesta[1,2]	   [1, 4, / 2,  / 3, ]
2	2	      5	     transpuesta[2,2]	   [1, 4, / 2, 5, / 3,]
2	3	      6	     transpuesta[3,2]	   [1, 4, / 2, 5, / 3, 6, ]
3	1	      7	     transpuesta[1,3]	   [1, 4, 7 / 2, 5,/ 3, 6, ]
3	2	      8	     transpuesta[2,3]	   [1, 4, 7 / 2, 5, 8 / 3, 6, ]
3	3	      9	     transpuesta[3,3]	   [1, 4, 7 / 2, 5, 8 / 3, 6, 9])

#### Ejercicio 15: Contar números primos en una matriz

*Enunciado: Leer una matriz de 4x4 y contar cuántos de sus elementos son números primos. Mostrar el total.*

**Pseudocódigo:**

```text
(Algoritmo contar_primos

    Definir matriz Como Entero;
    Definir i, j, k, contador, divisores Como Entero;
    Dimension matriz[4,4];

    Para i <- 1 Hasta 4 Con Paso 1 Hacer
        Para j <- 1 Hasta 4 Con Paso 1 Hacer
            Escribir Sin Saltar "Digite el valor [", i, ",", j, "]: ";
            Leer matriz[i,j];
        FinPara
    FinPara

    contador <- 0;

    Para i <- 1 Hasta 4 Con Paso 1 Hacer
        Para j <- 1 Hasta 4 Con Paso 1 Hacer
            divisores <- 0;
            Para k <- 1 Hasta matriz[i,j] Con Paso 1 Hacer
                Si matriz[i,j] mod k = 0 Entonces
                    divisores <- divisores + 1;
                FinSi
            FinPara
            Si divisores = 2 Entonces
                contador <- contador + 1;
            FinSi
        FinPara
    FinPara

    Escribir "El total de numeros primos en la matriz es: ", contador;

FinAlgoritmo)
```

**Prueba de escritorio:** (Datos de entrada:
[ 2  4  7  9 ]
[ 1  3  15  8 ]
[ 5  11  6  13 ]
[ 10  17  12  0 ]

i	j	 matriz[i,j]	divisores	        ¿primo?	contador
1	1	      2	        2(1, 2)	              Sí	1
1	2	      4         3(1, 2, 4)   	      No	1
1	3	      7	        2(1, 7)	              Sí	2
1	4	      9	        3(1, 3, 9)	          No	2
2	1	      1	        1(1)	              No	2
2	2	      3         2(1, 3)	              Sí	3
2	3	      15	    4(1, 3, 5, 15)	      No	3
2	4	      8	        4(1, 2, 4, 8)	      No	3
3	1	      5	        2(1, 5)	              Sí	4
3	2	      11	    2(1, 11)	          Sí	5
3	3	      6	        4(1, 2, 3, 6)	      No	5
3	4	      13	    2(1, 13)	          Sí	6
4	1	      10	    4(1, 2, 5, 10)	      No	6
4	2	      17	    2(1, 17)	          Sí	7
4	3	      12	    6(1, 2, 3, 4, 6, 12)  No	7
4	4	      0	               0	          No	7)
 Asi sale en pantalla:
 El total de numeros primos en la matriz es: 7
---

## Reflexión final

*(Escribe aquí un párrafo sobre qué aprendiste al manejar arreglos y por qué crees que son importantes en la programación.)*
