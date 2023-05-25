# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram (16 marks)
**
<img width="359" alt="UML USE CASE DIAGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8ab99a94-cff6-4ad1-99cc-8942cc3f51ab">

### UML: Class Diagram (14 marks)
<img width="201" alt="UML DIAGRAM" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/e5c41659-21be-4fa6-a549-6372702f5503">

## Testing (18 marks)
*VERSION 1 Console*
<img width="362" alt="student2" src="https://user-images.githubusercontent.com/102974083/233588939-34420f39-76e9-4b3d-8efa-3dedc3e0e34b.png">
<img width="176" alt="student3" src="https://user-images.githubusercontent.com/102974083/233588942-90786eb7-c528-4c8c-9ed3-330364e27795.png">
<img width="215" alt="network remove" src="https://user-images.githubusercontent.com/102974083/233588943-82beeff2-9c16-478e-a059-2d3f7f47702c.png">
<img width="226" alt="network1" src="https://user-images.githubusercontent.com/102974083/233588947-1e712e50-6411-4da3-ad79-b4216e4845e5.png">
<img width="230" alt="network2" src="https://user-images.githubusercontent.com/102974083/233588949-5ac333da-3ff5-4832-96e7-cda06fa3b98e.png">
<img width="251" alt="network3" src="https://user-images.githubusercontent.com/102974083/233588952-0ebaf701-3b8b-4ffb-ac52-50d356ba35da.png">
<img width="230" alt="network4 like unlike" src="https://user-images.githubusercontent.com/102974083/233588954-1e040499-5cd5-4ac6-9ce7-9616cc1810db.png">
<img width="239" alt="network5" src="https://user-images.githubusercontent.com/102974083/233588960-811c182b-6bd8-49fb-935e-d2132df44115.png">
<img width="667" alt="student1" src="https://user-images.githubusercontent.com/102974083/233588962-e0fcacff-81bb-4ba2-93eb-2c0e4038cbc2.png">
*VERSION 2 Console*
<img width="190" alt="APP04 INTRO" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/c977c09a-e252-4e7c-adbe-1dfbbced8e91">
<img width="186" alt="Comment and like" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/dfabd5b8-cdbf-467e-9d24-6b51bb5b0ed2">
<img width="221" alt="Remove post" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8e6ea973-ea89-4d75-b155-7c5cf1229df7">
<img width="157" alt="Add image" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b2a84249-41cc-4caf-8f15-517462b2623d">
<img width="177" alt="Add message and display" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/96508d5b-c5b3-4379-ba7b-e12087bc8cda">

### UNIT Testing
<img width="554" alt="Test UNIT Network App" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/523a425f-a9e1-4158-8108-ad97670b05ef">
### WEB FRONT 
Application is similar with Facebook and will allow user to:
1. Post a message post or a photo post
2. File can be uploaded using file upload but only from www , root folder
3.User can post message, caption, timestamp.
4.User can like or unlike posts
5.User can add comments
6.User can edit delete, modify posts.
7. user can view comments
8.User can add comments, edit or delete.
9.user have option to search by username 
10. Database is integrated and working
11. The html is optimized for mobile views.
<img width="904" alt="Web Intro" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b750994c-12d8-471e-a5e4-45c6eb75b3d9">
<img width="170" alt="Web Like Post" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/8b6b736c-468a-4077-8ee4-54f50b423802">
<img width="171" alt="Web Message Post" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/23a8aa0d-3a77-4c44-8b4a-59b3e8cf0535">
<img width="863" alt="Web Sesrch" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b1b33e6c-3399-4131-a2b1-5b7369701aa1">
<img width="164" alt="Web View Posts" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/74dd14d9-adee-4774-9af4-96dc961c72ad">
<img width="177" alt="Web Add Comment" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/db59f7b8-27db-419f-8ff9-7ecf3507bd9c">
<img width="171" alt="Web adding file photopost" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/36a687dc-a30e-46b0-9553-4d4345cb2987">
<img width="177" alt="Web Create Photopost" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b45c8fe3-e530-49ba-bf02-99426a34825c">
<img width="170" alt="Web Detail Post" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/9a68effc-0324-4057-aa56-15b55c2d3ae0">
<img width="169" alt="Web Edit" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/bcd02bc1-792f-44ce-8f07-c142e791f7ff">
<img width="855" alt="Web homepage" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/be5d59cb-fec2-4358-b3a9-3d583aeda56e">
<img width="915" alt="Web Intro 2" src="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b3161940-a493-4df6-8730-8c980c21bbcc">

## Video
<p>Videos APP04</p>
<p>
<a href="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/66fd8974-0a31-40ef-ad52-b3237415cde7">Video App04 Web</a></p>
<p>
<a href="https://github.com/UnicoAI/BC-CO453-MariusBoncica/assets/102974083/b9bcbd8b-f44b-46d2-925a-3c8ae94f9fa6">Video App04 Console</a></p>


## Evaluation (10 Marks)
**
1.An limitation of the web is that user can upload only from files existing in root folder. An improvement will be to allow user to upload local files.
2. Future improvements can be add it to create a user login database, and friends request.
3. Developing an android and IOS application will be considered as an improvement to ease access to majority of users,
4. An improvement will be to add a flag update of each post created  as " new post".
5.Application is limited to localhost use but can be extended and published once future development will be produced as members area and file upload. 

