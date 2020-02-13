```java
//No funciona bien
package T5;

import java.util.Scanner;

//Programa que lea un número positivo de 10 cifras y compruebe si es capicua utilizando un vector de números enteros de 10 componentes. Valida la entrada. 
//Rosana

public class PGR5_6Rosana {

	public static void esCapicua(long []array, long num) 
	{
		boolean capicua= false;
		double aux=num;
		for (int i=0; i<array.length/2 && array[i]!= array.length-i; i++) 
		{
			capicua=true;	
			System.out.println("No es capicúa.");
		}
	
			System.out.println("Es capicúa");
		}
		

	public static void main(String[] args) {
		Scanner teclado= new Scanner(System.in);
		final int MAX=10;
		long numero;
		//array
		long array[]= new long[MAX];
		//pedimos el número
		System.out.println("Introduce un número de 10 cifras");
		long num = teclado.nextLong();
		long aux=num;
		for (int i =0; aux!=0 ;i++)
		{
			long cifras=aux%10;
			array[i]= cifras;
			aux=aux/10;
		}


		for(int i=0; i<array.length; i++) {
			
					System.out.println("La posición " +i +" tiene el valor de " +array[i]);
			}
		
		esCapicua(array, num);
	
		
	
	}

}

```