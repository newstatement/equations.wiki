Welcome to the equations wiki!
`<!DOCTYPE html>
<html>
<body>

<p>Do a global search, and test for "Hello" and "W3Schools" in a string:</p>

<button onclick="myFunction()">Try it</button>

<p id="demo"></p>

<script>

function getVariables(str) {
    patt = [/\W/,/[0-9]/];
    var res = [];
    var i = 0;
    while (i < str.length) {
      j = i + 1;
      while (!patt[0].test(str.substring(i,j)) && 
             !patt[1].test(str.substring(i,i+1)) && 
             j <= str.length) {j++};
      if (j > i+1) {res.push(str.substring(i,j-1))};
      i = j;
    }

    return res;
}



function myFunction() {
    var str = "a2+3i2+3lo!+k/2=w^3i+23";

    
    document.getElementById("demo").innerHTML = getVariables(str) ;
}
</script>

</body>
</html>
`