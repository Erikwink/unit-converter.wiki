|Names|Reflections from Clean Code chapter 2|
|--|--|
|1 **converter**<br> Name of the main class|**Class Names** <br> Converter is a noun but could be more clear with a name like unit-converter |
|2 **toStandardMessure** <br> name of object key in my converters|**Avoid Disinformation** <br> Misspelled name can cause confusion when developing further <br> **Meaningfull distinction???** |
|3 **fromStandardUnit(value, unit)**<br> Method inside baseConverter, that converts the value to the standard value|**Don’t Add Gratuitous Context** <br> In the context the unit in the name might seem unessecary.|
|4 **formOfUnits** <br> Name of object key in converters |**Use intention-revealing names** <br> Could be clearer what that the name represents. Like unitSystem|
|5 **setValue** <br> Public method that sets the value of conversion|**Method Names**<br> SetValue is a verb that indicates an action. <br> **Use intention revealing names** <br> Could be more specific with "setInputValue".|



|Methods|Reflections from Clean Code chapter 3|
|--|--|
|1 **stringMode(boolean)**<br> Public method that changes the desired output|**Avoid flag arguments**<br> The point of stringMode is to determin the return value of converter.  <br> **Use Descriptive Names** <br> Could have a more descriptive name. Like enableStringMode.|
|2 **#checkDecimals(number)** <br> Private method that decides how many decimals to include in the return value|**To Many Responsibilities** <br> The method includes error-handeling, Negative numbers. Could be separated into more methods.|
|3 **convert(fromUnit, toUnit)**<br> The main method for converting values|**Too Many Responsibilities**<br> The return value is determined from flags inside the class. Could be broken out to separate methods for string, number, and calculated value. |
|4 **fromStandardUnit(value, unit)**<br> Method inside baseConverter, that converts the value to the standard value |**one level of abstraction** <br> Method handles both errors and conversion, and pushes strings to an array. Could break out to more methods.|
|5 **Constructor**|**Too Many Responsibilities** <br> Handles errors and maps different converters to the right units. Acording to SRP it should be in a method that is called from the constructor|

I realised that the naming in my converters where violating **Pick on word per concept**. I used g, kg and so on for my weight converter but for my temperature converter i used the full names celsius, fahrenheit. Would be a lot less confusing to use the same pattern.