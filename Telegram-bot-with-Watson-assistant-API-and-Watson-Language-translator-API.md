## Overview
In this exercise we will explore some basic IBM Watson Assistant capabilities and how we can integrate a bot with telegram. At the end of this exercise you will be able to:
* Set-up a bot Telegram in node-red
* Integrate Watson Assistant in node-red
* Understand some basic concept behind IBM Watson Assistant
* Integrate two features of IBM Watson Language translator API (translate and language identify)

You can use this bot right now, try to search in telegram WatsonExperiments bot and enjoy it!
Please be careful, is not multi-tenant chatbot.

## Step 1 - Set-up a bot Telegram in node-red
0. Download and install on you smartphone Telegram
1. Search @BotFather on Telegram search bar, type /start and follow the instruction provided. Type /newbot and enter the name of the bot (it must end with "bot")
2. Then, save the token string to use it later in Node-RED
3. You can also see this tutorial [video](https://www.youtube.com/watch?v=XVvU7QGdQP8)
4. If you don't have already installed telegram node-red module please do it.
5. From "manage palette" search and install "node-red-contrib-telegrambot".
6. If it is your first time using "manage palette" please see this [video](https://www.youtube.com/watch?v=Wlwe5Xry5cA)
7. add the "Telegram receiver" node
8. add the bot created by inserting the name and the token received from @BotFather by clicking on the pencil icon
9. add debug node a link it with the first output of the "Telegram receiver" node
10. add a function node and copy/paste the following code:
`msg.payload = {
    chatId : msg.payload.chatId,
    type : "message",
    content : "You said: "+msg.payload.content};
return msg;`
11. add the "Telegram sender" node and configure it with the same toke as the "Telegram receiver"
12. link "Telegram receiver" with "function" node and the "function" node with "Telegram sender"
13. Test the end-to-end telegram conversation
<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/Screen%20Shot%202018-12-11%20at%2014.04.03.png" width="500">

Note: If you don't pass the correct chatId you will not receive the answer to your message on telegram!

## Step 2 - Watson Assistant integration
We are developing a simple bot application based on the IBM Watson Assistant API:
1. Create a Watson assistant instance from IBM Cloud catalog (https://console.bluemix.net/)
2. Once you have created it, launch the Watson Assistant tool, browse to the "Skill" tab and import the skill json [file](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/skill-E1---Telegram-bot-with-Watson-assistant-API-and-Watson-Language-translator-API.json)
3. Open the skill just uploaded and browse to Dialog you would see the following simple dialog tree:
<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/Screen%20Shot%202018-12-11%20at%2014.44.51.png" width="350">

4. This dialog works with the following context variables:
* `source`: set from which language translate;
* `destination`: set to which language translate;
* `action`: set the action to do. We have `identifica` (we developed a simple algorithm to understand from the dialog how to set `source` and `destination` language) or `traduci` (from the conversation we gather both `source` and `destination` so we can directly translate).

5. Add a "function" node and copy/paste the following code: `msg.chatId = msg.payload.chatId;
msg.payload = msg.payload.content;
return msg;`. We need this set-up for the assistant node and meanwhile we don't want to loose the chatId.

6. Add the "assistant" node (if you don't have installed the "assistant" node please install the "node-red-node-watson" package)

7. From the "Manage" tab of the IBM Cloud Watson assistant panel copy both URL and API-key and paste them inside the correct fields of the "assistant" node. You have also to copy the Workspace ID (Skill ID) that you want to use. Just browse to Skill tab inside the Watson Assistant tool and select from the skill's menu "View API Details".

8. Finally you have to set-up a switch node to manage the context variable and a function node to prepare the answer for telegram. You can also add a couple of debug node in order to test the dialog.
<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/Screen%20Shot%202018-12-11%20at%2015.25.59.png" width="600">

## Step 3 - Watson Language translator integration
Now we can develop the case `action`=`traduci`:
1. Create a Watson Language translator instance from IBM Cloud catalog (https://console.bluemix.net/)
2. Add the "language translator" node (if you don't have installed the "assistant" node please install the "node-red-node-watson" package)
3. From the "Manage" tab of the IBM Cloud Language translator panel copy both URL and API-key and paste them inside the correct fields of the "assistant" node. You have also to copy the Workspace ID (Skill ID) that you want to use. Just browse to Skill tab inside the Watson Assistant tool and select from the skill's menu "View API Details".
4. See the node-red flow to check the function code useful in order to connect language translator and telegram. You need also to add a "reset" routine in order to free the context variable after the action execution.
5. Test the simplest dialog path (traduci - source - destination)
<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/Screen%20Shot%202018-12-11%20at%2015.42.15.png" width="600">

## Step 4 - Watson Language translator integration: identify option
Now we want to understand from the dialog source/destination parameters. We can do this using the "identify" feature of the Watson Language translator API.
1. Add the "language identify" node and configure it as you've already done with the "language translator" node.
2. See the node-red flow to check the function code useful in order to connect language identify to what has already developed till now.
3. Test the dialog path (traduci in inglese? - testo da tradurre)
<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/Screen%20Shot%202018-12-11%20at%2015.49.59.png" width="600">

Congratulations! You have just finished the node-red exercise "Telegram bot with Watson assistant API and Watson Language translator API".