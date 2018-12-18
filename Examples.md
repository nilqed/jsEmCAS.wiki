## Some Examples

[Source/orig](https://web.archive.org/web/20050216141408/http://eigenmath.sourceforge.net:80/doc.html)

### Example 1. 
Factor a number.

Enter

	10^39-1

Result

	999999999999999999999999999999999999999

Click the factor button or enter the word factor.

Result

	3^3 37 53 79 265371653 900900900900990990990991

### Example 2. 
Show that eiπ = –1 using a Taylor series expansion.

Enter

	taylor(exp(x),x,20)

Result

	1 + x + 1/2 x^2 + 1/6 x^3 + 1/24 x^4 + 1/120 x^5 +

Enter

	subst(i pi,x,last)

Result

	1 + i pi + 1/2 (i pi)^2 + 1/6 (i pi)^3 + 1/24 (i pi)^4 + 1/120 (i pi)^5 +

Enter

	float

Result

	-1 - 5.28918e-10 i

That's pretty close, just a small error term around i.

### Example 3. 
Show that a plane wave is a solution to Maxwell's equations. The wave front from a distant source is essentially flat, or planar. In this example, the axis of propagation is the z-axis and the wave front is the xy-plane. The electric field E is parallel to the x-axis and the magnetic field B is parallel to the y-axis.

Enter

	E = (cos(t - z), 0, 0)
	B = (0, cos(t - z), 0)
	div(E)
	curl(E) + d(B,t)
	div(B)
	curl(B) - d(E,t)

Result

	0
	0
	0
	0

The result is four zeroes, one for each of Maxwell's equations.

### Example 4. 
Compute the zeta function using both the sum and product methods.

Enter

	zeta(s)=sum(k,1,100,1/k^s)
	float(zeta(3))
	zeta(s)=product(k,1,100,1/(1-(1/prime(k)^s)))
	float(zeta(3))

Result

	1.20201
	1.20206

Enter

	N = 6
	I = unit(N + 1)
	ket(n) = I[n + 1]
	c = r exp(i phi)
	psi = exp(-1/2 r^2) sum(n, 0, N, c^n / sqrt(n!) ket(n))
	P = dot(conj(psi), psi)
	P = condense(P)
	x = taylor(exp(r^2), r, 2 N)
	P = subst(exp(r^2), x, P)
	P = eval(P)
	P

Result

	1

Instead of entering this example line-by-line, try using the Eigenmath script feature. Click on the Edit Script button, paste the example then click the Run button. After the script runs, new commands can be entered from the command line. For example, try entering ket(0) to see what a ket looks like, or enter x to see the series expansion for exp(r^2). Click here for more details about the Example 5 script.

#### Trivia

Command history is supported. Press the up and down arrow keys to choose a previously entered command.

The expression exp(1) should be used for the natural number. Eigenmath does not predefine the symbol e. The symbol e is left undefined so it is available for other things, like electron charge.

Normally a symbol cannot be used concurrently as both a variable and a function. There is, however, a single exception. The letter d can be used as both a variable and a function. The input scanner substitutes the keyword derivative for d when d is used as a function.

Built-in function names can be used without arguments. When no argument is present, the last result is used as a default. For example, integral is equivalent to integral(last).

List of built-in functions

How expressions are evaluated

How to translate tensor notation into Eigenmath code

Sample Scripts



### Example 6. 
Generate the vector potential A=(cos(ct-z),0,0).

Just a single mode k to sum over.

	L = 2 pi
	k = (0,0,1) 2 pi / L
	omega = c sqrt(dot(k,k))
	V = L^3
	C = sqrt(hbar c^2 / 2 / V / omega)
	a1 = exp(-i omega t) / C / 2
	a2 = 0
	e1 = (1,0,0)
	e2 = (0,1,0)
	X = (x,y,z)
	A1 = C e1 (a1 exp(i dot(k,X)) + conj(a1) exp(-i dot(k,X)))
	A2 = C e2 (a2 exp(i dot(k,X)) + conj(a2) exp(-i dot(k,X)))
	A = A1 + A2
	check(A - (expcos(c t - z),0,0))
	--Check Maxwell's equations.
	E = -d(A,t) / c
	B = curl(A)
	check(div(E))
	check(curl(E) + d(B,t) / c)
	check(div(B))
	check(curl(B) - d(E,t) / c)
	"OK"

### Example 7. 
As in Example 6 but with different polarization vectors.

    L = 2 pi
    k = (0,0,1) 2 pi / L
    omega = c sqrt(dot(k,k))
    V = L^3
    C = sqrt(hbar c^2 / 2 / V / omega)
    a1 = exp(-i omega t) / C / 2 / sqrt(2)
    a2 = exp(-i omega t) / C / 2 / sqrt(2)
    e1 = (1,1,0) / sqrt(2)
    e2 = (1,-1,0) / sqrt(2)
    X = (x,y,z)
    A1 = C e1 (a1 exp(i dot(k,X)) + conj(a1) exp(-i dot(k,X)))
    A2 = C e2 (a2 exp(i dot(k,X)) + conj(a2) exp(-i dot(k,X)))
    A = A1 + A2
    check(A - (expcos(c t - z),0,0))
    --Check orthogonality of polarization vectors.
    check(dot(e1,e1) - 1)
    check(dot(e2,e2) - 1)
    check(dot(e1,e2))
    check(dot(e1,k))
    check(dot(e2,k))
    "OK"

### Example 8. 
As in Example 6 but generate A = (sin(ct-z),0,0).

    --cos:  a1 = exp(-i omega t)
    --sin:  a1 = i exp(-i omega t)
    L = 2 pi
    k = (0,0,1) 2 pi / L
    omega = c sqrt(dot(k,k))
    V = L^3
    C = sqrt(hbar c^2 / 2 / V / omega)
    a1 = i exp(-i omega t) / C / 2
    a2 = 0
    e1 = (1,0,0)
    e2 = (0,1,0)
    X = (x,y,z)
    A1 = C e1 (a1 exp(i dot(k,X)) + conj(a1) exp(-i dot(k,X)))
    A2 = C e2 (a2 exp(i dot(k,X)) + conj(a2) exp(-i dot(k,X)))
    A = A1 + A2
    check(A - (expsin(c t - z),0,0))
    "OK"

### Example 9.

Simple example of clockwise (right hand) circular polarization.
Both E and B rotate clockwise while remaining at right angles to each other.
To see the rotation, consider the case t=0, z=0 giving E=(0,1,0).
Now increase t a little bit.
What happens is the y component decreases and the x component increases.
So now, instead of pointing straight up, E points to the right a little.

    E = (sin(t+z), cos(t+z), 0)
    B = (cos(t+z), -sin(t+z), 0)
    --Check Maxwell's equations.
    check(div(E))
    check(curl(E) + d(B,t))
    check(div(B))
    check(curl(B) - d(E,t))
    check(dot(E,B))
    --Already shown to be true by Maxwell above but do this anyway...
    check(dot(E,B))              --Check right angle
    check(dot(E,E) - dot(B,B))   --Check equal length
    --If we get here then everything checks out, print OK.
    "OK"

### Example 10.
Simple example of clockwise (right hand) elliptical polarization.

As in example 9 except E and B trace out ellipses.

Becomes linear polarization for EX=0 or EY=0.

Becomes circular polarization for EX=EY.

Note that at any given time E and B have the same length.

    E = (EX sin(t+z), EY cos(t+z), 0)
    B = (EY cos(t+z), -EX sin(t+z), 0)
    --Check Maxwell's equations.
    check(div(E))
    check(curl(E) + d(B,t))
    check(div(B))
    check(curl(B) - d(E,t))
    check(dot(E,B))
    --Already shown to be true by Maxwell above but do this anyway...
    check(dot(E,B))              --Check right angle
    check(dot(E,E) - dot(B,B))   --Check equal length
    --If we get here then everything checks out, print OK.
    "OK"

### Example 11.
Maxwell equations in tensor form.

See the book Gravitation p. 81.

    --
    --   F     + F     + F     = 0
    --    ab,c    bc,a    ca,b
    --
    --    ab           a
    --   F     = 4 pi J
    --      ,b
    --
    --For this demo, use circular polarized light.
    --
    EX = sin(t+z)
    EY = cos(t+z)
    EZ = 0
    BX = cos(t+z)
    BY = -sin(t+z)
    BZ = 0
    FDD = ((  0, -EX, -EY, -EZ),
           ( EX,   0,  BZ, -BY),
           ( EY, -BZ,   0,  BX),
           ( EZ,  BY, -BX,   0))   --See p. 74. Here, DD means "down down" indices.
    X = (t,x,y,z)   --Coordinate system
    FDDD = d(FDD,X)   --Gradient of F
    T1 = transpose(transpose(FDDD,2,3),1,2)   --Transpose bca to abc
    T2 = transpose(transpose(FDDD,1,2),2,3)   --Transpose cab to abc
    check(FDDD + T1 + T2)
    guu = ((-1,0,0,0),(0,1,0,0),(0,0,1,0),(0,0,0,1))
    FDDU = contract(outer(FDDD,guu),3,4)   --Easier to make FDDU than FUUD.
    check(contract(FDDU,2,3))   --For light J is zero.
    "OK"

### Example 12.
Can complex number multiplication be simulated using real vectors?

Yes, if a rank-3 tensor is used to do the multiply.

    A = (AX, AY)
    B = (BX, BY)
    P = (AX BX - AY BY, AX BY + AY BX) --Complex number product in vector form
    T11 = (1, 0)
    T12 = (0, 1)
    T21 = (0, -1)
    T22 = (1, 0)
    T = ((T11, T12), (T21, T22))
    check(dot(A,T,B) - P)
    "OK"

