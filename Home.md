# Develop an example of using REST to invoke an API using either Google or Amazon as guidance. Include adjustable parameters including access rights. The example can live within a repository to be testable, even with volume limits.

## Introduction
I have chosen google map API to get the distance between two places.
I have exposed an abstraction of the API into a REST service which will return a String with a sentence describing the distance between the places in input. In case the Google Map API doesn't find the place, my REST API will return another String suggesting to correct the input. While Google API could take in input a list of places and will give in output a matrix of distance, my rest API will work only with two places. 
All the methods are GET so you can set the parameters on the URL of the browser. I will provide some example later on. The parameters are:
**units **: which could have the value as "metric" or "imperial"
**origin**: The name of the origin of the trip. The value could be a city or an address. 
**destination**:  The name of the origin of the trip. The value could be a city or an address.
Note that if you insert a name of a street that is present in more than one city, Google Map API will pick the first result from the USA.
## API
The API has two methods :
drive/distance and walk/distance.
The latter one is accessible only by users with role "USER" while the first one is open to the public. For this exercise, I have chosen a simple HTTP basic authentication to ease the tests from your side. In a real-life scenario, we should use oauth2 and https. 
I have created a user with the following credentials "user" as username and "secret" as a password.
To ease the testing of the exercise from your side, I didn't disable the login form. In real life, the API should not be accessible by humans and the page should return an HTTP error code 401 which means Unauthorized.
However, you can test the Unauthorized scenario by putting the wrong user name and password on the method walk/distance
If the parameters are not set properly the service will return HTTP error code 403 Bad request.
#Architecture# 
The architecture of the solution decouples the dependency with the Google API which gives the possibility to switch to another map service operator without affecting the users of our API. In a real-world scenario, the implementation will be more complex and should include other aspects as such as HATEOAS. However, decoupling the dependencies is very important and will prevent to spend lots of time when we will need to make changes. The following class flow diagram shows the interaction between the components.

All the functional and non-functional requirements specified in this document have been unit tested.
You can use the source in attachment with this email or download it from https://github.com/danilo108/moneycatcha.git
I deployed the application on the Google App Engine Platform and to develop the project I used Spring-boot, SpringMVC, Spring-Security to secure the walk method based on roles, and Spring RestTemplate to call the Google API. I could use directly the SDK but I thought that the RestTemplate is what we are going to use in general for our projects.


### **Public method**
Anyone opening this URL in a browser will be able to call the method.
https://moneycatcha.appspot.com/drive/distance?units=metric&origin=Sydney&destination=Perth
### **Private method**
_Once you open the URL in a browser, it will ask you user name and password because this method is secured and accessible only for users with the role "USER"._
Use user and secret to access the method
https://moneycatcha.appspot.com/walk/distance?units=metric&origin=Sydney&destination=Perth
### **Not Found example**
https://moneycatcha.appspot.com/drive/distance?units=metric&origin=Sydney&destination=Brosbone

### **Bad Request examples**:
https://moneycatcha.appspot.com/drive/distance?units=xxx&origin=Sydney&destination=Perth


https://moneycatcha.appspot.com/drive/distance?units=metric&origin=&destination=Perth


https://moneycatcha.appspot.com/drive/distance?units=metric&origin=Sydney&destination=ydney&destination=