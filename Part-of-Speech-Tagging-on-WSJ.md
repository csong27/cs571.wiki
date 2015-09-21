### Early Stopping

Inspired by [here](http://deeplearning.net/tutorial/gettingstarted.html#early-stopping), we can re-implement early stopping  in the following way:

1. set a initial patience for how many epoch we are intend to train, and a maximum limit for epoch that will stop the training no matter what.

2. each time we have new score, we compare it with the old one. If the score improvements passed some threshold (e.g. it is 1.0015 times better), we double the patience.

3. if the score failed to improve and we reach our patience, we stop the training process before it reaches its maximum limit.

4. the accuracy in this case did not improve because of the high accuracy that the task can already achieve. However, this method can be applied to other task to combat over-fitting. 

### Results

**AdaGrad:**

batch ratio = 0.1, average = false, learning rate = 0.01, bias = 0.0

Final score: **97.21**

**AdaDelta:**

batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0 

Final score: 97.19

**Liblinear L2-SVC:**

loss = 1, cost = 0.1, tolerance = 0.0, bias = 0.0

Final score: 96.99

**Perceptron:**

average = true, learning rate = 0.01, bias = 0.0

Final score: 96.96

In my case, given the same hyper-parameter passed, AdaGrad actually achieved a better result than AdaDelta, while both of them are lot better than SVM or Perceptron. Two interesting graphs that might explain why annealing the learning rate can help:

![](http://cs231n.github.io/assets/nn3/opt2.gif)

![](http://cs231n.github.io/assets/nn3/opt1.gif)

All these graphs came from [here](http://cs231n.github.io/neural-networks-3/#ada), which shows how different learning rate methods find the optimal cost. Clearly, traditional stochastic  gradient descent can not compete with adaptive learning rate in terms of speed and accuracy (sometimes SGD does not even find the global optimal).  