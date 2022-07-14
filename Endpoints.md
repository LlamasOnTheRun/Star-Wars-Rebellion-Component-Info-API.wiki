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
| id | ID of the associated card | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the card | String exactly or similar to its title |
| deckLevelOne | A card with the number one on its back | True or False |
| deckLevelTwo | A card with the number two on its back | True or False |
| deckLevelThree | A card with the number three on its back | True or False |

# Action Cards

## GET

**Endpoint**: /components/actioncards/all

**Description**

Will fetch all Action Cards for the Rebel and Empire

## POST

**Endpoint**: /components/actioncards

**Description**

Fetches Action Cards based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated card | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the card | String exactly or similar to its title |
| faction | The faction the card belongs to | String of "IMPERIAL" or "REBEL" (Case Sensitive) |
| startingCard | This is to look for cards tailored to first time game sessions | True or False |

# Leaders

## GET

**Endpoint**: /components/leaders/all

**Description**

Will fetch all Leaders for the Rebel and Empire

## POST

**Endpoint**: /components/leaders

**Description**

Fetches Leaders based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated leader | Any Integer Greater than zero. Needs exact number in search |
| name | The name of the leader | String exactly or similar to the leaders name |
| faction | The faction the leader belongs to | String of "IMPERIAL" or "REBEL" (Case Sensitive) |
| startingLeader | Looks for leaders that you start with at the beginning of the game | True or False |

# Mission Cards

## GET

**Endpoint**: /components/missioncards/all

**Description**

Will fetch all Mission Cards for the Rebel and Empire

## POST

**Endpoint**: /components/missioncards

**Description**

Fetches Mission Cards based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated card | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the card | String exactly or similar to its title |
| leaderBonus | Leader that gives bonus to rolls when paired with card | Please refer to Leader POST request values for options (All values are not required for request) |
| skillType | The skill used in the mission card | LOGISTICS, DIPLOMACY, SPEC_OPS, or INTEL (Case Sensitive) |
| minSkillNumRequired | The minimum skill number that must be equal to or greater than the Leaders skill value for card to activate | Any Integer Greater than zero. Needs exact number in search |
| faction | The faction the card belongs to | String of "IMPERIAL" or "REBEL" (Case Sensitive) |
| isStartingCard | Mission Cards that you start with and return back to your hand after use | True or False |
| totalInDeck | Number of associated cards in deck | Any Integer Greater than zero. Needs exact number in search |

# Project Cards

## GET

**Endpoint**: /components/projectcards/all

**Description**

Will fetch all Project Cards for the Empire faction

## POST

**Endpoint**: /components/projectcards

**Description**

Fetches Project Cards based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated card | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the card | String exactly or similar to its title |
| totalInDeck | Number of associated cards in deck | Any Integer Greater than zero. Needs exact number in search |
