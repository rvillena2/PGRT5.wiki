```java
//Hacer un programa que al recibir como dato una cadena de caracteres que represente una fecha en formato (dd/mm/aa), genere otra cadena con la misma fecha pero con formato (dd de nombre del mes de aaaa). 
//Por ejemplo si se ingresa la cadena: 20/11/2006 la otra cadena será: 20 de Noviembre de 2006
//Rosana
import java.util.*;

public class PGR5_9RosanaC 
{
	public static void main(String[] args) 
	{
		Scanner teclado= new Scanner(System.in);
		String mes="";
		
		System.out.println("Ingresa la cadena tipo 20/11/2006");
		String cadena= teclado.nextLine();
		
		//Declaramos una array de strings
		String digitos[]=null;
		//Asignamos el valor a digitos
		digitos = cadena.split("/");
		//Sabemos la posicion de mes
		mes= digitos[1];
		switch(mes) 
		{
		case "01":
			mes =" de enero de ";
			break;
		case "02":
			mes =" de febrero de ";
			break;
		case "03":
			mes =" de marzo de ";
			break;
		case "04":
			mes =" de abril de ";
			break;
		case "05":
			mes =" de mayo de ";
			break;
		case "06":
			mes =" de junio de ";
			break;
		case "07":
			mes =" de julio de ";
			break;
		case "08":
			mes =" de agosto de ";
			break;
		case "09":
			mes =" de septiembre de ";
			break;
		case "10":
			mes =" de octubre de ";
			break;
		case "11":
			mes =" de noviembre de ";
			break;
		case "12":
			mes =" de diciembre de ";
			break;
		default:
			System.out.println("mes no reconocido");
		}
	System.out.println("La fecha es " +digitos[0] +mes +digitos[2]);
		
	}

}

```