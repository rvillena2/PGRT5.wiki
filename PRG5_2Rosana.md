```java

package T5;
import java.util.*;

//A partir del vector anterior, cargado y ordenado, solicitar dos números por teclado y mostrar los elementos del vector que estén comprendidos entre dos valores introducidos, que deberán ser validados
public class PGR5_2 {

	
	//Para ordenar los números hacemos el algoritmo de la burbuja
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

	//Ordenamos las posiciones
		burbuja(array);
		
	//Pedimos dos valores de referencia
	System.out.println("Introduce el primer valor de referencia");
	int ref1 = teclado.nextInt();
	System.out.println("Introduce el segundo valor de referencia");
	int ref2 = teclado.nextInt();	
	
	//Si ref1 es mayor a ref2, cambiamos los valores
	if(ref1>ref2)
	{
		int aux = ref1;
		ref1 = ref2;
		ref2 = aux;
	}

		
	//Mostrar números entre dos valores introducidos
	for (int i=0; i<array.length; i++) {
		if(array[i]>=ref1 && array[i]<=ref2)
		{
			System.out.println("La posicion " +i +" contiene el valor " +array[i]);
		}
		else if (ref1==ref2){
			System.out.println("Los valores de referencia son iguales");
		}
		else if (ref1> array[i] || ref2>array[i]) {
			System.out.println("Los valores de referencia son incompatibles con los de la array");
		}
		
		
		
	}
		
		
	}

}



```