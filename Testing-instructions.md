## Device testing

Contact Ryan Austin, an inquire about Amazon echo dots available for loan.

Ryan Austin         ★ Computing Infrastructure Director

rmaustin@cse.sc.edu ★ Computer Science & Engineering

+1 803 777-4611     ★ University of South Carolina


## Device configuration

### **note: The following instructions may require you to adjust your Wifi security settings.

In order to use the provided Amazon echo dot devices, you will need to connect them to the local Wifi.
To do so navigate to Alexa.amazon.com and login with the credentials provided under Amazon testing environment, alternatively you can use your own amazon credentials. Use the following steps to setup the devices wifi:

1. select settings tab 

2. select the appropriate device's name

3. select "Update Wifi" and follow the prompts.

## Alexa skill Installation instructions

### **note: The Amazon devices provided to the testers come pre-installed with the Alexa skill.

Navigate to Alexa.amazon.com, and sign in using the Amazon credentials listed under Amazon testing environments, or use your own amazon credentials if applicable.

Select skill tab on the left handside of your screen, and enter "cognito form RC1" into the search bar at the top of the screen. Click on the result named "cognito form RC1" and enable the skill. Accept the permission, and the skill will now be ready for testing.

Additionally, the skill can be installed on any device that has the Amazon alexa app installed on it.

## Amazon two factor requests

Occasionally Amazon requests you authenticate using an e-mail. Use the following mail.com e-mail credentials:

user: scsknner@mail.com
password: cognitoverify

## Amazon testing environments

Amazon credentials:

user: scsknner@mail.com
password: R1pvlamenc0

The skill can be tested, via the echo dot, by saying "Alexa, start cognito forms talk"; however, it is recommended that you use the testing environment provided at:

developer.amazon.com

## Using the test environment

Once logged onto developer.amazon.com, navigate to Alexa-> Alexa skill kit-> cognito form->Test

Type the command "start cognito forms talk" in the user input box and hit enter to invoke the skill.

It is also recommended that you view the visual card output on Alexa.amazon.com or your device's Alexa app, because visual cards displayed on Developer.amazon.com Test simulator behave inconsistently for unknown reasons as demonstrated with another skill here:

https://github.com/SCCapstone/CognitoFormsDev/issues/112


### **note: the most recent card generated appears the at the top of the home screen, while older cards are shifted downward.

To view the submitted forms navigate to:

Cognitoforms.com

form entries can be checked selecting a form name followed, by entries.

Use the following credentials to log into CognitoForms:

user: Cognitoformsdev@gmail.com
password: S1nkorcode

Forms available to test: Multichoice, RTD, Curreny, Number, States

### **note: before starting a new form you must end the current session by either submitting the form, using the "end session" command, or saying "reset".

### **note: you can log into cognitoforms.com and create your own forms, but see: [issue #92](https://github.com/SCCapstone/CognitoFormsDev/issues/92) for fields that will not be supported.

## Alexa scripts

Scripts for testing the above forms are located here:

https://github.com/SCCapstone/CognitoFormsDev/blob/master/cognito_form/CSCE%20490%20Alexa%20script.docx

Skill README

For more information on how to use the skill consult the skill README here:

https://github.com/SCCapstone/CognitoFormsDev/blob/master/cognito_form/README.txt

## Known issues that will not be resolved 

see issues 92, 112, 115, 116, 122, 126, 140