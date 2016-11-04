```
function checkCashRegister(price, cash, cid) {
  var changes = [];

  var stdCurrencies = { PENNY: 0.01, NICKEL: 0.05, DIME: 0.10, QUARTER: 0.25, ONE: 1, FIVE: 5, TEN: 10, TWENTY: 20, 'ONE HUNDRED': 100 };
  
  var totalCash = +cid.map(function(a) { return a[1];})
                      .reduce(function(a,b) { return a + b;} ).toFixed(2);
  var totalChange = +(cash - price).toFixed(2);
  
  if(totalChange === totalCash) {
    return 'Closed';
  }
  
  for(var stdCurrency, curCurrency, curAmount, curType, stdAmount, len = cid.length, i = len - 1; i>=0; i--) {
    curCurrency = +cid[i][1].toFixed(2);
    curType = cid[i][0];
    stdCurrency = stdCurrencies[curType];
    if(stdCurrency > totalChange) continue;
   
    stdAmount = Math.floor(curCurrency / stdCurrency);
    
    if(curCurrency >= totalChange) {
      stdAmount = Math.floor(totalChange / stdCurrency);
    }
    curAmount = stdAmount * stdCurrency;
    totalChange = (totalChange - curAmount).toFixed(2);
    cid[i][1] = (+cid[i][1] - curAmount).toFixed(2);
    
    changes.push([curType, curAmount]);
  }
  
  var changeAmount = +changes.map(function(a) { return a[1]; }).reduce(function(a,b) {
    return a+b;
  }).toFixed(2);
  
  if(changeAmount < totalChange) {
    return 'Insufficient Funds';
  }
  
  return changes;
}

```