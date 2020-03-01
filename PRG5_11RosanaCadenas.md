```java
import java.util.*;
//Rosana
//Ingresar un número telefónico en formato de cadena y luego lo convierta de la siguiente manera: 
//Número Telefónico: 5256284000 Nueva Cadena: (52)-5-6284000
public class PGR5_11RosanaC {

	public static void main(String[] args) 
	{
		Scanner teclado=new Scanner(System.in);
		String prefijo, num1 , num2;
		System.out.println("Ingresa un número");
		String tlf= teclado.nextLine();
	
		prefijo= tlf.substring(0, 2);
		num1= tlf.substring(2, 3);
		num2= tlf.substring(3, tlf.length());
		String numeroMod = "(" +prefijo  +")-" +num1 +"-" +num2;
		
		System.out.println(numeroMod);

	}

}


```