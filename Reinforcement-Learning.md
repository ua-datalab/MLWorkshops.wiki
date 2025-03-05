
<img src="https://github.com/ua-datalab/MLWorkshops/blob/main/images/ML_RL.png" width=640>

(Image credit: [David Silver](https://www.davidsilver.uk/wp-content/uploads/2020/03/intro_RL.pdf))

***

- [Reinforcement learning (RL)](https://en.wikipedia.org/wiki/Reinforcement_learning) is a branch of machine learning that focuses on finding the best possible behavior or path in a given situation to maximize rewards.
- Unlike [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning), reinforcement learning does not have a training dataset with correct answers. Instead, the reinforcement agent learns from its own experience and trial and error.
- It uses algorithms to learn from outcomes and make decisions based on feedback, making it suitable for automated systems that need to make numerous small decisions without human guidance.


What makes reinforcement learning different from other machine learning paradigms?
* There is no supervisor, only a reward signal
* Feedback is delayed, not instantaneous
* Time matters (sequential, non-independent identical distributions data)
* Agent’s actions affect the subsequent data it receives

**Rewards**:
* A reward $R_t$ is a scalar feedback signal.
* Indicates how well the agent is doing at step $t$.
* The agent’s job is to maximize cumulative reward

Reinforcement learning is based on the reward hypothesis:


_Reward Hypothesis_
```
All goals can be described by the maximization of the expected cumulative reward.
```

***

### Example

<img src="https://www.mathworks.com/discovery/reinforcement-learning/_jcr_content/mainParsys3/discoverysubsection_603098216/mainParsys3/image.adapt.full.medium.png/1724847000082.png" width=640>

In an example of training a dog to fetch a stick, the dog is the [agent](https://en.wikipedia.org/wiki/Agent-based_model) and its movements are the actions, while the environment includes the ground, person, and stick. The dog perceives the reward (a treat) in response to its action. [Reinforcement Learning (RL)](https://en.wikipedia.org/wiki/Reinforcement_learning) is a goal-directed learning and decision-making process through environmental interaction. The agent senses the environment's state and performs actions that lead to a change in the state and ideally generate a reward.

In RL, we assume the environment's state follows the [Markov property](https://en.wikipedia.org/wiki/Markov_decision_process), meaning each state depends solely on the previous state, action taken, and corresponding reward.

In contrast to [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning), the agent isn't given training examples and doesn't know the correct action. Unlike [unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning), its goal isn't to find structure in the input but to maximize long-term rewards and minimize punishments.


### RL key concepts

Let's break down the key concepts:

* _State_: The current situation the agent is in.
* _Action_: What the agent does in response to the state.
* _Reward_: A signal (positive or negative) the agent receives for taking an action in a state.
* _Policy_: A set of rules that determines how the agent selects actions based on the state it's in.
* _Return_: The total amount of reward expected in the future, starting from a particular state.
* _Value function_: An estimate of how good it is for the agent to be in a specific state, considering future rewards.
* _Environment_: Everything the agent interacts with; it provides the states, and the rewards for the agent's actions.

***

## Deep Reinforcement Learning (DRL)

[Deep reinforcement learning (DRL)](https://en.wikipedia.org/wiki/Deep_reinforcement_learning) is a subfield of [machine learning](https://en.wikipedia.org/wiki/Machine_learning) that merges reinforcement learning (RL) and [deep learning](https://en.wikipedia.org/wiki/Deep_learning). RL involves computational agents learning to make decisions through trial and error. Deep RL integrates deep learning, enabling agents to make decisions from unstructured data without manually engineering the [state space](https://en.wikipedia.org/wiki/State_space). These algorithms can process large inputs (like every pixel in a video game) to optimize an objective (like maximizing the game score). Deep RL has diverse applications, including [robotics](https://en.wikipedia.org/wiki/Robotics), [video games](https://en.wikipedia.org/wiki/Video_game), [natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing), [computer vision](https://en.wikipedia.org/wiki/Computer_vision), education, transportation, finance, and [healthcare](https://en.wikipedia.org/wiki/Health_care). 

***

[<img src="https://huggingface.co/datasets/huggingface-deep-rl-course/course-images/resolve/main/en/notebooks/unit-bonus1/huggy-cover.jpeg" width=480>
**Play with Huggy**](https://huggingface.co/spaces/ThomasSimonini/Huggy)

***

### Examples of DRL
* [AlphaGo Zero](https://deepmind.google/discover/blog/alphago-zero-starting-from-scratch/). AlphaGo Zero is a program developed by DeepMind that achieved superhuman ability to play the game Go, without relying on human game data for training.
* [Frigatebird, AI-controlled sailplanes](https://www.microsoft.com/en-us/research/project/project-frigatebird-ai-for-autonomous-soaring/). Microsoft's controller system, compatible with various autopilot hardware like [ArduPilot](https://en.wikipedia.org/wiki/ArduPilot) and [Raspberry Pi 3](https://en.wikipedia.org/wiki/Raspberry_Pi), enables sailplanes to autonomously utilize naturally occurring thermals for sustained flight, eliminating the need for a motor or human intervention.
* [Locomotion Behavior](https://youtu.be/hx_bgoTF7bs?si=FRGXHUrehj5DaKhx). DeepMind researchers gave agents diverse environments with varying difficulty levels. This process led the agents to learn [advanced locomotion skills](https://arxiv.org/pdf/1707.02286.pdf) without any reward engineering.
* [Data center cooling using model-predictive control](https://proceedings.neurips.cc/paper/2018/file/059fdcd96baeb75112f09fa1dcc740cc-Paper.pdf). Data centers, crucial to the digital revolution, handle data storage, transfer, and processing, accounting for ~1.5% of global energy use. If unchecked, this consumption will rise. However, in 2016, DeepMind and Google Research used reinforcement learning models to cut their data center's energy use by 40%.
* [Controlling nuclear fusion plasma](https://www.nature.com/articles/s41586-021-04301-9). A recent (2022) and interesting application of RL is in controlling nuclear fusion plasma with the help of reinforcement learning. 

***

📔 [**See Jupyter Notebook with Examples**](https://github.com/ua-datalab/MLWorkshops/blob/main/ReinforcementLearning/RL_Examples.ipynb)

***

## References

* [Introduction to Reinforcement Learning](https://www.davidsilver.uk/teaching/). David Silver.
* [Algorithms for Reinforcement Learning](https://www.ualberta.ca/~szepesva/papers/RLAlgsInMDPs.pdf). Csaba Szepesvári.

***

Created: 03/01/2024 (C. Lizárraga); 
Last update: 03/14/2023 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
