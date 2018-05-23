[Back](https://github.com/rachelzachariah/Power-Systems-Data/wiki/Hyperplane-Hugging)

I took points (uniformly at random on the unit hypersphere) and for those with 8 real roots (of which there were 154074) I computed their distances to each of the 4 critical hyperplanes b01=b03, b01=-b03, b12=b23, b12=-b23, and recorded the smallest of those 4 distances - call it d. Here is the distribution for d. It still indicates some clustering around these planes but is not as dramatic as when we restricted to the "quadrant" with all positive coordinates (or equivalently to a "quadrant" with an even number of the first four coordinates positive) - there we had 22% within 0.001 of one of the hyperplanes - here it's only 6%. So the picture of what happens in the 16 "odd" "quadrants" is still unclear - any thoughts on that?
All the best,
Nigel

d < 0.001                6.0%
0.001 < d < 0.002   5.0%
0.002 < d < 0.003   4.4%
0.003 < d < 0.004   4.0%
0.004 < d < 0.005   3.8%
0.005 < d < 0.006   3.4%
0.006 < d < 0.007   3.2%
0.007 < d < 0.008   2.9%
0.008 < d < 0.009   2.8%
0.009 < d < 0.010   2.7%
0.010 < d < 0.011   2.5%
0.011 < d < 0.012   2.3%
and then it carries on 2.3%, 2.2%, 2.0%,1.9%,1.9%,1.8%,1.7%,1.7%,1.6%,1.5%,1.5%,1.4%,1.3%,1.3%,1.2%,1.2%,1.2%,1.1%,1.1%,1.0%,1.0%,1.0%,1.0%,1.0%,0.9%,0.9%,0.9%,0.9%,0.8%,0.8%,0.7%,0.7%,0.7%,0.7%, and so on.
It's very nicely monotone. Not sure what to make of that. Note that the neighborhoods of the hyperplanes given by k < d < k+0.001 grow quite fast in volume as k increases, so this is more evidence that the points are sticking close to the hyperplanes.