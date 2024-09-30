1. Test of conversion (gram to pund)
Steps:

Create a new converter object.
call setValue(1000) to set the value to 1000.
Call converter.convert('g', 'lbs')
Expected result:

Result should be 2.20462
Exempel:

``` javascript
const converter = new Converter();
converter.setValue(1000);
console.log(converter.convert('g', 'lbs')); // Förväntat resultat: 2.20462
```