### How to Run

1. To run the parser, simply clone all the sources including train.txt and trainVector.txt.

2. If you wish to train your own word embedding vectors, make some changes in Word2VecRawTextExample.java under the package edu.emory.mathcs.nlp.test. Make sure the file is under your project path.

3. If you want to run neural network model, run DEPNeuralNetworkTrain.java instead of DEPTrain.java. The config file must also changes, in your command line, type:

        java DEPNeuralNetworkTrain.java -c src/main/resources/configuration/config_neural_dep.xml -t wsj/dep/trn -d wsj/dep/dev -te dep -de dep

### Some Issues

1. My DEPParser extends the old NLPComponent which has N,L,S extends NLPState<N,L>, so it might be compatible with the latest code on the main course webpage. The SpeedTest.java needs to make some changes, which are already been pushed to my forked webpage. Other changes in MultinomialWeightVector.java to avoid exceptions.

2. My pre-trained model is **exceeding the size limit of github upload**. So it is not on the webpage currently.

Here is the link to the pre-trained model with Stanford golden label:
[Stanford Model](https://drive.google.com/file/d/0B-Sax9UIUp6ickhLZVlaRGdodTg/view?usp=sharing)

Here is the link to the pre-trained model with Malt Parser golden label:
[Malt Model](https://drive.google.com/file/d/0B-Sax9UIUp6iM2ItLTF1RWJIU0U/view?usp=sharing)


###Codes for this Homework

1. All the codes under package **edu.emory.mathcs.nlp.test**. GenerateFiles.java is used to convert our data set into raw text. Word2VecRawTextExample.java is to train the word vectors based on the raw text. VectorReader.java is used by FeatureTemplate to read the vectors corresponding the word.

2. AdaGradRegression is implemented under package **edu.emory.mathcs.nlp.learn.optimization.sgd**, which is the main algorithm that used for training.

3. All the code under package **edu.emory.mathcs.nlp.bin** except for POSTrain.java. This package includes the neural network wrapper.

4. All the code under package **edu.emory.mathcs.nlp.component.dep**, which contains the parser, state and feature template.

5. I made some changes in NLPTrain.java. See the details in **myTrainOnline** function.
