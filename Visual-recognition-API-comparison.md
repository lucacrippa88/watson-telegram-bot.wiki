## Overview
In this exercise we will explore the basic visual recognition capabilities of several CSPs.
At the end of this exercise you will be able to:
1. Create a visual recognition service on Microsoft Azure, Google Cloud and IBM Cloud;
2. Call the visual recognition services through API calls in node-red
3. Build a basic web app to compare different visual recognition services

## Step 1 - Create a basic web app with node-red
Import in node-red the partial [solution](https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/partialSolution.json) (just the basic web app structure).
This web app is composed by one web page (`/VisualRec`) that can have two aspects:
* Get Image URL
* Visual Recognition Report

Webpage change is managed through `imageurl` variable.

<img src="https://github.com/lucacrippa88/watson-telegram-bot/blob/master/img/wikiE2/Screen%20Shot%202018-12-12%20at%2016.39.03.png" width="600">