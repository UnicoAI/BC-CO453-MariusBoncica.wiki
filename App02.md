# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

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
<img width="667" alt="BMI Activity diagram" src="https://user-images.githubusercontent.com/102974083/222536141-4248db6d-d786-47f8-aa06-e206623b8ef8.png">

### UML Class Diagram (10 Marks)
<img width="455" alt="BMI CLASS DIAGRAMS" src="https://user-images.githubusercontent.com/102974083/222536160-678ddb5b-301c-4520-a264-aa87647cb5fa.png">

## Testing
### Console Screen Shots

1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator]()   

### Web Screen Shots 
   
<img width="304" alt="BM1 TEST1" src="https://user-images.githubusercontent.com/102974083/222536344-d5bce1b6-5338-4e76-b283-146fbaa86dfd.png">
<img width="307" alt="BMITEST1" src="https://user-images.githubusercontent.com/102974083/222536412-6689dce8-4c43-416f-b2b4-bd49e80ed5a7.png">
<img width="516" alt="BMITEST2" src="https://user-images.githubusercontent.com/102974083/222536429-a771e140-9101-4a90-81d1-6cb3c5b333a2.png">
<img width="485" alt="BMITEST4" src="https://user-images.githubusercontent.com/102974083/222536443-8b8d5a14-0449-4a26-bbc5-20397e7b6db2.png">

   
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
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

##Black Box Testing

Test No | Proposed Test | Data Entered (m & kg) | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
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
<img width="944" alt="Web Appindex" src="https://user-images.githubusercontent.com/102974083/222537462-02fe1b20-389d-4ea7-954e-8940cc6a5684.png">
<img width="600" alt="BMI Web App" src="https://user-images.githubusercontent.com/102974083/222537545-69072ddb-6185-4a66-808f-6a319fc510a1.png">

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. A GUI version can be created for a better user experience.
2.A phone app can be made for easy access.
3.Can add a way to store user's results to make the user look back and improve overtime.
4.can provide the user with tips to improve their BMI.
5.The results could have been calculated depending on age and gender.













