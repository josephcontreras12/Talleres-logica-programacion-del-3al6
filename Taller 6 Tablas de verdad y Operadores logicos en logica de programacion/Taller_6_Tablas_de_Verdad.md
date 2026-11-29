# Taller: Tablas de Verdad y Operadores Lógicos en Lógica de Programación

**Asignatura:** Lógica de Programación

**Tema:** Operadores Booleanos y Tablas de Verdad

**Basado en:** Lógica de programación, Omar Iván Trejos Buriticá (Capítulo 4.4.3)

**Estudiante:** \[Nombre completo\]

**Fecha de entrega:** \[Fecha\]

## Parte 1: ¿Qué es una tabla de verdad?

*Resumen de media página sobre qué es una tabla de verdad y para qué sirve en lógica de programación (basado en el libro y en tu investigación). Cita al autor y explica los tres operadores: Y, O, NO.*

&#91;Escribe aquí tu resumen\]

## Parte 2: Ejercicios resueltos

*Para cada ejercicio: completa la tabla de verdad (V = Verdadero, F = Falso), escribe el pseudocódigo del algoritmo que evalúa la condición y redacta una breve conclusión indicando en qué casos la condición es Verdadera. Agrega o quita filas si lo necesitas.*

### Nivel Básico (operadores simples)

#### Ejercicio 1: Operador Y

**Condición:** `(edad >= 18) Y (tiene_licencia = Verdadero)`

**Tabla de verdad**

| edad >= 18 | tiene_licencia | Resultado final |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 2: Operador O

**Condición:** `(dia = "sábado") O (dia = "domingo")`

**Tabla de verdad**

| dia = "sábado" | dia = "domingo" | Resultado final |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 3: Operador NO

**Condición:** `NO (esta_lloviendo)`

**Tabla de verdad**

| esta_lloviendo | Resultado final |
| --- | --- |
|  |  |
|  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 4: Combinación de Y con NO

**Condición:** `(tengo_dinero) Y NO (esta_cerrado)`

**Tabla de verdad**

| tengo_dinero | esta_cerrado | NO (esta_cerrado) | Resultado final |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 5: Combinación de O con NO

**Condición:** `NO (tengo_tarea) O (es_fin_de_semana)`

**Tabla de verdad**

| tengo_tarea | es_fin_de_semana | NO (tengo_tarea) | Resultado final |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

### Nivel Intermedio (condiciones compuestas)

#### Ejercicio 6: Acceso a un sistema

**Condición:** `password_correcta Y NO (cuenta_bloqueada)`

**Tabla de verdad**

| password_correcta | cuenta_bloqueada | NO (cuenta_bloqueada) | Resultado final |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 7: Descuento en una tienda

**Condición:** `(compra_mayor_100 Y cliente_frecuente) O compra_mayor_200`

**Tabla de verdad**

| compra_mayor_100 | cliente_frecuente | compra_mayor_200 | compra_mayor_100 Y cliente_frecuente | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 8: Aprobación de un crédito

**Condición:** `(ingresos_mayores_1000 Y sin_deudas) O tiene_fiador`

**Tabla de verdad**

| ingresos_mayores_1000 | sin_deudas | tiene_fiador | ingresos_mayores_1000 Y sin_deudas | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 9: Validación de un triángulo

**Condición:** `(a + b > c) Y (a + c > b) Y (b + c > a)`

**Tabla de verdad**

| a + b > c | a + c > b | b + c > a | Resultado final |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

*Puedes simplificar la tabla si lo consideras conveniente.*

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 10: Clasificación de un número

**Condición:** `(es_positivo Y es_par) O (es_negativo Y es_impar)`

**Tabla de verdad**

| es_positivo | es_par | es_negativo | es_impar | es_positivo Y es_par | es_negativo Y es_impar | Resultado final |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

### Nivel Avanzado (aplicación en algoritmos)

#### Ejercicio 11: Sistema de inicio de sesión con múltiples condiciones

**Condición:** `usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado)`

**Tabla de verdad**

| usuario_correcto | password_correcta | cuenta_bloqueada | correo_verificado | telefono_verificado | Resultado final |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

*Con 5 variables la tabla completa tiene muchas filas: puedes agrupar variables (por ejemplo, correo_verificado O telefono_verificado en una sola columna) o agregar las filas que necesites.*

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 12: Elegibilidad para una beca

**Condición:** `(promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones)`

**Tabla de verdad**

| promedio_ge_8_5 | sin_reprobadas | promedio_ge_9_0 | tiene_publicaciones | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 13: Control de acceso a una sala VIP

**Condición:** `(tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores))`

**Tabla de verdad**

| tiene_invitacion | es_mayor | es_socio | acompanado_menores | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 14: Validación de una contraseña segura

**Condición:** `longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial`

**Tabla de verdad**

| longitud_ok | tiene_mayuscula | tiene_numero | tiene_especial | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 15: Sistema de alerta de temperatura

**Condición:** `(temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte)`

**Tabla de verdad**

| temp_mayor_40 | humedad_mayor_80 | temp_menor_0 | viento_fuerte | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

## Reflexión final

*Un párrafo sobre qué aprendiste al construir tablas de verdad y por qué crees que son importantes para escribir condiciones en algoritmos.*

&#91;Escribe aquí tu reflexión\]
