* **Perceptron vs. AdaGrad.**

 1. Unaveraged
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/PvsA(UA).png)

For the unaveraged case, adagrad outperforms perceptron and the accuracy of adagrad is generally increasing while there is a lot of fluctuating in perceptron.
  
 2. Averaged
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/PvsA(A).png)

For the averaged case, perceptron outperforms adagrad and the accuracy of adagrad is decreasing overtime. Apparently averaged weight vector does not work for adagrad. A possible reason is that adagrad uses hinge loss which will not overfit with later example learned. Thus averaging the weight does not help in adagrad.


* **Averaging vs. non-averaging.**
 1. Perceptron
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/AvsUA(PP).png)

We can see a huge improvement when we used averaged weight in perceptron. It is because that perceptron is easily overfitted with the later instance in the training set. Thus, averaging the weight can combat this kind of overfitting. 



 2. Adagrad
![](https://github.com/csong27/cs571/blob/master/src/test/resources/edu/emory/mathcs/nlp/img/AvsUA(A).png)
As explained above. Averaging the weight does not help the adagrad with hinge loss.