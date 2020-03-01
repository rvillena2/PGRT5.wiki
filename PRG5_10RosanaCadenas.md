```java
//Rosana
//Ingresar una frase y modificarla convirtiendo el primer carácter de cada palabra si esta fuera una letra, de minúsculas a mayúsculas.
import java.util.*;
public class PGR5_10RosanaC {

	public static void main(String[] args) 
	{
		Scanner teclado=new Scanner(System.in);
		System.out.println("Ingresa una frase");
		String frase= teclado.nextLine();
		String palabra;
		char inicial;
		
		//Array de strings
		String cadena[]=null;
		//Asignamos el valor a digitos
		cadena = frase.split(" ");
		//Sabemos la posicion de la inicial

		for(int i=0; i<cadena.length;i++) 
		{
			inicial= cadena[i].charAt(0);
			if(Character.isLetter(inicial)) 
			{
				String restoFrase = cadena[i].substring(1,cadena[i].length());
				inicial=Character.toUpperCase(inicial) ;
				cadena[i] = Character.toString(inicial).concat(restoFrase);
			}
			
		}
		for(int j=0; j<cadena.length;j++)
		{
			
			System.out.print(cadena[j]);
		}
		
				
	}
		
		
	}




```