The least squares (LS) method solves for a vector of unknown modeling parameters **x** given a vector of observations **z** assuming the measurement model,

**z** = _A_**x** + **v**

where _A_ is a matrix relating the observations to the solve for parameters and **v** is a vector of observation errors that are zero mean.  The LS best fit is determined by minimizing a cost function such that

||**z** - _A_**x**|| = _minimum_

For a critically determined scenario where the number of observations is equal to the number of solve for parameters, the minimum is equal to zero via

**z** = _A_**x**

Under these conditions, _A_ is a square matrix and **x** may be solved for through Gauss-Jordan elimination, matrix decomposition,or even inversion of _A_ when nothing else is available in your math library (or you simply don't know any better).

The system is typically overdetermined where there are more measurements than solve for parameters.  In this case, the classic least squares best fit is through solving the normal equations

_A_'_A_**x** = _A_'**z**

