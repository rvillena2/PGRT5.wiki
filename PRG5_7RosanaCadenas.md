```java
//Leer una frase y encontrar la palabra de mayor longitud. El programa debe imprimir la palabra como el número de caracteres de la misma
//Rosana

import java.util.*;
public class PGR5_7RosanaC 
{

	public static void main(String[] args) 
	{
		Scanner teclado=new Scanner(System.in);
		
		System.out.println("Este programa lee una frase y encuentra la palabra de mayor longitud");
		String frase= teclado.nextLine();
		String substring="";
		String subcadena="";
		int longPalabra=0;
		//creamos array de strings
		String[] palabra= null;
		
		//Método que separa por espacios, devuelve array de strings
		palabra=frase.split(" ");
		//recorremos el array
		for(int j=0; j<palabra.length;j++)
		{
			if(palabra[j].length()>longPalabra)
			{
				longPalabra= palabra[j].length();
				subcadena=palabra[j];
			}
		}
		System.out.println("Para la frase " +frase +" la palabra más larga es " +subcadena +" con una longitud de " +longPalabra +" caracteres");
	}

}




```