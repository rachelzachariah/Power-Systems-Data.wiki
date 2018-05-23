[Back](https://github.com/rachelzachariah/Power-Systems-Data/wiki/Examples-of-Phenomena)

[Number of Components](https://github.com/rachelzachariah/Power-Systems-Data/wiki/Number-of-Components-Hyper-Plane-Hugging-K4-minus-b02)

[Distribution of Distance of Points on Unit Hypersphere With 8 Real Solutions to One of 4 Hyperplanes](https://github.com/rachelzachariah/Power-Systems-Data/wiki/K4-minus-b02-Hyperplane-Hugging:-Distribution-of-distance-of-points-on-unit-hypersphere-with-8-real-solutions)

[24 Points Which Don't Lie on one of 4 Hyperplanes](https://github.com/rachelzachariah/Power-Systems-Data/wiki/K4-%7Bb02%7D-Hyperplane-Hugging:-24-Points-Which-Don't-Lie-on-Hyper-Plane)

In the case of K4-{b02}, the maximum number of real solutions tend to cluster around two hyperplanes: H1: b01=b03 and H2: b12=b23.

Picking points P at random (uniformly on the unit hypersphere) and looking at the distribution of minimum of the distances from P to H1 and from P to H2. They're always very small. The largest found is a distance of 0.0762, but they tend to be much closer. The mean distance is about 0.0043.

If we look at the distribution of distances d, we get the following:

d < 0.001                          21.9%

0.001 < d < 0.002             16.2%

0.002 < d < 0.003             12.0%

0.003 < d < 0.004               9.8%

0.004 < d < 0.005               7.6%

0.005 < d < 0.006               6.3%

0.006 < d < 0.007               5.7%

0.007 < d < 0.008               4.2%

0.008 < d < 0.009               3.0%

0.009 < d < 0.010               3.2%

0.010 < d < 0.011               2.1%

0.011 < d < 0.012               2.2%

0.012 < d < 0.013               1.6%

0.013 < d < 0.014               1.0%

0.014 < d < 0.015               0.6%

0.015 < d < 0.016               0.6%

0.016 < d < 0.017               0.8%

0.017 < d < 0.018               0.5%

0.018 < d < 0.019               0.2%

0.019 < d < 0.02                 0.1%

and so on...


As regards the points with positive susceptances for which there are 8 real roots, they do appear to cluster around the two hyperplanes (can we give a heuristic reason why?!). I've now obtained slightly over 15000 such points. The largest distance found is 0.147, but the mean is much smaller 0.0043. The distribution of distances is

d < 0.001                      22%

0.001 < d < 0.002         15.6%

0.002 < d < 0.003         12.3%

0.003 < d < 0.004           9.4%

0.004 < d < 0.005           7.7%

0.005 < d < 0.006           6.4%

0.006 < d < 0.007           5.2%

0.007 < d < 0.008           4.3%

0.008 < d < 0.009           3.4%

0.009 < d < 0.010           3.0%

0.010 < d < 0.011           2.3%

0.011 < d < 0.012           2.0%

0.012 < d < 0.013           1.6%

0.013 < d < 0.014           1.2%

0.014 < d < 0.015           1.0%

0.015 < d < 0.016           0.8%

0.016 < d < 0.017           0.6%

0.017 < d < 0.018           0.4%

0.018 < d < 0.019           0.3%

0.019 < d < 0.020           0.1%

A point far from both hyperplanes is (b01,b12,b23,b03,b13) = (248750222, 341067617, 238, 424186353, 497798846) (and then normalize it to be on the unit hypersphere). This is 0.1594 from H1 and 0.3098 from H2.


Hi. As I said yesterday, if I try to creep from one point to another (both in the first "quadrant" with associated octics having 8 real roots) and one point is near b01=b03 and the other near b12=b23, then we seem to end up always at a point close to b01=b03=b12=b23. 
For instance, if we try to go from [2,7,5,2,4] to [6,1,1,5,6], then I end up (so far) at [4161,4168.1,4184.2,4160.3,5486.4] (I make small decimal offsets so that I never run into a case where the octic vanishes). The normalized point is still about 0.497 from the normalized [6,1,1,5,6] but we've hit a local minimum there. 
So apparently there are lots of points with 8 real roots close to [1,1,1,1,x]. (What are these points? Which x are possible?) It's hard to find them by search however.


