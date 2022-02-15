var texto="a";


for(var i = 0; i<=10; i++){

  console.log(texto);

  texto=texto+"a";

}

_**--------------------------------------------------------------------------------------**_

var num = [];

for(var i = 0; i<=10; i++){

    num.push(i);

}

console.log(num);

_**--------------------------------------------------------------------------------------**_

var i = 0;

var arr = [32, 65, 83, 25, 7];

var max = arr.length;

var numMax = 100;

var resultat = 0;


for (var i = 0; i<max; i++) {
    
    resultat = resultat + arr[i]
    
}

console.log(resultat)

_**--------------------------------------------------------------------------------------**_

var num = [1, -31, 72, -9, 21];

var num2 = [2, 34, 53, -78, 42];

var numarr = num.length;

var resultat = [];

var i = 0;

var u = 1;

while(i<numarr) {

    resultat.push(num[i]+num2[numarr-u]);

    u++;

    i++;

}

console.log(resultat);

_**--------------------------------------------------------------------------------------**_

var num1 = [34, 5, 83, -92, 0, 1];

var n = 5;

for (var i = 0; i<num1.length; i++) {

    if (n == num1[i]) {

        num1[i] = 0;

    }

}

console.log(num1);

_**--------------------------------------------------------------------------------------**_

var a1 = [34, 54, 74, 546, 6984];

var max = a1.length-1;

var i = 0;

if (a1[i] < a1[i+1]) {

        console.log("Està ordenat");

    } else {

        console.log("Està desordenat");

    }

_**--------------------------------------------------------------------------------------**_

var a1 = [34, 54, 74, 546, 6984];

var max = a1.length-1;

var i = 0;

var situacio = "OK";

for (; i<max; i++) {

    if (a1[i] > a1[i+1]) {

        situacio = "KO";

        break;

    }

}

if (situacio == "OK") {

    console.log(a1 + " Tiene los valores ordenados");

} else {

    console.log(a1 + " No tiene los valores ordenados")

}

_**--------------------------------------------------------------------------------------**_

function dibujarLetra(letra) {
    console.log(letra)
}

for (i=0; i<7; i++) {
    dibujarLetra("b");
}

function elevar(num1){

    var total = num1*num1;

    return total;

}

var arr = [2, 4, 7, 8];

for (i=0;i<5;i++) {

    var arr = elevar(arr[i]);

    console.log(arr);

}

_**--------------------------------------------------------------------------------------**_

function dibujarLetra(letra) {

    console.log(letra)

}

for (i=0; i<7; i++) {

    dibujarLetra("b");

}

_**--------------------------------------------------------------------------------------**_

function PrecioConIVA(precio){

    return precio*1.21;

}

function monedaPais(precio, pais) {

    if (pais == "Francia") {

        return precio + "€";

    } else if (pais == "USA") {

        return precio + "$";

    } else if (pais == "England") {

        return precio + "£";

    }

}

var PrecioTotal = PrecioConIVA(100);

var PrecioTotal2 = PrecioConIVA(200);

var PrecioTotal3 = PrecioConIVA(400);


console.log(monedaPais(PrecioTotal, "Francia"));

console.log(monedaPais(PrecioTotal2, "USA"));

console.log(monedaPais(PrecioTotal3, "England"));

_**--------------------------------------------------------------------------------------**_

var dineroExtra = 0;

var dineromin = 1600;

function calcularNomina(horas) {

    if (horas>160) {

        var cantidadExtra = horas - 160;

        dineroextra = cantidadExtra * 15;

        console.log("Horas mínimas 160 " + "+ Horas extra "+ cantidadExtra + " = " + (dineromin + dineroextra));

    } else {

        console.log("Usted no ha hecho horas extra");

    }

}

calcularNomina(160);

_**--------------------------------------------------------------------------------------**_

var bebidaprecio = 10; //Sin IVA

console.log("Precio sin IVA = " + bebidaprecio)

var IVA = 1.21;

function ponerIVA (precio) {

    var conIVA = precio * IVA;

    console.log("Precio con IVA = " + conIVA)

    return conIVA;

}

function ponerPropina (conIVA) {

    var propina = conIVA / 20;

    var conPropina = conIVA + propina;

    console.log("Precio final incluyendo propina = " + conPropina);

}

ponerPropina(ponerIVA(bebidaprecio));

_**--------------------------------------------------------------------------------------**_

function getRnd() {

    var numrandom = Math.random(); 

    var numrandom10 = numrandom * 10; 

    var numrandomredondo = Math.floor(numrandom10); 

    return numrandomredondo;}

var arrayrandom = [];

for (var i = 0; i<5; i++){

arrayrandom.push(getRnd());

}

console.table(arrayrandom);

_**--------------------------------------------------------------------------------------**_

var array = [[1, 2, 3], [4, 5, 6], [7, 8, 9]];

console.log(array[0][1]);

_**--------------------------------------------------------------------------------------**_

var array = [[1, 2, 3], [4, 5, 6], [7, 8, 9]];

console.table(array);

for (var fila = 0; fila<3; fila++) {

    for (var columna = 0; columna<3; columna++){

        console.log(array[fila][columna]);

    }

}

_**--------------------------------------------------------------------------------------**_

function getRnd() {

    var numrandom = Math.random(); 

    var numrandom10 = numrandom * 10; 

    var numrandomredondo = Math.floor(numrandom10); 

    return numrandomredondo;
    
}

var arrayrandom = [];

var arrayrandom2 = [];

var arrayrandom3 = [];

for (var i = 0; i<3; i++) {

    arrayrandom.push(getRnd());
    
    arrayrandom2.push(getRnd());
    
    arrayrandom3.push(getRnd());

}

var arraysuma = [arrayrandom, arrayrandom2, arrayrandom3];

console.table(arraysuma);