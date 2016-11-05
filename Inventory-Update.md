```
function updateInventory(arr1, arr2) {
  var obj = {},
      result = [];
  
  for(var i=0, len=arr1.length; i<len; i++) {
    item = arr1[i][1];
    obj[item] = arr1[i][0];
  }
  
  i = 0;
  len = arr2.length;
  for(; i<len; i++) {
    item = arr2[i][1];
    obj[item] = obj[item] || 0;
    obj[item] += arr2[i][0];
  }
  
  for(var item in obj) {
    result.push([obj[item], item]);    
  }
  
  result.sort(function(a, b) {
    if(a[1] < b[1]) { return -1; }
    if(a[1]> b[1]) { return 1; }
    return 0;
  });
                
  return result;
}


```