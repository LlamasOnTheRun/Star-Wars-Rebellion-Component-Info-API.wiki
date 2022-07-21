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

# Rings

## GET

**Endpoint**: /components/ring/all

**Description**

Will fetch all Rings

## POST

**Endpoint**: /components/ring/

**Description**

Fetches Rings based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated ring | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the ring | String exactly or similar to its title |

# System

## GET

**Endpoint**: /components/system/all

**Description**

Will fetch all system

## POST

**Endpoint**: /components/system/

**Description**

Fetches systems based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated system | Any Integer Greater than zero. Needs exact number in search |
| name | The name of the system | String exactly or similar to its name |
| remote | States whether the system is remote or not | Boolean: true or false |

# TacticCard

## GET

**Endpoint**: /components/tacticcards/all

**Description**

Will fetch all tactic cards

## POST

**Endpoint**: /components/tacticcards/

**Description**

Fetches tactic cards based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated tactic card | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the tactic card | String exactly or similar to its title |
| tacticType | The type of the tactic card | An enum as specified: SPACE, GROUND |

# Unit

## GET

**Endpoint**: /components/units/all

**Description**

Will fetch all units

## POST

**Endpoint**: /components/units/

**Description**

Fetches units based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated unit | Any Integer Greater than zero. Needs exact number in search |
| title | The title of the unit | String exactly or similar to its title |
| faction | The faction the card belongs to | An enum as specified: IMPERIAL, REBEL |
| unitType | The type of the unit | An enum (string) as specified: SPACE, GROUND |
| productionType | The production type of the unit | An enum (string) as specified: LIGHT, MEDIUM, HEAVY |
| blackDie | The # of black die's usable by the unit | Any integer greater than zero. Needs exact # in search |
| redDie | The # of red die's usable by the unit | Any integer greater than zero. Needs exact # in search |
| health | The # health points of the unit | Any positive integer. Needs exact # in search |
| healthColor | The health color of the unit | Specified characters: B, R, P (BLACK_HEALTH_COLOR, RED_HEALTH_COLOR, NO_HEALTH_COLOR)|
| shipCarryingCapacity | The ship carrying of capacity of the unit | Any exact positive integer |
| invincible | The invincibility status of a unit | Boolean: true or false |
| needsTransport | The units need for transportation | Boolean: true or false |
| structure | The structure status of a unit | Boolean: true or false |
| totalInGame | The total # of units in game | Any non-zero integers |

# Region

## GET

**Endpoint**: /components/regions/all

**Description**

Will fetch all regions

## POST

**Endpoint**: /components/regions/

**Description**

Fetches regions based on search criteria

**JSON Request Values**

| Request Value | Description | Valid Options |
| ------------- | ----------- | ------- |
| id | ID of the associated region | Any Integer Greater than zero. Needs exact number in search |
| containsSystem | A system that this region contains | String of system's name that exists within the region |