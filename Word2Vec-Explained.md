### Negative sampling in bag-of-words 

In word2vec.java


		for (i=-window,j=index+i; i<=window; i++,j++)
		{
			if (i == 0 || words.length <= j || j < 0) continue;
			l = words[j] * vector_size;
			for (k=0; k<vector_size; k++) neu1[k] += W[k+l];
			wc++;
		}
		
		if (wc == 0) return;
		for (k=0; k<vector_size; k++) neu1[k] /= wc;
		optimizer.learnBagOfWords(rand, word, W, neu1, neu1e, alpha_global);


The for loop will get the sum of the context word and send the average to the optimizer (Negative Sampling) to get the error and update the weight according to the error.

In NegativeSampling.java

	public void learnBagOfWords(Random rand, int word, float[] syn1, float[] neu1, float[] neu1e, double alpha)
	{
		learnBagOfWords(1, word, syn1, neu1, neu1e, alpha);
		
		for (int sample : getNegativeSamples(rand, word))
			learnBagOfWords(0, sample, syn1, neu1, neu1e, alpha);
	}

It will learning the central word with label 1 first and then learn the sampled word with label zero in the for loop and get update the error in neu1e

### Negative sampling in skip-grams