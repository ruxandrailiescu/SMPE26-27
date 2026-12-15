# Subject 4: Latency and capacity estimation for a network connection from asymmetric measurements

## Model and assumptions
This task assumes the performance of a network connection T(S) (measured in seconds) is an affine function of the size of the message S (measured in bytes), and is inverse proportional to S. 

The model is:
	T(S) = L + S*(1/C),
where 
- T(S) is the time required for sending a message (measured in seconds)
- S is the size of the message (measured in bytes)
- L is the latency (measured in seconds)
- C is the capacity (measured in bytes/second)

We are interested in finding an estimation of the mean time required for sending a message with a certain number of bytes.

To do that, we are going to estimate L and C from observation pairs (T,S).

## Datasets
There are two datasets:
- http://mescal.imag.fr/membres/arnaud.legrand/teaching/2014/RICM4_EP_ping/liglab2.log.gz
- http://mescal.imag.fr/membres/arnaud.legrand/teaching/2014/RICM4_EP_ping/stackoverflow.log.gz

Both contain the raw output of the `ping` command, with packets of varying sizes. The computational document will contain the preprocessing of the response strings (of the `ping` command).
    
