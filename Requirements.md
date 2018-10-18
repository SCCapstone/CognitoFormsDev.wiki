## Functional Requirement 1
### Requirement Name: getNewFormIntent. 
### Requirement #: FR-1 
### Introduction: In order for the app to function, it must retrieve a form from Cognito forms. 
Inputs:
        tell cognito form to start form{form_name}

        tell cognito form to make form{form_name}

        cognito form make form {form_name}

        tell cognito form to begin form{form_name}

        cognito form {form_name}

        tell cognito form show me {form_name}

        ask cognito form to open{form_name}

       ask cognito form to show me {form_name}

       ask cognito about {form_name}

       cognito form fill {form_name}
 
### Requirements Description: Once the cognito form skill has been invoked, the user must invoke the getNewFormIntent using one of the above inputs to retrieve the desired form. Once invoked the getNewForm will make a request to cognitoforms.com and retrieve a Json version of the form.
 
• If the user fails to give a valid form within 16 seconds of invoking the intent Alexa session will end, and no data collected will persist. 

• If the form name is invalid file alexa will respond with a default error message, these error messages are built in to Alexa.
### Outputs: Alexa will respond with “Readying form,” followed by the form name.


## Functional Requirement 2
### Requirement Name: askQuestionIntent. 
### Requirement #: FR-2 
### Introduction: This requirement must retrieve a question from the requested form and transmit it vocally through Alexa. 
### Inputs: 
       cognito form get next Question

       tell cognito form next Question

       tell cognito form continue

       cognito form are there more questions

       ask cognito form any other questions

       ask cognito form is that all

       cognito form more questions
 

### Requirements Description: Once getNewFormIntent has been invoked, the user must then invoke the askQuestionIntent using one of the above inputs. 
 
• If the user fails to give a valid response within 16 seconds of invoking the Intent the Alexa session will end, and no data collected will persist. 

• If the response given is not one of the accepted responses alexa will respond with a default error message, these error messages are built in to Alexa.
### Outputs: Alexa will respond with “I have a question for you” followed by one of the questions from the json form, followed by the accepted responses.


## Functional Requirement 3
### Requirement Name: answerIntent. 
### Requirement #: FR-3 
### Introduction: This requirement must have Alexa store user answers until the session is over.
### Inputs: 

   cognito form option one

   tell cognito form option one

   cognito form option two

   tell cognito form option two

   cognito form option three

   tell cognito form option three

   cognito form option four

   tell cognito form option four

   cognito form option five

   tell cognito form option five
 
### Requirements Description: Once askQuestionIntent has been invoked and the question and options read, the user must then invoke the answerIntent using one of the above inputs. Alexa will then check to see if the answer is valid. 

• If the user fails to give a valid response within 16 seconds of invoking the Intent the Alexa session will end, and no data collected will persist. 

• If the input given is not one of the accepted responses alexa will respond with a default error message, these error messages are built in to Alexa.
### Outputs: If the input is valid and within the accepted range of options for the question, alexa will respond “Storing answer,” followed by the chosen option. If the input is valid but not within the accepted range of s options, e.g. A true of false question with option 1 true, option 2 false, user answers option 3, Alexa responds “I’m sorry, that answer is invalid, say reprompt to repeat the question”.


## Functional Requirement 4
### Requirement Name: submitIntent. 
### Requirement #: FR-4 
### Introduction: This requirement must decide on what to do with form upon completion. 
### Inputs: 

   cognito form submit form

   tell cognito form to submit form

   cognito form send form

   ask cognito form to submit form

    
### Requirements Description: Once submitInent is invoked from the input above, the app will take the stored answers from the form session, and send them to cognitoforms.com, or delete the form information.

 
• If the input given is not one of the accepted responses alexa will respond with a default error message, these error messages are built in to Alexa.
### Outputs: If the user replies with one of the submit commands the form will be submitted to cognitoforms.com. Alexa will then respond “submitting form” followed by form name.


## Functional Requirement 5
### Requirement Name: submitIntent. 
### Requirement #: FR-5 
### Introduction: This requirement must decide on what to do with form upon completion. 
### Inputs: 

   cognito form delete form

   tell cognito form to delete form

   ask cognito form to delete form

   cognito form delete
 
### Requirements Description: Once deleteInent is invoked from the input above, the app will take the stored answers from the form session, and delete the form information.

• If the input given is not one of the accepted responses alexa will respond with a default error message, these error messages are built in to Alexa.
### Outputs: If the user input matches one of the delete inputs, Alexa will respond with “Deleting form data” followed by the name of the form.
