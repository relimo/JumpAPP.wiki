###  Iteration 1 goals:
Because this iteration is the first out of 4 iterations we want to give impression and "taste" how the project will be designed, built and used, so our goals are:
* Having the minimal parts of our project: main pages and 3 basic tables in the database.
* Creating the outer graphical interface which will allows the customer to get an initial impression of the product.
* Showing how a logged-in client will be able to see the lessons which he has registered already.
* Enabling a logged-in client to delete lessons which he has registered to them. 
* Setting the structure of the whole project. 

###Information about the tasks:
[Huboard](https://huboard.com/relimo/JumpAPP#/)<br>
[Issues](https://github.com/relimo/JumpAPP/issues)<br>
[Our gitter](https://gitter.im/elishla/jump)<br>

###Testing
optional tests on the main tasks of this iteration:<br> 
1.<br> 
**test:** press in nav bar on "Gallery" <br> 
**expected result:** the page "Gallery" will be shown with some beatiful photos<br> 
2.<br> 
**test:** press in nav bar on "login" <br> 
**expected result:** the page "login" will be shown<br> 
3.<br> 
**test:**fill in existing user name and password (there is a need to see the table "client" if it really exists)<br> 
**expected result:** the page "individual" will be shown with the lessons which this specific is registered to.<br> 
4.<br>
**test:**press the delete button in one of the lines<br> 
**expected result:**<br>
-this line will not be shown anymore<br> 
-in the table "lessons_of_clients" this line was deleted.

###screenshot of the huboard in the end of this iteration
![screenshot after](https://github.com/relimo/JumpAPP/blob/master/screenshot%20after%201.pdf)

###  Iteration 2 planning:
In next iteration we continue working on the started project: <br>
**adding more tables:**<br>
Machines,Teachers,Contract_types<br>
**creating more pages:**<br>
RegisterUser,ChooseLesson,RegisterLesson,explain<br>
**functionality:**<br>
login-logout
resoring forgetten password