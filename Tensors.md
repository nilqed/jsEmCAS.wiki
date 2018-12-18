<table cellspacing="0" cellpadding="5" border="1">

<tr>
<td>
Tensor Form
</td>
<td>
Eigenmath Code
</td>
<td>
Notes
</td>
</tr>

<tr>
<td> 
<img src="https://web.archive.org/web/20050324231743im_/http://eigenmath.sourceforge.net:80/mtw/1.gif">
</td>
<td>
<pre>
gdd = ((-1, 0, 0, 0),
       ( 0, 1, 0, 0),
       ( 0, 0, 1, 0),
       ( 0, 0, 0, 1))
</pre>
</td>
<td>
Flat space metric
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/2.gif">
</td>
<td>
<pre>
FUD = (( 0,  EX,  EY,  EZ),
       (EX,   0,  BZ, -BY),
       (EY, -BZ,   0,  BX),
       (EZ,  BY, -BX,   0))

EX = sin(z - t)
EY = 0
EZ = 0

BX = 0
BY = sin(z - t)
BZ = 0

FUD = eval(FUD)
</pre>
</td>
<td>
Electromagnetic field tensor.
U is for up, or contravariant index.
D is for down, or covariant index.
For this example, a plane wave moving in the z direction is used.
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/3.gif">
</td>
<td>
<pre>
FDD = contract(outer(gdd,FUD),2,3)

FDD = dot(gdd,FUD)
</pre>
</td>
<td>
Lower the first index. These two methods are equivalent. The first method
does an outer product and then sums over mu like the tensor form.
The second method (dot product) is faster because it does fewer multiplications
than an outer product.
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/4.gif">
</td>
<td>
<pre>
FDDD = d(FDD,(t,x,y,z))

FDDD = outer(d(FDD,t),(1,0,0,0)) +
       outer(d(FDD,x),(0,1,0,0)) +
       outer(d(FDD,y),(0,0,1,0)) +
       outer(d(FDD,z),(0,0,0,1))
</pre>
</td>
<td>
Gradient of F.
These two methods are equivalent.
Oops, just noticed that the second method doesn't work because zero vectors
are converted to scalar zero.
I'll fix it in version 103.
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/5.gif">
</td>
<td>
<pre>
tmp = FDDD +
 transpose(transpose(FDDD,2,3),1,2) +
 transpose(transpose(FDDD,1,2),2,3)

check(tmp)
</pre>
</td>
<td>
We're adding tensors so we transpose to align index labels.
Transpositions are ordered to produce
alpha beta gamma.
The check function signals an error if tmp is not zero.
</td>
</tr>

<tr>
<td>
<img src="https://web.archive.org/web/20050324183834im_/http://eigenmath.sourceforge.net:80/mtw/6.gif">
</td>
<td>
<pre>
gdd = ((-exp(2 Phi(r)), 0, 0, 0),
       (0, exp(2 Lambda(r)), 0, 0),
       (0, 0, r^2, 0),
       (0, 0, 0, r^2 sin(theta)^2))
</pre>
</td>
<td>
Spherical metric
</td>
</tr>

<tr>
<td> 
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/7.gif">
</td>
<td>
<pre>
guu = inv(gdd)
</pre>
</td>
<td>
Inverse of metric
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/14.gif">
</td>
<td>
<pre>
gddd = d(gdd,(t,r,theta,phi))
</pre>
</td>
<td>
Gradient of metric
</td>
</tr>

<tr>
<td>
<img src="https://web.archive.org/web/20050324235259im_/http://eigenmath.sourceforge.net:80/mtw/8.gif">
</td>
<td>
<pre>
GAMDDD = 1/2 (gddd +
 transpose(gddd,2,3) -
 transpose(transpose(gddd,2,3),1,2))
</pre>
</td>
<td>
Connection coefficients
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/9.gif">
</td>
<td>
<pre>
GAMUDD = dot(guu,GAMDDD)
</pre>
</td>
<td>
Raise first index
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/10.gif">
</td>
<td>
<pre>
tmp1 = d(GAMUDD,(t,r,theta,phi))

tmp2 = contract(outer(GAMUDD,GAMUDD),2,4)

RUDDD = transpose(tmp1,3,4) -
 tmp1 +
 transpose(tmp2,2,3) -
 transpose(transpose(tmp2,2,3),3,4)
</pre>
</td>
<td>
Riemann tensor.
Transpositions are ordered to produce alpha beta gamma delta.
</td>
</tr>

<tr>
<td>
<img src="/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/11.gif">
</td>
<td>
<pre>
RDD = contract(RUDDD,1,3)
</pre>
</td>
<td>
Ricci tensor
</td>
</tr>

<tr>
<td>
<img src="https://web.archive.org/web/20050325020047im_/http://eigenmath.sourceforge.net:80/mtw/12.gif">
</td>
<td>
<pre>
tmp = outer(guu,RDD)

R = contract(contract(tmp,1,3),1,2)
</pre>
</td>
<td>
Ricci scalar
</td>
</tr>

<tr>
<td>
<img src="https://web.archive.org/web/20050322045418im_/http://eigenmath.sourceforge.net:80/mtw/13.gif">
</td>
<td>
<pre>
GDD = RDD - 1/2 gdd R
</pre>
</td>
<td>
Einstein tensor
</td>
</tr>

</table>