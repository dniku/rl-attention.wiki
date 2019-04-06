If you are going to read through a paper and make notes please add it to the list below with your name so we know what is being covered.


### Learn to Interpret Atari Agents

[arXiv](https://arxiv.org/abs/1812.11276) | [Github](https://github.com/yz93/Learn-to-Interpret-Atari-Agents)

Weird thing: they compute multiple attention masks (`N=2` in their experiments), but then sum them and only then apply them to the input tensor.


## Papers on saliency detection in RL

### Visualizing and Discovering Behavioural Weaknesses in Deep Reinforcement Learning (Nov 2018) https://openreview.net/pdf?id=BJf9k305Fm (withdrawn from ICLR'19)
**Idea:**
1. Feed the input image through a VAE before giving it to the policy network.
   Force the VAE to focus on reproducing the salient portion the input image,
   where "salient" is defined as "using the network's guided backprop saliency map".
2. Then use the VAE to generate synthetic states with specific characteristics
   relevant to debugging (e.g. certain actions, abnormally high rewards, etc.)

**Main reasons for rejection:**
1. Not enough experiments shown (reviewers worry that results were cherrypicked)
2. No trust in the guided backprop method to choose salient places.
3. Skepticism whether VAEs can dream up states that are both novel and useful

**Potential questions:**
- (Meta) Since the paper was withdrawn for now, would it be okay for us to work
  on this, or is that a jerk move?
- Can we use the attention mechanism instead of the guided backprop mechanism and see
  if we get better results?


## Papers on saliency detection generally

### Sanity Checks for Saliency Maps (Oct 2018)

[arXiv](https://arxiv.org/pdf/1810.03292.pdf)

**Idea:**
1. Train an image classification model and use a backprop method to obtain a saliency map.
2. Replace the weights of n layers closest to the output with noise, effectively breaking the model.
3. Run the backprop saliency method again and see what happens.

**Results:**
- Shockingly, not much happens at all. It turns out that backprop-based saliency seems
to depend much more on the input image than on the model, and is therefore useless.


### Evaluating Feature Importance Estimates (Jun 2018)

[arXiv](https://arxiv.org/pdf/1806.10758.pdf)

**Idea:**
1. Train an image classification model and use some method X to obtain a saliency map.
2. Delete some of the salient pixels from the input images (sort of like dropout) and train the model again (from scratch).
3. If the model can still learn well, then evidently method X is useless.

**Results:**
- Backprop and other simple gradient-based methods are no better than random.
- Ensemble-based methods are pretty good; particularly SmoothGrad-Squared and VarGrad.


### Noise-adding Methods of Saliency Map as Series of Higher Order Partial Derivative

[arXiv](https://arxiv.org/pdf/1806.03000.pdf)

**Idea:**
1. Everyone talks about noise-adding methods as if they "smooth out the gradients"
   or some such handwavy claim.
2. That is actually nonsense, and we should properly derive the math.

**Results:**
- By perturbing each pixel, the noise really just allows higher-order
  derivatives to participate in the saliency map. In fact, in VarGrad, it's
  *only* those higher-order derivatives that make up the saliency map, which
  (surprisingly) suggests that "how does the network output change with this
  pixel" is mostly irrelevant to saliency, but "how does the network output's
  *change* change with this pixel" is more important.


## Papers on attention in general

### Attention is not Explanation (Feb 2019)

[arXiv](https://arxiv.org/pdf/1902.10186.pdf)

**Idea:**
1. In NLP, everyone treats attention masking as a perfect explanation for what the network is doing. Is that correct?
2. Let's run a model on a sentence and then mess with the attention layer. What happens to the output?

**Results:**
- When comparing the attention weights to other saliency methods, the correlation is quite weak (<=0.5), both for gradient-based methods (which we know to be bad, so may be irrelevant), and also for perturbation/leave-one-out methods (cause for concern!).
- It's really easy to find attention masks that look totally different (i.e. that attend to arguably irrelevant words) and still give the same output with the same strong confidence.

**Thoughts:**
- As far as I understand, the adversarial attention weights were computed for every individual sentence. This proves that nets are vulnerable to adversarial attacks on their attention layers (perhaps that isn't surprising, especially since the decision space of sentiment analysis models is so small), but it doesn't invalidate attention as a concept. Unless I misunderstand the work, the title seems a bit sensationalist.
- It's unclear how these findings translate to image-based models, but I'm sure those can be fooled, too.
- Nevertheless the paper is a good reminder that attention masking is quite a blunt instrument, good for excluding irrelevant input but not very useful for explaining how relationships between parts of the input affected the decision. They point to some other NLP papers that build structural relationships into their attention mechanism (I'm still working through those)


## Papers from AISC 2

### Capture the Flag: the emergence of complex cooperative agents

[Deepmind](https://deepmind.com/blog/capture-the-flag/)

### Feature Visualization
[Distill](https://distill.pub/2017/feature-visualization/)

### Graying the black box: Understanding DQNs

[arXiv](https://arxiv.org/pdf/1602.02658.pdf)
**Idea**

Let's put model over RL model such that it provides us a meaningful representation of an agent's logic.

**Main trick**

Build Markov Decision Process (MPD) with n states, clusterize this states into C classes and extract "skills". Using this knowledge visualize agent's behavior.

**Resume**

There are a lot of gray zones in the paper. No source code. Some ideas seem like ad-hocs.


### How to Use t-SNE Effectively

[Distill](https://distill.pub/2016/misread-tsne/)

### The Building Blocks of Interpretability

[Distill](https://distill.pub/2018/building-blocks/)

### Visual Interpretability for Deep Learning: a Survey

[arXiv](https://arxiv.org/pdf/1802.00614.pdf)

### Visualizing and Understanding Atari Agents

[arXiv](https://arxiv.org/pdf/1711.00138.pdf)

**Idea:**

We want to understand what features are taken by an agent for decision making. This knowledge may help us to design reward function, debug an agent, etc. Unfortunately, most of modern RL visualization methods such as t-SNE embeddings, Jacobian Salience map, reward curves are difficult for non-experts to interpret, due to the need to understand expert-level concepts. This paper proposes a special technique to visualize a silence map for policy and ![](https://i.ibb.co/488FpNc/V-p.gif).

**Main trick**

Let's define perturbation as:

![](https://i.ibb.co/PTSxMsk/pertrub.gif)

Where ![](https://i.ibb.co/WnYf5NQ/I-t.gif) -- image at time ![](https://i.ibb.co/RgkJgnz/t.gif), ![](https://i.ibb.co/ZYM41Ym/Phi.gif) denote the perturbation ![](https://i.ibb.co/WnYf5NQ/I-t.gif) centered at pixel coordinetes ![](https://i.ibb.co/h1VGY6p/ij.gif), ![](https://i.ibb.co/PGXGnnR/circle.gif) -- Hadamard product ![](https://i.ibb.co/d4LsFQX/A.gif) -- Gaussian mixture, interpolation coefficient ![](https://i.ibb.co/TM0vPdp/M.gif).

Perturbation makes policy less certain about the object location, blurs it.

The saliency metric for policy as the follows:

![](https://i.ibb.co/KytQc38/S-p.gif)

where

![](https://i.ibb.co/b2MGYGC/I.gif)

The saliency map for ![](https://i.ibb.co/488FpNc/V-p.gif):

![](https://i.ibb.co/8P3pYQY/S-v-p.gif)

**Resume**

Overall, good article with source code. Make a lot of sense for me. Their way of visualizing really makes life easier.

### Visualizing Dynamics: from t-SNE to SEMI-MDPs

[arXiv](https://arxiv.org/pdf/1606.07112v1.pdf)


## Papers on interpretability in general

1. Simonyan, K., Vedaldi, A. & Zisserman, A. Deep Inside Convolutional Networks: Visualising Image Classification Models and Saliency Maps. https://arxiv.org/abs/1312.6034 `[cs]` (2013).
2. Zeiler, M. D. & Fergus, R. Visualizing and Understanding Convolutional Networks. https://arxiv.org/abs/1311.2901 `[cs]` (2013).
3. Springenberg, J. T., Dosovitskiy, A., Brox, T. & Riedmiller, M. Striving for Simplicity: The All Convolutional Net. https://arxiv.org/abs/1412.6806 `[cs]` (2014).
4. Sorokin, I., Seleznev, A., Pavlov, M., Fedorov, A. & Ignateva, A. Deep Attention Recurrent Q-Network. https://arxiv.org/abs/1512.01693 `[cs]` (2015).
5. Bojarski, M. et al. VisualBackProp: efficient visualization of CNNs. https://arxiv.org/abs/1611.05418 `[cs]` (2016).
6. Lipton, Z. C. The Mythos of Model Interpretability. https://arxiv.org/abs/1606.03490 `[cs, stat]` (2016).
7. Mousavi, S., Schukat, M., Howley, E., Borji, A. & Mozayani, N. Learning to predict where to look in interactive environments using deep recurrent q-learning. https://arxiv.org/abs/1612.05753 `[cs]` (2016).
8. Noh, H., Araujo, A., Sim, J., Weyand, T. & Han, B. Large-Scale Image Retrieval with Attentive Deep Local Features. https://arxiv.org/abs/1612.06321 `[cs]` (2016).
9. Ribeiro, M. T., Singh, S. & Guestrin, C. ‘Why Should I Trust You?’: Explaining the Predictions of Any Classifier. https://arxiv.org/abs/1602.04938 `[cs, stat]` (2016).
10. Selvaraju, R. R. et al. Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization. https://arxiv.org/abs/1610.02391 `[cs]` (2016).
11. Zahavy, T., Zrihem, N. B. & Mannor, S. Graying the black box: Understanding DQNs. https://arxiv.org/abs/1602.02658 `[cs]` (2016).
12. Bau, D., Zhou, B., Khosla, A., Oliva, A. & Torralba, A. Network Dissection: Quantifying Interpretability of Deep Visual Representations. https://arxiv.org/abs/1704.05796 `[cs]` (2017).
13. Dabkowski, P. & Gal, Y. Real Time Image Saliency for Black Box Classifiers. https://arxiv.org/abs/1705.07857 `[stat]` (2017).
14. Doshi-Velez, F. & Kim, B. Towards A Rigorous Science of Interpretable Machine Learning. https://arxiv.org/abs/1702.08608 `[cs, stat]` (2017).
15. Fong, R. & Vedaldi, A. Interpretable Explanations of Black Boxes by Meaningful Perturbation. 2017 IEEE International Conference on Computer Vision (ICCV) 3449–3457 (2017). doi:10/gcsk62
16. Greydanus, S., Koul, A., Dodge, J. & Fern, A. Visualizing and Understanding Atari Agents. https://arxiv.org/abs/1711.00138 `[cs]` (2017).
17. Kindermans, P.-J. et al. The (Un)reliability of saliency methods. https://arxiv.org/abs/1711.00867 `[cs, stat]` (2017).
18. Koh, P. W. & Liang, P. Understanding Black-box Predictions via Influence Functions. https://arxiv.org/abs/1703.04730 `[cs, stat]` (2017).
19. Oord, A. van den, Vinyals, O. & Kavukcuoglu, K. Neural Discrete Representation Learning. https://arxiv.org/abs/1711.00937 `[cs]` (2017).
20. Shrikumar, A., Greenside, P. & Kundaje, A. Learning Important Features Through Propagating Activation Differences. https://arxiv.org/abs/1704.02685 `[cs]` (2017).
21. Sundararajan, M., Taly, A. & Yan, Q. Axiomatic Attribution for Deep Networks. https://arxiv.org/abs/1703.01365 `[cs]` (2017).
22. Zhu, F., Li, H., Ouyang, W., Yu, N. & Wang, X. Learning Spatial Regularization with Image-level Supervisions for Multi-label Image Classification. https://arxiv.org/abs/1702.05891 `[cs]` (2017).
23. Adadi, A. & Berrada, M. Peeking Inside the Black-Box: A Survey on Explainable Artificial Intelligence (XAI). IEEE Access 6, 52138–52160 (2018).
24. Adebayo, J. et al. Sanity Checks for Saliency Maps. https://arxiv.org/abs/1810.03292 `[cs, stat]` (2018).
25. Ancona, M., Ceolini, E., Öztireli, C. & Gross, M. Towards better understanding of gradient-based attribution methods for Deep Neural Networks. https://openreview.net/forum?id=Sy21R9JAW (2018).
26. Guidotti, R. et al. A Survey of Methods for Explaining Black Box Models. ACM Comput. Surv. 51, 93:1–93:42 http://doi.acm.org/10.1145/3236009 (2018).
27. Hooker, S., Erhan, D., Kindermans, P.-J. & Kim, B. Evaluating Feature Importance Estimates. https://arxiv.org/abs/1806.10758 `[cs, stat]` (2018).
28. Morcos, A. S., Barrett, D. G. T., Rabinowitz, N. C. & Botvinick, M. On the importance of single directions for generalization. https://arxiv.org/abs/1803.06959 `[cs, stat]` (2018).
29. Rodríguez, P., Cucurull, G., Gonzàlez, J., Gonfaus, J. M. & Roca, X. A Painless Attention Mechanism for Convolutional Neural Networks. https://openreview.net/forum?id=rJe7FW-Cb (2018).
30. Rupprecht, C., Ibrahim, C. & Pal, C. Visualizing and Discovering Behavioural Weaknesses in Deep Reinforcement Learning. https://openreview.net/forum?id=BJf9k305Fm (2018).
31. Yang, Z., Bai, S., Zhang, L. & Torr, P. H. S. Learn to Interpret Atari Agents. https://arxiv.org/abs/1812.11276 `[cs, stat]` (2018).
32. Zanca, D. & Gori, M. Visual Attention driven by Convolutional Features. https://arxiv.org/abs/1807.10576 `[cs]` (2018).
33. Zong, B. et al. Deep Autoencoding Gaussian Mixture Model for Unsupervised Anomaly Detection. https://openreview.net/forum?id=BJJLHbb0- (2018).
34. Jain, S. & Wallace, B. C. Attention is not Explanation. https://arxiv.org/abs/1902.10186 `[cs]` (2019).
35. Mrabah, N., Khan, N. M. & Ksantini, R. Deep Clustering with a Dynamic Autoencoder. https://arxiv.org/abs/1901.07752 `[cs, stat]` (2019).
