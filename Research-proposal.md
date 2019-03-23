**Research question:** Can built-in attention help debug RL agents that rely on visual input?

### Background

Recent years have seen a growing interest in techniques to determine which areas
of an input image are most responsible for a neural network's output
("explainable AI", "interpretable AI", "decision attribution", etc.). Such tools
are of critical importance for developers trying to identify weaknesses in their
trained models. During AISC2, a [Tensorboard
plugin](https://github.com/andrewschreiber/agent) implementing [Greydanus et
al.](http://arxiv.org/abs/1711.00138) was developed.

The techniques proposed so far are based on a wide range of vastly different
ideas, and their performance is typically evaluated by comparison against simple
benchmarks (such as gradient-based saliency maps, [Simonyan et
al.](https://arxiv.org/abs/1312.6034)) on standard image classification tasks.
Widely used techniques include *guided backpropagation* ([Springenberg et
al.](http://arxiv.org/abs/1412.6806)), *perturbation* (partial occlusion or blurring)
([Greydanus et al.](http://arxiv.org/abs/1711.00138)), noise-adding *ensemble methods* ([Smilkov et al.](https://arxiv.org/pdf/1706.03825.pdf)),
*layer-wise relevance propagation* ([Bach et al.](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0130140)),
*contextual decomposition* ([Murdoch et al.](https://arxiv.org/abs/1801.05453)), and many variations on each of them.

One particular approach involves a set of additional network layers implementing a multiplicative attention mask. This has been studied in an RL context by [Yang et al.](https://arxiv.org/abs/1812.11276) (CNN,
Rainbow, good results) and [Sorokin et al.](http://arxiv.org/abs/1512.01693) (LSTM, DQN, mixed results).


### Goal

For this project, we intend to better characterize the performance of such
attention-based saliency maps on RL tasks.

One particular concern is that the masks obtained typically appear washed-out
and blurry. On one hand, this might be an indication that the RL network truly
requires a large, fuzzy area of pixels to make good decisions, instead of
focusing on particular entities within the image. On the other hand, if this is
false, then much more informative attention masks could be obtained by enforcing
a less blurry appearance, without reducing the network performance significantly.

We plan to examine this by imposing various kinds of regularizations on the attention mask, such as:

* **Entropy loss:** an added loss term representing the entropy of the attention mask.
  Lower-entropy distributions are more discrete ("lumpy"). It is not clear what is
  the best way to apply entropy loss to attention maps (applying it per-pixel will reward sharp pixel-sized peaks and likely produce noisy results). Possible ideas are applying entropy to downsampled or blurred images.

* **Mixed Gaussian clustering:** an added loss term representing how badly the attention mask deviates
  from a mixture of Gaussians, the peaks of which would correspond to clusters of attention that ideally coincide with meaningful objects in the input image.

Time permitting, we also hope to test different architectures for the attention
mechanism, document their impact on the performance, and compare the results to
at least some of the more well-known methods listed above.

### Metrics

* [Earth mover's distance](https://en.wikipedia.org/wiki/Earth_mover%27s_distance): quantify differences between approaches
* [Hooker et al.](https://arxiv.org/abs/1806.10758): test whether saliency maps encode details essential for classification (but it is unclear how to apply this to RL)

### Environment

[Atari OpenAI Gym](https://gym.openai.com/envs/#atari) (we would prefer to use one that is less black-box but are not aware of any)

### Implementation

[`stable-baselines`](https://github.com/hill-a/stable-baselines) (fork of OpenAI Baselines, based on Tensorflow)
