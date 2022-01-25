var numPar = 0;
var numImpar = 0;
 for (var i = 0; i<= 100; i++) {
   if (i%2 == 0) {
    numPar = numPar+1;
  } else {
    numImpar = numImpar +1;
  }
}
console.log(numPar + " Pares");
console.log(numImpar + " Impares")