## Overview
In this exercise we will explore the basic visual recognition capabilities of several CSPs.
At the end of this exercise you will be able to:
1. Create a visual recognition service on Microsoft Azure, Google Cloud and IBM Cloud;
2. Call the visual recognition services through API calls in node-red
3. Build a basic web app to compare different visual recognition services

You can try it [here](https://nodered-experiments.eu-gb.mybluemix.net/VisualRec)

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/Screen%20Shot%202018-12-12%20at%2017.29.04.png" width="600">

## Step 1 - Create a basic web app with node-red
Import in node-red the partial [solution](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/partialSolution.json) (just the basic web app structure).
This web app is composed by one web page (`/VisualRec`) that can have two aspects:
* Get Image URL
* Visual Recognition Report

Webpage change is managed through `imageurl` variable.

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/Screen%20Shot%202018-12-12%20at%2016.39.03.png" width="600">

## Step 2 - Integrate IBM Visual Recognition API call
1. Create in IBM Cloud a Visual Recognition instance, once the instance has been created copy/paste API key and URL (from manage panel)
2. Add the node "visual recognition" and fill up the node properties with you API key and URL. Select "Classify image" as "Detect" feature
3. In order to use the template built in "Visual Recognition Report" we need also to format the output of the API call (see the node "Format IBM Visual Rec result")
4. In the partial [solution](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/partialSolution2) you will fine also a "join" node, it will be clearer in the next step why we need a join from different input.

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/Screen%20Shot%202018-12-12%20at%2016.56.34.png" width="600">

## Step 3 - Integrate Google/Azure Visual Recognition API call
1. First of all you need to activate a free account both in [Google Cloud](https://cloud.google.com) and in [Azure](https://azure.microsoft.com/it-it/)
2. Once you have been subscribed there are two different paths to follow:
* Google; you don't have to create a specific resource, just browse on "API&Services" panel and create you credentials (Vision API should be enable by default, if not just enable it from the upper panel)
* Azure; you have to create a "VisualExperiment" resource (just search it from the search bar)
3. We want to call these services without a template node, instead we want to make an explicit API web call. In order to prepare a correct call you should always check what are the inputs for the specific API call. Usually these inputs are well described inside CSP's documentation (in the final node-red solution are included all the useful links)
4. Basically an API call in node-red should be composed by
* Request node
* POST node
* Post processing node

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/Screen%20Shot%202018-12-12%20at%2017.12.31.png" width="600">

5. Once you have configured both Google and Azure api calls you can also simplify the node-red structure by creating "subflow" routine (after you have selected which nodes you want to promote to subflow browse the node-red menu and click on subflow). See the final [solution](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/finalsolution.json).

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/Screen%20Shot%202018-12-12%20at%2017.24.24.png" width="600">