# Detailed Design
## Invocation
cognito form

## Intents
### getFormIntent -The intent launches an http request to our web server that retrieves Json data about the requested form indicated by{form_name}, parses it into a Question object to send back to Alexa. 
•	Utterance 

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

 •	Alexa response: “Opening cognito form {form_name}.”

samples: these samples for this intent are to be determined at later date, when the client decides on a list of valid forms to include. The names of those forms will then be hard-coded into the sample array for this intent. 

### askQuestionIntent-If the array containing the Question objects returned from our server is not empty, pull out question and have Alexa recite to user. As well as display question on amazon devices with a screens using home cards.
•	  Utterance 

           cognito form get next Question

           tell cognito form next Question

           tell cognito form continue

           cognito form are there more questions

           ask cognito form any other questions

           ask cognito form is that all

           cognito form more questions

•	Alexa response: Alexa reads a question from an array containing the downloaded questions.

### answerIntent-listens for and stores answers to form questions during the session.
•	Utterance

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

•	Alexa response: Store the answer as a string in an array.

### submitFormIntent- listens for users to say submit form, or delete form. If delete form is chosen the session ends. If the users says submit form the data is sent to our server to be parsed into Json and submitted to Cognito Forms.
•	utterance

       cognito form submit form

       tell cognito form to submit form

       cognito form send form


       ask cognito form to submit form

       cognito form delete form

       tell cognito form to delete form

       ask cognito form to delete form

       cognito form delete

•	Alexa response: “[Submitting|Deleting] form {form_name}.”

### Definitions
Question Objects- are Json key-value pairs {“Questions”:{“Question1”: <string>, “Options”: [Option 1<string>, Option 2 <string>,…]} }

Invocation- the phrase that triggers the skill

Utterance- the necessary wording to trigger and Intent.

Intent- a function listen for a prompt to take some action
*note utterances are tied to the sample utterances that are hard coded into Intent

### Visual design
See dataflow diagram, along with designs for Alexa home cards below. 
*note home cards are used across Alexa devices, which limits their overall design, in favor of adhering to prescribed standards.

![csce 490 cognito data flow](https://user-images.githubusercontent.com/23157098/46657485-6116c480-cb7e-11e8-9e6b-d8d1e6f1aa0c.PNG)


### Screen Design 1- Questions are placed at the top of the screen next to the forms name, followed by the invocation command in grey. The client logo is presented in the middle. A reminder to the questions options is written below in black. 

![csce 490 cognito screen 1](https://user-images.githubusercontent.com/23157098/46657503-70960d80-cb7e-11e8-8daf-47e0050d0531.PNG)


### Screen Design 2- All form names appear after the name of the app, followed by client logo, with grey invocation phrase to the right. Reminder of the question, as well as its options appear below the logo.


![csce 490 cognito screen 2](https://user-images.githubusercontent.com/23157098/46657521-7855b200-cb7e-11e8-9e69-37f421fb6975.PNG)


Screen Design flow: Current questions are placed at the top of the screen, pushing older questions down as they appear.

## Things we need

•	Web server/ web hosting for our web app

•	more information from client on API usage

•	Structure of forms valid for use with our Alexa app.

    At the moment, the list of valid choices is not being included with the Choice field or the YesNo field. 
    We are planning to add that in the near future. - Royal Nguyen Product Development Manager Cognito Forms