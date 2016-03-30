Your use case may involve higher stakes, such as using real robots instead of simulated ones. In this case, using [ROS](http://www.ros.org/) is a nice idea, since several drivers, communication protocols, and middleware is already developed and ready to use.

Referring to [A brave new world](wiki/A-Brave-New-World), ROS could nicely fit the example simulation loop by communicating with the real robots instead of simulating an environment. We only need to get or estimate the state somehow and send the selected actions through ROS to the robots.

```python
import agents

def simulate():
    ros = ROSCommunicationChannel()

    agent1 = CommunicatingAgent()
    agent2 = CommunicatingAgent()

    agent1.register_agent(0, agents.NorthAgent)
    agent2.register_agent(1, agents.SARSAAgent)

    agent1.init_agent()
    agent2.init_agent()

    agent1.start_game()
    agent2.start_game()

    while True:
        state = ros.get_state()
        agent1_action = agent1.get_action(state)
        agent2_action = agent2.get_action(state)
        ros.send_actions(agent1_action, agent2_action)
```

Now, it would be possible to see the action in real-time in the real world!