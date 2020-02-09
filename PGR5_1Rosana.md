```java
import java.util.Scanner;
public class MyClass {
    public static void main(String args[]) {
         Scanner teclado = new Scanner(System.in);
    
        int [] array = new int[7];
        
        //Para meter los números en las posiciones hacemos un for
        for (int index=0; index<array.length; index++) {
        	System.out.println("Introduce un valor");
        	int valor = teclado.nextInt();
        	array[index] = valor;
        }
        
        System.out.println("Introduce el valor de referencia");
        int referencia = teclado.nextInt();
        
        //Hacemos un for para imprimir los resultados 
        for (int j=0; j<array.length; j++) {
            if (array[j] > referencia) {
                System.out.println("posicion "  + j + " contiene " + array[j]);
            }
        }
    }
}




```