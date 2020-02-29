```java

package CADENAS;
import java.util.*;
//Rosana
//Ingresar una cadena de caracteres formadas por números y letras, en ese orden y obtenga otra cadena donde aparezca cada letra tantas veces como lo indique el numero que lo precede. Ejemplo: Si la cadena es 2w4r5f debemos obtener la siguiente cadena: wwrrrrfffff
public class PGR5_5RosanaC {

	public static void main(String[] args) {
	Scanner teclado= new Scanner(System.in);
	String expresion2="";
	int aux2;
	
	System.out.println("Introduce la expresión formada por números y letras");
	String expresion= teclado.nextLine();
	//recorrer expresion
	for(int i=0; i<expresion.length(); i++)
	{
		//Comprobamos si es número
		if(Character.isDigit(expresion.charAt(i))) 
		{
			//letra
			char aux= expresion.charAt(i+1);
			//indice
			//Tenemos que pasar el String a caracter y a número
			aux2= Integer.parseInt(Character.toString(expresion.charAt(i)));
			
			for (int j=0; j<aux2;j++)
			{
				//expresion2.concat(Character.toString(aux));
				expresion2 = expresion2 + Character.toString(aux);
			}
		
		}
	}
	
	
	System.out.println("La nueva cadena para " +expresion +" es " + expresion2 );

	}

}

```