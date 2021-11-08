# WIKI FOR ICP 10

* ICP Group 31
* Name: Apurva Thungathurthy
* Email: atn92@umsystem.edu
# My partner

* Partner Name: Jayanth Golla
* Partner Email: gjw6k@umsystem.edu
* Partner Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP10-gjw6k

# My Report, Source code, and video links :

* Github Link: https://github.com/UMKC-APL-WebMobileProgramming/ICP10-athungathurthy

* Video Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8ebe63c1-0e16-4e8a-9985-adda00334ffa

* Wiki Link: https://github.com/athungathurthy/Mobile-Programming---Fall-2021/wiki/Mobile-ICP-10

***

# Developing earthquake information application for Android
In this lesson, I have learned different concepts like Restful Services, fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async, and usage of List View.
# Task
**Earthquake Info App: Create a mobile application with the following requirements.**

1. The main activity should be a list of earthquakes with information

2. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

3. Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.

API endpoint: https://earthquake.usgs.gov/fdsnws/event/1/

**Create a URL from the requestUrl string and make a GET request to it.**

1. The endpoint URL is stored in a string "requestUrl" and then create an object for this URL to get it.

1. Open the URL connection.
1. Reading the inputStream from the API using BufferedReader.
1. Append the data to the StringBuilder by parsing the data.
1. Close the connection
1. Parse the JSON data.
1. After extracting JSONObject we will get "mag","place","time","URL" Features Array.
1. Extract the details by parsing them through the JSONObject.
1. Add these details to the List.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_10/Documentation/Screen%20Shot%202021-11-07%20at%204.08.53%20PM.png)

**Create a new intent to view the earthquake URI. Send the intent to launch a new activity which refers to *TODO4***

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_10/Documentation/Screen%20Shot%202021-11-07%20at%204.08.36%20PM.png)

**Adding internet permission and the Fine location to the application to get the data from remote api in AndroidManifest.xml file**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_10/Documentation/Screen%20Shot%202021-11-07%20at%204.09.19%20PM.png)

**Outputs:**

**1.The following image refers to the list of EarthQuakes on the main screen.**
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_10/Documentation/Screen%20Shot%202021-11-07%20at%204.10.02%20PM.png)

**2. When you click on any Earthquake in the list it redirects to the USGS webpage in another screen (NewActivity), which contains more information about the Earthquake.**
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Mobile/ICP_10/Documentation/Screen%20Shot%202021-11-07%20at%204.10.15%20PM.png)
