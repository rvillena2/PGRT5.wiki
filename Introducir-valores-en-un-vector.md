```java

package T5;
import java.util.*;
public class PGR5_1 {

public static void main(String[] args) {
Scanner teclado = new Scanner(System.in);

int [] array = new int[7];

//Para meter los números en las posiciones hacemos un for
for (int index=0; index<array.length; index++) {
	System.out.println("Introduce un valor");
	int valor = teclado.nextInt();
	array[index] = valor;
}

//Hacemos un for para imprimir los resultados
for (int index=0; index<array.length; index++) {
System.out.println("posicion "  + index + " contiene " + array[index]);
}

}

}
```