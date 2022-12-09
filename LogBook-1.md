# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is git?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

[Answers


1. Git is a free and open-source version control system used for tracking changes in computer files.Linus Torvalds created Git in 2005 for the development of the [Linux](https://www.simplilearn.com/linux-programming-for-beginners-article) kernel.(Parveez, 2021)
  
2. Push sends a set of commits and the objects they point to a remote repositories, Pull copies a set of commits and referred objects from a remote repositories and Commit creates a new snapshot of the project, pointing to updated directories, files, etc.(twalberg, 2002)

3. Cloning is a process of creating an identical copy of a Git Remote Repository to the local machine.When we clone a repository, all the files are downloaded to the local machine but the remote git repository remains unchanged.(Rajora, 2022)

4. In Git, a branch is a new/separate version of the main repository.When the work is complete, a branch can be merged with the main project.

5. Pull request is an event that takes place in software development when a contributor/developer is ready to begin the process of merging new code changes with the main project repository.During a pull request, the repository maintainer reviews new code updates from a developer to determine whether or not it is ready to be released.

6. An Issue in [GitHub](https://www.geeksforgeeks.org/ultimate-guide-git-github/) is a sort of bug tracker for a project which has its own section in every repository. It can be used for discussions which include a variety of things like reporting a bug on that repository, asking questions or even asking for a particular feature.
]

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

[ANSWER 

->Minification is the process of minimizing code and markup in your web pages and script files. Minification dramatically improves site speed and accessibility, directly translating into a better user experience.]

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

[ANSWER

->Bootstrap is the most popular, free and open-source framework for creating responsive layout in web pages. The first version of Bootstrap was released on August 19, 2011 by a team of Twitter developers.It contains HTML, CSS and JS components for creating forms, buttons, navigation, dropdown, modals, layout and many other things. We can create all these without much efforts, which otherwise would require a lot of CSS, HTML and JS code.Bootstrap's grid system allows up to 12 columns across the page.
]

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

[ANSWER

->It would not be good to recreate this function because the function is already created and this would be a waste of development time. Web Form in visual studio already exists for this type of functionality.

]

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

[ANSWER

->This means that the int value is nullable. This means that the int value can be left empty.]

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

[INSERT ANSWERS HERE

-> 1.MVC (Model-View-Controller) is an architectural design pattern that encourages improved application organization through a separation of concerns.
> Model is responsible for managing the data of the application. It receives user input from the controller.
> View means the presentation of the model in a particular format.
> Controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.

-> 2.Demostration Image

![Razor Syntax in Pages](https://github.com/Roarsan/CO-550/blob/master/lb2.png)

-> 3.Razor Pages is sometimes described as implementing the [MVVM (Model, View ViewModel)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) pattern. The MVVM pattern is applied to applications where the presentation and model share the same layer. A main feature of MVVM is that the view is updated automatically to reflect changes to the underlying model. This process is usually controlled by two way binding and an implementation of the Observer pattern.

-> 4.DotNET supports the dependency injection (DI) software design pattern, which is a technique for achieving [Inversion of Control (IoC)](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles#dependency-inversion) between classes and their dependencies. Dependency injection in .NET is a built-in part of the framework, along with configuration, logging, and the options pattern.

### Reference

***

1.Parveez, S. H. (2021). What is Git. Available at: https://www.simplilearn.com/tutorials/git-tutorial/what-is-git .(Accessed: 15 Oct 2022).

2.twalberg (2011) Difference between a push / pull and commit in source tree?, Stack Overflow. Available at: https://stackoverflow.com/questions/18017800/difference-between-a-push-pull-and-commit-in-source-tree (Accessed: October 15, 2022). 

3.Rajora, H. (2022) What is Git clone and how to clone a repository in Git?, TOOLSQA. Available at: https://www.toolsqa.com/git/git-clone/ (Accessed: October 15, 2022). 

4.(no date) Git Branch. Available at: https://www.w3schools.com/git/git_branch.asp (Accessed: October 15, 2022). 

5.What is a pull request? (2021) PagerDuty. Available at: https://www.pagerduty.com/resources/learn/what-is-a-pull-request/ (Accessed: October 15, 2022). 

6.Gupta, V. (2020) Issues in github, GeeksforGeeks. Available at: https://www.geeksforgeeks.org/issues-in-github/ (Accessed: October 15, 2022). 

7.What is minification: Why minify JS, HTML, CSS files: CDN guide: Imperva (2019) Learning Center. Available at: https://www.imperva.com/learn/performance/minification/ (Accessed: October 15, 2022).

8.What is bootstrap and why you should use it in web development (2021) YogiHosting. Available at: https://www.yogihosting.com/what-is-bootstrap/ (Accessed: October 15, 2022).  

9.What is Model-View and Control? [online] Available at: https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-model-view-control-mvc/#:~:text=The%20goal%20of%20MVC%20is%20to%20help%20structure [Accessed 1 Dec. 2022].

10. The Razor Pages PageModel | Learn Razor Pages. [online] Available at: https://www.learnrazorpages.com/razor-pages/pagemodel#:~:text=Razor%20Pages%20is%20sometimes%20described%20as%20implementing%20the [Accessed 1 Dec. 2022].

11.IEvangelist (n.d.). Dependency injection - .NET. [online] learn.microsoft.com. Available at: https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection [Accessed 1 Dec. 2022].

‌
‌

‌