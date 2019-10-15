Welcome to the wiki! For details about the q-Bessel functions, see the following pages.<br>
* [Jackson q-Bessel function](https://en.wikipedia.org/wiki/Jackson_q-Bessel_function)<br>
* [Hahn-Exton q-Bessel function](https://en.wikipedia.org/wiki/Hahn%E2%80%93Exton_q-Bessel_function)<br>
* [Swarttouw's PhD Thesis](https://repository.tudelft.nl/islandora/object/uuid%3A0bfd7d96-bb29-4846-8023-6242ce15e18f?collection=research) (The Hahn-Exton q-Bessel Function, Delft Technical University, 1992)<br>
<br>
Swarttouw's PhD Thesis includes many properties (recurrence and difference-reccurence relations, generating functions, orthogonality relations, integral representations, addition formulas and a q-Neumann function).<br>

#  Previous Research
Previously, the Bessel function was verified by using<br>
* [Leibniz Criterion](http://mathworld.wolfram.com/LeibnizCriterion.html) (Yamamoto-Matsuda,2005)
* Numerical Integration ([kv library](http://verifiedby.me/kv/index-e.html))
* Asymptotic Expansion (Oishi, 2008)
* Hypergeometric Function [(Johansson, 2015)](https://arxiv.org/abs/1606.06977)<br>
Rigorous computation of the q-Bessel function came from these ideas. Johansson (2015) and kv library also verified the Airy function.
## Zeros of Bessel Functions 

Three methods are known.
* Using Newton's method to the Bessel function (see "Numerical Methods for Physicists" by A. L. Garcia)<br>
* Using Newton's method to the ratio of Bessel functions (see "Numerical Methods for Special Functions" by Gil, Segura, Temme)<br>
* Using iteration including \arctan(ratio of Bessel functions) (see "Numerical Methods for Special Functions" by Gil, Segura, Temme)<br>
<br>
Zeros of the Bessel function are applied to numerical integration (Ogata-Sugihara, Frappier-Olivier, Grozev-Rahman).

### References

* Frappier, C., & Olivier, P. (1993). A quadrature formula involving zeros of Bessel functions. Mathematics of Computation, 60(201), 303-316.
* Grozev, G. R., & Rahman, Q. I. (1995). A quadrature formula with zeros of Bessel functions as nodes. Mathematics of Computation, 64(210), 715-725.
## Properties of the Zeros of q-Bessel Functions (When \nu>-1)

Hahn (1949) proved that Jackson's 2nd q-Bessel function has infinite number of zeros on the real axis. Ismail (1982) proved that all zeros of Jackson's 2nd q-Bessel function are on the real axis and they are simple. The same properties were proved for the Hahn-Exton q-Bessel function by Koelink-Swarttouw (1994).

### References

* Ismail, M. E. (1982). Journal of Mathematical Analysis and Applications, 86(1), 1-19.
* Koelink, H., Swarttouw, R. (1994). On the Zeros of the Hahn-Exton q-Bessel Function and Associated q-Lommel Polynomials, Journal of Mathematical Analysis and Applications, 186, 690-710.
## Methods to Obtain Zeros of q-Bessel Functions
I couldn't use the Newton method, Krawczyk method, interval Newton method because I couldn't compute the derivative of the q-Bessel functions. Instead, I used the q-Krawczyk method and interval q-Newton method.
### Related papers
* Neumaier, A. (1984). An interval version of the secant method. BIT Numerical Mathematics, 24(3), 366-372.
* Rajkovi´c, P., Stankovi´c, M., Marinkovi´c D., (2002). Mean Value Theorems in q-Calculus. Matematiˇcki Vesnik, 54(3-4), 171-178.
* Alefeld, G. (1994). Inclusion Methods for Systems of Nonlinear Equations in: J. Herzberger (Ed.), Topics in Validated Computations, Studies in Computational Mathematics, Elsevier, Amsterdam, 7-26.
## Zeros of Analytic Functions
For methods to obtain zeros of analytic functions, see Delves-Lyness method, Burniston-Siewart method, Ioakimidis-Anastasselou (1985), Kravanja-Cools-Haegemans (1998) and Johnson-Tucker (2009).

### References

* Delves, L. M., & Lyness, J. N. (1967). A numerical method for locating the zeros of an analytic function. Mathematics of computation, 21(100), 543-560.
* Burniston, E. E., & Siewert, C. E. (1973, January). The use of Riemann problems in solving a class of transcendental equations. In Mathematical Proceedings of the Cambridge Philosophical Society (Vol. 73, No. 1, pp. 111-118). Cambridge University Press.
* Ioakimidis, N. I., & Anastasselou, E. G. (1985). A new, simple approach to the derivation of exact analytical formulae for the zeros of analytic functions. Applied mathematics and computation, 17(2), 123-127.
* Kravanja, P., Cools, R., & Haegemans, A. (1998). Computing zeros of analytic mappings: A logarithmic residue approach. BIT Numerical Mathematics, 38(3), 583-596.
* Johnson, T., & Tucker, W. (2009). Enclosing all zeros of an analytic function—A rigorous approach. Journal of Computational and Applied Mathematics, 228(1), 418-423.

### Papers about Delves-Lyness method

* Li, T. Y. (1983). On locating all zeros of an analytic function within a bounded domain by a revised Delves/Lyness method. SIAM Journal on Numerical Analysis, 20(4), 865-871.
* Ioakimidis, N. I., & Anastasselou, E. G. (1985). A modification of the Delves-Lyness method for locating the zeros of analytic functions. Journal of Computational Physics, 59(3), 490-492.

### Papers about Burniston-Siewart method

* Anastasselou, E. G., & Ioakimidis, N. I. (1984). A generalization of the Siewert–Burniston method for the determination of zeros of analytic functions. Journal of Mathematical Physics, 25(8), 2422-2425.
* Ioakimidis, N. I. (1985). Application of the generalized Siewert-Burniston method to locating zeros and poles of meromorphic functions. Zeitschrift für angewandte Mathematik und Physik ZAMP, 36(5), 733-742.

# Importance of Computing q-Functions

Computation of q-functions will be a powerful tool to eliminate ****fake**** formulas from scientific publications. For example, [one paper](http://www.tandfonline.com/doi/abs/10.2991/jnmp.2006.13.4.2) claimed that a q-analog of the Gaussian multiplication formula for the gamma function was found. However, computation results of the left-hand side and right-hand side did not match. Verified computation should have easily prevented the appearance of this mistake. The mentioned paper is also blamed by [Koepf-Marinkovic-Rajkovic (2016)](http://www.tandfonline.com/doi/abs/10.1080/14029251.2016.1199496).<br>
## Other Motivations

Computation of (q-) special functions may be applied to digital signal processing. Refer Oaku-Shiraki-Takayama (2003) for details.<br>
## q-analog
q-special functions are q-analogs (q-extensions, q-deformations) of special functions. q-analogs are generalizations adding a new parameter q to the original. It reduces to the original with the continuous limit q\to 1. q-analogs are defined in a form that matches q-analysis (where q-derivatives, q-integrals, q-Pochhammer symbols appear). Modifications just using the parameter q are not regarded as q-analogs (For example, the damped Newton method is not a q-analog of the Newton method).<br> 
### Significance of q-analogs
q-analogs are defined for various mathematical objects (such as special functions, mathematical constants, differential equations, probability distributions etc.). Since q-derivative is defined as difference, a q-analog of an ODE, PDE is a discretization.<br>
## Mathematica and q-functions
Mathematica is capable to compute [q-Pochhammer symbols](http://reference.wolfram.com/language/ref/QPochhammer.html), [q-gamma function](http://reference.wolfram.com/language/ref/QGamma.html) and the [q-hypergeometric function](http://reference.wolfram.com/language/ref/QHypergeometricPFQ.html) since version 7 (2008). A visualization of the q-Pochhammer symbol by Mathematica can be seen by [here](https://www.wolfram.com/mathematica/newin7/content/NewCategoriesOfSpecialFunctions/VisualizeQPochhammer.html).<br>

## Computational Methods for the Infinite q-Pochhammer Symbol
<img src="https://latex.codecogs.com/gif.latex?$$(a;q)_n:=\prod_{k=0}^{n-1}(1-aq^k),&space;\&space;(a;q)_{\infty}:=\lim_{n\to\infty}(a;q)_n.$$"/><br>
See Sokal (2002) or Gabutti-Allasia (2008) for details of the algorithm.<br>
* Gabutti, B., & Allasia, G. (2008). Evaluation of q-gamma function and q-analogues by iterative algorithms. Numerical Algorithms, 49(1-4), 159.
<img src="https://latex.codecogs.com/gif.latex?\begin{align}&space;&(z;q)_\infty-T_{m-1,N}(z)=(z;q)_N\sum_{j=0}^\infty&space;d_{m&plus;j}(zq^N)^{m&plus;j},\nonumber\\&space;&d_k=\frac{qq^2\cdots&space;q^{k-1}(1-q)^k}{(1-q)(1-q^2)\cdots(1-q^k)}\leq&space;q^{k(k-1)/2},\nonumber\\&space;&T_{m,N}(z)=(z;q)_N\sum_{k=0}^m&space;d_k(zq^N)^k,&space;\quad&space;z\in\mathbb{C},\quad&space;0<q<1,\quad&space;N\in\mathbb{N}\quad&space;(\mbox{large&space;enough}).\nonumber&space;\end{align}"/><br>
### Further Reading
<img src="https://latex.codecogs.com/gif.latex?$$\frac{(z;q)_{\infty}}{(z;q)_m}=1&plus;r(z;m),&space;\quad&space;|r(z;m)|\leq\frac{2|z|q^m}{1-q},\quad&space;z\in\mathbb{C},\quad&space;0<q<1,\\$$&space;$$0<\frac{|z|q^m}{1-q}<\frac{1}{2}&space;\quad\mbox{for&space;some}\quad&space;m\in\mathbb{N}$$"/><br>
* Zhang, R. (2008). Plancherel-Rotach Asymptotics for Certain Basic Hypergeometric Series, Advances in Mathematics 217, 1588-1613.
* Zhang, R. (2008). On asymptotics of q-Gamma functions. Journal of Mathematical Analysis and Applications, 339(2), 1313-1321. ([arXiv Version](https://www.arxiv-vanity.com/papers/0705.2802/))
# DE formula
DE (Double Exponential) formula is a trapezoidal integration formula combined with DE variable transformation, and it works to compute infinite interval integration. It was proposed by Takahashi-Mori (1974). This method is also used in the Mathematica function **NIntegrate**, and verification of some special functions such as gamma function and modified bessel function (Yamanaka-Okayama-Oishi). For more details, see [tanh-sinh quadrature](https://en.wikipedia.org/wiki/Tanh-sinh_quadrature).