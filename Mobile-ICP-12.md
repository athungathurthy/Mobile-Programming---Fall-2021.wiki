# WIKI FOR ICP 12

* ICP Group 31
* Name: Apurva Thungathurthy
* Email: atn92@umsystem.edu
# My partner

* Partner Name: Jayanth Golla
* Partner Email: gjw6k@umsystem.edu
* Partner Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP12-gjw6k

# My Report, Source code, and video links :

* Github Link: https://github.com/UMKC-APL-WebMobileProgramming/ICP12-athungathurthy

* Video Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a6e59d0e-2a7b-4687-9861-adef00af9289

* Wiki Link: https://github.com/athungathurthy/Mobile-Programming---Fall-2021/wiki/Mobile-ICP-12

***
In this ICP, we are working on SQLite and Firebase databases and their CRUD operations.

**a. In SQLite,**
We need to add the two functionalities in an android application.

1. Deleting employee or employer details

2. Updating the employee details.

**Following code snippets will explain clearly.**

1. The following code snippet shows the HomePage of the developed SQLite application. 

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/sql_login.png)

2. Below snippet refers to the employer page where we insert our details and also added a delete button functionality in this activity and when we click on the search button it shows the complete details of the employer below of it.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/employer.png)

3. Following snippet shows the employee activity, we enter the required details and save it.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/employee.png)

4. The below snippet shows the details of the employee and employer when we click on the search button.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/view.png)

5. Below snippets refers to the Update method, when I make a change in the employee details and click on update button it will automatically change in the database.Here, you can observe I have changed date and description from the above snippet.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/update.png)

6. Following snippet refers to delete method, when i click on delete method the employer data will be deleted. When I click on search button, it shows empty.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/deleted.png)

**b. In firebase,**

We need to implement two functionalities 
**1. Delete**
**2. Logout**

For Firebase, we need to create an account in **https://firebase.google.com/** and register our app.

Then we need to download the google-services.json file and place in app folder of the project.

We need to enable the authentication and database in the firebase console.

The following snippets will explain the functionalities clearly,

1. Following snippet refers to the Homepage of the firebase application.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/Screen%20Shot%202021-11-29%20at%204.06.20%20AM.png)

2. The below snippet refers to the signup page, this data stores in authentication in the firebase console.
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/signup.png)

3. The following one shows the sign in page, when the authentication is successfull it redirects to the mainpage where we need to the enter the details for storing.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/login.png)

4. Fill the name, phone and save it in the following snippet.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/Screen%20Shot%202021-11-29%20at%204.07.39%20AM.png)

5. In the following snippet, when I change phone number and click on update it will change the data in the database.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/Save.png)

6. The final snippet refers to the logout page, when I click on it takes me to the main Homepage and if I forgot password it sends me the instructions to the mail I have used.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_12/Documentation/Fogot%20Pass.png)