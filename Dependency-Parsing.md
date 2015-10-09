### How to Run

1. To run the parser, simply clone all the sources including train.txt and trainVector.txt.

2. If you wish to train your own word embedding vectors, make some changes in Word2VecRawTextExample.java under the package edu.emory.mathcs.nlp.test. Make sure the file is under your project path.

3. If you want to run neural network model, run DEPNeuralNetworkTrain.java instead of DEPTrain.java. The config file must also changes, in your command line, type:

        java DEPNeuralNetworkTrain.java -c src/main/resources/configuration/config_neural_dep.xml -t wsj/dep/trn -d wsj/dep/dev -te dep -de dep