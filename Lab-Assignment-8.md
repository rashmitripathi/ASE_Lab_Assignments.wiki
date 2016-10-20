## 1. Implement a web server proxy (related to your own project) to integrate data from at least two Rest services.

As part of this project I have created two REST API.

a)GetBooksService: to give books list uding Google Books JSON API given for search text at UI level.

URL:
http://localhost:8080/restServiceSamples/rashmi/bookservice/android

Snapshot:
![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/FirstRestService.JPG)

b)GetSentimentService : to get sentiment for any text such as book title in this case

URL:http://localhost:8080/restServiceSamples/rashmi/reviewservice/Programming%20Android

Snapshot:
![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/SecondRestService.JPG)


Mashup UI using both REST services:

Before:

![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/UI.JPG)
After:
![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/mashupUI2.jpg)

Index.html file containing call to both REST APIs:

![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/Calling%20two%20rest%20API%20from%20index%20file.JPG)

## # 2. Write at least two suitable Junit Test cases for the classes created.

First test case testing GetBooksService:

![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/FirstTestCaseWithOutput.JPG)


Second test case testing GetSentimentService:

![](https://github.com/rashmitripathi/ASE_Lab_Assignments/blob/master/Lab8/documentation/reviewtest2.JPG)

### References:

http://tutorial-academy.com/restful-webservice-jersey-maven/
Class Tutorial