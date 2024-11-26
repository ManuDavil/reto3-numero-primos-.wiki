
Inicio

PASO 1. Crear una lista de números naturales desde 2 hasta n.

PASO 2. Crear una lista vacía para almacenar números primos.

PASO 3. Repetir para cada número k en la lista (desde 2 hasta n):

  PASO 3.1. Crear una variable es_primo y asignar el valor verdadero.

  PASO 3.2. Repetir para cada número i desde 2 hasta la raíz cuadrada de k:

   PASO 3.2.1. Si el residuo de la división de k entre i es igual a 0:

   - Establecer es_primo como falso.

   - Terminar el bucle interno.

  PASO 3.3. Si es_primo sigue siendo verdadero, añadir k a la lista de números primos.

PASO 4. Imprimir la lista de números primos.

Fin


      n : entero
      i : entero

    inicio
      escribir("Ingrese un número entero n:")
     leer(n)   // Solicitar el valor de n
     i := 2    // Inicializar el contador en 2

     Mientras (i < n) hacer
       Si (modulo(n, i) == 0) entonces
         escribir(i, " es divisor de ", n)
       sino
         escribir(i, " no es divisor de ", n)
       Fin Si
       i := i + 1   // Incrementar el contador
     Fin Mientras
     fin