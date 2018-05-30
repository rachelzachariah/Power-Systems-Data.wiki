[Back](https://github.com/rachelzachariah/Power-Systems-Data/wiki/Examples-of-Phenomena)

Example where zero power injection gives fewer real solutions than with power injection.

Random search produces examples where the case of zero power injection has fewer real solutions (namely 4) than with power injections (namely 6 real solutions). For example, take b01=581010, b02=-752686, b12=-319588, p1=238841, p2=329233, in the sextic polynomials
b01^4\*b02^4\*t^4 + 4\*b01^4\*b02^2\*b12^2\*t^6 - 2\*b01^4\*b02^2\*b12^2\*t^4 + b01^4\*b12^4\*t^4 - 2\*b01^2\*b02^4\*b12^2\*t^4 - 2\*b01^2\*b02^2\*b12^4\*t^4 + b02^4\*b12^4\*t^4

(4 real solutions) and
b02^4\*p1^4 - 2\*b02^2\*b12^2\*p1^4 + b12^4\*p1^4 - 4\*b02^2\*b12^2\*p1^3\*p2 + 4\*b12^4\*p1^3\*p2 - 2\*b02^2\*b12^2\*p1^2\*p2^2 + 6\*b12^4\*p1^2\*p2^2 + 4\*b12^4\*p1\*p2^3 + b12^4\*p2^4 + (-4\*b0\
1\*b02^4\*p1^3 + 8\*b01\*b02^2\*b12^2\*p1^3 - 4\*b01\*b12^4\*p1^3 + 12\*b01\*b02^2\*b12^2\*p1^2\*p2 - 12\*b01\*b12^4\*p1^2\*p2 + 4\*b01\*b02^2\*b12^2\*p1\*p2^2 - 12\*b01\*b12^4\*p1\*p2^2 - 4\*b01\*b12^4\*p2^\
3)\*t + (6\*b01^2\*b02^4\*p1^2 - 12\*b01^2\*b02^2\*b12^2\*p1^2 - 2\*b02^4\*b12^2\*p1^2 + 6\*b01^2\*b12^4\*p1^2 - 2\*b02^2\*b12^4\*p1^2 + 4\*b02^2\*b12^2\*p1^4 - 12\*b01^2\*b02^2\*b12^2\*p1\*p2 + 12\*b01^\
2\*b12^4\*p1\*p2 - 4\*b02^2\*b12^4\*p1\*p2 + 8\*b02^2\*b12^2\*p1^3\*p2 - 2\*b01^2\*b02^2\*b12^2\*p2^2 + 6\*b01^2\*b12^4\*p2^2 - 2\*b02^2\*b12^4\*p2^2 + 4\*b02^2\*b12^2\*p1^2\*p2^2)\*t^2 + (-4\*b01^3\*b02^4\
\*p1 + 8\*b01^3\*b02^2\*b12^2\*p1 + 4\*b01\*b02^4\*b12^2\*p1 - 4\*b01^3\*b12^4\*p1 + 4\*b01\*b02^2\*b12^4\*p1 - 16\*b01\*b02^2\*b12^2\*p1^3 + 4\*b01^3\*b02^2\*b12^2\*p2 - 4\*b01^3\*b12^4\*p2 + 4\*b01\*b02^2\
\*b12^4\*p2 - 24\*b01\*b02^2\*b12^2\*p1^2\*p2 - 8\*b01\*b02^2\*b12^2\*p1\*p2^2)\*t^3 + (b01^4\*b02^4 - 2\*b01^4\*b02^2\*b12^2 - 2\*b01^2\*b02^4\*b12^2 + b01^4\*b12^4 - 2\*b01^2\*b02^2\*b12^4 + b02^4\*b1\
2^4 + 24\*b01^2\*b02^2\*b12^2\*p1^2 + 24\*b01^2\*b02^2\*b12^2\*p1\*p2 + 4\*b01^2\*b02^2\*b12^2\*p2^2)\*t^4 + (-16\*b01^3\*b02^2\*b12^2\*p1 - 8\*b01^3\*b02^2\*b12^2\*p2)\*t^5 + 4\*b01^4\*b02^2\*b12^2\*t^6

(6 real solutions).


Set b01=-10, b02=-8, b12=-4, p1=5, p2=4. 
This has just 4 real solutions with no power injections, 6 real solutions with the above power injections

As regards the 3-bus case with/without power, since I made my observation that I can generate points uniformly in the unit ball (and hence by scaling on the unit sphere) by picking points uniformly in [-1,1]^n and simply throwing away points further than 1 from the origin, I've been able to make extensive calculations with Magma. 

In particular, I took the sextic polynomial in b01,b02,b12,p1, and p2, and saw how often we get 0,2,4,6 real roots and also, setting p1=0,p2=0 (but leaving the b01,b02,b12 the same) whether we get 4 or 6 real roots in that case. The data (obviously without power injection given first):

* [4,0]  1609243  37.46%
* [4,2]      536430    12.49%
* [4,4]      821330    19.12%
* [4,6]      137      0.003%
* [6,0]      542700    12.63%
* [6,2]      555817    12.94%
* [6,4]      190595      4.44%
* [6,6]        39733      0.92%
