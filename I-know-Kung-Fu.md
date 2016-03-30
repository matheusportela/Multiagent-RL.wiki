In [It's simple, we kill the Pac-Man](wiki/It's-simple,-we-kill-the-Pac-Man), we understood how to define a new ghost agent. In fact, it was pretty useless since the only action it takes is going North. Now, let's create a more complex agent, one that uses a learning algorithm to select the best possible action for the given state.

As in the previous tutorial, we define a class in `agents.py` that implements `choose_action`. However, instead of blindly selection an action, say we want to use [SARSA](https://en.wikipedia.org/wiki/State-Action-Reward-State-Action) learning algorithm and that algorithm is implemented in `learning.py`. Say also that this algorithm has two methods: `learn` - to incorporate the previous state, current state, executed action, and received reward - and `act` - to select an action based on the current state.

In order to create a learning agent, we only need to incorporate the learn-act steps in `choose_action`, as follows:

```python
import learning

class LearningAgent(object):
    def __init__(self):
        self.learning_algorithm = learning.SARSA()
        self.previous_state = None

    def choose_action(self, state, action, reward, legal_actions, explore):
        self.learning.learn(state, self.previous_state, action, reward)
        action = learning_algorithm.act(state)
        self.previous_state = state
        return action
```

Bang! Now, our agent is capable of learning which actions are better for the current game state.