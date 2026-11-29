# Taller 4: Tipos de Datos en Lógica de Programación

**Asignatura:** Lógica de Programación

**Tema:** Variables y Tipos de Datos

**Basado en:** Lógica de programación, Omar Iván Trejos Buriticá (Capítulo 3)

**Estudiante:** \[Joseph Matius Contreras Malaver\]

**Fecha de entrega:** \[28/11/2026\]

## Parte 1: Importancia de los tipos de datos

*Resumen de media página sobre la importancia de los tipos de datos en la lógica de programación (basado en el libro y en tu investigación). Cita al autor y explica la diferencia entre los tipos Entero, Real, Carácter, Lógico y Cadena.*

RTA:En la construcción de algoritmos, los tipos de datos cumplen una función que va más allá de una simple formalidad: determinan qué operaciones tienen sentido sobre un valor, cuánta memoria ocupa y qué resultados puede producir una expresión. Luis Joyanes Aguilar, en Fundamentos de programación: algoritmos, estructuras de datos y objetos, señala que todo dato que procesa un computador debe tener asociado un tipo, ya que este define el conjunto de valores que puede tomar y las operaciones que se pueden realizar con ellos (Joyanes Aguilar, 2008). Sin esa noción, un algoritmo podría intentar sumar una palabra con un número o comparar un valor lógico con un texto, errores que en pseudocódigo pasan desapercibidos pero en un lenguaje real impiden que el programa compile o producen resultados absurdos.
La diferencia entre los tipos básicos se resume así:

El tipo Entero representa números sin parte decimal, positivos, negativos o el cero (…, -2, -1, 0, 1, 2, …). Se emplea para contar, indexar arreglos o representar cantidades discretas, como el número de estudiantes de un curso.

El tipo Real representa números con parte decimal (3.14, -0.5, 2.0). Sirve para medidas, promedios, precios o cualquier valor que admita fracciones. Un mismo valor puede pertenecer a ambos tipos —el 5 se escribe igual como entero o como real—, pero internamente se almacenan distinto y las operaciones pueden comportarse diferente.

El tipo Carácter almacena un único símbolo: una letra, un dígito o un signo ('A', '7', '#'). Ocupa un solo espacio y se usa cuando el dato es una unidad mínima de texto, no una palabra completa.

El tipo Lógico (o booleano) solo admite dos valores: verdadero y falso. Es el tipo propio de las condiciones y banderas, como la variable encontrado que usaste en el ejercicio de buscar en la matriz.

El tipo Cadena es una secuencia de caracteres ("Hola mundo", "Juan Pérez"), útil para nombres, direcciones o mensajes. A diferencia del carácter, puede tener longitud variable y sus operaciones típicas son la concatenación y la comparación, no la aritmética.

En síntesis, comprender los tipos de datos es comprender qué puede hacerse con la información. Un algoritmo correcto no solo resuelve el problema: respeta la naturaleza de cada dato, y esa disciplina empieza por elegir bien el tipo de cada variable.

La diferencia esencial entre los cinco, entonces, no está en lo que guardan sino en cómo se interpreta y qué se puede hacer con cada uno: los numéricos admiten cálculos, los lógicos solo dos estados, y el carácter y la cadena solo manipulación de texto



## Parte 2: Ejercicios resueltos

*Para cada ejercicio: responde las preguntas, justifica el tipo de dato de cada variable, escribe el pseudocódigo completo (declaración de variables, Inicio y Fin) y, opcionalmente, una prueba de escritorio.*

### Ejercicio 1: Calcular el área de un triángulo

**Enunciado:** Leer la base y la altura de un triángulo y calcular su área (base × altura / 2).

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para la base y la altura? ¿Entero o Real? ¿Por qué?
RTA:Real. Porque una medida puede tener decimales (por ejemplo, base = 4.5 cm o altura = 7.25 cm)
2. ¿Qué tipo de dato usarías para el área?
RTA:Real. Porque el resultado de base × altura / 2 casi nunca es un número exacto; al dividir entre 2 aparecen fracciones (4.5 × 3 / 2 = 6.75)
   

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
|   base   |  real        | Es una medida de longitud que puede tener decimales.           |
|   base   |  real        | Es una medida de longitud que puede tener decimales
|   base   |  real        | El resultado de (base × altura) / 2 puede ser decimal
**Pseudocódigo**

```
Algoritmo area_triangulo
	
   Definir base, altura, area Como Real;
	Escribir "Digite la base del triangulo:";
	Leer base;
	Escribir "Digite la altura del triangulo:";
	Leer altura;
	area <- (base * altura) / 2;
	Escribir "El area del triangulo es: ", area;

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 2: Determinar si un número es positivo

**Enunciado:** Leer un número y determinar si es positivo. Mostrar un mensaje.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el número? ¿Entero o Real? ¿Por qué?

   RTA:Real. Porque el enunciado no especifica que el número deba ser entero, así que podría ingresar un número con decimales, como 3.7 o -0.5. Al usar Real, puedo trabajar tanto con números enteros como con decimales sin ningún problema.
2. ¿Necesitas una variable lógica? ¿Para qué?

   RTA:No. Porque puedo poner la condición numero > 0 directamente en el Si, y así el programa puede comprobar si el número es positivo sin necesidad de guardar ese resultado en otra variable. No veo necesario crear una variable adicional para algo que puedo comprobar directamente.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| numero  | real | Es el valor que digita el usuario y puede tener decimales. |

**Pseudocódigo**

```
Algoritmo numero_positivo
	
   Definir numero Como Real;
	Escribir "Digite un numero:";
	Leer numero;
	Si numero > 0 Entonces
		Escribir "El numero es positivo";
	SiNo
		Escribir "El numero no es positivo";
	FinSi

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 3: Convertir una letra a mayúscula

**Enunciado:** Leer una letra minúscula y convertirla a mayúscula usando el código ASCII (restar 32).

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para la letra?

  RTA:Carácter, porque lo que se lee es una letra y no un número. Para restar 32 uso otra variable de tipo Entero que guarde el código ASCII de esa letra.
  
2. ¿Qué pasa si el usuario ingresa un número en lugar de una letra?

   RTA:Si es un carácter como '5', el programa lo toma igual como un carácter, pero al restarle 32 a su código ASCII (53) da 21, que no es una letra sino un símbolo de control. El resultado sale mal. Para evitarlo, reviso antes que el código esté entre 97 ('a') y 122 ('z'), y si no, muestro un mensaje de error.


**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| letra| caracter | Es la letra minúscula que digita el usuario. |
|codigo| entero      |   Guarda el código ASCII de la letra, que es un número entero               |
|mayuscula| caracter  |  Guarda la letra ya convertida a mayúscula            |
**Pseudocódigo**
```
Algoritmo letra_mayuscula
	
   Definir letra, mayuscula Como Caracter;
	Definir codigo Como Entero;
	Escribir "Digite una letra minuscula:";
	Leer letra;
	codigo <- ASCII(letra);
	Si codigo >= 97 Y codigo <= 122 Entonces
		codigo <- codigo - 32;
		mayuscula <- CARACTER(codigo);
		Escribir "La letra en mayuscula es: ", mayuscula;
	SiNo
		Escribir "Error: no digito una letra minuscula";
	FinSi

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 4: Calcular el promedio de tres notas

**Enunciado:** Leer tres notas (pueden tener decimales) y calcular su promedio.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para las notas? ¿Entero o Real? ¿Por qué?
 RTA: Real, porque el enunciado dice que las notas pueden tener decimales, como 3.5 o 4.2. Si usara Entero se perderían los decimales y el promedio saldría mal.

2. ¿Qué tipo de dato usarías para el promedio?
 RTA: Real también. Aunque las notas fueran enteras, al dividir la suma entre 3 puede dar decimales. Por ejemplo, 3, 4 y 4 da 3.67.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| nota1 |  Real|  Primera nota, puede tener decimales|
| nota2| Real |Segunda nota, puede tener decimales. |
| nota3|Real |Tercera nota, puede tener decimales. | 
| promedio |Real |El resultado de la división puede ser decimal.|
**Pseudocódigo**

```
Algoritmo promedio_tres_notas
	
   Definir nota1, nota2, nota3, promedio Como Real;
	Escribir "Digite la primera nota:";
	Leer nota1;
	Escribir "Digite la segunda nota:";
	Leer nota2;
	Escribir "Digite la tercera nota:";
	Leer nota3;
	promedio <- (nota1 + nota2 + nota3) / 3;
	Escribir "El promedio es: ", promedio;

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 5: Validar si un usuario puede votar

**Enunciado:** Leer la edad de una persona y determinar si puede votar (mayor o igual a 18 años). Mostrar un mensaje.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para la edad? ¿Entero o Real? ¿Por qué?

   RTA:Entero, porque la edad se cuenta en años completos, como 17 o 18. No hace falta usar decimales.
2. ¿Necesitas una variable lógica? ¿Para qué?

   RTA:No la necesito. Con el `Si edad >= 18` ya sé si puede votar o no y muestro el mensaje, entonces no hace falta guardar ese resultado en otra variable.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| edad | Entero | La edad se mide en años completos, sin decimales. |

**Pseudocódigo**

```
Algoritmo puede_votar
	
   Definir edad Como Entero;
	Escribir "Digite su edad:";
	Leer edad;
	Si edad >= 18 Entonces
		Escribir "Puede votar";
	SiNo
		Escribir "No puede votar";
	FinSi

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 6: Concatenar nombre y apellido

**Enunciado:** Leer el nombre y el apellido de una persona y mostrar el nombre completo.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el nombre y el apellido? ¿Carácter o Cadena? ¿Por qué?

   RTA:Cadena, porque un nombre como "Miller" tiene varias letras. El tipo Carácter solo guarda una letra, entonces no alcanzaría.
   RTA: Se unen con el operador `+` o con la función `Concatenar()`. Hay que agregar un espacio (" ") en el medio, si no el nombre y el apellido salen pegados.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| nombre | Cadena | Guarda el nombre, que tiene varias letras. |
| apellido | Cadena | Guarda el apellido, que tiene varias letras. |
| nombreCompleto | Cadena | Guarda el nombre y el apellido unidos. |


**Pseudocódigo**

```
Algoritmo nombre_completo
	
   Definir nombre, apellido, nombreCompleto Como Cadena;
	Escribir "Digite su nombre:";
	Leer nombre;
	Escribir "Digite su apellido:";
	Leer apellido;
	nombreCompleto <- nombre + " " + apellido;
	Escribir "Su nombre completo es: ", nombreCompleto;

FinAlgoritmo

```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 7: Diferencia entre aritmética entera y real

**Enunciado:** Realizar las siguientes operaciones y mostrar los resultados: a = 10 / 3 (con variables enteras) y b = 10.0 / 3.0 (con variables reales).

**Respuestas a las preguntas**

1. ¿Qué diferencia hay entre los resultados?

   RTA:Con enteros, `a` da 3. Con reales, `b` da 3.3333... (con decimales). El resultado con reales es más exacto.
2. ¿Por qué ocurre esta diferencia?

   RTA:Porque una variable Entero solo guarda números sin decimales. Cuando 10 / 3 da 3.3333, la parte decimal se pierde y queda solo el 3. En cambio, una variable Real sí guarda los decimales, entonces el resultado queda completo.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| x, y | Entero | Guardan el 10 y el 3 para la división con enteros. |
| a | Entero | Guarda el resultado de x / y, sin decimales. |
| m, n | Real | Guardan el 10.0 y el 3.0 para la división con reales. |
| b | Real | Guarda el resultado de m / n, con decimales. |
**Pseudocódigo**

```
Algoritmo division_entera_real
	
   Definir x, y, a Como Entero;
	Definir m, n, b Como Real;
	x <- 10;
	y <- 3;
	a <- x / y;
	m <- 10.0;
	n <- 3.0;
	b <- m / n;
	Escribir "Division con enteros: ", a;
	Escribir "Division con reales: ", b;

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 8: Calcular el salario neto

**Enunciado:** Leer el salario bruto de un empleado y el porcentaje de descuento (ej: 0,10 para 10%). Calcular y mostrar el salario neto.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el salario y el descuento? ¿Entero o Real? ¿Por qué?

RTA:Real para los dos. El descuento es un decimal como 0.10, entonces no puede ser Entero. El salario también lo dejo Real porque puede tener centavos y porque al multiplicarlo por el descuento el resultado sale con decimales.

2. ¿Qué pasa si el descuento se ingresa como entero (ej: 10 en lugar de 0.10)? ¿Cómo lo corregirías?

RTA:El programa multiplicaría el salario por 10 en vez de por 0.10, y el descuento sería 10 veces el salario. El salario neto saldría negativo. Lo corregiría con un `Si`: si el descuento es mayor que 1, lo divido entre 100 para pasarlo a decimal (10 pasa a ser 0.10).


**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| salarioBruto | Real | Puede tener decimales. |
| descuento | Real | Es un porcentaje en decimal, como 0.10. |
| valorDescuento | Real | Es el dinero que se descuenta, puede tener decimales. |
| salarioNeto | Real | Es el resultado de restar el descuento al salario bruto. |

**Pseudocódigo**

```
Algoritmo salario_neto
	
   Definir salarioBruto, descuento, valorDescuento, salarioNeto Como Real;
	Escribir "Digite el salario bruto:";
	Leer salarioBruto;
	Escribir "Digite el porcentaje de descuento (ej: 0.10 para 10%):";
	Leer descuento;
	Si descuento > 1 Entonces
		descuento <- descuento / 100;
	FinSi
	valorDescuento <- salarioBruto * descuento;
	salarioNeto <- salarioBruto - valorDescuento;
	Escribir "El salario neto es: ", salarioNeto;

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 9: Determinar si un carácter es una vocal

**Enunciado:** Leer un carácter y determinar si es una vocal (a, e, i, o, u). Mostrar un mensaje.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el carácter?

  RTA:Carácter, porque solo se lee una letra. No necesito una cadena porque no hay que guardar una palabra.

2. ¿Cómo compararías el carácter con las vocales?

   RTA:Comparo la letra con cada vocal usando el operador `=` y los uno con `O`. Así, si la letra es igual a cualquiera de las cinco, la condición se cumple y es vocal.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| letra | Carácter | Guarda la letra que digita el usuario. |

**Pseudocódigo**

```
Algoritmo es_vocal
	
   Definir letra Como Caracter;
	Escribir "Digite una letra:";
	Leer letra;
	Si letra = "a" O letra = "e" O letra = "i" O letra = "o" O letra = "u" Entonces
		Escribir "La letra es una vocal";
	SiNo
		Escribir "La letra no es una vocal";
	FinSi

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 10: Calcular el factorial de un número

**Enunciado:** Leer un número entero positivo y calcular su factorial (ej: 5! = 120). Mostrar el resultado.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el número y el factorial? ¿Entero o Real? ¿Por qué?

   RTA:El número lo dejo Entero, porque el factorial solo se calcula con enteros positivos. El factorial en teoría también es un entero, pero lo declaro Real porque crece muy rápido y un Entero se queda corto con números grandes (ver la pregunta 2).

2. ¿Qué pasa si el número es muy grande? ¿Qué tipo de dato usarías para evitar el desbordamiento?

   RTA:El factorial crece muy rápido. Por ejemplo, 12! es 479.001.600, pero 13! ya da 6.227.020.800, que no cabe en un entero normal (el máximo es de unos 2.147 millones). Entonces el resultado sale mal o negativo. Para evitarlo uso Real, que aguanta números más grandes, o un entero largo si el lenguaje lo tiene.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| numero | Entero | El factorial se calcula con enteros positivos. |
| i | Entero | Es el contador del ciclo, va de 1 hasta el número. |
| factorial | Real | Guarda el resultado, que crece muy rápido y puede desbordar un Entero. |


**Pseudocódigo**

```
Algoritmo factorial_numero
	
   Definir numero, i Como Entero;
	Definir factorial Como Real;
	Escribir "Digite un numero entero positivo:";
	Leer numero;
	Si numero >= 0 Entonces
		factorial <- 1;
		Para i <- 1 Hasta numero Con Paso 1 Hacer
			factorial <- factorial * i;
		FinPara
		Escribir "El factorial de ", numero, " es: ", factorial;
	SiNo
		Escribir "Error: el numero debe ser positivo";
	FinSi

FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

## Reflexión final

*Un párrafo sobre qué aprendiste al elegir tipos de datos y por qué crees que es importante hacerlo correctamente antes de programar.*

RTA:En este taller aprendí que elegir el tipo de dato no es un detalle menor, porque de esa decisión depende que el programa arroje el resultado correcto. Antes pensaba que un número era simplemente un número, pero ahora entiendo que un Entero y un Real se comportan de forma distinta: por ejemplo, 10 / 3 da 3 con enteros y 3.33 con reales. También aprendí que no siempre hace falta declarar una variable lógica, ya que a veces la comparación puede escribirse directamente en la condición del Si. En ejercicios como el promedio, el salario neto y el factorial comprobé que una mala elección me habría dado resultados equivocados o incluso un desbordamiento. Por eso considero que vale la pena pensarlo bien antes de empezar a programar: así se evitan errores que después son difíciles de rastrear, y el algoritmo queda más claro y ordenado.
