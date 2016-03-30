In order to create a new ghost agent, we need to declare a new class in `agents.py` that implements the `choose_action` method. This method is called whenever the agent is allowed to execute an action.

For instance, let's create an agent that always walk North (assuming that `North` is a valid representation of an action that moves it upwards in a particular simulator).

```python
class NorthAgent(object):
    def choose_action(self, state, action, reward, legal_actions, explore):
        return 'North'
```

That's it! This agent chooses the action `North` whenever requested.