# WIKI FOR ICP 13

* ICP Group 31
* Name: Apurva Thungathurthy
* Email: atn92@umsystem.edu
# My partner

* Partner Name: Jayanth Golla
* Partner Email: gjw6k@umsystem.edu
* Partner Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP13-gjw6k

# My Report, Source code, and video links :

* Github Link: https://github.com/UMKC-APL-WebMobileProgramming/ICP13-athungathurthy

* Video Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6355295d-1a72-4481-8a1f-adf600a269f3

* Wiki Link: https://github.com/athungathurthy/Mobile-Programming---Fall-2021/wiki/Mobile-ICP-13
***
**This ICP is about understanding the Speech to Text and Text to Speech Application.**

# Source Code

The source of code of the Speech to Text application is shown below screenshots, most part of the code is provided by Professor, where I utilized it and made the necessary changes to complete the application. It has all of the necessary features. When the app is launched, the *onInIt()(intialization)* function displays hello, while the *startvoiceinput* function displays the Google Speech-to-text prompt and begins recognizing the voice, and the last function is to display the text on the screen.


**The below is MainActivity.java where the necessary changes have been made.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/m1.png)

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/m2.png)

**The below is the Speaker function code where all the Text to Speech conversion methods are written and this function is called in the main activity.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/s1.png)

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/s2.png)

**The below one is XML file corresponding to MainActivity.java file, where we align all buttons which are displayed in front end of the application.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/xml.png)

# Approach

* Using the layout given in the second use case speech to text.

* As soon as the app opens, it should say hello.

* The user clicks on the mic button to say hello.

* Once the user said hello the app should speak “what is your name”.

* Then the user clicks on the mic button to say, “My name is” + name.

* Extract the name of the user and then save it as editor level.

# Output

**The below is the Mainpage of the application where the assistant says "hello" and it also contains a mic button where the user can use it.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/1.png)

**After saying hello, it will ask for your name to store in it.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/2.png)

**Next, you can give some information like, I am not feeling good.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/3.png)

**It asks for symptoms, you can say like head ache or high temperature or warm.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/4.png)

**You can also ask "What time it is in the Kansas City?".**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/5.png)

**Thanking the Assistan.**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_13/Documentation/6.png)