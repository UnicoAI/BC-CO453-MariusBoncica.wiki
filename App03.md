# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
**
<img width="368" alt="UML USE CASE APP03" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/9540b7a7-529f-41f8-82e1-35296c5d4f3a">
<img width="358" alt="Diagram Activity" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/84baf59f-94fb-469d-af96-3ab74a106d2c">



### UML: Class Diagram 
**
<img width="400" alt="UML CLASS DIAGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/ca7a8eb5-e150-4f67-8add-a73f4be76fae">

## Testing

Valid Data

Test Type | Input Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Test Grade A 100 Marks | Total: 100, Marks:100 | A | A | pass
Test Grade A 70 Marks | Total: 100, Marks:70 | A | A | pass
Test Grade A 80 Marks | Total: 100, Marks:80 | A | A | pass
Test Grade A 90 Marks | Total: 100, Marks:90 | A | A | pass
Test Grade A Random Loop Test: 1 | Marks:89 | A | A | pass
Test Grade A Random Loop Test: 2 | Marks:71 | A | A | pass
Test Grade A Random Loop Test: 3 | Marks:89 | A | A | pass
Test Grade A Random Loop Test: 4 | Marks:76 | A | A | pass
Test Grade A Random Loop Test: 5 | Marks:80 | A | A | pass
Test Grade B 60 Marks | Total: 100, Marks:60 | B | B | pass
Test Grade B Random Loop Test: 1 | Marks:68 | B | B | pass
Test Grade B Random Loop Test: 2 | Marks:69 | B | B | pass
Test Grade B Random Loop Test: 3 | Marks:63 | B | B | pass
Test Grade B Random Loop Test: 4 | Marks:60 | B | B | pass
Test Grade B Random Loop Test: 5 | Marks:62 | B | B | pass
Test Grade C 50 Marks | Total: 100, Marks:50 | C | C | pass
Test Grade C Random Loop Test: 1 | Marks:51 | C | C | pass
Test Grade C Random Loop Test: 2 | Marks:58 | C | C | pass
Test Grade C Random Loop Test: 3 | Marks:51 | C | C | pass
Test Grade C Random Loop Test: 4 | Marks:56 | C | C | pass
Test Grade C Random Loop Test: 5 | Marks:55 | C | C | pass
Test Grade D 40 Marks | Total: 100, Marks:40 | D | D | pass
Test Grade D Random Loop Test: 1 | Marks:41 | D | D | pass
Test Grade D Random Loop Test: 2 | Marks:46 | D | D | pass
Test Grade D Random Loop Test: 3 | Marks:44 | D | D | pass
Test Grade D Random Loop Test: 4 | Marks:44 | D | D | pass
Test Grade D Random Loop Test: 5 | Marks:43 | D | D | pass
Test Grade F 10 Marks | Total: 100, Marks:10 | F | F | pass
Test Grade F 20 Marks | Total: 100, Marks:20 | F | F | pass
Test Grade F 30 Marks | Total: 100, Marks:30 | F | F | pass
Test Grade F Random Loop Test: 1 | Marks:10 | F | F | pass
Test Grade F Random Loop Test: 2 | Marks:28 | F | F | pass
Test Grade F Random Loop Test: 3 | Marks:26 | F | F | pass
Test Grade F Random Loop Test: 4 | Marks:5 | F | F | pass
Test Grade F Random Loop Test: 5 | Marks:32 | F | F | pass
Test Percentage 10 | Total: 100, Marks:10 | 10% | 10% | pass
Test Percentage 100 | Total: 100, Marks:100 | 100% | 100% | pass
Test Percentage 20 | Total: 100, Marks:20 | 20% | 20% | pass
Test Percentage 30 | Total: 100, Marks:30 | 30% | 30% | pass
Test Percentage 40 | Total: 100, Marks:40 | 40% | 40% | pass
Test Percentage 50 | Total: 100, Marks:50 | 50% | 50% | pass
Test Percentage 60 | Total: 100, Marks:60 | 60% | 60% | pass
Test Percentage 70 | Total: 100, Marks:70 | 70% | 70% | pass
Test Percentage 80 | Total: 100, Marks:80 | 80% | 80% | pass
Test Percentage 90 | Total: 100, Marks:90 | 90% | 90% | pass

Invalid Data

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Invalid Name | name = "james345" | Error Message | "Only Alphabetical Characters are Allowed." | pass
02 | Invalid Mark | marks = "24ksd" | Error Message | "Please enter a valid number." | pass
03 | Mark Out Of Range | marks = 101 | Error Message | "The field Marks must be between 0 and 100." | pass
04 | Blank Name | name = "" | Error Message | "Name is Required." | pass
04 | Blank Mark | marks = "" | Error Message | "Marks is Required." | pass


### Console Screen Shot
*Version 1*

<img width="325" alt="app03 student marks1" src="https://user-images.githubusercontent.com/102974083/233587034-8db8f6eb-b50d-49cb-ac0d-0326a2b0769e.png">
<img width="250" alt="app03 student marks2" src="https://user-images.githubusercontent.com/102974083/233587041-95c75ff6-eae1-485c-94c8-6d8cbe10d774.png">
<img width="667" alt="student1" src="https://user-images.githubusercontent.com/102974083/233587044-3f129ab7-0d41-4ee3-9b20-21ba21da0823.png">
<img width="362" alt="student2" src="https://user-images.githubusercontent.com/102974083/233587045-14609bcc-f050-4384-b859-c34c1944d4a8.png">
<img width="176" alt="student3" src="https://user-images.githubusercontent.com/102974083/233587047-3d3c6d66-6934-4177-bd9f-3876149654d2.png">

Version 2 Refactored
<img width="185" alt="APP03 REFACTORED INPUT" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/f41c78b0-d05d-479a-9cc2-ae08bb4a25f8">
<img width="165" alt="App03 Stats" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/ceb09927-62c1-4de7-8c19-1bbc9c04966f">
<img width="228" alt="Outupt grade prfile" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/2633cd50-f702-4084-9eb8-22cc28979ee1">
<img width="176" alt="APP03 OUTPUT" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/298cdf46-4cf0-43dd-bde9-d4cda9fca36d">

### Results of Unit Testing
*Unit testing screen shot*
<img width="586" alt="Unit Testing STudents" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/dc121194-ffa3-4b30-85be-9bdb1efdf442">
### Web Version
*Web Version can offer options to view, edit, delete Student, add new student, search for students, analyse grades and display chart.*
<img width="919" alt="Web Charts" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/1a800917-937e-4387-a869-6e85165cf17d">
<img width="909" alt="WEB DATABASE" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/5b98d59e-32ba-4838-8b5c-ee65960360b7">

<img width="908" alt="Web Search for student" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/19141f1f-2050-4d52-9585-4f4c72010e46">
<img width="882" alt="Web View Details" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/58c5ec21-4f75-49ec-96bf-1c6beb9400cd">
<img width="916" alt="WEBAPP03 INTRO" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/4a45ee8c-861d-4d5c-8acc-809d6374c712">
<img width="866" alt="Add New Student" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/eac69954-53a5-4c97-a7ba-aa5bb8743ad1">
<img width="902" alt="Web Analyse Charts" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/0e403bca-cb78-401c-bd65-a1ebdc828baa">

<img width="899" alt="Web DELETE sTUDENT" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/958beb1e-a0da-4e2d-81fd-afe5061bd16d">
<img width="787" alt="Web Edit Student" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/e1a3454a-2976-41bd-b28c-27108d7717fc">
### Mobile Version
<img width="341" alt="Mbile1" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/98e85eb4-3cc3-4f8f-9951-3674e9fdf481">
<img width="368" alt="Mobile 2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/a6c2219b-80d2-4bc0-b32c-e0623c049221">
<img width="370" alt="mobile3" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/cea7d4fc-eae9-4b0c-8875-dd90627d199c">

## Video
<p>Videos APP03</p>
<p>
<a href="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/4bfa987a-4f5a-4c21-8f68-8b9f87db87f8">Video App 03 Console</a>
</p>
<a href="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/93c18550-0163-4bae-9109-3598a6192ae5">Video App03</a>

</p>

## Evaluation
1. Adding user login possibility to limit access to database.
2. Adding a student alert when grades are modified.
3. Adding function to enable to download data into a file format of csv.
4. It is a simple database but can be improved by adding classes and courses classes with the marks received.
5. It can be improved by extending the web version to an Android/Ios Application that can be downloaded from Playstore.