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
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Use Case Disgram](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/UseCase.jpg)
### UML: Class Diagram (14 marks)
*to be replaced by the student*
![Class Diagram](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/UML.jpg)
## Testing (18 marks)
*Just add Screen Shots that cover all of the  Tests listed under Testing (9 tests) use as few screen shots as possible*

### Displaying News Feed:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/newsfeed.jpg"/>

### Displaying Posts by User order:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/name%20sort.jpg"/>

### Displaying Posts by Date/Time order:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/timesort.jpg"/>

### Displaying Posts by Search Function:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/namesearch.jpg"/>

### Displaying Posts by ID Order:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/idsort.jpg"/>

### Liking and Commenting on a Post:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/commentstest.jpg"/>
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/commenttested.jpg"/>
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/commenttest2.jpg"/>

### Creating a Post:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/phototestcreate.jpg"/>
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/createdtestuser.jpg"/>

### Deleting a Post:
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/deleting%20test.jpg"/>
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App04/Screenshots/deleted%20user.jpg"/>


### Black Box Testing
*NONE*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Implementing a login system for a user to be able to view their own posts and likes etc. This would allow the user to easily see what posts they have uploaded and also what they have liked or commented on.  
2. Add an upload button that would search the Users own local files then upload them to the database to allow the user to easily add photos to posts within the website, as the current version is not user friendly. 
3. Improving the filters of the news feed to allow to search for certain types of post "Image or text" and be able to add other Users to see their posts in your feed, to personalise the site to your own preferences. 
4. Remove the like button from the Add post as the current you have to mark this as "0" to add the post, this doesn't make a great deal of sense for the user to have to do to upload a post.
5. Be able to like the posts from the news feed instead of having to go into the details of each post. This would be much more user friendly and faster to use, possibly even a drop-down for each post to also add a comment as well from the same page, other than being redirected to do each function. 
