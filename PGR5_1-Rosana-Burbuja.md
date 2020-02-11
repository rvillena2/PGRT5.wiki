```java
package T5;
import java.util.*;
public class PGR5_1 {
		
	
	//Para comparar los números hacemos el algoritmo de la burbuja
		public static void burbuja(int[] array) {
	        int i, j, aux;
	        for (i = 0; i < array.length - 1; i++) {
	            for (j = 0; j < array.length - i - 1; j++) {
	                if (array[j + 1] < array[j]) {
	                    aux = array[j + 1];
	                    array[j + 1] = array[j];
	                    array[j] = aux;
	                }
	            }
	        }
	}
		
		
		
	public static void main(String[] args) {
		Scanner teclado = new Scanner(System.in);
		
		int [] array = new int[7];
		
		//Para meter los números en las posiciones hacemos un for 
		for (int index=0; index<array.length; index++) {
			System.out.println("Introduce un valor");
			int valor = teclado.nextInt();
			array[index] = valor;
		}

		burbuja(array);
		
		
		for (int index=0; index<array.length; index++) {
			System.out.println("posicion "  + index + " contiene " + array[index]);
		
		}
		
	}

}




```