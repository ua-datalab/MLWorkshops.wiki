# Introduction

RNNs are a good architecture for working with sequential data in the form of x <sup>(1)</sup>, ...x <sup>(τ)</sup>. RNNs are better suited for sequences with many members, and varied lengths than the perceptron or feed-forward layers. This is because they are able to use the relationship between adjacent members of a sequence to make their predictions. Due to their ability to retain information about previous states and process large sequences, RNNs a good option for time-series analysis and  natural language processing.

RNNs process sequential data by defining a [recurrence relation ](https://en.wikipedia.org/wiki/Recurrence_relation)over timesteps which is typically the following formula:

$$ S_{k} = f(S_{k-1}\cdot W_{rec} + X_{k}\cdot W_{X}) $$

Where $S_{k}$ is the state at time k, $X_{k}$ an exogenous input at time , $W_{rec}$ and $W_{X}$  are parameters similar to wrights. The RNN can be viewed as a state model with a [feedback loop ](https://en.wikipedia.org/wiki/Feedback). The state evolves over time due to the recurrence relation, and the feedback is fed back into the state with a delay of one timestep. This delayed feedback loop gives the model memory because it can "remember" information between timesteps in the states.

The final output of the network at a certain timestep  is typically computed from one or more states.

This structure allows us to predict the next state $S_{k+1}$ from the current state $S_{k}$ and current input $X_{k}$

![](https://github.com/ua-datalab/MLWorkshops/blob/main/RNN/RNN.png)


Source for information and image: [How to implement an RNN (1/2) - Minimal example](https://peterroelants.github.io/posts/rnn-implementation-part01/)


# Use Cases
RNNs are great for tasks that require a many-to-many, or many-to-one mapping. Such as classifying different series of letters to classes, or machine translation.

# RNNs for NLP
 We will transition into this Python notebook for our demonstration: [pytorch_char_rnn_classification_tutorial.ipynb](https://github.com/ua-datalab/MLWorkshops/blob/main/RNN/pytorch_char_rnn_classification_tutorial.ipynb)
