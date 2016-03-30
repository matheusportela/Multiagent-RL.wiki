In order to create a new ghost agent, we need to declare a new class in `agents.py` that implements the `choose_action` method. This method is called whenever the agent is allowed to execute an action.

For instance, let's create an agent that always walk North (assuming that `North` is a valid representation of an action that moves it upwards in a particular simulator).

```python
class NorthAgent(object):
    def choose_action(self):
        return 'North'
```

That's it! This agent chooses the action `North` whenever requested.

A more complex agent may use a learning algorithm to select the best possible action for the given state, such as the following example.

```python
class LearningAgent(object):
    def __init__(self, learning_algorithm):
        self.learning_algorithm = learning_algorithm
    def choose_action(self, state):
        return learning_algorithm.act(state)
```