## Wat is context?

Context is gerelateerd aan objecten. Het refereert naar het object die aan een functie toebehoort. Een keyword in dit verhaal is 'this'. 'This' verwijst naar het object in een bepaalde functie. Het behoort dus in de zelfde scope. 

Wanneer je bijvoorbeeld een object in een functie laat kan je dit object als 'this' benoemen.

```Javascript
const coffee = {
  strong: true,
  info: function() {
    console.log(`The coffee is ${this.strong ? '' : 'not '}strong`)
  },
}

coffee.info() // The coffee is strong
```
Je kan elke functie binden aan elke context
