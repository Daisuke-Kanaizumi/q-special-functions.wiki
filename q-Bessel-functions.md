For details about the q-Bessel functions, see the following pages.<br>
[Jackson q-Bessel function](https://en.wikipedia.org/wiki/Jackson_q-Bessel_function)<br>
[Hahn-Exton q-Bessel function](https://en.wikipedia.org/wiki/Hahn%E2%80%93Exton_q-Bessel_function)<br>
# Previous Research
Previously, the Bessel function was verified by using
* [Leibniz Criterion](http://mathworld.wolfram.com/LeibnizCriterion.html) (Yamamoto-Matsuda,2005)
* Numerical Integration ([kv library](http://verifiedby.me/kv/index-e.html))
* Asymptotic Expansion (Oishi,2008)
* Hypergeometric Function [(Johansson, 2015)](https://arxiv.org/abs/1606.06977)<br>
<br>
Computation of the q-Bessel function came from these ideas.
# Tools
The second Jackson q-Bessel functions has the following integral representation.
:<math>
J_{\nu}^{(2)}(x;q)=\frac{(q^{2\nu};q)_{\infty}}{2\pi(q^{\nu};q)_{\infty}}(x/2)^{\nu} 
\times\int_0^{\pi} \frac{\left(e^{2\mathrm{i}\theta}, e^{-2\mathrm{i}\theta},-\frac{\mathrm{i} x q^{(\nu+1)/2}}{2}e^{\mathrm{i}\theta}, -\frac{\mathrm{i} x q^{(\nu+1)/2}}{2}e^{-\mathrm{i}\theta};q\right)_{\infty}}{(e^{2\mathrm{i}\theta}q^{\nu}, e^{-2\mathrm{i}\theta}q^{\nu};q)_{\infty}}\mathrm{d}\theta,
</math>