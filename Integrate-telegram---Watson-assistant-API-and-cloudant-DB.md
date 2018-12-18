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
1. `action`;
* read, I just want to read something from the DB;
* write, I want to write something in the DB (new/change/delete);
* otherwise, I don't want call the DB
2. `what`;temp_order
3. `writeDB`; write/delete DB items

[WORK IN PROGRESS]