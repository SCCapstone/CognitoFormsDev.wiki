### Apr 26, 2019

Working on presentation.


### Apr 12, 2019

Amazon has approved alexa.

One can go to alexa.amazon.com and install the "Cognito Forms Skill RC1" this would install it in my echo.


### Apr 1, 2019

RC1 Issues approved:

[#96 Issues added to RC1](../issues/96)  
[#95 Add visual cards ](../issues/95)  
[#94 List survey command](../issues/94)  
[#93 Bonus Feature](../issues/93)  


### Mar 29, 2019
Did not attend:
- Ayla El-Mereebi [@aylapaz](https://github.com/aylapaz)
- Jacob Meisten [@jmeisten](https://github.com/jmeisten) 

Demo

TODO:
- Add Issues below to Issues for RC1
- Add Bonus feature: advertising for Cognito to RC1
- when done adding issues then @-mention me so I can approve


### Mar 8, 2019
- Jeffrey Cocklin [@tjcocklin](https://github.com/tjcocklin)
- Kassidy Block [@kblock97] (https://github.com/kblock97)

We can test with Alexa phone app to see the visual parts of it, but we need to login using the developer account.

RC1:
- will add visual cards: list of surveys, questions (multiple choice especially), repeat answers
- "list surveys" command
- Release Notes specify how to get the alexa app to use the cognito app.

### Mar 5, 2019 -- for next meeting

As I have mentioned before, this program is very very simple. We are looking at [about 1000 LOC](https://github.com/SCCapstone/CognitoFormsDev/blob/master/cognito_form/lambda/us-east-1_cognito-skill/index.js) for 4 people. Projects in this class have about 10 times that or more.

### Feb 22, 2019
- Jacob Meisten [@jmeisten](https://github.com/jmeisten) -- interview

Can do free-form answers
alexa can tell how many questions are left
list forms
question types of address and name

Met with client, add:
- checkbox question type
- can recognize that what the user said is not one of the checkboxes' text

Beta issues approved:

[#58 Code home cards for cognito skill](../issues/58)  
[#39 Find ways to minimize the use of the Invocation phrase "[ask | tell ] cognito"](../issues/39)  
[#70 Cognito Feature Request: Implement a means of giving multiple answers for Checkbox questions](../issues/70)  
[#69 Cognito Feature Request: Validate checkbox answers](../issues/69)  
[#67 Alexa tells users how many questions are left](../issues/67)  
[#66 Have alexa list the available forms when skill launched](../issues/66)  

Ask Ryan to get me a DOT so the team can put it in.

For Beta team will put app in Alexa DOT.

### Feb 8, 2019
- Ayla El-Mereebi [@aylapaz](https://github.com/aylapaz)

Demo: added new question types: ratings scale (like the google grid), date and time. Can give free-form answer (no option 1, option 2..)

Test: looks good.

Exmaple app: wunderlist alexa app.

Add Beta Issues:
- Support Free-from text question types
- [#66](../issues/66) is List forms, preferably also visual
- Conversational: minimize the "tell cognito forms"
- Alexa tells users how many questions left.


### Jan 25, 2019
- Ayla El-Mereebi [@aylapaz](https://github.com/aylapaz)
- Jacob Meisten [@jmeisten](https://github.com/jmeisten)  Interview

Read:

- [Test Your Skill | Developer Console](https://developer.amazon.com/docs/devconsole/test-your-skill.html)
- [Functional Testing for a Custom Skill | Custom Skills](https://developer.amazon.com/docs/custom-skills/functional-testing-for-a-custom-skill.html)
- For behavioral testing I found [botium](https://www.botium.at/) It lets you write scripts to test your conversations. Use it.

For next meeting:
- Add Beta Issues, we want a complex enough program.
- demo


### Nov 29, 2018
Did not attend:
- Jacob Meisten [@jmeisten](https://github.com/jmeisten)
- Jeffrey Cocklin [@tjcocklin](https://github.com/tjcocklin)

Demo:
- can get form from cognito, read questions, give answers
- post results back to cognito, sort of (buggy)

Team will place the code in one of our Alexas. rmaustin@cse.sc.edu Ryan Austin: ask him about getting the Alexa dot. 

Team will create a test account and associate the Alexa with it. Put the test account credentials on the Release. 

### Nov 8, 2018

- Jaret Kiser [@jaretmkiser](https://github.com/jaretmkiser)

Added [#38](../issues/38).

Don't assign everyone to every issue. If you do, no one will do it.

Every meeting from now on is a demo.

Demo: can ask alexa to start a form, alexa then asks questions from a static json file, which simulates the response we will get from cognito.

Will demo on a device.


### Oct 28, 2018

POC Issues approved:

[#23 User can say, "tell cognito form get form {form name}"](../issues/23)  
[#22 User can say "tell cognito form submit form"](../issues/22)  
[#21 User can say, "tell cognito form next question"](../issues/21)  
[#20 User can say, "tell cognito form option {option number}"](../issues/20)  
[#19 User can say "tell cognito form voice answers"](../issues/19)  

The replies to the above commands are shown in the Issue details. All commands must have appropiate response.

### Oct 25, 2018
Did not attend:
- Nicholas Belegrinos [@belegrin](https://github.com/belegrin)

For POC, User can say
- U: "list all forms" A: "form 1 Scheduling form, form 2 survey form..." 
- U: "get form 2" A: "form retrieved"
- A: "<reads first question in form 2>", U: "<answers>" Repeat

TODO: Update POC Issues to be from User's perspective, as above, and more detailed (ie, specific). @-mention me when done.

Will try to demo on a real Alexa. Looking into approval process. Look into publishing.

Checkout [Serverless - The Serverless Application Framework powered by AWS Lambda, API Gateway, and more](https://serverless.com/)

Discussed [#24](../issues/24) 

Detailed design has not been graded. Team will add an issue for me/tas to grade.

For next meeting:
- Add POC issues
- start coding
- demo

### Oct 18, 2018

Requirements not approved. We will wait till next semester. There is enough there for this semester. See [#24](../issues/24) 

### Oct 11, 2018

USC closed so we [met online](https://github.com/orgs/SCCapstone/teams/cognitoformsdev/discussions/5).

### Sep 27, 2018

[Actions on Google](https://developers.google.com/actions/extending-the-assistant)

Look into showing stuff in screen. 

Learn the cognitoapi. How do we submit an answer to a question from a form? `POST /form/22/q2 this is my answer`

Watch my [Web Application Development lectures](https://cse.sc.edu/capstone/lecture/web-application-development).

Can postpone detail design until you know what can and cannot be done. Let me know if you want to in our team conversation.

For next meeting:

- Must do tutorial and build an assistant app. Figure out if what the client wants is even possible 🔥 
- See [Webhooks](https://www.cognitoforms.com/support/66/data-integration/webhooks) alternative?
- Tell me how we code an Alexa skill, or Google Conversation.

### Sep 19, 2018

[Rough Design discussion](https://github.com/orgs/SCCapstone/teams/cognitoformsdev/discussions/3)


### Sep 12, 2018

USC is closed so we [met online](https://github.com/orgs/SCCapstone/teams/cognitoformsdev/discussions/2)

All apps for this class must have lots of code.

For our next meeting:
- How will you code your app?
- How will you deploy it?

# Members

- Ayla El-Mereebi [@aylapaz](https://github.com/aylapaz)
- Jacob Meisten [@jmeisten](https://github.com/jmeisten) 
- Jeffrey Cocklin [@tjcocklin](https://github.com/tjcocklin)
- Kassidy Block [@kblock97] (https://github.com/kblock97)

- Jaret Kiser [@jaretmkiser](https://github.com/jaretmkiser) - 490 only
- Nicholas Belegrinos [@belegrin](https://github.com/belegrin) - 490 only
