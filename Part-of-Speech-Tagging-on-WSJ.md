### Early Stopping

Inspired by [here](http://deeplearning.net/tutorial/gettingstarted.html#early-stopping), we can re-implement early stopping  in the following way:

1. set a initial patience for how many epoch we are intend to train, and a maximum limit for epoch that will stop the training no matter what.

2. each time we have new score, we compare it with the old one. If the score improvements passed some threshold (e.g. it is 1.0015 times better), we double the patience.

3. if the score failed to improve and we reach our patience, we stop the training process before it reaches its maximum limit.

### Results on different training methods


