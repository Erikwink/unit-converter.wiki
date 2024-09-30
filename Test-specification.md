## Objective:
The purpose of these tests is to validate the functionality, error handling, and edge cases of the Converter class, ensuring that unit conversions (weight, speed, temperature) are performed correctly and consistently.

## Scope:
The tests will cover the following functionalities of the Converter class:

* Setting values and converting between units.
* Handling invalid inputs.
* Decimal rounding.
* Switching between string and calculation modes.
* Handling conversions across different types (e.g., speed to weight).
* Edge case handling like zero values, negative values, and non-numeric inputs.

## Test Case 1: Convert weight from grams to pounds
Test Objective: Verify that the module correctly converts a value in grams to pounds.

Test Steps:

Create a new Converter object.
Call setValue(1000) to set the value to 1000 grams.
Call convert('g', 'lbs') to convert from grams to pounds.
Expected Result:

The result should be approximately 2.20462 pounds.
Execution Example:

```javascript

const converter = new Converter();
converter.setValue(1000);
console.log(converter.convert('g', 'lbs')); // Expected output: 2.20462
```
## Test Case 2: Handle invalid value input
Test Objective: Ensure that non-numeric inputs throw an error when passed to setValue.

Test Steps:

Create a new Converter object.
Call setValue('notANumber') and observe the result.
Expected Result:

The system should throw an error with the message: "Value needs to be a number".
Execution Example:

```javascript

const converter = new Converter();
try {
  converter.setValue('notANumber');
} catch (error) {
  console.log(error.message); // Expected output: Value needs to be a number
}
```
## Test Case 3: Conversion between different unit types (should fail)
Test Objective: Verify that converting between different unit types (e.g., speed to weight) throws an error.

Test Steps:

Create a new Converter object.
Call setValue(100) to set the value to 100 km/h.
Call convert('km/h', 'kg') to attempt converting speed to weight.
Expected Result:

An error should be thrown with the message: "Cannot convert between km/h and kg".
Execution Example:

```javascript
const converter = new Converter();
converter.setValue(100);
try {
  console.log(converter.convert('km/h', 'kg'));
} catch (error) {
  console.log(error.message); // Expected output: Cannot convert between km/h and kg
}
```
## Test Case 4: Decimal precision handling
Test Objective: Ensure that decimal precision is correctly applied when converting values.

Test Steps:

Create a new Converter object.
Call setValue(1000) and then set the decimals using setDecimals(3).
Call convert('g', 'lbs') to convert from grams to pounds.
Expected Result:

The result should be 2.205 pounds.
Execution Example:

```javascript
const converter = new Converter();
converter.setValue(1000).setDecimals(3);
console.log(converter.convert('g', 'lbs')); // Expected output: 2.205
```
## Test Case 5: String mode
Test Objective: Ensure that when string mode is enabled, the result is returned as a descriptive string.

Test Steps:

Create a new Converter object.
Call setValue(1000) and enable string mode with stringMode(true).
Call convert('g', 'lbs') to convert from grams to pounds.
Expected Result:

The result should be a string: "1000 grams is 2.205 pounds".
Execution Example:

```javascript

const converter = new Converter();
converter.setValue(1000).stringMode(true);
console.log(converter.convert('g', 'lbs')); // Expected output: 1000 grams is 2.205 pounds
```
## Test Case 6: Calculation mode
Test Objective: Ensure that calculation mode returns a detailed breakdown of the conversion steps.

Test Steps:

Create a new Converter object.
Call setValue(1000) and enable calculation mode with calculationMode(true).
Call convert('g', 'lbs') to convert from grams to pounds.
Expected Result:

The result should include detailed calculation steps (depending on how getCalculationSteps is implemented).
Execution Example:

```javascript
const converter = new Converter();
converter.setValue(1000).calculationMode(true);
console.log(converter.convert('g', 'lbs')); // Expected output: Detailed calculation steps
```
## Test Case 7: Negative value conversion
Test Objective: Ensure that negative values are correctly converted and rounded.

Test Steps:

Create a new Converter object.
Call setValue(-500) to set a negative value.
Call convert('g', 'lbs') to convert from grams to pounds.
Expected Result:

The result should be approximately -1.10231 pounds.
Execution Example:

```javascript

const converter = new Converter();
converter.setValue(-500);
console.log(converter.convert('g', 'lbs')); // Expected output: -1.10231
```