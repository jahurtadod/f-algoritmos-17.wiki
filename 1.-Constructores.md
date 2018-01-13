# Constructores

Los constructores de una clase tienen una tarea especial que realizar: su responsabilidad es poner cada objeto de esa clase en un estado adecuado para que pueda ser usado una vez que haya sido creado.

> Esta operación se denomina inicialización. 

Uno de los rasgos distintivos de los constructores es que tienen el mismo nombre que la clase en la que son definidos, en este caso MaquinaDeBoletos. En Java se requiere llamar al constructor para cada objeto creado. Donde al momento de escribir **new** se esta llamando al constructor de la clase para realizar la inicialización. 

```java
public class MaquinaDeBoletos 
{ 
    Se omitieron los campos 
    /** 
    * El Código muestra el constructor de la clase MaquinaDeBoletos.
    */ 
    public MaquinaDeBoletos (int precioDelBoleto) { 
        precio = precioDelBoleto; 
        saldo = 0; 
        total = 0; 
    } 
    Se omitieron los métodos 
}
```
Al igual que los métodos, los constructores también pueden recibir parámetros como se observa en el ejemplo el constructor recibe un valor entero precioDelBoleto. No obstante, una importante diferencia entre los constructores y los métodos es que los constructores no pueden devolver valores, por lo cual no pueden especiﬁcar un tipo de valor de retorno (ni siquiera void).

Cabe mencionar que el compilador de Java de manera predeterminada, proporciona un constructor predeterminado el mismo que carece de parámetros, en cualquier clase que no incluya un constructor en forma explícita.

### Referencias

* Barnes, D. J., & Kölling, M. (2007). Programación orientada a objetos con Java. MANEJO EFICIENTE DEL TIEMPO.
* Deitel, H. M., & Deitel, P. J. (2004). Cómo programar en Java. Pearson Educación.

