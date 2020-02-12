```java
package T5;
import java.util.*;
// Realiza un programa que lee 20 números reales y saca por pantalla aquellos que sean mayores que la media.
public class PGR5_5 {

	public static void main(String[] args) {
	Scanner teclado = new Scanner (System.in);
	//declaramos el array
	int array [] = new int [20];
	int suma=0;
	float media=0;
	for(int i=0; i<array.length; i++)
	{
		System.out.println("Introduce un valor ");
		int valor = teclado.nextInt();
		array[i]= valor;
		suma+= valor;	
		media = suma / array.length;
	}
	
	
	System.out.println("La media es" +media);
	for(int i=0; i<array.length; i++) {
	if (array[i]>media)
			System.out.println("La posición " +i +" tiene el valor de " +array[i]);
	}
	}
}



```