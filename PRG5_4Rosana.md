```java
package T5;
//Escribe un programa que lee secuencias de 50 números almacenándolos en un vector Numeros y los imprime en orden inverso.
//Rosana
import java.util.*;

public class PGR5_4 
{




	//Para ordenar los números hacemos el algoritmo de la burbuja
	public static void OrdenInverso(int[] array , int POSICIONES) {	
	for (int i = POSICIONES-1; i >=0; i--)
		 System.out.println(" Posicion " +i + " valor " +array[i]);

	}
	
	
	
	public static void main(String []args)
	{
	final int POSICIONES = 50;
	//Inicializamos la array
	int[] array = new int[POSICIONES];
	
	//Rellenamos la array
	for(int i=0; i<POSICIONES; i++)
	{
		array[i]= (int) (Math.random()*100 + 7);
	}
	
	OrdenInverso(array, POSICIONES);
	
		
		
		
		
		
	}
	
	
}



```