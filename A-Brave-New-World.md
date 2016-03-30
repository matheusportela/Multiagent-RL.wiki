It's possible to use Multiagent RL with different simulators by modifying `simulator.py`.

First of all, each simulated agent must have it's own communication client with `controller.py`. The easiest way of achieving it is to create a base class to all agents that instantiates a client in its constructor.

```python
import communication

PORT = 5555

class CommunicatingAgent(object):
    num_agents = 0
    def __init__(self):
        self.agent_id = CommunicatingAgent.num_agents
        CommunicatingAgent.num_agents += 1

        self.client = communication.Client(port=PORT)

    def send_message(self, message):
        self.client.send(pickle.dumps(message))

    def receive_message(self):
        return pickle.loads(self.client.recv())
```

Next, every agent must register itself with the controller by sending to it which agent class will be used. This is achieved by sending a `RegisterMessage`.

```python
import messages

class CommunicatingAgent(object):
    # ...
    def register_agent(self, agent_team, agent_class):
        message = messages.RegisterMessage(
            agent_id=self.agent_id,
            agent_team=agent_team,
            agent_class=agent_class)
        self.send_message(message)
        self.receive_message()
```

The agent also needs to send an init message before the first simulation is executed.

```python
class CommunicatingAgent(object):
    # ...
    def init_agent(self):
        self.send_message(messages.InitMessage(agent_id=self.agent_id))
        self.receive_message()
```

Since a simulation may have multiple games, before every game start, the agent must send a start message to the controller.

```python
class CommunicatingAgent(object):
    # ...
    def start_game(self, map_width, map_height):
        self.send_message(messages.StartMessage(agent_id=self.agent_id))
        self.receive_message()
```

Finally, during simulation, the agent must have some mechanism to encode the current game state to a `StateMessage`, send it to controller, and retrieve an action message.

```python
class CommunicatingAgent(object):
    # ...
    def get_action(self, game_state)
        message = messages.StateMessage(
            agent_id=self.agent_id,
            agent_positions=game_state.agent_positions,
            food_positions=game_state.food_positions,
            fragile_agents=game_state.fragile_agents,
            wall_positions=game_state.wall_positions,
            legal_actions=game_state.actions,
            reward=game_state.reward,
            executed_action=self.previous_action,
            test_mode=self.test_mode)
        self.send_message(message)
        message = self.receive_message()
        return message.action
```

**Observation:** The messages implemented in `messages.py` may not be enough for your simulation. You are free to create your own messages by defining a class in `messages.py` and modifying `controller.py` to process your message type.

Our agent base class is complete now. Let's integrate it with the simulation.

```python
import agents

def simulate():
    simulator = MySimulator()

    agent1 = CommunicatingAgent()
    agent2 = CommunicatingAgent()

    agent1.register_agent(0, agents.NorthAgent)
    agent2.register_agent(1, agents.SARSAAgent)

    agent1.init_agent()
    agent2.init_agent()

    agent1.start_game()
    agent2.start_game()

    while simulator.is_running:
        agent1_action = agent1.get_action(simulator.state)
        agent2_action = agent2.get_action(simulator.state)
        simulator.simulate(agent1_action, agent2_action)
```

With this, we have a simulation running with Multiagent RL.