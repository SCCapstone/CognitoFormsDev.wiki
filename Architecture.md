# Architecture

## Development Framework
The chosen development framework is Alexa Skills Kit SDK with AWS Lambda. The Alexa Skills kit allows users to communicate their intent using voice recognition front end. AWS Lambda serves as the backend service that can process user input, and make requests to users or to websites through http.

## URLs
https://services.cognitoforms.com/forms/api/apikey/forms
https://services.cognitoforms.com/forms/api/apikey/forms/form_name/schema
https://services.cognitoforms.com/forms/api/apikey/forms/form_name/entry

### Parameters:
Apikey- a 36 character key used to access an organizations forms, designated by the client (cognito forms).

form_name- the name of the requested form.

## Model/Schema

![csce 490 model](https://user-images.githubusercontent.com/23157098/47274074-a0c1b100-d56d-11e8-99b7-f5a7ae818d68.PNG)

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

