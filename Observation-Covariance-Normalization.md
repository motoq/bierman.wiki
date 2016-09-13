The measurement model

z = Ax + v

often assumes the observation covariance is equal to the identity matrix:

E[vv'] = I

This is accomplished by normalizing the observations y and partials A with the square root of the true observation covariance P

S = sqrt(P)

such that

y = Sy

and

A = SA

where

P = SS'

Note that the observation covariance information is now embedded within the observations vector and partials matrix.  The resulting estimate will then lead to an estimate covariance without the use of a separate weighting matrix.  For example, the batch weighted least squares estimate covariance is

(A'WA)^{-1}




where A is a matrix relating the observations to the solve for parameters and v is a vector of observation errors that are zero mean. The LS best fit is determined by minimizing a cost function such that

||z - Ax|| = minimum

For a critically determined scenario where the number of observations is equal to the number of solve for parameters, the minimum is equal to zero via

z = Ax

Under these conditions, A is a square matrix and x may be solved for through Gauss-Jordan elimination, matrix decomposition,or even inversion of A when nothing else is available in your math library (or you simply don't know any better).

The system is typically overdetermined where there are more measurements than solve for parameters. In this case, the classic least squares best fit is through solving the normal equations

(A'A)x = A'z