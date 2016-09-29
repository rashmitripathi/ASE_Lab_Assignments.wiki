
1.
Create a basic login with 2 buttons “Login” and “Register”
•
On clicking “Login” button, user should be navigated to “Home” page
•
On clicking “Register” button, user should be navigated to 
“Registration” page

The following are the snapshots. When user click on login , then user get logged in via localStorage.
 The registration data is saved in localStorage.

Browser 👍 
![Login Page in browser](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/loginpage.JPG)


![Registeration Page in browser](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/registerationPageBefore.JPG)

![Registeration Page after in browser](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/registerPageAfter.JPG)


In mobile:


![Login Page in mobile](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/loginMobile.JPG)


![Registeration Page before in mobile](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/registerPagemobile2.JPG)

![Registeration Page after in mobile](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/registerpagemobile.JPG)



2.Home page should have a Mashup using at least Two Web Services

In lab 3 I have used alchemy API and NYTimes API. Here I am using EventFul REST API  to get the events by location and then using google map to map on it. Further we will use gps location in our project as well.

Rest API to get popular events by location is --

http://api.eventful.com/json/events/searchapp_key=...&location=chicago&date=future&include=popularity

Home Page will display user current location on loading.

In browser:


![home Page on Loading](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/homePage.JPG)


![Home page marked up after search](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/homePageMarkers.JPG)


![Home Page markers data popuated from rest API](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/markersData.JPG)


In mobile:

![home Page on Loading](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/beforeHomePagemobile1.JPG)


![Home page marked up after search](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/mobileHomeageAfterSearch.JPG)


![Home Page markers data popuated from rest API](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/homePageAfterMarkupMobile.JPG)



### **# 3.Also create a mobile application related to your project. Application should **
### **# have good UI/UX. Design a good UI using a wireframe tool.**

Wireframes designed are below for each page:

![Login Page wireframe](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/loginwireframe.JPG)


![register Page wireframe](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/registerwireframe.JPG)


![Home page wireFrame](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/homePagewireframe.JPG)




**4.Write at least 3 unit test cases related to your application.**

I have used karma with jasmine to test my application. I have tried writing small test cases for the same.

Code for the same is present at 👍 

https://github.com/rashmitripathi/ASE_Lab_Assignments/tree/master/Lab5/source/mySampleApp/tests

One of it is 👍 


describe("Unit Testing Examples", function() {

  beforeEach(angular.mock.module('app'));

  it('should have a LoginCtrl controller', function() {
    expect(App.LoginCtrl).toBeDefined();
  });
  
});

Karma output:

![karma output](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab5/documentation/karmaTestCases.JPG)




