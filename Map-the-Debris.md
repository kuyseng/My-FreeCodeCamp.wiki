```
function orbitalPeriod(arr) {
 
  return arr.map(function(obj) {
    return {name: obj.name, orbitalPeriod: getOrbitalPeriod(obj.avgAlt)};
  });
  
  function getOrbitalPeriod(avgAlt) {    
    // 2*PI * sqrt(r**3/GM)
    var GM = 398600.4418;
    var earthRadius = 6367.4447;
    var r3 = Math.pow(earthRadius + avgAlt, 3);
    return Math.round((2 * Math.PI) * Math.sqrt(r3/GM));
  }
}

```