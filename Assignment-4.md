### LAB ASSIGNMENT 4 

**TEAM ID : 8-1**

**NAME : SINDHUJA THOUTULA**

**Class ID : "43"**

Contributions : Completed the Login and Registration Activities along with the test cases and performed the plugin, documentation and performance part of it.

**TECHNICAL PARTNER : RATNAVALLI AVASARALA**

**Class ID : "2"**

Contributions : Completed the Home Page Activity with the Mashup of two APIs i.e., the geo location and the google places API and performed the deployment along with the performance, documentation and performance part of it.

**Create an ionic application having**

**1.Login and Registration Pages:**

The application should have login page for the existing user and the registration page for new users.

**Login Page :**

The below indicated screenshot shows the GUI of our user login. The credentials of the user are being verified in the local storage and if the attempt is made successful, the user gets directed to the home page.

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Login.PNG)

**Register Page :**

Here is the register page. We made use of the local storage to store the credentials of the user.

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Register.PNG)

**2.Home page**

The Page should be Mashup of at least Two Web Services.

The below indicated is the home page of the app where it fetches the geo-location and displays the list of restaurants nearby making use of the google places API. We have also shown the map with markers for current location and locations of the nearby restaurants. 

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Home%20Page.PNG)

**3.Testing**

Write at least 3-unit test cases related to your application

Case1: When user enters only email or only password but not both in login page.

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Test1.PNG)

Case2: When the user enters a wrong field value.

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Test2.PNG)

Case3: When the user misses out any field in the register form

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Test3.PNG)

**4.Plugin** 

Use at least one Cordova plugin related to your project 

A plugin is a bit of add-on code that provides JavaScript interface to native components. 
Ionic configurations are set and we added cardova-plugin-geolocation to package.json.

**The command is :** 

Ionic cardova plugin add cardova-plugin-geolocation --save


**5.Performance:**

Use YSlow to analyze the performance of all your pages

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/YSLOW1.PNG)

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/YSLOW2.PNG)

**6.Deployment: Deploy the application to your android device/ ionic Lab**

When the user clicks on "view" button, it redirects to a page where the detailed information like the image, address, phone number, restaurant timings etc are displayed. To obtain this, we made another API to be called by passing the restaurant ID to get the detailed information.

The browser views of the above images are as shown:

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Deployment.PNG)

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Deployment2.PNG)

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Deployment3.PNG)

**Source Code Screenshots :** 

**Tslint :**

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/tslint.PNG)

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Code%201.PNG)

**Cardova :** 

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/cardova.PNG)

**Ionic Config :**

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/ionic%20config.PNG)

**Package.json :**

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/p.PNG)

**Index.html clear snippet :** 

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Source%20code%20index.PNG)

**Tsconfig :**

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/tsconfig.PNG)

**Variables :**

![](https://github.com/ratnavalli24/CS551_team8-1_labassignments/blob/master/Assignment%204/Documentation/Themes.PNG)

**Source :** 

https://github.com/ratnavalli24/CS551_team8-1_labassignments/tree/master/Assignment%204/Source

**References :**

www.stackoverflow.com

www.youtube.com

https://ionicframework.com/docs/intro/tutorial/

https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/Using_geolocation

https://developers.google.com/places/








