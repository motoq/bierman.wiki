Slight modifications have been made to the algorithms in Bierman's book to better address the nonlinear nature of the primary example problem used for this project.  Instead of generating the observation residual using the partials of the observations w.r.t. the solve for parameters,

delta = z - Ax

the residual is formed using the (nonlinear) observation model with all parameters updated based on the most recent estimate:

delta = z - f(x)

The concept of an extended Kalman filter has essentially been applied to the algorithms in this book.