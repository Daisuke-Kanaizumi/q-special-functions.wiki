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
<br>
Rigorous computation of the q-Bessel function came from these ideas. Johansson (2015) and kv library also verified the Airy function.<br>

## Zeros of Bessel Functions 

Three methods are known.<br>
* Using Newton's method to the Bessel function (see "Numerical Methods for Physicists" by A. L. Garcia)<br>
* Using Newton's method to the ratio of Bessel functions (see "Numerical Methods for Special Functions" by Gil, Segura, Temme)<br>
* Using iteration including \arctan(ratio of Bessel functions) (see "Numerical Methods for Special Functions" by Gil, Segura, Temme)<br>
<br>
Zeros of the Bessel function are applied to numerical integration (Ogata-Sugihara, Frappier-Olivier, Grozev-Rahman).<br>

## Properties of the Zeros of q-Bessel Functions (When \nu>-1)
Hahn (1949) proved that Jackson's 2nd q-Bessel function has infinite number of zeros on the real axis. Ismail (1982) proved that all zeros of Jackson's 2nd q-Bessel function are on the real axis
 and they are simple. The same properties were proved for the Hahn-Exton q-Bessel function by Koelink-Swarttouw (1994).<br>

## Methods to Obtain Zeros of q-Bessel Functions
I couldn't use the Newton method, Krawczyk method, interval Newton method because I couldn't compute the derivative of the q-Bessel functions. Instead, I used the q-Krawczyk method and interval q-Newton method.<br>

## Zeros of Analytic Functions
For methods to obtain zeros of analytic functions, see Delves-Lyness method, Kravanja-Cools-Haegemans (1998) and Johnson-Tucker (2009).<br>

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
See Sokal (2002) or Gabutti-Allasia (2008) for details of the algorithm.<br>

# DE formula
DE (Double Exponential) formula is a trapezoidal integration formula combined with DE variable transformation, and it works to compute infinite interval integration. It was proposed by Takahashi-Mori (1974). This method is also used in the Mathematica function **NIntegrate**, and verification of some special functions such as gamma function and modified bessel function (Yamanaka-Okayama-Oishi). For more details, see [tanh-sinh quadrature](https://en.wikipedia.org/wiki/Tanh-sinh_quadrature).