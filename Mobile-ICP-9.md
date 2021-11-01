# WIKI FOR ICP 9

* ICP Group 31
* Name: Apurva Thungathurthy
* Email: atn92@umsystem.edu
# My partner

* Partner Name: Jayanth Golla
* Partner Email: gjw6k@umsystem.edu
* Partner Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP9-gjw6k

# My Report, Source code, and video links :

* Github Link: https://github.com/UMKC-APL-WebMobileProgramming/ICP9-athungathurthy

* Video Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6ecce13b-7258-4f86-9957-add1009ef1df

* Wiki Link: https://github.com/athungathurthy/Mobile-Programming---Fall-2021/wiki/Mobile-ICP-9


# Developing Pizza Ordering Application for android

For Creating an App we can use Android Studio

* Install Android Studio https://developer.android.com/studio/index.html
* Install Java Development Kit (JDK) http://java.oracle.com/

# Task-01

* Create an application(Get Pizza App)
* Create an order page with checkboxes for toppings.
* Add Increment and Decrement buttons for changing the quantity.
* Create Summary button on Order Page.
* When clicked on the 'Summary' button, the summary should display in a new activity in a List View.
* It also has Place Order and Go To Order buttons.
* When clicked on the 'Go To Order' button, the screen should navigate back to the order(Main) Screen(MainActivity).
* When clicked on the 'Place Order' button, it will send an email with the summary of the order.

## We have followed the steps in the lesson plan and source code for completing the ICP.

Following Code Snippets will explain clearly.
## Code Snippets:
1. The following snippets shows enabling the Internet permission in AndroidManifest.xml file and it also contains link to the Order Screen Page(MainActivity) and Summary(SecondActivity).

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.14.33%20PM.png)

2. The following Code Snippet refers to MainActivity.java, which contains the logic i.e., Reading User Name, Adding Toppings(Checkboxes), and when we clicked on a Summary button it navigates to the Summary page.
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.16.10%20PM.png)

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.16.36%20PM.png)

3. Following Code Snippets refers to the SumActivity.java, which contains the logic of the second page which will be navigated by user when clicked on Summary button. It has logic for listing the order summary, placing an order and sending an Email with order summary.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-30%20at%204.31.01%20AM.png)

4. Following code snippet displays the layout design of the main page(Order Page). As this task belongs to order activity, we will have an option to select the "Empty Activity" page layout while creating new application. Here, we can add and edit all the properties of the html components like button, textbox, textfield, checkboxes in the layout. However, there will be avaliable only few default page layouts which are generally used in android applications.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.17.11%20PM.png)

5. Following page is related to "activity_summary" page where we have setup for viewing the List of Order and buttons for Placing an Order(Which redirects it for sending an Email with Order Summary) and Go To Order(which navigates to it the main screen i.e., Order Page).

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.17.37%20PM.png)

## Output Screens of Mobile Application

1. The below image displays the Icon of our Get Pizza App.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.21.04%20PM.png)

2. Following image displays the Main Screen(Order Page) of an Application(Get Pizza).

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.21.18%20PM.png)

3. Following image displays how the user can add toppings(checkboxes).

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.21.47%20PM.png)

4. Following image displays the Summary Screen with ListView and Place Order and Go To Order buttons.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.22.08%20PM.png)

5. Following image displays the Email which contains order summary when clicked on Place Order button.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.22.59%20PM.png)

6. Following images displays the Order Page which is redirected when user clicked on Go To Order button.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_9/Documentation/Screen%20Shot%202021-10-29%20at%201.23.38%20PM.png)