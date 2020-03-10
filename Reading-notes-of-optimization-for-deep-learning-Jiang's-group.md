#  Reading notes of optimization for deep learning Jiang's group 
## Chapter 1-3 Notes
### Lipschitz const on Neural networks
Deep neural networks are known for being very sensitive to their input, and adversarial examples provide a good illustration of their lack of robustness  Indeed, a well-chosen small perturbation of the input image can mislead a neural network and significantly decrease its classification accuracy. One metric to assess the robustness of neural networks to small perturbations is the Lipschitz constant (see Definition 1), which upper bounds the relationship between input perturbation and output variation for a given distance.
Intuitively, a Lipschitz continuous function is limited in how fast it can change: there exists a real number such that, for every pair of points on the graph of this function, the absolute value of the slope of the line connecting them is not greater than this real number; the smallest such bound is called the Lipschitz constant of the function.
Recently, Lipschitz continuity was used in order to improve the state-of-the-art in several deep learning topics: (1) for robust learning, avoiding adversarial attacks was achieved in by constraining local Lipschitz constants in neural networks. (2) For generative models, using spectral normalization on each layer allowed to successfully train a GAN on the ILRSVRC2012 dataset. (3) In deep learning theory, novel generalization bounds critically rely on the Lipschitz constant of the neural network.
Even for 2-layer Multi-Layer-Perceptrons (MLP), NP-hard.
Multiple techniques are developed to upper bound the Lip const.
Ref:
  1. Lipschitz regularity of deep neural networks:
analysis and efficient estimation
## Normalization Trick 
Understanding Batch Normalization, eg.
![](2020-03-07-14-36-02.png)
###  The benefits of BN
- Higher learning rates.
- More robust to changes to hidden layers.
- Reduce the amount of the covariate shift in the hidden layer. $W$ value in each layer is more stable so the next layer has a rock to stand on. Input changes, it changes less. Also, it makes each layer to learn more independently.
- Regularization effect: each input batch is normalized on each mini-batch and has noise introduced. So by subtracting the mean the noise of that batch, it is adding noise in each layer's activations just like dropout. (slight). By using a larger mini-batch size, you reduce the regularization effect.([batch norm line](https://www.youtube.com/watch?v=nUUqwaxLnWs))
- reduce covariate shife
## Skip Connection
- Problem: as the network goes deeper and deeper, the performance of nn on the training set gets worse. 
- Skip connection helps the layer to learn identity matrix so it guarantees that it least does not get worse.  Sometimes you get lucky and get better results. (The skip layer's input and output are of same dimension.[skip connection link](https://www.youtube.com/watch?v=Qoz1KCfPtBk))
## Gradient Descent Method
For an intuitive understanding of variants of GD:
https://ruder.io/optimizing-gradient-descent/ gives a thorough summarize.
Convergence Proof: an open problem
Current progress: convergence results on some special networks under specified conditions.
Reference paper: on the convergence of a class of adam-type algorithms for non-convex optimization.
## Accelerated GD
Momentum methods take into account the history of first-order information (Nesterov, 2013; 1983;
Nemirovskii et al., 1983; Ghadimi & Lan, 2016; Polyak, 1964; Ghadimi et al., 2015; Ochs et al.,
2015; Yang et al., 2016; Johnson & Zhang, 2013; Reddi et al., 2016; Lei et al., 2017). A well-known method, called Nesterov’s accelerated gradient (NAG) originally designed for convex deterministic optimization (Nesterov, 2013; 1983; Nemirovskii et al., 1983), constructs the descent direction using the difference between the current iterate and the previous iterate. A recent work (Ghadimi& Lan, 2016) studied a generalization of NAG for non-convex stochastic programming. (which received a lot of attention from people in deep learning world) Similar in spirit to NAG, heavy-ball (HB) methods (Polyak, 1964; Ghadimi et al., 2015; Ochs et al., 2015; Yang et al., 2016) form the descent direction vector through a decaying sum of the previous gradient information. In addition to NAG and HB methods, stochastic variance reduced gradient (SVRG)methods integrate SGD with GD to acquire a hybrid descent direction of reduced variance (Johnson &Zhang, 2013; Reddi et al., 2016; Lei et al., 2017). Recently, a certain accelerated version of the # perturbed gradient descent (PAGD) algorithm is also proposed in (Jin et al., 2017), which shows the fastest convergence rate among all Hessian free algorithms.
