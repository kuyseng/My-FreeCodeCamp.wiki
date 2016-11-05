```
function pairwise(arr, arg) {
  var pairs = [];
  var len = arr.length;
  var i = 0;
  arr.forEach(function(val, ix) {
    for(i = ix +1; i<len; i++) {
      if(pairs.indexOf(ix) > -1 || pairs.indexOf(i) > -1) continue;
      
      if(val + arr[i] === arg) { 
        pairs.push(ix);
        pairs.push(i); 
      }
    }
  });
  
  return pairs.reduce(function(a,b) { return a+b;}, 0) ;
}

```