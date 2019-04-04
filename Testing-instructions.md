## Amazon two factor requests

Occasionally Amazon requests you authenticate using an e-mail. Use the following mail.com e-mail credentials:

user: scsknner@mail.com
password: cognitoverify

## Amazon testing environments

Amazon credentials:

user: scsknner@mail.com
password: R1pvlamenc0

The skill can be tested, via the echo dot, by saying "Alexa, start cognito forms"; however, it is recommended that you use the testing environment provided at:

developer.amazon.com

## Using the test environment

Once logged onto developer.amazon.com, navigate to Alexa-> Alexa skill kit-> cognito form->Test

Type the command "start cognito forms" in the user input box and hit enter to invoke the skill.

It is also recommended that you view the home card output on:

alexa.amazon.com

### **note: the most recent card generated appears the at the top of the home screen, while older cards are shifted downward.

To view the submitted forms navigate to:

Cognitoforms.com

form entries can be checked selecting a form name followed, by entries.

Use the following credentials to log into CognitoForms:

user: Cognitoformsdev@gmail.com
password: S1nkorcode

Forms available to test: Multichoice, RTD, Curreny, Number, States

### **note: before starting a new form you must end the current session, with the "end session" command

### **note: you can log into cognitoforms.com and create your own forms, but see: [issue #92](https://github.com/SCCapstone/CognitoFormsDev/issues/92) for fields that will not be supported.

## Alexa scripts

Scripts for testing the above forms are located here:

https://github.com/SCCapstone/CognitoFormsDev/blob/master/cognito_form/CSCE%20490%20Alexa%20script.docx

Skill README

For more information on how to use the skill consult the skill README here:

https://github.com/SCCapstone/CognitoFormsDev/blob/master/cognito_form/README.txt