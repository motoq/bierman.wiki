The least squares (LS) method solves for a vector of unknown modeling parameters **x** given a vector of observations **z** assuming the measurement model,

**z** = _A_**x** + **v**

where _A_ is a matrix relating the observations to the solve for parameters and **v** is a vector of observation errors that are zero mean.  The LS *best* fit is determined by minimizing a cost function such that

||**z** - _A_**x**|| = minimum

For a critically determined scenario where the number of observations is equal to the number of solve for parameters, the minimum is equal to zero via

**z** = _A_**x**
**x** = _A_^{-1}**z**
