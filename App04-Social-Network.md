# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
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
### UML: Use Case Diagram      
![Use Case Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/ConsoleAppProject/App04/UserCase%20Diagram.png)

### UML: Class Diagram      
![Class Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/ConsoleAppProject/App04/Class%20Diagram.png)

## Testing

![1](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App04%20test/Screenshot%202024-03-21%20152604.png)

Display all posts(10 Posts)

![1](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/10%20posts.png)

Add Photo Post


![2](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App04%20test/Screenshot%202024-03-21%20153546.png)

Remove Post (Message and Image)


![3](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App04%20test/Screenshot%202024-03-21%20153647.png)

![3](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/r%20post.png)


Post by Users



![6](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App04%20test/Screenshot%202024-03-21%20153935.png)

![6](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/user%20test.png)


Add Comments to post


![7](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App04%20test/Screenshot%202024-03-21%20154034.png)

![7](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/comment.png)


Like or Unlike Post



![8](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App04%20test/Screenshot%202024-03-21%20154217.png)

![8](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/like.png)




*NONE*

## Evaluation
1. The System only allowed one message and photo post at the time.
2. The System only able to see image name not actual picture.
3. No graphical user interface.
4. The system not able to add picture comment.
5. User need to know post ID to find the post.

