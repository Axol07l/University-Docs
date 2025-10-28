---
tags:
  - WIP
---
REPASO PARA EL TERCER PARCIAL 

- ¿Qué palabra clave se utiliza para definir un evento en C#? 
- a) trigger 
- b) delegate 
	- **c) event** 
- d) notify 



- Los eventos en C# solo pueden ser manejados por métodos que coincidan con los objetos asociados. **Verdadero** 

- ¿Cuál de las siguientes opciones es un control adecuado para mostrar un mensaje de error en un formulario de Windows Forms? 
- a) TextBox 
	- **b) ErrorProvider** 
- c) MessageBox 
- d) ToolStrip 
    

- El evento TextChanged de un TextBox se puede usar para validar datos en tiempo real. **Verdadero** 

- ¿Cuál es la forma correcta de validar si un campo de texto no está vacío en un TextBox? 
- a) if (textBox1.Text == "") 
	- **b) if (textBox1.Text.Length > 0)** 
- c) if (string.IsNullOrWhiteSpace(textBox1.Text)) 
- d) if (textBox1.Text.Contains(" ")) 
    

- ¿Qué clase se utiliza para agregar gráficos en una aplicación Windows Forms? 
	- **a) Chart**  
- b) Graph 
- c) Diagram 
- d) Plot 
    

- Si tienes un formulario que almacena datos en un arreglo, ¿cómo puedes prevenir que el usuario agregue más datos de los que permite el arreglo? 
    
	**a) Mostrar un mensaje de error si el arreglo está lleno. **

b) Redimensionar el arreglo automáticamente. 

c) Permitir solo números positivos. 

d) No validar, simplemente ignorar los datos adicionales. 

- ¿Qué método se usa para agregar datos a una serie de un Chart? 
- a) AddPoints() 
- b) DataSource() 
	- **c) Points.Add()** 
- d) UpdateChart() 
    

- ¿Cuál de los siguientes controles es ideal para mostrar datos almacenados en un arreglo? 
    

a) TextBox 

b) ListBox 

c) ComboBox 

- d) **DataGridView** 

- El tipo de gráfico de un Chart se define mediante la propiedad ChartType. **Verdadero** 

- ¿Qué clase se usa comúnmente para implementar hilos en C#? 
	- **a) Thread**  
- b) Task 
- c) Threading 
- d) Process 
    

- ¿Qué componente en Windows Forms es ideal para mostrar el avance de una tarea ejecutada en un hilo? 
    

a) ListBox 

b) DataGridView 

- **c) ProgressBar**

d) Timer 


- Al usar un hilo para actualizar un control en la UI, puedes acceder directamente al control desde el hilo. Verdadero o **Falso**  

- ¿Qué propiedad de un Thread indica si el hilo está actualmente ejecutándose? 
	- **a) IsAlive** 
- b) Running 
- c) Active 
- d) Status 
    

- Al implementar hilos en C#, la interfaz gráfica puede ser manipulada directamente desde cualquier hilo. Justifica tu respuesta. **Verdadero** 

Ya que lo hicimos en la actividad de los motores.

- ¿Qué clase se utiliza para leer archivos de texto en C#? 
- a) TextReader 
- b) FileReader 
	- **c) StreamReader** 
- d) File.Open 


- ¿Qué ocurre si intentas agregar un elemento adicional a un arreglo que ya está lleno? 
    

	a) El programa lanza una excepción. 

b) El arreglo se redimensiona automáticamente. 

c) El nuevo valor reemplaza al último elemento del arreglo. 

d) No pasa nada. 

- ¿Cómo podrías ordenar un arreglo en C# de manera eficiente? 
    

a) Usando un ciclo for con comparación manual.  

- **b) Usando el método Array.Sort()**

c) Usando Array.Copy(). 

d) Convertirlo a una lista y ordenarla. 


- ¿Qué excepción se debe manejar al trabajar con archivos en C#? 
	- **a) IOException**  
- b) FileException 
- c) StreamException 
- d) InputException 
    

- El método File.OpenText() abre un archivo de texto en modo solo lectura. **Falso** 

- ¿Qué método de la clase File permite leer todas las líneas de un archivo de texto en un arreglo? 
- a) ReadText() 
- b) ReadLines() 
	- **c) ReadAllLines()** 
- d) ReadFile() 
    

- ¿Qué excepción es común al trabajar con archivos en C#? 
    

a) NullReferenceException 

- **b) FileNotFoundException** 

c) IndexOutOfRangeException 

d) InvalidOperationException 

- ¿Qué objeto o control se utiliza comúnmente para mostrar datos tabulares en Windows Forms? 
- a) DataTable 
	- **b) DataGridView** 
- c) ListBox 
- d) GridTable 
    

- ¿Qué método se utiliza para ordenar un arreglo de cadenas en orden alfabético en C#? 
	- **a) Array.Sort()** 
- b) Array.Order() 
- c) Array.OrderBy() 
- d) Array.Arrange() 
    

- El método File.WriteAllLines() sobrescribe el contenido existente en un archivo de texto. **Verdadero**

- ¿Qué representa un diagrama de secuencia en UML? 
- a) La estructura de clases en un sistema. 
	- **b) El flujo de mensajes entre objetos en una interacción.** 
- c) Los estados por los que pasa un objeto. 
- d) Las relaciones jerárquicas de herencia. 
    

- ¿Qué símbolo se utiliza para representar un mensaje sincrónico en un diagrama de secuencia? 
- a) Una línea discontinua con flecha. 
	- **b) Una línea sólida con flecha llena.** 
- c) Una línea sólida con flecha vacía. 
- d) Una línea curva. 
    

- En un diagrama de secuencia, las barras verticales que descienden de los objetos representan la duración de su activación. **Verdadero**


Pregunta Abierta: Explica la diferencia entre un mensaje sincrónico y un mensaje asincrónico en un diagrama de secuencia. 

En los mensajes sincrónicos, uno de nuestros procesos para hasta recibir el dato del otro sistema, haciendo su interacción sincrónica, en los mensajes asincrónicos, un sistema manda los datos cuando los tiene disponibles, mientras que el otro sistema lo utiliza cuando llegue a ese punto en ejecución.



- ¿Qué representa un diagrama de estado en UML? 
- a) Los pasos necesarios para completar un proceso. 
	- **b) El ciclo de vida de un objeto a través de sus estados.** 
- c) La interacción entre diferentes componentes del sistema. 
- d) La estructura jerárquica de las clases. 
    

Pregunta Abierta:¿Cómo se representa una iteración (bucle) en un diagrama de estado y para qué se utiliza? 


Una iteración dentro de un diagrama representa un cambio de estado propio, o un proceso que hace cambio al estado de manera ciclica.



Pregunta Abierta: Describe la diferencia entre un estado simple y un estado compuesto en un diagrama de estado. 


Un diagrama de estado simple representa los estados de un solo sistema, un diagrama compuesto representa los cambios de estados del sistema y posibles subsistemas que llame dentro de el.



- ¿Cómo se representa el inicio de un diagrama de estado? 
	- **a) Un círculo vacío.** 
- b) Un rectángulo con texto. 
- c) Un círculo negro sólido. 
- d) Una línea con una flecha. 
    

- En un diagrama de estado, una transición debe siempre incluir una condición o evento que la desencadene. **Verdadero**


Pregunta Abierta:¿Cómo se representa una transición condicional en un diagrama de estado y cuál es su propósito? 


Los cambios de estados se representan con flechas, con su condición de cambio desplegada como un texto sobre la flecha, estas nos dicen cuando un objeto cambia de estado, por que razones y a que estado esta cambiando



Pregunta Abierta: Dibuja un diagrama de estado que modele el ciclo de vida de un pedido en una tienda en línea (estados: "Nuevo", "Procesando", "Enviado", "Entregado", "Cancelado").


![[Blank diagram (3).png]]

