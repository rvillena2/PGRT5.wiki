package perritos;

import java.util.ArrayList;
import java.util.Scanner;


public class perro1 {

	private String nombre;
	private String raza;
	private int edad;

	public perro1() {
		
	}

	public perro1(String nombre, String raza, int edad)
	{
	this.nombre=nombre;
	this.raza=raza;
	this.edad=edad;
	}

	public String getNombre() {
		return nombre;
	}

	public void setNombre(String nombre) {
		this.nombre = nombre;
	}

	public String getRaza() {
		return raza;
	}
public void setRaza(String raza) {
	this.raza = raza;
}

public int getEdad() {
	return edad;
}

public void setEdad(int edad) {
	this.edad = edad;
}

	public static void main(String[] args) {
	Scanner teclado= new Scanner(System.in);
		ArrayList<perro1> Perro=new ArrayList<perro1>();

		System.out.println("nombre");
		String nombre=teclado.nextLine(); 
		System.out.println("raza");
		String raza=teclado.nextLine(); 
		System.out.println("edad");
		int edad=teclado.nextInt(); 
		//Creamos un objeto para recoger los datos			
		perro1 bady = new perro1(nombre, raza, edad);
		System.out.println(+bady.getEdad() +" " +bady.getNombre() + " " +bady.getRaza());
	}


}

