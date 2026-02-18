# Taller Evaluativo Kotlin 

Nombre: Brayan Sanchez\
Asignatura: Programación para Dispositivos Móviles\
Universidad: Universidad de Caldas\
Año: 2026

------------------------------------------------------------------------
 Evidencia de Comprensión (Cuestionario)

Sección A --- Kotlin Básico

 1. Diferencia entre val y var

En Kotlin, `val` se usa para declarar variables inmutables, es decir,
que no pueden cambiar su valor después de asignarse.\
`var` permite reasignación del valor.

Ejemplo: val nombre = "Brayan" var edad = 21 edad = 22

------------------------------------------------------------------------
 2. Interpolación de Strings

Es la forma de insertar variables dentro de un texto usando `$`.

Ejemplo: val ciudad = "Manizales" println("Vivo en \$ciudad")

------------------------------------------------------------------------
 3. ¿Qué es una función?

Una función es un bloque de código reutilizable que realiza una tarea
específica.\
Permite evitar repetir código y hace que el programa sea más organizado
y mantenible.

------------------------------------------------------------------------
 4. Función que retorna valor vs Unit

Una función que retorna valor devuelve un dato específico.\
Una función que retorna `Unit` no devuelve nada explícitamente.

------------------------------------------------------------------------
 5. ¿Qué es un tipo de dato?

Es la clasificación del tipo de valor que puede almacenar una variable.\
Ejemplos: Int, Double, String, Boolean.

------------------------------------------------------------------------
 6. ¿Por qué dividir en funciones pequeñas?

Porque mejora la organización, facilita la lectura y hace más fácil
detectar errores.

------------------------------------------------------------------------
 Sección B --- Condicionales

 7. Clasificación de nota

Se puede usar `when` para mayor claridad:

fun clasificarNota(nota: Int): String { return when { nota \>= 90 -\>
"A" nota in 80..89 -\> "B" nota in 70..79 -\> "C" else -\> "D" } }

------------------------------------------------------------------------
 8. ¿Cuándo usar when?

Cuando hay múltiples condiciones relacionadas. Es más limpio y legible
que muchos if/else.

------------------------------------------------------------------------
9. If como expresión

En Kotlin, `if` puede devolver un valor.

val estado = if (edad \>= 18) "Mayor" else "Menor"

------------------------------------------------------------------------
 Sección C --- Nullabilidad
 10. Diferencia entre String y String?

`String` no puede ser null.\
`String?` sí puede ser null.

------------------------------------------------------------------------
 11. Safe Call (?.)

Permite ejecutar algo solo si la variable no es null.

val texto: String? = null println(texto?.length)

------------------------------------------------------------------------
 12. Operador Elvis (?:)

Permite asignar un valor por defecto si es null.

val nombre: String? = null val resultado = nombre ?: "Invitado"

------------------------------------------------------------------------
 13. Operador !!

Fuerza a que algo no sea null. Puede causar NullPointerException si
realmente es null.

------------------------------------------------------------------------
 Sección D --- Programación Orientada a Objetos

 14. Clase vs Objeto

Una clase es una plantilla.\
Un objeto es una instancia concreta de esa clase.

------------------------------------------------------------------------
 15. Propiedades y métodos

Propiedades: características (nombre, precio, edad).\
Métodos: acciones o comportamientos (vender(), saludar()).

------------------------------------------------------------------------
 16. Ventaja de POO

Permite organizar mejor el código agrupando datos y comportamientos
relacionados, haciendo el sistema más escalable.

------------------------------------------------------------------------
Sección E --- Lambdas

17. ¿Qué es una lambda?

Es una función anónima que puede almacenarse en una variable o pasarse
como parámetro.

val doble: (Int) -\> Int = { x -\> x \* 2 }

------------------------------------------------------------------------
 18. Función de orden superior

Es una función que recibe otra función como parámetro.

------------------------------------------------------------------------
 19. Diferencia entre pasar lambda y llamar función

Pasar una lambda significa enviar el comportamiento como argumento.\
Llamar una función significa ejecutarla directamente.

------------------------------------------------------------------------
 Sección F --- Integración
 20. Modelar Usuario con cupón opcional

Crearía una clase Usuario con una propiedad `cupon: String?`.\
Usaría condicionales para validar el cupón y operadores seguros para
evitar errores null.

------------------------------------------------------------------------

 21. Decisiones para legibilidad

-   Usar nombres descriptivos.
-   Dividir el código en funciones pequeñas.
-   Comentar la lógica importante.

------------------------------------------------------------------------

 22. Errores comunes en principiantes

-   No manejar correctamente la nullabilidad.
-   Escribir todo el código dentro de main().

------------------------------------------------------------------------

 23. Ventaja de la nullabilidad en Kotlin

Reduce errores en tiempo de ejecución al obligar a pensar si un valor
puede ser null.

------------------------------------------------------------------------

24. Función con lista y lambda

Se puede crear una función que reciba una lista y un criterio para
filtrar o contar elementos.

------------------------------------------------------------------------

25. Reflexión personal

El concepto más valioso para mí fue la nullabilidad, porque ayuda a
prevenir errores comunes y hace que el código sea más seguro.
