```java

package T5;
//Rosana
//Aceptar una matriz de números enteros 3 x 3, permutando la fila 0 por la 1.
import java.util.*;

public class PGR_22 {

	public static void main(String[] args) 
	{
		Scanner teclado= new Scanner(System.in);
		//Matriz nº enteros
		int [][]matriz = new int[3][3];
		
		for(int i=0; i<matriz.length;i++)
		{
			for(int j=0; j<matriz[i].length; j++)
			{
				System.out.println("Introduce los valores para  " +i +" " +j);
				matriz[i][j]= teclado.nextInt();
			}
		}
		
		//Mostrar
		for(int i=0; i<matriz.length;i++)
			{
				for(int j=0; j<matriz[i].length; j++)
				{
					System.out.println("La posición " +i +j +" contiene el valor " +matriz[i][j]);
				}
		}
						
		
		
		for(int i=0; i<1;i++) {
			for(int j=0; j<matriz[i].length; j++) 
			{
				int aux=matriz[i][j];
				matriz[i][j] = matriz[i+1][j];
				matriz[i+1][j]= aux;
			}
		}
		System.out.println("------------------------");
		//Mostrar
		for(int i=0; i<matriz.length;i++)
		{
			for(int j=0; j<matriz[i].length; j++)
			{
				System.out.println("La posición " +i +j +" contiene el valor " +matriz[i][j]);
			}
		}
		
		
		
	}

}



```