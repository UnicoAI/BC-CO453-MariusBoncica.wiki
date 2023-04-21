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
<img width="349" alt="web app1" src="https://user-images.githubusercontent.com/102974083/222480613-1a2b6321-61f7-4e98-8500-b4e4e9678da6.png">

<img width="657" alt="test1p10" src="https://user-images.githubusercontent.com/102974083/222480485-78e388f7-5fe6-4670-8e52-f01bffa6dd6d.png">

###TEST STAGE1
<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/216579162-158eec0f-de87-49fb-ab18-013a416cc582.png">
##St
<img width="398" alt="miles meter feet stage2" src="https://user-images.githubusercontent.com/102974083/216597537-a1577ff2-9bf0-465f-859e-8895ce29af97.png">
<img width="577" alt="testUnitApp01" src="https://user-images.githubusercontent.com/102974083/233579559-13e850b2-0147-46ad-9095-29d2945d2df0.png">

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
<img width="403" alt="activity diagram" src="https://user-images.githubusercontent.com/102974083/216578902-d380ae5c-a66a-4b49-bb4c-4c42f9bd65ab.png">

*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram]
<img width="403" alt="activity diagram" src="https://user-images.githubusercontent.com/102974083/216578902-d380ae5c-a66a-4b49-bb4c-4c42f9bd65ab.png">

### Class Diagram
<img width="119" alt="class diagram" src="https://user-images.githubusercontent.com/102974083/222477428-fd82a145-01df-4ab6-bef8-3f8b5ab4d93b.png">
<img width="604" alt="class diagramm app01 relations" src="https://user-images.githubusercontent.com/102974083/222478876-c2c4b068-7d5f-4b04-859d-6e3ca864d5c9.png">


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](
<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/222477526-f0254fa0-1e88-4f1c-b8b0-7536484a547f.png">
)
### Screen Shot 2 

Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

<img width="256" alt="testp50" src="https://user-images.githubusercontent.com/102974083/222477810-e386fcdb-571f-4db9-9f33-b3a7dabb90e4.png">


### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working
<img width="373" alt="testp40" src="https://user-images.githubusercontent.com/102974083/222477905-fe1f7b82-1c60-48c9-b816-6788b99d6a66.png">

## Feature Testing
### Unit Testing (50% of Testing)
<img width="577" alt="testUnitApp01" src="https://user-images.githubusercontent.com/102974083/222534766-53b014f0-0599-4278-b498-90bd95e25dc8.png">


![Unit Testing](<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/216579162-158eec0f-de87-49fb-ab18-013a416cc582.png">)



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
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|    | Error Message & repeat |passed|
| 02 | Invalid distance | miles = -50 | Error Message & repeat |    | Error Message & repeat|passed|
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message & repeat |passed|
### WEB Application
<img width="345" alt="Distance converter web app" src="https://user-images.githubusercontent.com/102974083/222478619-d7fd5953-cc7d-4a08-acf9-c7f6791ed622.png">
<img width="944" alt="Web Appindex" src="https://user-images.githubusercontent.com/102974083/233579916-212fbe2c-04f2-48c4-bdca-cf3b4a0380ff.png">
<img width="880" alt="WEBAPP FEETTO METERS" src="https://user-images.githubusercontent.com/102974083/233579921-fdd41f35-d574-43e1-9726-182e9c4b4b27.png">
<img width="875" alt="WEBAPP LIGHT YEARS TO MM" src="https://user-images.githubusercontent.com/102974083/233579923-076c0ecb-02c1-4bd9-a5cf-f5879c799e6d.png">
<img width="893" alt="WEBAPPDISTANCE MULTIPLE CHOICES" src="https://user-images.githubusercontent.com/102974083/233579925-4512fd1a-d8f2-4dff-9d6e-e8b613023695.png">
<img width="863" alt="WEBAPPDISTANCEINTRO" src="https://user-images.githubusercontent.com/102974083/233579927-efdf2d1f-12b3-4135-ad46-5b0257c8ab35.png">
<img width="880" alt="WEBAPPINCHTO METERS" src="https://user-images.githubusercontent.com/102974083/233579929-27622fe4-7a43-4f26-b11b-6e4a0c305c24.png">
<img width="859" alt="WEBAPPMILESTO METERS" src="https://user-images.githubusercontent.com/102974083/233579931-61c3508b-70d3-4d18-a7bd-64551dd33e71.png">
<img width="577" alt="testUnitApp01" src="https://user-images.githubusercontent.com/102974083/233579935-a722eb60-92a2-41e8-8ef4-2aea1559d0df.png">
<img width="349" alt="web app1" src="https://user-images.githubusercontent.com/102974083/233579937-6b688e13-bcb5-4fe9-ba29-edfcff355b0a.png">

## Evaluation

1. A mobile version of this app can be created for mobile devices.
2. This app can be made in a GUI for enhanced user experience
3. To provide an additional layer of confirmation, a prompt can be added for users to confirm their unit selection before proceeding.
4. After a convertion, a prompt could be added to restart the app if necessary.
5. After a convertion, a prompt could be added to restart the app if necessary.
