
	 # Trabajo practico Final de Complegidad de algoritmo y estructuras de datos 


### Nombre y Apellido: Alexis Redes Huerta 
Comision 5
### Dni: 43256520
### Profesor: Alejandro Fontan 
### Materia :Complegidad de algoritmo y estructura de datos 
## Juego de conquista planetaria



Este informe trata de la resolución que se le ha dado a las consignas planteadas en el trabajo final de la materia, se explica métodos de cada resolución, maneras alternativas, conflictos encontrados entre otras cosas. Al final se da una conclusión personal sobre el trabajo y la materia en general.


### Explicación de cada resolución de las consignas

En este trabajo los puntos a implementar eran precisamente cuatro:


El primer punto se trata de darle vida a la inteligencia del enemigo, en este caso es el planeta azul, donde las estrategias planteadas fueron dos, la primera consistía hacer llegar el planeta de la IA(Inteligencia Artificial) al centro de los planetas que representado en un árbol binario es el nodo raíz, esto se hacia consiguiendo un camino el cual contenía los planetas por donde la IA tendría que avanzar para llegar a su destino que en este caso es el centro. Para lograrlo se utilizó un recorrido Preorden como se puede ver en el código hecho, ya que se intentó de primera instancia utilizar un recorrido Por Niveles sin tener un resultado positivo por que este no dejaba un camino preciso al buscar el planeta dominado por la IA. El recorrido Preorden cumple su función perfectamente ya que este va inspeccionando de manera consecutiva los planetas y te de la información más importante a la hora de seleccionar un movimiento eficaz, la cual es obtener el padre del nodo que pertenece a la IA, y al tener esos datos podemos encontrar un camino de “salida” y en dirección a nuestro objetivo “El nodo raíz”. 
La segunda estrategia fue menos difícil a la hora de ser resuelta ya que esta deriva de la misma idea y estructura de la primera. Esta consiste en una vez el planeta centro o nodo raíz del árbol pertenezca a la IA, esta misma pueda llegar al planeta del JH(Jugador Humano). Esto se resuelve de la manera antes dicha con un recorrido Preorden pero esta vez en vez de buscar una dirección hacia el planeta centro se busca ir hacia el planeta del JH y esto pasa si y solo si el planeta centro pertenece a la IA.





En el segundo punto se resuelve la consulta 1 la cual trata de calcular la distancia del nodo raíz al nodo más cercano al planeta de la IA, esto fue resuelto con el ya utilizado recorrido Preorden. En este caso se busca un camino desde el planeta centro hacia un planeta antes de la IA, entonces al tener los planetas que componen ese camino almacenados en una lista, solo se cuenta la longitud de esta misma obteniendo la distancia que hay. Otra manera de resolver esta consigna, es haciendo un recorrido por niveles y contar los niveles que hay hasta el planeta del cual queremos saber su distancia (esta última forma no fue implementado en el código, solo quedó como una idea). 






En el tercer punto se resuelve la consulta 2 la cual consiste en devolver la cantidad de planetas cuya población sea mayor a 10 (por cada nivel) esta fue resuelta haciendo un recorrido por niveles y contando la población de cada planeta, si la población de un planeta era mayor a 10 se sumaba uno a un contador definido al principio de la función, así se van sumando los planetas por cada nivel que tiene población mayor a 10. 



En el cuarto punto se resuelve la consulta 3 esta plantea el retornar el promedio poblacional que existe en los niveles del árbol. Esta fue resuelta con la misma idea y estructura de la resolución de la consulta 2, con un recorrido por niveles, este en cada nivel de el árbol iba sumando todas las poblaciones de cada planeta de ese nivel y luego se la dividía por la cantidad de planetas que eran, asi se conseguía un promedio de cada nivel del árbol.












### Conclusión personal sobre el trabajo:
 Este trabajo fue una buena experiencia de aprendizaje sobre árboles, la cual yo considero que me sirvió para reforzar los temas vistos al principio de la materia, ya que me hizo pensar fuertemente maneras de resolver lo pedido y tras muchos errores y horas de intento se pudo lograr lo pedido lo cual me deja satisfecho por el resultado obtenido. Sin embargo como humilde opinión, me hubiera gustado poder tener mucho más tiempo para hacer el trabajo y no solo tener que resolver esas consultas propuestas, sino que tener que empezar un juego desde el 0, ya que de esta manera se tornaría un gran desafío y aportaría muchísimo a mi formación como un programador, por que no solo me daría la experiencia de trabajar en un “Proyecto completo” sino que me tendría en muchísima práctica en cuanto a las estructuras de datos. Yo creo que no es lo mismo modificar el proyecto de alguien a tener un propio proyecto empezado y terminado por uno mismo. Pero como ya antes dije hablo desde mi humilde opinión y desde mi posición de alumno muy fanático de la programación. 

### Conclusión personal de la materia:
 La materia fue dada de una manera muy bien planteada, yo creo que el dar los tipos de árboles al principio de la materia es una buena manera de recibir a los estudiantes que vienen de cursar algoritmo y programación, de esta manera se los tiene en constante práctica de la programación y esto a nivel personal me parece genial, una cosa que se podría corregir seria la atención por mails u otros medios de los profesores para con los alumnos ya que a veces se nos presentan conflictos a la hora de resolver ejercicios. 