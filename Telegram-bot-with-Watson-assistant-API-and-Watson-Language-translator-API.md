# Set-up the environment

## Step 1 - Create a bot on Telegram
1. Search @BotFather on Telegram search bar, type /start and follow the instruction provided. Type /newbot and enter the name of the bot (it must end with "bot")
2. Then, save the token string to use it later in Node-RED
3. You can also see this tutorial [video](https://www.youtube.com/watch?v=XVvU7QGdQP8)

## Step 2 - Install Telegram nodes on Node-RED
1. If you don't have already installed telegram node-red module please do it.
2. From "manage palette" search and install "node-red-contrib-telegrambot".
3. If it is your first time using "manage palette" please see this [video](https://www.youtube.com/watch?v=Wlwe5Xry5cA)

## Step 3 - Create send/receive flow with Telegram
1. add the "Telegram receiver" node
2. add the bot created by inserting the name and the token received from @BotFather by clicking on the pencil icon
3. add debug node a link it with the first output of the "Telegram receiver" node
4. add a function node and copy/paste the following code:
`msg.payload = {
    chatId : msg.payload.chatId,
    type : "message",
    content : "You said: "+msg.payload.content};
return msg;`
5. add the "Telegram sender" node and configure it with the same toke as the "Telegram receiver"
6. link "Telegram receiver" with "function" node and the "function" node with "Telegram sender"
7. Test the end-to-end telegram conversation
![](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE1/Screen%20Shot%202018-12-11%20at%2014.04.03.png)
Note: If you don't pass the correct chatId you will not receive the answer to your message on telegram!