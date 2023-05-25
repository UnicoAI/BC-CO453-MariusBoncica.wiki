# App02: Body Mass Index Calculator
## Description
BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children
<img width="600" alt="BMI Web App" src="https://user-images.githubusercontent.com/102974083/222536034-120a1bc2-5a4c-4b2f-a29d-8f0437e13fa4.png">

## Design
### UML Activity Diagram

<img width="296" alt="Diagram BMI CALCULATOR USE CASE" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/3696da56-9d0a-47a3-86fc-7e74b0572cdd">
<img width="428" alt="UML APP02" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/93670498-dcb5-4f44-90ae-314bfac9326d">

### UML Class Diagram (10 Marks)
Version1 Dagram
<img width="455" alt="BMI CLASS DIAGRAMS" src="https://user-images.githubusercontent.com/102974083/222536160-678ddb5b-301c-4520-a264-aa87647cb5fa.png">
Refactored Diagram
<img width="274" alt="App02 Class Diagram" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8d5c5cd6-3367-490e-bf8d-759587903921">

## Testing
### Console Screen Shots

1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

    

![BMI Calculator]()   

### Console App Screen Shots Stage 1 
  
<img width="304" alt="BM1 TEST1" src="https://user-images.githubusercontent.com/102974083/222536344-d5bce1b6-5338-4e76-b283-146fbaa86dfd.png">
<img width="307" alt="BMITEST1" src="https://user-images.githubusercontent.com/102974083/222536412-6689dce8-4c43-416f-b2b4-bd49e80ed5a7.png">
<img width="516" alt="BMITEST2" src="https://user-images.githubusercontent.com/102974083/222536429-a771e140-9101-4a90-81d1-6cb3c5b333a2.png">
<img width="485" alt="BMITEST4" src="https://user-images.githubusercontent.com/102974083/222536443-8b8d5a14-0449-4a26-bbc5-20397e7b6db2.png">
<img width="307" alt="BMITEST1" src="https://user-images.githubusercontent.com/102974083/233580181-13fb509c-60ca-4af5-bb11-832ff116f939.png">
<img width="516" alt="BMITEST2" src="https://user-images.githubusercontent.com/102974083/233580183-f653ad05-80fc-44d5-874a-b3a502da4ae3.png">
<img width="485" alt="BMITEST4" src="https://user-images.githubusercontent.com/102974083/233580185-e064b69f-ad32-4930-ad68-285fce4b1e6a.png">

Web Screensohts Stage1
<img width="349" alt="web app1" src="https://user-images.githubusercontent.com/102974083/233580188-34cb34e1-bfd5-49ed-8255-7e0c2ae62ef8.png">
<img width="944" alt="Web Appindex" src="https://user-images.githubusercontent.com/102974083/233580189-baed65e1-eba5-4301-8899-2b4ea8bf2a5d.png">
<img width="880" alt="WEBAPP FEETTO METERS" src="https://user-images.githubusercontent.com/102974083/233580190-28aca874-88c2-4efd-88f1-d0e57ee0a983.png">
<img width="875" alt="WEBAPP LIGHT YEARS TO MM" src="https://user-images.githubusercontent.com/102974083/233580193-27907e72-53d5-4cba-acc1-1881a424a811.png">
<img width="893" alt="WEBAPPDISTANCE MULTIPLE CHOICES" src="https://user-images.githubusercontent.com/102974083/233580195-3c0243c1-5b77-43a1-9bb4-fa853cbf7096.png">
<img width="863" alt="WEBAPPDISTANCEINTRO" src="https://user-images.githubusercontent.com/102974083/233580197-ddc2ca2b-6db8-4789-a778-ebf8f0ea1f2f.png">
<img width="880" alt="WEBAPPINCHTO METERS" src="https://user-images.githubusercontent.com/102974083/233580199-05383182-5054-4582-a5a4-c1d005f3cb0f.png">
<img width="859" alt="WEBAPPMILESTO METERS" src="https://user-images.githubusercontent.com/102974083/233580202-51db38dc-d27e-4aae-a60c-b81df13fcf8d.png">
<img width="304" alt="BM1 TEST1" src="https://user-images.githubusercontent.com/102974083/233580203-16e42633-d5ea-461c-acc1-e97579161f2f.png">

   
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **AND** Unit Tests 
Unit test
<img width="588" alt="BMI CALCULATOR TEST 61 PART1" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/45a051a9-5f73-4635-9344-755a5383f5ff">
<img width="591" alt="Test App02 61 Part2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b9d448f3-d6cb-407e-9012-e530f82fa294">

Black box Testing

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |17  |passed  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 17 | passes |
03 | Normal min | height = 1.8, weight = 59.95 | BMI = 18.5 | 18.5 | Passed

04 | Normal max | height = 1.8, weight = 80.68 | BMI = 24.9 | 24.9 | Passed
05 | Overweight min | height = 1.8, weight = 81 | BMI = 25 | 25 | Passed
06 | Overweight max | height = 1.8, weight = 96.88 | BMI = 29.9 | 29.9 | Passed
07 | Obese Class I min | height = 1.8, weight = 97.2 | BMI = 30 | 30 | Passed
08 | Obese Class I max | height = 1.8, weight = 113.08 | BMI = 34.9 | 34.9 | Passed
09 | Obese Class II min | height = 1.8, weight = 113.4 | BMI = 35 | 35 | Passed
10 | Obese Class II max | height = 1.8, weight = 129.28 | BMI = 39.9 | 39.9 | Passed
11 | Obese Class III min | height = 1.8, weight = 129.61 | BMI = 40 | 40 | Passed
12 | Obese Class III max | height = 1.8, weight = 162 | BMI = 50 | 50 | Passed

##Black Box Testing continue

Test No | Proposed Test | Data Entered (m & kg) | Expected Result | Actual Result | Comments
|:---:|-----|------|------|------|------|
01 | Underweight min | height = 1.8, weight = 55.08 | BMI = 17 | 17 | Passed
02 | Underweight max | height = 1.8, weight = 59.91 | BMI = 18.49 | 18.49 | Passed
03 | Normal min | height = 1.8, weight = 59.95 | BMI = 18.5 | 18.5 | Passed
04 | Normal max | height = 1.8, weight = 80.68 | BMI = 24.9 | 24.9 | Passed
05 | Overweight min | height = 1.8, weight = 81 | BMI = 25 | 25 | Passed
06 | Overweight max | height = 1.8, weight = 96.88 | BMI = 29.9 | 29.9 | Passed
07 | Obese Class I min | height = 1.8, weight = 97.2 | BMI = 30 | 30 | Passed
08 | Obese Class I max | height = 1.8, weight = 113.08 | BMI = 34.9 | 34.9 | Passed
09 | Obese Class II min | height = 1.8, weight = 113.4 | BMI = 35 | 35 | Passed
10 | Obese Class II max | height = 1.8, weight = 129.28 | BMI = 39.9 | 39.9 | Passed
11 | Obese Class III min | height = 1.8, weight = 129.61 | BMI = 40 | 40 | Passed
12 | Obese Class III max | height = 1.8, weight = 162 | BMI = 50 | 50 | Passed

#Web App BMI Calculator

Version1
<img width="944" alt="Web Appindex" src="https://user-images.githubusercontent.com/102974083/222537462-02fe1b20-389d-4ea7-954e-8940cc6a5684.png">
<img width="600" alt="BMI Web App" src="https://user-images.githubusercontent.com/102974083/222537545-69072ddb-6185-4a66-808f-6a319fc510a1.png">
<img width="891" alt="BMI UNDERWEIGHT" src="https://user-images.githubusercontent.com/102974083/233580348-89dd702c-f827-4d35-8bc3-5450155b1012.png">
<img width="600" alt="BMI Web App" src="https://user-images.githubusercontent.com/102974083/233580351-6b5d20e1-23c5-4da4-8747-b622ad2a0396.png">
<img width="889" alt="CLASS 3 BMI" src="https://user-images.githubusercontent.com/102974083/233580357-6390a839-816d-4518-8813-10979db77eef.png">
<img width="893" alt="BMI IMPERIAL OPTION" src="https://user-images.githubusercontent.com/102974083/233580363-314b95bf-aba1-437c-b69e-2a66dc103551.png">

Version 2

<img width="893" alt="Web app02 Normal" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/afb63c2d-f9f6-49b8-b9e0-0e9317aed8cc">
<img width="779" alt="Web Imperial Underweight" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/c6de71e0-4e0b-40b1-a380-33a8916879ab">
<img width="775" alt="Web Obese 1" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/75583f84-6322-407c-87c9-b5ab5d92a089">
<img width="821" alt="Web Obese 2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/d21e496b-3821-4ed2-9f87-179fe4b40382">
<img width="792" alt="Web Obese 3" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/003b5c10-c60b-4b31-952b-7097bb1bc773">
<img width="830" alt="Web Overwiright" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/1fe5af61-b7cf-4b41-9613-b875fad6d6ab">
<img width="900" alt="Wen App Metric input" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/4580d779-190a-42d5-805f-5e2319d3b0d5">
<img width="883" alt="Web app02 input imperial" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/d9aa6a0d-8216-48f5-8770-c93eae349bc7">

## MOBILE VERSION

<img width="356" alt="APP O2 MOBILE VERSION" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/d1189746-87f4-433c-896d-0f88bc0aa291">
<img width="260" alt="APP 02 MOBILE VERSION" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/51656b83-2a40-4186-9f14-7bd7621db5f5">

## Video
<p>Videos APP02</p>
<p>
<a href="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8b1cbf36-85a0-409a-bcfa-328ad721bb6c">Video App02 Console</a></p>
<p>
<a href="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/367d7562-e57c-46e9-9142-b0fc5789a5c3">Video App02 Web</a></p>

## Evaluation

1. A GUI version can be created for a better user experience.
2.A phone app that can be downloaded from Apple or Play store can be made for easy access.
3.Can add a database to store user's results to make the user look back and improve overtime.
4.can provide the user with tips to improve their BMI.
5.The results could have been calculated depending on age and gender.













