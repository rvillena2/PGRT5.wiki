```java
package CADENAS;

import java.util.*;

// Ingresar una cadena y determinar cuantas palabras se encuentran en la cadena. Cada palabra se separa por medio de un espacio en blanco.
//Rosana
public class PGR5_6RosanaC 
{

	public static void main(String[] args) 
	{
		
		Scanner teclado= new Scanner(System.in);
		int palabras =0;
		System.out.println("Introduce la cadena");
		String frase= teclado.nextLine();
		
		for(int i=0; i<frase.length(); i++)
		{
			if(Character.isWhitespace(i)) 
			{
				palabras++;
			}
		}
		palabras+=1;
		System.out.println("La expresión contiene " +frase +" contiene " +palabras +" palabras.");
	}

}


```