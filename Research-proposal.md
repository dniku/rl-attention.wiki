**Research question:** Can built-in attention help debug RL agents that rely on visual input?

### Background

There are multiple approaches for determining which areas of an input image are most responsible for a neural network’s decision. Attention-based models for RL agents are investigated in [Yang et al.](https://arxiv.org/abs/1812.11276) (CNN, Rainbow, good results) and [Sorokin et al.](http://arxiv.org/abs/1512.01693) (LSTM, DQN, mixed results). There are also multiple papers on saliency maps for trained models: [Simonyan et al.](https://arxiv.org/abs/1312.6034) (backprop into input), [Springenberg et al.](http://arxiv.org/abs/1412.6806) (guided backprop), [Greydanus et al.](http://arxiv.org/abs/1711.00138) (blurring parts of input). During AISC2, a [Tensorboard plugin](https://github.com/andrewschreiber/agent) implementing [Greydanus et al.](http://arxiv.org/abs/1711.00138) was developed.

### Goal

Test whether adding various kinds of regularization to an attention map improves interpretability, score, or performance. The ideas we are going to test are:

* Making the attention map more discrete ("lumpy") by regularizing it using entropy loss. It is not clear what is the best way to apply entropy to attention maps (applying it per-pixel won't work because it will be too noisy). Possible ideas are applying entropy to downsampled or blurred images.
* Enforcing clustering after applying attention to test whether this forces the agent to attend to meaningful objects or clusters or meaningful objects. A baseline for this could be an extra loss term to maximize the log-likelihood of attended vectors with respect to a mixture of Gaussians with fixed means and covariances.

### Metrics

* [Earth mover's distance](https://en.wikipedia.org/wiki/Earth_mover%27s_distance): quantify differences between approaches
* [Hooker et al.](https://arxiv.org/abs/1806.10758): test whether saliency maps encode details essential for classification (but it is unclear how to apply this to RL)

### Environment

[Atari OpenAI Gym](https://gym.openai.com/envs/#atari) (we would prefer to use one that is less black-box but are not aware of any)

### Implementation

[`stable-baselines`](https://github.com/hill-a/stable-baselines) (fork of OpenAI Baselines, based on Tensorflow)
