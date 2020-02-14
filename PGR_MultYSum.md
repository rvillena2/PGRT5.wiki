```java

package T5;
//Suma dos matrices de la misma dimensión. C(i, j) = A(i, j) + B(i, j)
//Rosana
import java.util.*;


public class PGR5_24Rosana {

	public static void main(String[] args) {
	Scanner teclado= new Scanner(System.in);
	
	//Instanciamos dos matrices
	int [][]matriz1 = new int[3][3];
	int [][]matriz2 = new int[3][3];

	//Matriz vacía
	int[][]matriz3 = new int[3][3];
	
	//Valores matriz 1
	for(int i=0; i<matriz1.length;i++)
	{
		for(int j=0; j<matriz1[i].length; j++)
		{
			System.out.println("Introduce los valores para  " +i +" " +j);
			matriz1[i][j]= teclado.nextInt();
		}
	}
	//Valores matriz 2
	for(int i=0; i<matriz2.length;i++)
	{
		for(int j=0; j<matriz2[i].length; j++)
		{
			System.out.println("Introduce los valores para  " +i +" " +j);
			matriz2[i][j]= teclado.nextInt();
		}
	}
	
	suma(matriz1, matriz2, matriz3);
	mostrar(matriz3);
	
	
	
	}
	
	public static boolean suma(int matriz1[][], int matriz2[][], int matriz3[][])
	{
		boolean check=true;
		
		if (matriz1.length ==matriz2.length && matriz1[0].length ==matriz2[0].length)
		{
				for (int i=0; i<matriz3.length; i++) 
				{
					for(int j=0; j<matriz3[i].length; j++)
					{
						matriz3[i][j]= matriz1[i][j]+ matriz2[i][j];
					
					}
				}
		}
		else 
		{
			check=false; 	
			
		}
		return check;

	}
	
	
	/*public static boolean multiplicacion(int matriz1[][], int matriz2[][], matriz3[][]) 
	{
		boolean check=true;
		
		if(matriz1[0].length==matriz2.length)
		{
			for(int i=0; i<matriz1.length;i++)
			{
				for(int j=0; j<matriz2[i].length; j++)
				{
					for(int z=0; z<matriz2.length; z++) 
					{
						matriz3[i][j] += matriz1[i][z] * matriz2[z][j];
					}
						
								
				}
			}
		}
		
		
	}*/
	
	
	
	
	
	
	
public static void mostrar (int matriz3[][])
{
	for(int i=0; i<matriz3.length;i++)
	{
		for(int j=0; j<matriz3[i].length; j++)
		{
			System.out.println("El valor de la posición " +i +" " +j +" es " +matriz3[i][j]);
		
		}
	}
}
	
	
	

}


```