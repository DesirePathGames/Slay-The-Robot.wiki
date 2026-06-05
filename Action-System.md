1. [Action Handler](#Action-Handler)
1. [Actions (Basic)](#Actions-Basic)
1. [Actions (Advanced)](#Actions-Advanced)
1. [Meta Actions](#Meta-Actions)
1. [Action Interception](#Action-Interception)


# Action Handler
# Actions Basic
### Action Payloads
### Action Generator
### Async Actions
### Value Hierarchy
# Actions Advanced
# Card Picking
### Cardset Actions
# Meta Actions

Meta actions are simply actions that affect or generate other actions. This includes if/else trees, "looping", and modifying action values.

ActionValidator is your standard if statement. Supplying it validators can check for various conditions such as the state of the player. enemies, or the currently played card. If all validators pass it will generate a child payload of actions from passed_action_data, otherwise it will use failed_action_data.

For for-loop logic, there is ActionVariableActionGenerator, which simply clones an action payload a given number of times.

ActionVariableCostModifer will take a card's input energy costs and then multiply child action values by that amount. This is the primary meta action for getting X cost cards to work, and can be combined with ActionVariableActionGenerator to repeat an action X number of times by nesting them.

# Action Interception
### Interception Chains
### Action Previews and Side Effects