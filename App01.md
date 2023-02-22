# App01: Distance Converter 
# Author: Marius Boncica
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

#PROGRESS
##STAGE 1
###ACTIVITY DIAGRAM
<img width="403" alt="activity diagram" src="https://user-images.githubusercontent.com/102974083/216578902-d380ae5c-a66a-4b49-bb4c-4c42f9bd65ab.png">
###UML CLASS DIAGRAM
<img width="119" alt="class diagram" src="https://user-images.githubusercontent.com/102974083/216579094-e15962be-36fc-4afe-bc9c-d2260b842ec4.png">
###TEST STAGE1
<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/216579162-158eec0f-de87-49fb-ab18-013a416cc582.png">
##St
<img width="398" alt="miles meter feet stage2" src="https://user-images.githubusercontent.com/102974083/216597537-a1577ff2-9bf0-465f-859e-8895ce29af97.png">
age 2
## STAGE 2 REFACTORING
###TESTING
<img width="658" alt="version 6 refactoring" src="https://user-images.githubusercontent.com/102974083/218120659-5fdf6e6d-c2a9-409a-982b-7ddb2918c100.png">
###CODE MATRIX VERSION 1
<img width="652" alt="code matrix app1 v1" src="https://user-images.githubusercontent.com/102974083/218120735-e5072818-8570-4414-8d16-78ac5a9b2ce7.png">
###CODE MATRIX VERSION 2
<img width="828" alt="code matrix app1 v2" src="https://user-images.githubusercontent.com/102974083/218120825-a8861f3d-6871-42ff-8f17-b18d73c94408.png">



## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](<img width="658" alt="version 6 refactoring" src="https://user-images.githubusercontent.com/102974083/218120659-5fdf6e6d-c2a9-409a-982b-7ddb2918c100.png">)
### Screen Shot 2 

Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
<img width="658" alt="version 6 refactoring" src="https://user-images.githubusercontent.com/102974083/218120659-5fdf6e6d-c2a9-409a-982b-7ddb2918c100.png">
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/216579162-158eec0f-de87-49fb-ab18-013a416cc582.png">)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |1056  |ok |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok|
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.68 |ok |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2 | ok|
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 |ok |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 |ok |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
