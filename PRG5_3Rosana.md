```java

package T5;

import java.util.Scanner;

//Se dispone de un vector de enteros de 15 elementos, de los cuales solo están con datos las 8 primeras posiciones. Los datos almacenados en el vector están ordenados de forma creciente. Se pide solicitar un número entero al usuario y colocarlo en el lugar que le corresponda del vector, para que se mantenga el orden y sin quitar ningún elemento anterior.
public class PGR5_3Rosana {
	
	//inserción directa
	
	public static void insercionDirecta(int []array)
	{
	int i, j, aux;
		for(i = 1; i <9; i++){ 
		aux = array[i];
		j = i;
			while (j > 0 && aux < array[j-1]) 
			{
				array[j] = array[j-1];
				j--;
			}
			array[j] = aux;
		} 
	}
	
	public static void main (String args[]) 
	{
		Scanner teclado = new Scanner (System.in);
		//Declaramos array de 15 elementos con 8 
		int array [] = new int[15];
		
		//Para meter los números en las posiciones hacemos un for 
		for (int index=0; index<8; index++) {
			System.out.println("Introduce un valor");
			int valor = teclado.nextInt();
			array[index] = valor;
		}
		
		System.out.println("Introduzca el valor a insertar");
		int nuevoValor = teclado.nextInt();
		
		//insercionDirecta(array);
		//Añadimos el nuevo valor a la array
		array[8]= nuevoValor;
		insercionDirecta(array);
		
		for (int i=0; i<array.length; i++) {
			System.out.println("posicion "  +i + " contiene " + array[i]);
		}
				
		
		
		
		
		
	}
}

```