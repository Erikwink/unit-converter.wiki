

Summary of Test Cases:
|Test Case  | Description | Expected Result |Test status|notes|
|-- | -- | -- | -- |--|
|1 | Convert 1000 grams to pounds | 2.2|✅|
|2 | Handle invalid value input | Error: "Value needs to be a number"|✅|
|3 | Conversion between different unit types (fail) | Error: "Cannot convert between kmh and kg"|✅|
|4 | Decimal precision handling | 2.204|✅|
|4.1|Decimal rounding point|98.6 and 98.60|❌|Due to nodejs it will display 98.60 as 98.6 |
|4.2|Negative numbers|-3 and -3.01|❌|Numbers below 0 will always return the full number.|
|4.3|Numbers below 1|0.15|❌|Numbers below 1 will return the full number with decimals.
|5 | String mode | "2.205 lbs"|✅|
|6 | Calculation mode | Detailed calculation steps|✅|
|7 | Negative value conversion | -1.103 pounds|✅|

