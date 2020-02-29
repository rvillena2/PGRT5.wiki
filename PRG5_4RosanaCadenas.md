```java
package CADENAS;
import java.util.*;
//Rosana
//Contar cuantas veces se encuentra una subcadena dentro de una cadena.

public class PGR5_4RosanaC 
{

	public static void main(String[] args) 
	{
		Scanner teclado= new Scanner(System.in);
		boolean encontrado=false;
		int nVeces=0;
		
		System.out.println("Este programa cuenta cuantas veces se encuentra una subcadena dentro de una cadena. \n Introduce la cadena");
		String cadena= teclado.nextLine();
		System.out.println("Introduce la subcadena a buscar");
		String subcadena= teclado.nextLine();
		
		int longitudSubcadena = subcadena.length();
		
		for(int i=0; i<cadena.length(); i++)
		{
			//Comprobamos que la longitud de la subcadena no sea mayor a la cadena
			if(i + longitudSubcadena <= cadena.length()) {
				String aux = cadena.substring(i, i + longitudSubcadena);
				if(aux.contentEquals(subcadena)) {
					nVeces++;
				}
			}
		}
		System.out.println("La subcadena " +subcadena +" aparece " +nVeces +" veces en " +cadena );
		}
	}

```