# Objective Cards 

## GET

**Endpoint**: /components/objectivecards/all

**Description**

Will fetch all Objective Cards for the Rebel
faction

## POST

**Endpoint**: /components/objectivecards

**Description**

Fetches Objective Cards based on search criteria


**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated card | Any Integer Greater than zero|
| title | The title of the card | String exactly or similar to Objective Card you are looking for |
| deckLevelOne | A card with the number one on its back | True or False |
| deckLevelTwo | A card with the number two on its back | True or False |
| deckLevelThree | A card with the number three on its back | True or False |