**Perceptron vs. AdaGrad.**

* Unaveraged
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/PvsA(UA).png)

For the unaveraged case, adagrad outperforms perceptron and the accuracy of adagrad is generally increasing while there is a lot of fluctuating in perceptron.

* Averaged
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/PvsA(A).png)

For the averaged case, perceptron outperforms adagrad and the accuracy of adagrad is decreasing overtime. Apparently averaged weight vector does not work for adagrad. A possible reason is that adagrad uses hinge loss which will not overfit with later example learned. Thus averaging the weight does not help in adagrad.


**Averaging vs. non-averaging.**

* Perceptron
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/AvsUA(PP).png)

We can see a huge improvement when we used averaged weight in perceptron. It is because that perceptron is easily overfitted with the later instance in the training set. Thus, averaging the weight can combat this kind of overfitting. 

* Adagrad
![](https://github.com/csong27/cs571/blob/master/src/test/resources/edu/emory/mathcs/nlp/img/AvsUA(A).png)
As explained above. Averaging the weight does not help the adagrad with hinge loss.

**L2 Regularization.**

* Perceptron
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/L2(P).png)

* Adagrad
![](https://raw.githubusercontent.com/csong27/cs571/master/src/test/resources/edu/emory/mathcs/nlp/img/L2(A).png)

Given my implementation of L2 regularization is correct, we could not see much improvement on the accuracy. One possible reason for that is the test data set is pretty similar to the training data set so that overfitting on the training data set will not hurt the accuracy much. If the test data set is very different from the training data set, L2 regularization should improve the accuracy by beating overfitting of weight on training data set. 

<font color="red">Could you point me to your source code doing L2-regularization?  Thanks.</font>