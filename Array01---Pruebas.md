```java
package arrays;
import java.util.*;
//Pruebas arrays.
public class EJ1 {
	
	
	public static void main(String args[]) {
	Scanner teclado = new Scanner (System.in);	
		
	//Instanciamos matriz
	//tipo nombre[] = new tipo[nº valores]
	int [] notas = new int [10];
	//Inicializamos la matriz (empieza en 0)
	//nombre [posición/índice] = valorposicion
	/*notas[0] = 10;
	notas[1] = 30;
	notas[2] = 30;
	notas[3] = 30;
	notas[4] = 40;
	notas[5] = 50;
	notas[6] = 60;
	notas[7] = 70;
	notas[8] = 80;
	notas[9] = 90;*/
	//Otra posibilidad : int [] notas = new int[] {10, 30, 30 };
	

	for(int i=0; i< notas.length; i++) {
		System.out.println("Introduce un valor");
		int posicion = teclado.nextInt();
		notas[i]= posicion;
		
		System.out.println(i +" " +notas[i]);
	}
	}
	
}


```