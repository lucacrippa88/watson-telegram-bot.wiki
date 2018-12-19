## Overview
[WORK IN PROGRESS]
## Step 1 - Set-up telegram in node-red
If you don't know how to do it, read the Step 1 of [this](https://github.com/lucacrippa88/watson-telegram-bot/wiki/Telegram-bot-with-Watson-assistant-API-and-Watson-Language-translator-API) exercise.
## Step 2 - Integrate Watson assistant: Pizzeria Nando use case
We will develop a node-red structure quite similar to the one implemented in [this](https://github.com/lucacrippa88/watson-telegram-bot/wiki/Telegram-bot-with-Watson-assistant-API-and-Watson-Language-translator-API) exercise. If you don't know how to build an IBM Watson Assistant resource follow the first activities of the exercise mentioned.
The aim is to build a simple chatbot able to:
1. take pizza orders
2. save the order in a DB
3. read current orders
4. delete all orders that has been submitted
5. describe the menu

Based on these requirements and taking into account that we want to interact with a DB (we will see later what kind of DB), the dialog works with the following context variables:

`action`;
* read, I just want to read something from the DB;
* write, I want to write something in the DB (new/change/delete);
* otherwise, I don't want call the DB;

`what`;
* temp_order, I want to manage the temporary order (order status before submit)
* final_order, I want to manage the final order (order status after submit)
* menu, I want to manage the menu
* delete_temp_order, flag to delete all the temporary orders;
* delete_final_order, flat to delete all the final orders.

NOTE: there are many ways to develop this kind of exercise and for sure this is not the best one, but it will be easy to understand once you draw the node-red flow.

Furthermore we need also context variables to manage the single order:
* `pizze`, type of pizza
* `number`, quantity of pizzas

[Here](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/skill-E3---Integrate-telegram-_-Watson-assistant-API-and-cloudant-DB.json) you can find the chatbot dialog/entities/intents JSON file. You can import the file into your own Watson Assistant instance following the same procedure described in the step 2 of [this](https://github.com/lucacrippa88/watson-telegram-bot/wiki/Telegram-bot-with-Watson-assistant-API-and-Watson-Language-translator-API) exercise.

Once you have imported the JSON you will see this dialog structure:

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/Screen%20Shot%202018-12-18%20at%2010.58.32.png" width="350">

You can browse the dialog and see how the context variables are filled (the most complex is "Fare un ordine"). Below I listed the calls that we have to implement to the DB:

"Mostra menu"
* `read` > menu

"cancellatutto"
* `write` > delete_final_order

"lista ordini finali"
* `read` > final_order

"fare un ordine"
* `write` > temp_order
* `read` > temp_order
* `write` > final_order
* `write` > delete_temp_order
* `pizze`/ `number`

You can test just the dialog by implementing [this](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/solution-part01.json) partial solution. Depending on the chatbot tree you will activate different debug node (the top flow is used to force the reset of context variables).

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/Screen%20Shot%202018-12-18%20at%2011.37.48.png" width="750">

## Step 3 - Work with and integrate cloudantDB

[WORK IN PROGRESS]

## Step 4 - How to build the DB call
### Read menu
[WORK IN PROGRESS]
### Read temp_order
[WORK IN PROGRESS]
### Read final_order
[WORK IN PROGRESS]
### Write temp_order
[WORK IN PROGRESS]
### Write final_order
[WORK IN PROGRESS]
### Delete all final_order
[WORK IN PROGRESS]
### Delete temp_order
[WORK IN PROGRESS]
## Final solution
[Here](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/soluzione_finale.json) you can find the final solution for this exercise and the [JSON file](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/skill-E3---Integrate-telegram-_-Watson-assistant-API-and-cloudant-DB.json) to create Watsona Assistant skill.

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE3/Screen%20Shot%202018-12-19%20at%2011.52.26.png" width="750">