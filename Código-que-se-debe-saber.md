**siempre acabar la línea de código con ;**

var/dim (variable) = número de veces que se lee/hace una acción; valor predetermindo de variable mejor 0; count++ = count+1, se suele usar i como nombre de variable en vez de count

var count = 4 guarda el número 4 en count, mientras que count == 4 compara y te dice si la condición es cierta o no

const (constante) = número o texto no variable, siempre tiene el mismo valor

array (matriz?) = variable con mas de una variable dentro, se declara como var (variable) = ["Variable 1, "Variable 2"...]

for/foreach (iterar) = si se cumple la condición, hará el código que se repite hasta que se cancele (si no se cancela de alguna forma como poniendo count++ u otra suma será infinito); siempre espera tres campos, la declaración,la condición y la operación, las cuáles la primera y la tercera se pueden poner aparte pero siempre con el ;

if (si) = si se cumple la condición (de momento solo hemos visto de var), hace un resultado, si no, hace el otro (else)

_if (condición) es true, hace el resultado de if_

else if (si no también) = seguna condición que se puede cumplir, la cuál hace otro resultado si cumple esta misma condición

else (≈si no) = si no se cumple la condición de if, hace el segundo resultado

_if (condición) es false, hace el resultado de else_

.slice (0,-1) = quita la última letra