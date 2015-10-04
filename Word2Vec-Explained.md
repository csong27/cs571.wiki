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

In word2vec.java

	void skipGram(int[] words, int index, int window, Random rand, float[] neu1e)
	{
		int i, j, k, l1, word = words[index];
		
		for (i=-window,j=index+i; i<=window; i++,j++)
		{
			if (i == 0 || words.length <= j || j < 0) continue;
			l1 = words[j] * vector_size;
			Arrays.fill(neu1e, 0);
			optimizer.learnSkipGram(rand, word, W, V, neu1e, alpha_global, l1);
			
			// input -> hidden
			for (k=0; k<vector_size; k++) W[l1+k] += neu1e[k];
		}
	}

In the for loop, it will send the central word window times to the optimizer (Negative Sampling) and update the weight window times according to the error.

In NegativeSampling.java

	public void learnSkipGram(Random rand, int word, float[] syn0, float[] syn1, float[] neu1e, double alpha, int l1)
	{
		learnSkipGram(1, word, syn0, syn1, neu1e, alpha, l1);
		
		for (int sample : getNegativeSamples(rand, word))
			learnSkipGram(0, sample, syn0, syn1, neu1e, alpha, l1);
	}

it will again update the word with label one and and update the negative samples with label zero.

The difference is that in the Optimizer.java, the learnSkipGram function does the following:

		int l2 = word * vector_size, k;
		double score = 0, gradient;
		
		// input -> output
		for (k=0; k<vector_size; k++) score += syn0[k+l1] * syn1[k+l2];
		gradient = (label - sigmoid.get(score)) * alpha;
		
		if (gradient != 0)
		{
			// output -> hidden
			for (k=0; k<vector_size; k++) neu1e[k] += syn1[k+l2] * gradient;
			// input -> output
			for (k=0; k<vector_size; k++) syn1[k+l2] += syn0[k+l1] * gradient;
		}

Where l1 is the offset of the context word and l2 is the offset for the target word


                 score += syn0[k+l1] * syn1[k+l2]


In here the score is calculated as the the input weight w.r.t the context word multiplies the output weight w.r.t the target word. 


### Question


However I think in skip-gram, the target word should be the central word with label one and sampled word with label zero. Should the input offset l1 be the index of the central word and l2 be the index of the context word when the label is one? When we pass the word to the optimizer in Word2Vec.java, we passed the central word as the target word with label one (I think it should be words[j] instead of word?).

			optimizer.learnSkipGram(rand, word, W, V, neu1e, alpha_global, l1);


