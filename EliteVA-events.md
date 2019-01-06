# EliteVA events

Whenever you do something in-game, so called 'events', the game's log gets updated. EliteVA detects these updates, and sends every event directly to Voice Attack for you to process.

## Usage
EliteVA supports all in-game events that have been added to EliteAPI. A full list of the events and their parameters can be found [here](http://hosting.zaonce.net/community/journal/v22/Journal_Manual_v22.pdf). In order to subscribe to an event you create an command with the following syntax: `((EliteAPI.<EventName>))`. The event's parameters will be assigned to `{<Type>:EliteAPI.Event.<ParameterName>}`.

## Example
### Warn us if our weapons are deployed when we enter a no-firezone.
Every station has an no-firezone were fireing your weapons is strictly prohibited. We can help the player by warning them if we have our weapons deployed whenever we enter one.

Create a new command, and name it `((EliteAPI.ReceiveText))`, we can uncheck the *when I say box*, to make sure we don't accidentally trigger the command ourselves. Now, EliteVA will run this command every time we receive a text in-game. We can check for what the text says, by using the parameter `{TXT:EliteAPI.Event.Message_Localised)`. Create a new conditional block, and check whether the text is `No fire zone entered.`. If that's the case, check `EliteAPI.Hardpoints`, and if that's true, we can warn the user.

## Full list of events
We aim to make every event available. You can check the full list of events [here](http://hosting.zaonce.net/community/journal/v22/Journal_Manual_v22.pdf). You you find an unadded event, please do not hesitate to open a [new issue](https://github.com/EliteAPI/EliteAPI/issues/new).