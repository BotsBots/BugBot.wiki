## Features
* Integrate with Github to create issues on a project
* Allow a user to create an issue through a conversation (questions/answers)
* Integrate with a chat application to interact with the user
* Telegram
* Slack
* Handle error conditions and respond to the user asking for help
* Some level of natural language processing to respond to user requests

## Libraries
#### Using:
* NodeJS
* Request, better http - https://github.com/request/request
* Js-yaml, for config file parsing - https://github.com/nodeca/js-yaml
* BotKit, tools for integrating with slack - https://github.com/howdyai/botkit
* NeDB - persisting user tokens and github usernames

#### Consider:
* async/await, avoid callback hell - https://github.com/yortus/asyncawait
* Natural node, natural language tools for nodejs - https://github.com/NaturalNode/natural
* Telegram integration - https://github.com/naltox/telegram-node-bot

## Potential Hurdles
I like to keep a list of things that could become difficult or be annoying.


## What makes a good issue?
* Clear description
* What was happening at the time
* Any error codes that may have occurred - possible lookup of error code
* Version of software affected
* Reference to any similar issue
* The user’s platform (OS, web browser, etc)


### Conversations
Here are some basic outlines for how the bot will respond. Obviously they will need to be expanded into full decision trees.

/issue
What project would you like to report an issue for?
BotsBots/BugBot
        What would you like to call the issue. This should be just a few words.
Bot does not bounds check issue string
        I have searched the known issues on BugBot and this does not appear to be a 
known bug. Would you like to report it?
Yes
        What were you doing when the issue occurred? Try to help the troubleshooter 
recreate the issue.
Attempt to fill out a report. Put in absurdly long issue string for issue title.
        What should have happened if the program had worked correctly?
User should have been prompted.
        Now, how did the program actually respond? Be sure to include any error codes.
Bot crashed and failed to respond to any further input.

        What version of the software were you running?
0.0.1 latest version
(Note that for this we may be able to make it smart enough to detect incorrect versions)
        Now, tell us about the device where the error occurred What operating system is 
it running? (I.E., Windows 7, Android, etc)
Mac OSX Lion
        //TODO more info
        Thank you. Your issue has been submitted. It should appear on github, here 
https://github.com/BotsBots/BugBot/issues/1


## AI features
The bread and butter of this project is not plugging chat programs into issue trackers, it is guiding the user with some degree of intelligence.
Detect phrases like “X does not work” and ask for more information.
Search known issues and alert users when their issue has already been reported
Lookup error codes. I.E., for java exceptions link to the java documentation for that exception in the issue
