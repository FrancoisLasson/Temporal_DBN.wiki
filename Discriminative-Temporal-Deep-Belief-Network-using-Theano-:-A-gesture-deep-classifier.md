This code is a Theano Temporal Deep Belief Network implementation (TDBN) used for temporal pattern recognition.

This model is based on the Sukhbaatar paper :
Robust generation of dynamical patterns in human motion by a deep belief nets
[http://jmlr.csail.mit.edu/proceedings/papers/v20/sukhbaatar11/sukhbaatar11.pdf]

In his study, Sukhbaatar uses TDBN to generate human gestures. In our case, TDBNs used for gesture recognition.
To do that, we stacked a regressive layer on top of a TDBN, a new layer who is in charge of supervised criterion respect.

Our architecture is the following :
 
<img src="https://cloud.githubusercontent.com/assets/11289891/14319232/b5f4175e-fc10-11e5-93b2-558740b31c60.png" width="500">

**To launch the code :** 

This library requires Theano and Numpy

In a terminal, go to the main folder repository and launch the following command : 
> python code/tdbn.py

To change dataset, train or test model, see tdbn.py and more precisely, the main part.