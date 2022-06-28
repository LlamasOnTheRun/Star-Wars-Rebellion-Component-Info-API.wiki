# Objective Cards

### Endpoint: /components/objectivecards/all

## Description

## JSON Values Information

| Value Name | Description | Note |
| --- | --- | --- |
| id | The associated ID for the given entity | |
| reputationGained | The amount of reputation gained after completing the objective | Inspire Sympathy will have a unique value "*" as it depends on how many system planets are destroyed |


## JSON Example
```json
[
    {
        "id": 160,
        "reputationGained": "1",
        "cardText": {
            "title": "Inspire Sympathy",
            "description": "Play to game 1 reputation to\neach destroyed system.\n"
        },
        "actionType": "Start of Refresh Phase",
        "inDeckLevelOne": false,
        "inDeckLevelTwo": false,
        "inDeckLevelThree": true
    },
    ...
]
```