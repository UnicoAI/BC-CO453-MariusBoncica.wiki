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

<p>
<img width="657" alt="test1p10" src="https://user-images.githubusercontent.com/102974083/222480485-78e388f7-5fe6-4670-8e52-f01bffa6dd6d.png">
</p>
###TEST STAGE1
<p>
<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/216579162-158eec0f-de87-49fb-ab18-013a416cc582.png">
</p>
##Stage2
<p>
<img width="398" alt="miles meter feet stage2" src="https://user-images.githubusercontent.com/102974083/216597537-a1577ff2-9bf0-465f-859e-8895ce29af97.png"></p>

Test Stage 2
<p>
<img width="583" alt="UNIT TEST DISTANCE CONVERTER" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8b9d9dff-88a0-4f72-9186-23e1b596dfa9">
</p>

## STAGE 3 REFACTORING
<p>
<img width="242" alt="INTRO PROGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/d00eb30f-1a16-48c4-97b0-c2db56fea148">

<img width="268" alt="meters to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/e69143bc-707a-4a02-bf74-6a0e2c703e4a">

<img width="299" alt="milimeters to feet" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/9e749763-aefa-45a0-b11b-d2dc4bae3fbd">

<img width="295" alt="CENTIMETER TO INCHES" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/05c4c33b-e778-47db-891e-4942e7aaec55">

<img width="331" alt="feet to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/17920b8b-a1c0-4465-9f76-bd3ee94ef80b">

<img width="242" alt="INTRO PROGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/314e868a-034b-47f4-a749-b140b01374d0">

<img width="290" alt="km to inches" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/d6be8b5c-f000-4ab2-b807-b22fd993a158">

<img width="280" alt="km to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/9e382f1e-386e-4975-af18-d0a8772309d8">

<img width="293" alt="lightyears to kilometers" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/3ad3dbae-6ad8-4771-a614-cc3c31d47dde">

<img width="313" alt="MENU OPTION" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/35d20561-bc0b-40f6-aaf4-33319fd87f60">

<img width="241" alt="meters to feet" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/87d22b9b-565e-43a1-8a1c-98ae748a8d7a">

<img width="265" alt="meters to kilometres" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/e536210e-fb38-4fc9-ba5a-c623d9f796c5">

<img width="268" alt="meters to meters" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8c824604-a125-4428-9819-fa808ceb0279">

</p>

###TESTING
<p>
<img width="658" alt="version 6 refactoring" src="https://user-images.githubusercontent.com/102974083/218120659-5fdf6e6d-c2a9-409a-982b-7ddb2918c100.png">
</p>
<p>
<img width="290" alt="km to inches" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/14ad4b0e-c17e-4547-ad63-0d6b5aaad2b4">

<img width="280" alt="km to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/c09ce580-b3fe-4d89-9435-c2191dc46729">

<img width="293" alt="lightyears to kilometers" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/6b227e60-9c5a-4fb9-a8e8-7d0881d26f1e">
</p>
<img width="241" alt="meters to feet" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/6f87fed7-533a-4707-9818-817bec96cd59">

<img width="265" alt="meters to kilometres" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/4974338b-418b-4c84-ae87-ccd7f4bc10d5">

<img width="268" alt="meters to meters" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/d89e75e9-4855-42b0-a9a2-cec512ab3ecd">

<img width="268" alt="meters to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/97b799f8-5858-42d4-aecf-f170f0c92e8b">

<img width="299" alt="milimeters to feet" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/3ee7b803-a0e5-4cb4-b71c-7acdbb2cd90b">

<img width="295" alt="CENTIMETER TO INCHES" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/2ae56445-e46c-4c6a-bdbc-0655def6128e">
<p>
<img width="331" alt="feet to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b0c1a9d5-527f-454f-ac04-bd669fd70609">
</p>

###UNIT TESTING
<p>
<img width="597" alt="TOTAL TESTS" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/e6e5af2a-9f10-4bec-aed4-cdd8bcccac9f">
</p>
<img width="583" alt="UNIT TEST DISTANCE CONVERTER" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8b9d9dff-88a0-4f72-9186-23e1b596dfa9">

<img width="295" alt="CENTIMETER TO INCHES" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/9e44c87c-9cdc-4cda-8130-67c922b1d864">

<img width="331" alt="feet to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/a01ca979-e163-4ad3-b17b-98145482b679">

<img width="290" alt="km to inches" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/1bcad5c8-e5a6-4bd6-8abc-796f7ca06c37">

<img width="280" alt="km to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/f5ffc3e7-77bd-4494-b6ba-84f671daa2c2">
<img width="293" alt="lightyears to kilometers" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/5166f0c0-c58b-424e-8851-9cc206675660">

<img width="241" alt="meters to feet" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/415b6b7d-bc5b-4937-9043-202fcec8d151">

<img width="265" alt="meters to kilometres" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/48f8bbc0-33f0-481e-ae92-651414c0136e">

<img width="268" alt="meters to meters" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/637fde77-5f0b-49b1-b337-357ce791bf86">
<img width="268" alt="meters to miles" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/53b51b3d-2d2e-4ad8-bf59-bb73ae151ba0">

<img width="299" alt="milimeters to feet" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/17d711ed-37ba-434a-a39f-38f1da7cfcfc">

<img width="347" alt="TEST UNICONVERTER 3" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/efbd2a11-41a5-4a37-b463-5a51c7b13eaf">
<p>
<img width="590" alt="Test UNIT CONVERTER 2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/72c630aa-8643-4dd0-9663-d6f3a0ceea32">
</p>
###CODE MATRIX VERSION 1
<p>
<img width="652" alt="code matrix app1 v1" src="https://user-images.githubusercontent.com/102974083/218120735-e5072818-8570-4414-8d16-78ac5a9b2ce7.png">
</p>
###CODE MATRIX VERSION 2


<img width="828" alt="code matrix app1 v2" src="https://user-images.githubusercontent.com/102974083/218120825-a8861f3d-6871-42ff-8f17-b18d73c94408.png">

<img width="596" alt="MATRIX GENERAL" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/878f309c-5518-4a51-80df-b20780061ec2">

<img width="590" alt="MATRIX DISTANCE CONVERTER" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/ddd609af-c926-4c6e-a2b7-02d5b87d019f">



## UML Design

<img width="290" alt="APP01 DIAGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/3e0f25b7-2a48-4e33-a1f3-2e73557e1bfa">


### Activity Diagram

<img width="566" alt="Diagram activiity stage 1" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/a120785c-f4db-4dfe-8757-f2bf31f66db7">
<img width="490" alt="Activitiy stage 2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8a6b7844-3b89-43b0-976d-5d139ec75925">

<img width="337" alt="Use Case" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/4b6b7580-db7a-4154-b4b7-89edaeaf8b51">


### Class Diagram
<img width="290" alt="APP01 DIAGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/c72eba85-3ee1-4047-aee9-85c7bd8272fc">


## Required Screen Shots
### Screen Shot 1 
<img width="295" alt="CENTIMETER TO INCHES" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/c0f0ce14-2ade-4c29-820a-06f7e7625550">

### Screen Shot 2 
<p>
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
</p>
<img width="256" alt="testp50" src="https://user-images.githubusercontent.com/102974083/222477810-e386fcdb-571f-4db9-9f33-b3a7dabb90e4.png">


### Screen Shot 3
<p>
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
</p>
<img width="366" alt="error" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b51270f1-744e-4a79-b5ab-5ec8e45de629">

### Screen Shot 4
<p>Screen shots showing that the outstanding features are working</p>
<img width="373" alt="testp40" src="https://user-images.githubusercontent.com/102974083/222477905-fe1f7b82-1c60-48c9-b816-6788b99d6a66.png">
<img width="290" alt="km to inches" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/25e81e59-1a0b-4feb-b8da-afe313e0aa1f">

## Feature Testing
### Unit Testing (50% of Testing)
<p>
<img width="597" alt="TOTAL TESTS" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/ab12eaf5-2c8a-4a92-8d97-585ce08c4744">
<img width="583" alt="UNIT TEST DISTANCE CONVERTER" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/bdf5f780-cc0c-4539-bcd9-fb4386ed83a0"></p>
<img width="590" alt="Test UNIT CONVERTER 2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/de9ff2b2-2ec0-40f0-9e2e-2df30b77fa10">


![Unit Testing](<img width="344" alt="appstage1" src="https://user-images.githubusercontent.com/102974083/216579162-158eec0f-de87-49fb-ab18-013a416cc582.png">)

<p>
<img width="583" alt="UNIT TEST DISTANCE CONVERTER" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8b9d9dff-88a0-4f72-9186-23e1b596dfa9">
</p>
### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet    | miles = 2.0        | 10560|   |   1056  |ok  |
| 02 | Feet to Miles    | feet = 10560       | 2.0 |    | 2.0     | ok |
| 03 | Miles to Metres  | metres = 2.0       | 3218.69| | 3218.68 |ok  |
| 04 | Metres to Miles  | metres = 3218.69   | 2.0|     | 2       | ok |
| 05 | Metres to Feet   | metres = 2.0       | 6.56168| | 6.56168 |ok  |
| 06 | Feet to Metres   | feet = 6.56168     | 2.0Z     | 2.0     | ok |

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
<img widt
<img width="347" alt="TEST UNICONVERTER 3" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/a3323fa6-41ab-4882-9781-3de857c3f653">

Final Web Version
<pHave been tested all the functions of the application to convert distance from unit selcted to outout selected and displayed in the browser.</p>
<img width="950" alt="iNTRO WEB" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8a739393-4d13-41cf-992b-371ce9884a94">
<img width="941" alt="Web unit available" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/795c19b6-d496-41a7-8e83-8e0878818ec0">
<img width="890" alt="WEB2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/36e64f60-611f-4fc5-82c3-f6b1caeb9094">

<img width="349" alt="web app1" src="https://user-images.githubusercontent.com/102974083/233579937-6b688e13-bcb5-4fe9-ba29-edfcff355b0a.png">
<img width="847" alt="WEB3" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/945808f3-e98a-4217-b216-97694ec82237">
<img width="875" alt="WEB4" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/025fac24-d57b-4999-8ca1-f7abfc29452b">
<img width="854" alt="WEB5" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/f473e7de-aabd-45a7-aab3-2d542a8ce4a6">
<img width="852" alt="WEB6" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/2652ede5-f186-4e4b-9605-7f62b554e4fb">
<img width="914" alt="WEB7" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/6606750d-4f87-4974-ae25-d0f2cb4ea90d">
<img width="956" alt="APP01 MENU" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/16f8d680-6da0-4e16-b8b5-3afeaa8a2e27">
## Video
1. App01  Video Console App
<p>
[app01console.webm](https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/f9aba7bf-315b-400b-a80b-83e35be02e3f)</p>
<p>
2. App01 Web  VideoM</p>
<p>
[app01web.webm](https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/1a053234-f765-4c28-8a37-b9df48c1e062)</p>

## Evaluation

1. A mobile version of this app can be created for mobile devices.
2. This app can be made in a GUI for enhanced user experience
3. To provide an additional layer of confirmation, a prompt can be added for users to confirm their unit selection before proceeding.
4. After a conversion, a prompt could be added to restart the app if necessary.
5. After a conversion, a prompt could be added to restart the app if necessary.
