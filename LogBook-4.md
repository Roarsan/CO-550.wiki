# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

[Scaffolding is a technique used by many MVC frameworks like ASP.NET MVC, Ruby on Rails, Cake PHP and Node.JS etc., to generate code for basic CRUD (create, read, update, and delete) operations against your database effectively. Further you can edit or customize this auto generated code according to your need. Scaffold templates allow you to quickly build a functional data-driven Website.]

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

* Razor Details

[[ LINK TO My CODE REPOSITORY HERE](https://github.com/Roarsan/Asp_RazorContoso2)] 
[[MY SCREENSHOT HERE](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/LB4SSs1.png)]

* Mvc Details

[[LINK TO My CODE REPOSITORY HERE](https://github.com/Roarsan/AspMvcContoso)]
 [[MY SCREENSHOT HERE](https://github.com/Roarsan/AspMvcContoso/blob/master/LB4SS1.png)]

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

[Over psoting occurs during the model binding phase of a Razor Pages request. It happens when a user sends data in a request that you weren't expecting to be there, and that data is used to modify state on the server.
By creating a nested InputModel in your Razor Page, and only using BindProperty on this single type. This keeps your vulnerable surface-area very explicit, while not exposing other values that you might need to display the Razor view correctly]

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[[LINK TO My CODE REPOSITORY HERE](https://github.com/Roarsan/AspMvcContoso)]
 [[MY SCREENSHOT HERE 1](https://github.com/Roarsan/AspMvcContoso/blob/master/LB4SS2.png)]
[[MY SCREENSHOT HERE 2](https://github.com/Roarsan/AspMvcContoso/blob/master/lb4ss3.png)]
[[MY SCREENSHOT HERE 3](https://github.com/Roarsan/AspMvcContoso/blob/master/LB4SS4.png)]


## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach


![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/dropdatabase.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/initialmigrate.png)
![INSERT SCREENSHOTS FOR EACH POINT](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/DATAanotation.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/datetimeremoved.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/clientsidevalidation.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/addesecondMigration.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/u%5BdateCourse.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/updatestudent.png)
![INSERT SCREENSHOTS FOR EACH POINT ](https://github.com/Roarsan/Asp_RazorContoso2/blob/master/new%20entities.png)


***

## REFERENCE
1.www.dotnettricks.com. (n.d.). Understanding ASP.NET MVC Scaffolding. [online] Available at: https://www.dotnettricks.com/learn/mvc/understanding-aspnet-mvc-scaffolding#:~:text=Scaffolding%20is%20a%20technique%20used%20by%20many%20MVC [Accessed 8 Dec. 2022].
2.Andrew Lock | .NET Escapades. (2020). Preventing mass assignment or over posting with Razor Pages in ASP.NET Core. [online] Available at: https://andrewlock.net/preventing-mass-assignment-or-over-posting-with-razor-pages-in-asp-net-core/.[Accessed 8 Dec. 2022].

***
