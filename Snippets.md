# Snippets Overview

Todo: A brief explanation of what snippets are, how they're used in conversations, and what scripts are necessary.


## Snippet Condition List

These commands will show or a hide a node based on the outcome of the snippet. For example, if you use condition-has-quest and the player does NOT have that quest, the node will be hidden.

| Command | Arguments | Description | Example |
| --- | --- | --- | --- |
| condition-has-quest | QuestId | Displays the node if player has a quest. | {{condition-has-quest myQuestId}} |
| condition-on-quest-state | QuestId, StateNumber | Displays the node if player is on any of the specified state numbers. At least one one state number must be specified. | {{condition-on-quest-state myQuestId 1 3 4 5}}
| condition-completed-quest | QuestId | Displays the node if player has completed a quest. | {{condition-completed-quest myQuestId}} |


## Snippet Action List

These commands will be run when a player clicks on a conversation node. For example, if you use action-accept-quest, the player will receive the specified quest.

| Command | Arguments | Description | Example |
| --- | --- | --- | --- |
| action-accept-quest | QuestId | Accepts the specified quest for a player. | {{action-accept-quest myQuestId}} |
| action-advance-quest | QuestId | Advances the specified quest to the next state for a player. | {{action-advance-quest myQuestId}} |
| action-request-quest-items | QuestId | Forces player to open a container in which they can place required quest items. | {{action-request-quest-items myQuestId}} |