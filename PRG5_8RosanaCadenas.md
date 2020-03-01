```java 
import java.util.*;
//Rosana
//8. Ingresar una cadena de caracteres y obtener otra con todos los caracteres de las  posiciones impares de la cadena   

public class PGR5_8RosanaC 
{

	public static void main(String[] args) 
	{
		String  cadenaImpar="";
		Scanner teclado= new Scanner(System.in);
		System.out.println("Introduce una cadena de caracteres");
		String cadena1=teclado.nextLine();
		
		for(int i=0; i<cadena1.length();i++)
		{
			char valor= cadena1.charAt(i);
			if(i%2==0)
			{
				//Al ser char un tipo simple, invocamos a char para cambiarlo a string.
				cadenaImpar+= Character.toString(valor);
			}
		}
		System.out.println(cadenaImpar);
	}

}



```