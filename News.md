**11 Dec 2013:** There seemed to be issues with how `triangulation.py` interfaced with the L-BFGS-B algorithm. I have reverted from using `sp.optimize.minimize()` to `sp.optimize.fmin_l_bfgs_b()`.

**4 Jun 2014:** Code for performing contig orientation was added. Note that this code is under development.
