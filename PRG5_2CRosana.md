```java
import java.util.Scanner;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class consonantes1 {

	public static void main(String[] args) 
	{
		Scanner teclado= new Scanner(System.in);
		int nConsonante=0;
		
		
	
		System.out.println("Introduce la frase");
		//Método toLowerCase para minus
		String frase= teclado.nextLine().toLowerCase();
	
		//Pasamos instrucción deseada (lo que queremos buscar individualmente)
		Pattern referencia = Pattern.compile("[qwrtypsdfghjklñzxcvbnm]");
		//Mandamos dónde queremos buscar
		Matcher consonante = referencia.matcher(frase);
		
		//Recorremos la frase
		for(int index=0; index<frase.length(); index++) 
		{
			//char valor= frase.charAt(index);
			if(index+1 <= frase.length()) {
				//Le ordenamos buscar de la  posicion 0 a la 1, utilizamos cada char como un String
				String letra = frase.substring(index, index + 1);
				//Le pasamos la expersion regular y la letra, nos devuelve un booleano que usamos de indicador
				if(referencia.matches("[qwrtypsdfghjklñzxcvbnm]", letra)) {
					nConsonante++;
				}
			}
			//OP2. if con discriminación de minúsculas y espacio, no es del todo correcto 
			//porque contará también otros caracteres
			/*if(valor !='a' || valor !='e' || valor !='i' || valor !='o' || valor !='u'|| valor !=' ')
			{
				nConsonante++;
			}*/
			
		}
		System.out.println("La frase tiene " +nConsonante +" consonantes");
	}

}
```