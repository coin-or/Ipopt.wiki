# Hints and Tricks

On this page, Ipopt users can share their experience with the Ipopt algorithm and software.
For example, if you noticed that a particular choice of algorithmic parameters was able to overcome an undesired behavior that you ran into, other users might be very happy to learn about this!

## Scaling of the optimization problem

When you formulate your optimizaton problem, you should try to make it "well-scaled" to make it easier for Ipopt (or any nonlinear optimization package) to solve it.
For this, you should try to make the "typical" values of the non-zero first partial derivatives of the objective and constraint functions to be on the order of, say, 0.01 to 100.
For example, if you multiply a problem function by a number K, then the first partial derivatives for this function are also multiplied by K.
On the other hand, if you replace a variable xi by a number K, then the partial derivatives with respect to this variable are divided by K.

By default, Ipopt performs some very simple scaling of the problem functions, by looking at the gradients of each function evaluated at the user-provided starting point.
If any entry for a given function is larger than 100, then this function is scaled down to make the largest entry in the gradient 100 (see the Ipopt options _nlp_scaling_method_ and _nlp_scaling_max_gradient_).
Of course, if some of the gradient elements are huge and some are very small, the variables corresponding to the small entries are almost ignored.
If you set the _print_level_ to at least 5, then you can see by how much the functions are scaled.
For sufficiently large _print_level_ you can also see the individual scaling factors for each constraint, and also the values of the first derivatives, if you want to find out which derivatives are very large or very small.

## Increasing robustness

If you have trouble finding a solution with Ipopt, it might sometimes help to increase to accuracy of the computation of the search directions, which is done by solving a linear system.
There are a number of ways to do this:  First, you can tell Ipopt to scale the linear system before it is sent to the linear solver; this assumes that you compiled your code with the Harwell routine MC19.
By default this option is only activated if it seems necessary (see _linear_system_scaling_ and _linear_scaling_on_demand_).
Also, you can increase the pivot tolerance of the linear solver (if that is supported by the linear solver), for example, by increasing the value of _ma27_pivtol_ if you are using the linear solver MA27.

Other options you might want to play with if you have trouble solving a problem are: _mu_strategy_, _obj_scaling_factor_, _mu_init_, _bound_relax_factor_...

## Equality constraints

If you find that your equality constraints are not being satisfied exactly, it may help to set option _bound_relax_factor_ equal to 0.
This problem may arise when you are using intermediate variables in a penalty-like formulation, for example.
