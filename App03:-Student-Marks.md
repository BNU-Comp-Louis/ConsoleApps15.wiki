# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![App03 Use Case Diamgram](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/UseCase.jpg)
### UML: Class Diagram (16 Marks)
![App03 Class Diagram](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/Class%20Diagram.jpg)
## Testing
### Example Screen Shots (36 Marks)

<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/TestingMarkErrorMsg.jpg" height="410" />  
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/TestingGradeProfile.jpg" height="410" />  
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/TestingOutputStats.jpg" height="410" />  
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/testingOutputMarks.jpg" height="410" />  
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/TestingInputMarks.jpg" height="410"/>  
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/TestingDisplayMenu.jpg" height="410" />  

### Web Screen Shots 

<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/Website1.jpg" width="400" />    
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/Website2.jpg" width=400" />    
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/Website3.jpg" width=400" /> 
<img src="https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/Website4.jpg" width=400" /> 

*Screen shots to be inserted by the student, should include examples of each of the features and the student's name*
### Results of Unit Testing (44 Marks)
![Unit Testing](https://github.com/BNU-Comp-Louis/ConsoleApps15/blob/master/ConsoleAppProject/App03/Screenshots/Unit%20Testing.jpg)
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Currently the Webapp only displays the overall data of all students that have been entered. It would be better to have more displays with graphs and display each student within that graph as well so individual and overall data was visible.
2. Currently the App only accepted One mark, A Improvement would be to include more marks and modules to log more data for the students. This is includes a first and last name.
3. Increase the amount of data that the student has when they are created such as course and start date, this would be a good extension for the web version.
4. Extra menu items in the console app would be better functions such as remove mark or add/remove student would be an improvement. 
5. Following on from the web improvements, for inputting data it would be better to have drop downs for course module and mark, this will reduce typing errors and make it easy to input data for the students, therefore, improving the functionality of the app.