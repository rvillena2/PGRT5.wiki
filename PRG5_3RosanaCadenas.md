```java

//Rosana
//Invertir cadena caracteres
import java.util.*;
public class invertircaracteres {

	public static void main(String[] args) 
	{
		Scanner teclado=new Scanner(System.in);
		String fraseInvertida = "";
		
		System.out.println("Inserte una frase");
		String frase= teclado.nextLine();
		
		//Recorremos la cadena al reves
		for (int i=frase.length()-1;i>=0;i--) 
		{
			//Vamos añadiendo caracteres
			fraseInvertida = fraseInvertida + frase.charAt(i);
		}
		System.out.println(fraseInvertida);
	}

}


```