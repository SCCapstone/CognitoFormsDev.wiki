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
