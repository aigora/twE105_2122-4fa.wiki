#  BIENVENIDO A LA MISTICA WEB DEL TAROT **4FANORACULOUS**
En esta web se te darán a elegir entre 22 cartas de las cuales tendrás que seleccionar 12, una para cada aspecto de tu vida. Cada carta revelara una parte de ti, y como resultado de todas las cartas, 4fanoraculous te podrá aconsejar sobre como seguir tu camino de la forma mas coherente y prospera.

![image](https://user-images.githubusercontent.com/79969508/169809289-ccf527bb-755d-483c-bacf-193f345d2c66.png)

## · ¿QUÉ ES 4FANORACULOUS?

4fanoraculous es el oráculo de moda que te va a leer el futuro basado en las diferentes cartas que elijas y los diferentes arcanos que te toquen. El programa te pide el nombre y te pide que introduzcas números al azar en base a las cartas disponibles, cada carta elegida es eliminada de la baraja de cartas y vueltas a mezclar. De modo que cada elección es totalmente aleatoria y una vez elegidas las cartas necesarias, cada una de las cartas tiene un karma distinto, por lo que el nivel de karma obtenido dependerá únicamente de tus cartas. Finalmente, basado en el karma obtenido, 4fanoraculous te leerá el pasado, el presente y el futuro.

## · DIAGRAMA DE FLUJO DE LOS PROCESOS REALIZADOS POR EL PROGRAMA

![image](https://user-images.githubusercontent.com/79969508/170086502-39c99ccd-dacf-48d3-bc50-481f604498d1.png)

## · FUNCIONAMIENTO DE LA WEB

Al iniciar el programa se nos presenta el panel introductorio con una breve introducción a nuestro oráculo, donde finalmente te pide el nombre. Una vez introducido el mismo, el programa empieza a ejecutarse y pide al usuario que introduzca un numero comprendido entre el 1 y el 22 (el numero de cartas del tarot disponibles).

![image](https://user-images.githubusercontent.com/80158943/170723744-db604904-d4ba-40e2-aa08-abf009b610cb.png)

Cada vez que se introduce un numero y selecciona una carta, nuestro programa muestra por pantalla la carta seleccionada, el karma que tiene la carta seleccionada así como su descripción y lo que representa. Este proceso se repite para todas las preguntas almacenadas en el fichero llamado _PREGUNTAS.txt_. 

![image](https://user-images.githubusercontent.com/80158943/170724194-c1178055-4d67-4092-b6bb-b5c7879804bd.png)

Como podéis observar, este es el formato que sigue todo el programa así que en la siguiente foto se mostraran 3 preguntas realizadas en nuestro programa.

![image](https://user-images.githubusercontent.com/80158943/170724948-75fca6ff-f17a-47f7-9363-4a2ef20c6379.png)

Finalmente una vez, elegidas todas las cartas, el programa calcula el karma obtenido en base a las cartas elegidas y muestra por pantalla el resultado del mismo es decir si es muy malo, malo, bueno o muy bueno. Una vez anunciado el karma, el programa de nuestro oráculo habrá finalizado.

![image](https://user-images.githubusercontent.com/80158943/170725593-8d62dafa-3204-4e87-8b56-9e2d7135b419.png)

Además, una vez finalizado el programa, se crea un fichero en el que se almacenaran los nombres de los usuarios con el numero de su respectivo karma, como se puede visualizar a continuación. 

![image](https://user-images.githubusercontent.com/80158943/170728938-1bf9ee3d-6578-4a90-a0e4-f5e07c7d0318.png)

## · FUNCIONES USADAS

- La función `int cargarPreguntas(FILE *fichero)` abre el fichero _PREGUNTAS.txt_ y carga las preguntas que contiene el fichero.

- La función `int construirMazo(FILE *fichero)` construye el mazo con una carta menos cada vez que se elige una carta.
- La función `int indexOf(int *indices, int cont, int num)` reestructura los índices de las cartas que ya están establecidos, de forma aleatoria.
- La función `void mezclarCartas (int *indices, int cont)` muestra por pantalla la carta elegida por el usuario aleatoriamente.
- La función `void barajar (int cont)` acaba de barajar las cartas gracias a la función `void intercambiarCartas(int i, int n)`. 
- La función `void mostrarCartas (int cont)` muestra por pantalla el numero de cartas que quedan, es decir, cada vez que se escoge una carta, el numero de cartas disminuye una unidad.
- La función `void intercambiarCartas(int i, int n)` mezcla las cartas del mazo aleatoriamente mediante una variable auxiliar cada vez que se quita una carta por pregunta.
- La función `int pedirSeleccion()` pide al usuario que elija una carta de la cantidad exacta en cada pregunta, es decir, una carta menos por cada pregunta.
- La función `void quitarCarta(int n, int max)` quita una carta cada vez que elige una una carta, la retira del mazo de cartas.
- La función `int actualizarKarma(int seleccion)` hace que cada vez que el usuario elija una carta con su karma correspondiente, el contador del karma se actualice según la carta escogida.
- La función `void iniciarPreguntas()` hace que por cada carta escogida mire el karma que le corresponde en el archivo _arcanosmayores.csv_ y lo imprima por pantalla.
- La función `float resultadoKarma(int karma, int numPreguntas)` hace la division del karma entre el numero de preguntas que hay, para así sacar el porcentaje.
- La función `void leerDescripciones(float reskar)` abre el fichero _DESCRIPCIONES.txt_ y en base al porcentaje de karma obtenido, muestra por pantalla el resultado correspondiente al mismo. 




