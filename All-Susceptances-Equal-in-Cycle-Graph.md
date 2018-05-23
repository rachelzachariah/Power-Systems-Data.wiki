[Back](https://github.com/rachelzachariah/Power-Systems-Data/wiki/Worked-Cases)

If we set x_j=cos(\theta_j) and y_j=sin(\theta_j), then the equations for the n-bus ring system become 
sin(\theta_j - \theta_{j-1}) = sin(\theta_{j+1} - \theta_j) 
for j=1,2,...,n (where the indices wrap around mod n).
Let u_j = (\theta_j - \theta_{j-1})/\pi (j=1,2,...,n).
Then we consider the u_j as defined mod 2 and we have two facts:
\sum u_j = 0 (mod 2)
u_i = u_j or 1 - u_j  (for every i,j)

Example: n=3. There are two possibilities:
Case 1: all u_j equal, say to u. Then u+u+u = 0 (mod 2) implies u=0, 2/3, or 4/3. So we get 3 solutions (u_1,u_2,u_3) = (0,0,0) or (2/3,2/3,2/3) or (4/3,4/3,4/3).
Case 2: exactly one u_j different, say they're u,u,1-u. Then u+u+(1-u) = 0 (mod 2) implies u=1 (and 1-u=0), so we get 3 solutions (u_1,u_2,u_3) = (1,1,0) or (1,0,1) or (0,1,1).
You can check that these 6 solutions (translating back from u_j to \theta_j, setting \theta_1=0) are the ones we know already.

Example: n=4. Consider the possibilities:
Case 1: all u_j equal, say to u. Then u+u+u+u=0 (mod 2) yields 4 solutions (u_1,u_2,u_3,u_4)=(0,0,0,0) or (1/2,1/2,1/2,1/2) or (1,1,1,1) or (3/2,3/2,3/2,3/2). 
Case 2: exactly one u_j different, say they're u,u,u,1-u. Then u+u+u+(1-u)=0 (mod 2) implies 2u=1 (mod 2), but then 1-u=u so u and 1-u aren't actually different.
Case 3: two of the u_j different, say they're u,u,1-u,1-u. Then u+u+(1-u)+(1-u) = 0 (mod 2) implies 2=2. 
This means we get a whole infinite family of solutions for this degenerate case! It also explains why Mathematica gives crazy answers (PHCPack not so much) when you type in:

NSolve[{(x3*y2-x2*y3)+y2==0,(x2*y3-x3*y2)+(x4*y3-x3*y4)==0,(x3*y4-x4*y3)+y4==0,x2^2+y2^2-1==0,x3^2+y3^2-1==0,x4^2+y4^2-1==0},{x2,x3,x4,y2,y3,y4}]

You can try for yourself e.g. that x_2=c, y_2=s, x_3=-1, y_3=0, x_4=-c, y_4 = -s (for any c^2+s^2=1) leads to infinitely many solutions of the above equations. This will likewise be a problem for any even n. For odd n, the above method should yield that we get the maximum number of solutions. I'll check this for n=5 now, but the tools above should prove the general case.

Actually, my argument for infinitely many real solutions only works for n divisible by 4. 
Suppose n=6. Then the case of 3 different gives equation u+u+u+1-u+1-u+1-u=0 (mod 2), so 3=0 (mod 2), which never (rather than always) happens!
From the all equal case, we get 6 solutions.
From the 1 different case, we get 24 solutions.
From the 2 different case, we get 30 solutions.
So overall we do get 60 (real) solutions, as we'd like.
For general even n, if n is not divisible by 4, we get the same sum as in my last email and it works out to the known maximum.
For n divisible by 4, we get the infinitely many real solutions.

Say n=2k+1. The case of i different u_j yields equation (n-2i)u = 0, so we get (n-2i) times (n choose i) such solutions.
The sum from i=0 to k of (n choose i) times (n-2i) yields n!/(k!)^2, so we attain the maximum number of real solutions.