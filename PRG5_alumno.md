```java

import java.util.*;
		//Rosana
	
		/* Desarrollar un programa que gestione las calificaciones de alumnos de una escuela. Los datos que interesa saber de cada alumno son:
		Nombre: Máximo 20 caracteres.
		Apellidos: Máximo 80 caracteres.
		DNI: Máximo 15 caracteres.
		Calificación media: float. 
		Las operaciones que se deben realizar son:
		Añadir alumno.
		Modificar datos de un alumno.
		Ordenar alfabéticamente todos los alumnos por apellidos.
		Buscar un alumno por apellidos y mostrar sus datos.*/


public class alumnos {
	//Atributos	
	String nombre, apellidos, dni;
	float media;
	
	//Constructor por defecto
	public  alumnos() {
	}
	
	//Constructor por parámetro
	public alumnos (String nombre, String apellidos, String dni, float media) {
		this.nombre = nombre;
		this.apellidos = apellidos;
		this.dni = dni;
		this.media = media;
	}
	
	//Métodos set
	public void setNombre (String nombre) {
		this.nombre = nombre;
	}
	
	public void setApellidos (String apellidos) {
		this.apellidos = apellidos;
	}
	
	public void setDni (String dni) {
		this.dni = dni;
	}
	public void setMedia (float media) {
		this.media = media;
	}
	
	
	//Métodos get
	public String getNombre () {
		return nombre;
	}
			
	public String getApellidos () {
		return apellidos;
	}
			
	public String getDni() {
		return dni;
	}		
	
	public float getMedia() {
		return media;
	}	
	

	public static void main(String[] args) {
		
		Scanner teclado= new Scanner(System.in);
		//Declaramos el arraylist
		ArrayList<alumnos> alumnos = new ArrayList<alumnos>();
		
		int seleccion;
		do {
			System.out.println("Este programa gestione las calificaciones de alumnos de una escuela. Seleccione la opción"
					+ " \n 1. Añadir alumno."
					+ " \n 2. Modificar datos de un alumno. "
					+ " \n 3. Ordenar alfabéticamente todos los alumnos por apellidos. "
					+ " \n 4. Buscar un alumno por apellidos y mostrar sus datos. "
					+ "	\n 5. Salir ");
		
		seleccion = teclado.nextInt();
		switch (seleccion)
		{
		case 1:
			System.out.println("Añade el nombre del alumno");
			String nombre = teclado.nextLine();
			System.out.println("Añade el apellido del alumno");
			String apellidos = teclado.nextLine();
			System.out.println("Añade el DNI del alumno");
			String dni = teclado.nextLine();
			System.out.println("Añade la media del alumno");
			float media = teclado.nextFloat();
		
		//Creamos un objeto para recoger los datos			
		alumnos alumno1 = new alumnos(nombre, apellidos, dni, media);
		//Añadimos las palabras al array list	
		alumnos.add(alumno1);
		break;
		case 2:
			//iterador para modificar elementos
			Iterator <alumnos> it= alumnos.iterator();
			
			System.out.println("Añade el nombre del alumno");
			alumno1.setNombre(nombre= teclado.nextLine());
			System.out.println("Añade el apellido del alumno");
			alumno1.setApellidos(apellidos= teclado.nextLine());
			System.out.println("Añade el DNI del alumno");
			alumno1.setDni(dni= teclado.nextLine());
			System.out.println("Añade la media del alumno");
			alumno1.setMedia(media= teclado.nextFloat());

		break;
		case 3:
			Collections.sort(alumnos);

/* // Ordenamos la lista.
        Collections.sort(nombres); 
         
        // Imprimimos
        for (String nombre : nombres) {
            System.out.println(nombre);
        }
		*/	
		break;
		
		}while(seleccion!=5);


		}
	}
}

```