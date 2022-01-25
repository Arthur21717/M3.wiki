var count=0;
var par=0;
var impar=0;

for( count=0; count<101; count++) {
  if (count % 2 === 0) { 
    par= par +1;
  }  else  {
    impar = impar +1;
  }

 

}

console.log( par + " pares");
console.log( impar + " impares");
//console.log(count);