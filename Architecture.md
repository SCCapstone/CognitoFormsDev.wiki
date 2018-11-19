# Architecture

## Development Framework
The chosen development framework is Alexa Skills Kit SDK with AWS Lambda. The Alexa Skills kit allows users to communicate their intent using voice recognition front end. AWS Lambda serves as the backend service that can process user input, and make requests to users or to websites through http.

## URLs
https://services.cognitoforms.com/forms/api/apikey/forms  
https://services.cognitoforms.com/forms/api/apikey/forms/form_name/schema  
https://services.cognitoforms.com/forms/api/apikey/forms/form_name/entry

## UML DIAGRAM
https://drive.google.com/file/d/1qCoACDbtzvs1RboIy-cLhFjV7HIJnsmv/view?usp=sharing


### Parameters:
Apikey- a 36 character key used to access an organizations forms, designated by the client (cognito forms).

form_name- the name of the requested form.

## Model/Schema

![csc 490 model](https://user-images.githubusercontent.com/23157098/47319917-efc71f00-d61d-11e8-8d8b-d667b680cdd6.PNG)

### Controller
Jmestien

### Logic
JaretKiser

## View

### Alexa only

User invocation.

Alexa Response.

### Amazon echo show only

![csce 490 cognito screen 1](https://user-images.githubusercontent.com/23157098/47319397-9ca09c80-d61c-11e8-9c3c-a343c287ea04.PNG)

### Alexa companion app

![csce 490 cognito screen 2](https://user-images.githubusercontent.com/23157098/47319463-be018880-d61c-11e8-977c-bfab81173984.PNG)

