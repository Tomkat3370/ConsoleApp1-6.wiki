# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example, it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.

## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contain 1609.34 metres

## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter

## Design: UML Activity Diagram

### Stage 1
![Activity Diagram](https://github.com/Tomkat3370/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App01/Stage1%20Activity%20Diagram.jpg)

### Stage 3
![Activity Diagram](https://github.com/Tomkat3370/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App01/App01%20Stage3%20Activity%20Diagram%20UML.jpg)

## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/Tomkat3370/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App01/App01%20Class%20Diagram.jpg)

## Console Testing: Screenshots (16 Marks)
![Concole Testing]()

## Unit Testing (24 Marks)
![Unit Testing]()

## Web App Screenshots (16 Marks)
*A screenshot of the Web App version of the distance converter should be placed here*

## Testing: [Black Box]() (30 Marks)

## [Valid Data]()
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0 | ok |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | ok |
| 06 | Miles to Metres | miles = 2.0 | 3218.68 | 3218.68 | ok |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | ok |
| 08 | Metres to Miles | metres = 3218.68 | 2.0 | 2.0 | ok |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | ok |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | ok |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | ok |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | No Error Message | Add Error Message and A Check for Invalid Data |
| 02 | Invalid unit | choice = 55 | Error Message | No Error Message  | Add Error Message and A Check for Invalid Data |
| 03 | Invalid number | choice = "miles" | Error Message, Application Crashed | No Error Message  | Add Error Message and A Check for Invalid Data |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation: Limited knowledge of C# coding means I do not fully understand how to add some of the more complex element, such as the use of an enumeration for the distance units.
2. Improvement: Add a check and error message for all possible invalid data entries.
3. Extension: Add more conversion options.
4. Extension: Add more conversion calculations.
5. Limitation: The way the application is programmed you need a separate calculation method for each conversion.
