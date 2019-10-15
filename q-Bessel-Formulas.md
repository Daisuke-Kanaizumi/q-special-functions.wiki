This page is about Jackson's 2nd q-Bessel function and the Hahn-Exton q-Bessel function.
# Definitions
<img src="https://latex.codecogs.com/gif.latex?$$_r\phi_s(\alpha_1,\cdots,\alpha_r;\beta_1,\cdots,\beta_s;q,z):=\displaystyle\sum_{n=0}^{\infty}\frac{\displaystyle\prod_{i=1}^r(\alpha_i;q)_n&space;\left[(-1)^n&space;q^{\binom{n}{2}}\right]^{1&plus;s-r}z^n}{\displaystyle\prod_{j=1}^s(\beta_j;q)_n&space;(q;q)_n}.$$"/><br>
<img src="https://latex.codecogs.com/gif.latex?$$J_{\nu}^{(2)}(x;q):=\frac{(q^{\nu&plus;1};q)_\infty}{(q;q)_\infty}\left(\frac{x}{2}\right)^{\nu}&space;\&space;_0\phi_1\left(-;q^{\nu&plus;1},q,-\frac{q^{\nu&plus;1}x^2}{4}\right),&space;\quad&space;x\in\mathbb{C},$$" /><br>
<img src="https://latex.codecogs.com/gif.latex?$$J_{\nu}^{(3)}(x;q):=\frac{(q^{\nu&plus;1};q)_\infty}{(q;q)_\infty}x^{\nu}&space;\&space;_1\phi_1(0;q^{\nu&plus;1},q,q&space;x^2),&space;\quad&space;x\in\mathbb{C}.$$" />
# Integral Representations
<img src="https://latex.codecogs.com/gif.latex?\begin{align}&space;&&space;&J_{\nu}^{(2)}(x;q)=&\frac{(q^{2\nu};q)_{\infty}}{2\pi(q^{\nu};q)_{\infty}}(x/2)^{\nu}&space;\nonumber&space;\\&space;&&space;&\times&\int_0^{\pi}&space;\frac{\left(e^{2\mathrm{i}\theta},&space;e^{-2\mathrm{i}\theta},-\frac{\mathrm{i}&space;x&space;q^{(\nu&plus;1)/2}}{2}e^{\mathrm{i}\theta},&space;-\frac{\mathrm{i}&space;x&space;q^{(\nu&plus;1)/2}}{2}e^{-\mathrm{i}\theta};q\right)_{\infty}}{(e^{2\mathrm{i}\theta}q^{\nu},&space;e^{-2\mathrm{i}\theta}q^{\nu};q)_{\infty}}\mathrm{d}\theta.&space;\nonumber&space;\end{align}" /><br>
* Rahman, M. (1987). An integral representation and some transformation properties of q-Bessel functions. Journal of Mathematical Analysis and Applications, 125, 58-71.<br>
<img src="https://latex.codecogs.com/gif.latex?$$J_{\nu}^{(2)}(z;q)=\frac{(z/2)^\nu}{\sqrt{2\pi\log&space;q^{-1}}}\int_{-\infty}^{\infty}\frac{\left(\frac{q^{\nu&plus;1/2}z^2e^{\mathrm{i}x}}{4};q\right)_{\infty}\exp\left(\frac{x^2}{\log&space;q^2}\right)}{(q,-q^{\nu&plus;1/2}e^{\mathrm{i}x};q)_{\infty}}\mathrm{d}x.$$"/><br>
<img src="https://latex.codecogs.com/gif.latex?$$J_{\nu}^{(3)}(z;q)=\frac{z^\nu}{\sqrt{\pi\log&space;q^{-2}}}\int_{-\infty}^{\infty}\frac{\exp\left(\frac{x^2}{\log&space;q^2}\right)}{(q,-q^{\nu&plus;1/2}e^{\mathrm{i}x},-q^{1/2}z^2e^{\mathrm{i}x};q)_{\infty}}\mathrm{d}x.$$"/><br>
* Ismail, M. E., \& Zhang, R. (2018). Integral and series representations of q-polynomials and functions: Part I. Analysis and Applications, 16(02), 209-281.
# Asymptotic Expansions
<img src="https://latex.codecogs.com/gif.latex?$$J_{\nu}^{(2)}(x;q)=\frac{(x/2)^{\nu}}{(q;q)_{\infty}}\&space;_1\phi_1(-x^2/4;0;q,q^{\nu&plus;1}).$$"/><br>
* Koelink, H. (1993). Hansen-Lommel Orthogonality Relations for Jackson's q-Bessel Functions. Journal of Mathematical Analysis and Applications, 175, 425-437.<br>
<img src="https://latex.codecogs.com/gif.latex?\begin{align}&space;&&J_{\nu}^{(2)}(x;q)=&\frac{(x/2)^{\nu}(\sqrt{q};q)_{\infty}}{2(q;q)_{\infty}}\nonumber&space;\\&space;&&\times&[f(x/2,q^{(\nu&plus;1/2)/2};q)&plus;f(-x/2,q^{(\nu&plus;1/2)/2};q)],&space;\nonumber&space;\end{align}&space;\\&space;$$f(x,a;q):=(\mathrm{i}ax;\sqrt{q})_\infty&space;\&space;_3\phi_2&space;\left(\begin{matrix}&space;a,&space;&&space;-a,&space;&&space;0&space;\\&space;-\sqrt{q},&space;&&space;\mathrm{i}ax&space;\end{matrix}&space;;&space;\sqrt{q},\sqrt{q}&space;\right).&space;$$"/><br>
* Chen, Y., Ismail, M., Muttalib, K. (1994). Asymptotics of Basic Bessel Functions and q-Laguerre Polynomials, Journal of Computational and Applied Mathematics, 54, 263-272.<br>
<img src="https://latex.codecogs.com/gif.latex?$$J_{\nu}^{(3)}(x;q)=x^{\nu}\frac{(x^2&space;q;q)_{\infty}}{(q;q)_{\infty}}&space;\&space;_1\phi_1(0;x^2&space;q;q,q^{\nu&plus;1}).$$"/><br>
* Daalhuis, A. (1994). Asymptotic Expansions for q-Gamma, q-Exponential, and q-Bessel functions.
Journal of Mathematical Analysis and Applications, 186, 896-913.
# Modified q-Bessel
## Definition
<img src="https://latex.codecogs.com/gif.latex?$$I_\nu^{(j)}(x;q)=e^{i\nu\pi/2}J_{\nu}^{(j)}(x;q),&space;\&space;j=1,2.$$"/><br>
* Ismail, Mourad (1981), "The Basic Bessel Functions and Polynomials", SIAM Journal on Mathematical Analysis, 12 (3): 454–468.
* Olshanetsky, M. A.; Rogov, V. B. (1995), "The Modified q-Bessel Functions and the q-Bessel-Macdonald Functions", arXiv:q-alg/9509013.
## Asymptotic Expansions
<img src="https://latex.codecogs.com/gif.latex?I_\nu^{(2)}(z;q)=\frac{(z/2)^\nu}{(q,q)_{\infty}}&space;{}_1\phi_1(z^2/4;0;q,q^{\nu&plus;1})."/><br>
* Ismail, M. E. H.; Zhang, R. (2018), "q-Bessel Functions and Rogers-Ramanujan Type Identities", Proceedings of the American Mathematical Society, 146 (9): 3633–3646, [arXiv:1508.06861](https://www.arxiv-vanity.com/papers/1508.06861/).
## Further Reading
* Kemp, A. W. (1997). On Modified q-Bessel Functions and Some Statistical Applications. In Advances in Combinatorial Methods and Applications to Probability and Statistics (pp. 451-463). Birkhäuser Boston.
# Related Hypergeometric Identities
<img src="https://latex.codecogs.com/gif.latex?$$(w;q)_{\infty}&space;\&space;_0\phi_1(-;w;q,w&space;z)=&space;\&space;_1\phi_1(z;0;q,w).$$"/><br>
* Koelink, H. (1993). Hansen-Lommel Orthogonality Relations for Jackson's $q$-Bessel Functions. Journal of Mathematical Analysis and Applications, 175, 425-437.
## Confluent Basic Hypergeometric Series
<img src="https://latex.codecogs.com/gif.latex?$$(w;q)_{\infty}&space;\quad&space;_1\phi_1(0;w;q,z)=(z;q)_{\infty}&space;\quad&space;_1\phi_1(0;z;q,w)$$"/><br>
<img src="https://latex.codecogs.com/gif.latex?$$(w;q)_{\infty}&space;\quad&space;_1\phi_1(v;w;q,z)=(z;q)_{\infty}&space;\quad&space;_1\phi_1(vz/w;z;q,w)$$"/><br>
* Koornwinder, T.,  Swarttouw, R. (1992). On $q$-Analogues of the Fourier and Hankel Transforms. Transactions of the American Mathematical Society, 333, 445-461.<br>
*  [El-Guindy, A., & Ismail, M. E. (2016). On Certain Generalizations of Rogers-Ramanujan Type Identities. arXiv preprint arXiv:1602.00316.](https://www.arxiv-vanity.com/papers/1602.00316/) Theorem 3.1