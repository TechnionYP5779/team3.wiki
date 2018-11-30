Date: 30.11.18
Time: 11:00-13:00
Location: The Virtual Hub of Skype

Attendance:

1. Anny Firer
2. Daniella Dagan
3. Ilia Smagloy
4. Eric Kiel
5. Elad Yundler
6. Ranni Jammal
7. Yaniv "the ghost" Baldinger


## Meeting Goal: Escalation of work on the parking Project

Summary of Progress Since Wednesday:
1.  Eric came to a conclusion that the team should work with SQLite. Reasons explained in the issue ( #132). Team accepts.
2.  Daniella has made a basic sketch of the future website of the project. Team accepts.
3.  Elad brings to consideration the web framework Bootstrap. Team is going to renew the meeting shortly after thinking about it.
4.  Team renewed meeting, and accepted Elad's proposal.
5.  Anny proposes using Java Servlets for the server side. Team accepts. Anny suggests the team looks on the tutorials provided in the site. Eric is happy of the proposal (i.e. "Mabsout").
6.  Yaniv has planned the database scheme.  Eric points out we should think of registration(i.e. login) in the future, though it can be solved with login with Google.
7.  Ilia asks for small delay with preparing the user story. Team accepts delay for 1 hour.

Further Progress Discussion:
1. Anny: Every DB entry needs a class. How to we put in data?

   Eric: In practice you have tables and you need to enter rows into them. You should be able to do it with different classes (API allows further work with it). Let's do DBManager class.

   Yaniv: We should do different classes for different types of object.

   Eric: DBManager should be useful though. DBManager is the only class to work with the DB itself and it brings you back the data in the generic classes we've built.

Issues: 
* Create classes for objects. UPDATE(See 2) Add class for user register.
* Create class for DBManager.
* Connect DBManager to SQLite(In the future).

2. Daniella: We need to create the web pages.

   Eric: CoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCoolCool.
BUT, we should divide the work to at least 2 people. If we have a register - we should add in the DB user registers.

Issues:
* Create Home Page (For unregistered users), Register Page, Login Page, User Main Page (Buttons and "Welcome Back").
* User Pages (Include taskbar to move from each of those to each): Edit profile, Manage User's Parking, Add User Parking, View Rented Parkings, Search for new Parking

3. Anny: We work in CSS. For us to work properly with changes of colors/strings we shall have an external resource 
css to work with (Like in Android). The file will contain the resources and then if one of the resources is 
problematic we'll change it in the file and not in every instance of it in the file. We shall prepare this one.

   Eric: We should create our CSS in a way that will allow us to easily modify the website in the future. We should 
have a class a class that defines our primary/secondary colors. This is the way to start and in the future we'll add one for strings if needed.


Issues:
* Create the class the defines the primary/secondary colors. Logically it's connected to the design, so it should we go with the design's issues.

4. Elad: We should start designing the Bootstrap template to start from. And change it to our needs.


Issues:
* Choose a Bootstrap template and change it to suit our needs.

5. Anny: We Should  add class for the Server to work with Servlets.

Issues:
* Add Server Class for work with Servlets

NOTICE: We should not forget Wednesday - work with Pull requests, update in the personal work what have you done, keep the staff updated via Wiki or the Telegram Group.

### Next Meeting: On Monday afternoon. Details further on.