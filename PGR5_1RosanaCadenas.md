```java
import java.util.*;
//Rosana
//Contar el número de vocales que se encuentran en una cadena.
public class PGR5_1Rosana
{
	public static void main(String[] args) 
	{
		Scanner teclado= new Scanner(System.in);
		int vocales=0;
		System.out.println("Introduce una frase");
		//Método lower case que devuelve minusculas
		//Pueden concatenarse métodos en función del dato devuelto
		String frase= teclado.nextLine().toLowerCase();
		
		for(int i =0; i< frase.length(); i++)
		{
			//Obtiene el valor char de la posición del String
			//ojo tipo dato =tipo dato devuelto por método
			char aux= frase.charAt(i);
			
			if(aux =='a' || aux =='e' || aux =='i' || aux =='o' || aux =='u') 
			{
				vocales++;
			}
		}
		System.out.println("La frase contiene " + vocales +" vocales");

	}
	
}

```