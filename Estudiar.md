* 22/02

* **PE**                                             **PO**
- var, const, let                                  - objetos
- if/else/ else if/ if ternario                    - clases
- for/while

* El get y el set funcionan de una manera especial, son funciones pero se guardan y como si fueran variables. Hay que llamarlos como si designármos un valor a una variable.

* CLASES (IMPORTANTE):

* //Crearemos una nueva clase llamada 'producto' y dos objetos nuevos 'p1' y 'p2' a partir de ella.
class producto {
    constructor (nombre, precio){
        this.nombre=nombre;
        this.precio=precio;
    }//no hace falta poner ;
}//no hace falta poner ;

var p1=new producto('pera',10);
var p2=new producto('manzana',5);
var p3=new producto('pollo',6);
var p4=new producto('piña',3);
console.table(p1);

* //1. Definir una clase coche y crear varios coches (kilometraje, caballos, marca, antigüedad).
//2. La suma total de todos los kilómetros recorridos.
class coche{
    constructor (marca, precio, kilometraje, antigüedad, caballos){
        this.marca=marca;
        this.precio=precio;
        this.kilometraje=kilometraje;
        this.antigüedad=antigüedad;
        this.caballos=caballos;
    }
}

var Audi= new coche('Audi',16000,20000,4,150);
var Mitsubishi= new coche('Mitsubishi',14000,10000,2,75);
var Mazda= new coche('Mazda',26000,2000,4,130);
var Volkswagen= new coche('Volkswagen',26000,5000,1,200);
var total= new coche('Total',Audi.precio+Mitsubishi.precio+Mazda.precio+Volkswagen.precio,Audi.kilometraje+Mitsubishi.kilometraje+
Mazda.kilometraje+Volkswagen.kilometraje,Audi.antigüedad+Mitsubishi.antigüedad+Mazda.antigüedad+Volkswagen.antigüedad,Audi.caballos+Mitsubishi.caballos+Mazda.caballos+Volkswagen.caballos);
//console.table (Volkswagen);


function sumaCoches(){
    var coches=[];
        coches.push(Audi,Mitsubishi,Mazda,Volkswagen,total);
        return coches;
}


console.table(sumaCoches());



* EL CONSTRUCTOR NUNCA PUEDE TENER UN RETURN

* También se puede escribir:

*  //1. Definir una clase coche y crear varios coches (kilometraje, caballos, marca, antigüedad).
//2. La suma total de todos los kilómetros recorridos.
class coche{
    nombre='';
    km=1000;
    precio=0;
    constructor (nombre,km,precio){
        this.nombre=nombre;
        this.precio=precio;
        this.km=km;
    }
}

var Audi= new coche('Audi',16000,200);
var Mitsubishi= new coche('Mitsubishi',14000,3232);
var Mazda= new coche('Mazda',26000,4344);
var Volkswagen= new coche('Volkswagen',2999,4342);

//console.table (Volkswagen);



    var coches=[];
        coches.push(Audi,Mitsubishi,Mazda,Volkswagen);
    var sumaKm=0;
    var precioTotal=0;
    for(var i=0;i<coches.length;i++){
        sumaKm=sumaKm+coches[i].km;//= sumaKm += coches[i].km
        precioTotal+=coches[i].precio;
    }
console.log(sumaKm);

*  //clase parking con varios objetos dentro, cuántos coches hay dentro de él y qué características tienen, también debe exponer las propias características intrínsecas del mismo.

class parking{
    constructor(){
        this.coches=[];
    }
    agregarCoche(){
        this.coches.push(coche);
    }
    obtenerKmTotal(){
        
    }
}
var p1=new parking(c1);
console.log(p1.agregarCoche());