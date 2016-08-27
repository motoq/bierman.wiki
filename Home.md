[Key Concept]

The least squares (LS) method solves for a vector of unknown modeling parameters **x** given a vector of observations **z** assuming the measurement model,

**z** = _A_**x** + **v**

where _A_ is a matrix relating the observations to the solve for parameters and **v** is a vector of observation errors that are zero mean.  The LS best fit is determined by minimizing a cost function such that

||**z** - _A_**x**|| = _minimum_

For a critically determined scenario where the number of observations is equal to the number of solve for parameters, the minimum is equal to zero via

**z** = _A_**x**

Under these conditions, _A_ is a square matrix and **x** may be solved for through Gauss-Jordan elimination, matrix decomposition,or even inversion of _A_ when nothing else is available in your math library (or you simply don't know any better).

The system is typically overdetermined where there are more measurements than solve for parameters.  In this case, the classic least squares best fit is through solving the normal equations

(_A_'_A_)**x** = _A_'**z**

With the product (_A_'_A_) a square matrix, decomposition methods or the previously mentioned redneck approach leads to the least squares fit (actual statistics are employed to describe the conditions under which such a fit is considered to be a maximum likelihood and/or a minimum variance estimate).

A key element to Bierman's book is recognizing minimization of the cost function is unaffected by an orthogonal transformation _T_:

||**z** - _A_**x**|| = _T_||**z** - _A_**x**|| = ||_T_**z** - _T_ _A_**x**||

Orthogonal transformations through Householder reflections are used to recursively annihilate portions of _A_ and **z**, allowing the cost function to:
  1. Transform _A_ to a square matrix _R_
  2. Perform that transformation such that _R_ can be used to easily solve for **x** (upper triangular form allowing for backwards substitution)

This approach eliminates the need to "square up" the Jacobian _A_, leading to greater numerical stability.  The linear independence of the columns of _A_ dictates the observability of the solve for parameters **x** w.r.t. the observations **z**.  The closer these *vectors* are to being parallel, the worse the observability.  Formation of the normal equations amplifies numerical instability.  The application of Householder transformations to the observation model eliminates the need to square up the Jacobian.

Consult Gerald Bierman's "Factorization Methods for Discrete Sequential Estimation" for a detailed description, or the original work on this method (I believe), Gene Golub's short paper "Numerical Methods for Solving Linear Least Squares Problems"