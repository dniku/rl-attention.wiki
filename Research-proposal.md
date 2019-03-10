**Research question:** can built-in attention help debug RL agents that rely on visual input?

**Description:** There are multiple approaches to determining which areas of an input image are most responsible in a neural network’s decision ([1]: backprop into input, [2]: guided backprop, [3]: blurring parts of input). All of these approaches are not end-to-end, i.e. the network is not trained with interpretability in mind. There is also some prior work on implementing visual attention in RL ([4]: DQN+LSTM+attention, mixed results; [5]: Tensorboard plugin implementing [3] developed during AISC2).

The primary goal of this project is to construct an agent architecture that would be a) competitive with SotA, b) have built-in attention, and provide its visualization. There are several open questions here:

* What kinds of attention provide the most interpretable visualizations?
* What kinds of attention introduce minimal score penalty?
* What kinds of attention introduce minimal performance penalty (in terms of FPS, both during training and inference)?
* Is there a way to get the best of three worlds?

A subsequent question can be the following: does introducing various kinds of regularization on attention map help with interpretability, score, or performance? One idea for regularization is enforcing clustering after applying attention to test whether this forces the agent to attend to meaningful objects or clusters or meaningful objects. A baseline for this could be an extra loss term to minimize KL-divergence between the distribution of attended vectors and a mixture of Gaussians with fixed means and covariances.

**Links:**
* [1] https://arxiv.org/abs/1312.6034
* [2] http://arxiv.org/abs/1412.6806
* [3] http://arxiv.org/abs/1711.00138
* [4] http://arxiv.org/abs/1512.01693
* [5] https://github.com/andrewschreiber/agent