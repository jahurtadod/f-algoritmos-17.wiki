# Recursividad

Se conoce como un **método recursivo** a aquellos métodos que se llaman a sí mismos, ya sea de forma directa o indirecta.

De manera directa el método se llama a sí mismo en algún momento de su ejecución, mientras que de forma indirecta este llama a otro método, que a su vez puede hacer una llamada de vuelta al método recursivo.

### Características de un método recursivo
* El problema original se ha de poder reducir al mismo problema, pero a una versión ligeramente más sencilla o simple del mismo.
* Debe existir un caso base o una condición de parada.

En otras palabras, este concepto de la recursividad separa el problema en dos porciones más pequeñas es una forma del método “divide y vencerás”.

Se pueden producir muchas llamadas recursivas más, a medida que el método divide cada nuevo subproblema en dos piezas conceptuales. Para que la recursividad termine en un momento dado, cada vez que el método se llama a sí mismo con una versión más simple del problema original, la secuencia de problemas cada vez más pequeños debe converger en un caso base. En ese punto, el método reconoce el caso base y devuelve un resultado a la copia anterior del método. Después se origina una secuencia de retornos, hasta que la llamada al método original devuelve el resultado final al método que lo llamó.

Observemos un ejemplo de recursividad en java, donde se calcula el factorial del 0 al 10:
```java
public class CalculoFactorial {
    // declaración recursiva del método factorial
    public long factorial ( long numero ) {
        if ( numero <= 1 ) // evalúa el caso base
            return 1; // casos base: 0! = 1 y 1! = 1
        else // paso recursivo
            return numero * factorial( numero - 1 );
    } // fin del método factorial

    // imprime factoriales para los valores del 0 al 10
    public void mostrarFactoriales () {
        // calcula los factoriales del 0 al 10
        for ( int contador = 0; contador <= 10; contador++ )
            System.out.printf( "%d! = %d\n", contador, factorial( contador ) );
    } // fin del método mostrarFactoriales
} // fin de la clase CalculoFactorial
```

> La Recursividad permite programar algoritmos aparentemente complicados con un código simple y claro. A simple vista parece la forma más optima de dar solución a muchos problemas, pero hay que tener en cuenta que en ocasiones ralentizará el programa en exceso. Por lo que es necesario saber diferenciar cuando es útil y cuando no.




### Referencias

* Joyanes Aguilar, L., & Aguilar, L. J. (2003). Fundamentos de programación: algoritmos y estructura de datos y objetos.
* Deitel, P. J. D., Deitel, H. M., & Deitel, H. M. (2008). Java: cómo programar. Pearson Educación.
* Fernández, O. B. (2010). Introducción al lenguaje de programación Java. Universitat Jaume, España.
