|Names|Reflections from Clean Code chapter 2|
|--|--|
|1 **converter**<br> Name of the main class|**Class Names** <br> Converter is a noun but could be more clear with a name like unit-converter |
|2 **toStandardMessure** <br> name of object key in my converters|**Avoid Disinformation** <br> Misspelled name can cause confusion when developing further. Change the name! |
|3 **fromStandardUnit(value, unit)**<br> Method inside baseConverter, that converts the value to the standard value|**Don’t Add Gratuitous Context** <br> In the context the unit in the name might seem unessecary.|
|4 **formOfUnits** <br> Name of object key in converters |**Use intention-revealing names** <br> Could be clearer what that the name represents. Like unitSystem|
|5 **setValue** <br> Public method that sets the value of conversion|**Method Names**<br> SetValue is a verb that indicates an action. <br> **Use intention revealing names** <br> Could be more specific with "setInputValue".|

After reading chapter 2 i realised that ive been writing code for myself before. Even though i understand it its harder to make the code understandable to others. For example "***Avoid Missinformation***" made me realise that i misspelled "toStandardMessure" which wont bother me to much while working on my code but for someone else it would be really confusing. 
I realised that the naming in my converters where violating "***Pick on word per concept***". I used g, kg and so on for my weight converter but for my temperature converter i used the full names celsius, fahrenheit. Would be a lot less confusing to use the same pattern. This is not something ive been thinking about to much before but it makes a lot of sense now.
I also think that planing ahead of writing the code will help a lot with "***Add Meaningfull Context***". If you see the whole picture you can spot where the names needs to be changed to make them understandable.

|Methods|Reflections from Clean Code chapter 3|
|--|--|
|1 **stringMode(boolean)**<br> Public method that changes the desired output|**Avoid flag arguments**<br> The point of stringMode is to determin the return value of converter.  <br> **Use Descriptive Names** <br> Could have a more descriptive name. Like enableStringMode.|
|2 **#checkDecimals(number)** <br> Private method that decides how many decimals to include in the return value|**To Many Responsibilities** <br> The method includes error-handeling, Negative numbers. Could be separated into more methods.|
|3 **convert(fromUnit, toUnit)**<br> The main method for converting values|**Too Many Responsibilities**<br> The return value is determined from flags inside the class. Could be broken out to separate methods for string, number, and calculated value. ex. convertToString(), convertToNumber()... |
|4 **fromStandardUnit(value, unit)**<br> Method inside baseConverter, that converts the value to the standard value |**Command query separation** <br> Method returns a converted value but also manages the internal state of the class which according to the book should be avoided. Could break out to separate methods.|
|5 **Constructor**<br> The constructor of the Converter class.|**Too Many Responsibilities** <br> Handles errors and maps different converters to the right units. Acording to SRP it should be in a method that is called from the constructor|

After reading chapter 3 i realised many parts of my code which didn't apply by the rules. "***Avoid flag arguments***" is nothing i ever considered to be a bad thing. But now it makes sense to let the user call different methods for differet return values rather then keeping track of a flag. 
Big methods is something ive been doing aswell, for me it made more sense to make one method that does the job rather then several small. But considering the understandability and maintainace of it, it makes sense to make several smaller methods that works togheter and does their part good. 
A method that returns a value but changes a state aswell "***Command Query Separation***" is another thing i haven't really thought about. For me it makes the code easier to write but i can see that in bigger scales i could be problematic while maintaining a lot of dependencies. 


## Reflection
Working on this module have made me think a bit differently 
Avoid Disinformation
Correct spelling and avoiding misleading names are crucial for clarity.


