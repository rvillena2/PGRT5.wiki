```java

package T5;
//Rosana
import java.util.*;
//Aceptar una matriz de números enteros 3 x 7, mostrando por pantalla la fila y la columna del elemento con mayor valor.

public class PGR5_21 {

	public static void main(String[] args) {
		Scanner teclado = new Scanner (System.in);
		int fila=0, col=0;
		//Instanciamos la matriz
		int [][] matriz = new int[3][7];
		
		//Recorremos las filas
		for(int i =0; i<matriz.length; i++)
		{
			//Recorremos las columnas
			for(int j=0; j<matriz[i].length; j++) 
			{
				System.out.println("Introduce los valores para  " +i +" " +j);
				matriz[i][j]= teclado.nextInt();
			}
			
		}
		
		
		int aux= matriz[0][0];
		
		
		for(int i=0; i<matriz.length;i++)
		{
			for (int j=0; j<matriz[i].length;j++)
			{
				if(matriz[i][j]> aux)
				{
					aux= matriz[i][j];
					fila = i;
					col=j;
				}
			}
		}
		
		System.out.println("El valor más alto es " +aux +", en la posicion  " +fila +" " +col );
		
		
		
	}

}



```