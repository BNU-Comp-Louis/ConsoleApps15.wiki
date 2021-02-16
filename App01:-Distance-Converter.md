# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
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
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing/Class_Diagram1.jpg)

*This was completed in Visual Studio which cannot display the relationships and therefore gets less marks (2) than the same diagram completed in Visual Paradigm.*
## Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing/Test2.jpg)

## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing/Unit%20testing.jpg)

*This screen shot needs replacing by the students own unit testing*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0  | ok |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0  | ok |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34  | ok |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.69 | ok |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | ok |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0 | ok |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | ok |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | ok |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | ok |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | Feet = 1 Feet | Error Message | Error Message  | Ok |
| 02 | Invalid unit | choice = 11 | Error Message | Error Message | Ok |
| 03 | Invalid number | choice = "miles" | Error Message | Error Message | Ok |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. After every Conversion has been completed the app will ask the user if they wish to close the application every time. To Improve this a Menu item to quit the application would be more efficient.
2. Limited amount of conversions that the user can select. 
3. The user Can select the same conversion type and the app will not throw an error message that the conversion measurement is the same.
4. Some of the answers provided are 16 digits long would be better to simply display up to 5 digits after the decimal point to improve the look of results.
5. The Application Will does not allow negative numbers however the error message does not make sense as it says only digits allowed.