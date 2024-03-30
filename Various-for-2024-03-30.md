The smacof project has trifurcated. There are now three github repositories.

https://github.com/deleeuw/smacofCode.git
https://github.com/deleeuw/smacofManual.git
https://github.com/deleeuw/smacofExamples.git

All three repositories are also Rstudio projects. Little essays such as this one
will be in the wiki of the smacofManual repository.

smacofCode has subdirectories smacofRR (one symmetric matrix analyzed with B-splines and I-splines),
smacofRC (currently a bit sleepy: smacofRR engine in C) and smacofNM (non-metric scaling).
smacofManual has subdirectories smacofManual. The basis structure of all programs
in the project is the same: frontend for input and data handling in R, engine doing the
computations in either R or C, and backend for output and plotting again in R.

smacofNM (in smacofCode and smacofManual) is new. It is true that smacofRR can approximate
Kruskal non-metric scaling by choosing ordinal = TRUE, degree = 0, and ninner equal to the number of
distinct dissimilarities. If there are no ties the B-spline basis matrix is a permutation 
matrix and we do classical non-metric MDS. But very inefficiently in terms of memory and
computing time. If there are ties we again do classical non-metric MDS with the secondary
approach to ties. Because smacofRR computes a transformation of the dissimilarities,
which is a function, it cannot do the primary approach to ties, which produces different
disparities for the same dissimilarity. That is why the project needs a proper
non-metric MDS. smacofRR is appropriate if we have metric dissimilarities and we
are confortable using their numeric values.

By the way smacofRR with transform parameter equal to zero now does raw metric
scaling of the dissimilarities (no normalization, no transformation). 

From the very beginning I have had trouble choosing the basic structure of the
project. This explains the various versions, data formats, normalizations, 
switches between R and C, and so on. I am about to switch again from
explicit normalization of the configuration to implicit normalization (i.e.
stress has the sum of squares of the distances in the denominator, as in
Kruskal 64a,b). No Lagrange multipliers in smacof any more and at a
solution the gradient vanishes. This makes it easier to handle relaxation acceleration,
confidence ellipsoids, second derivatives, etc. The actual differences with explicit normalization
are small: both updates are proportional to the Guttman transform, only
the proportionality factor is different. But because the Guttman transform
is homogeneous of order zero (i.e. G(aX)=G(X) for all positive a) basically 
the same sequence is generated. In addition we only have to normalize every
once in a while (as in the power method for eigenvalues).

I am writing the theory for non-metric MDS so that it can handle pick s/r and order s/r data (see
Coombs, 1964). Here s is how many you pick from sets dissimof size r.
Order m/m is the usual non-metric MDS, but the program can also handle paired
comparions, the various methods of triads, and conditional rank orders (still
for symmetric matrices of dissimilarities). Each pick or order defines 
a partial order on a subset of the dissimilarities, a corresponding monotone
regression algorithm, and a component of stress. The different partial orders
can be replicated, and are not necessarily consistent with any single
weak order. Paired comparisons, triads, etc are plugin modules that do a bunch of 
monotone regressions. These transformation steps are separated by a number of 
Guttman iterations.

For paired comparion data (where the subject says which one of two pairs of
objects is the more similar pair -- for example, is the distance from Amsterdam to Paris
larger or smaller that the distance between Melbourne and London) the 
algorithm becomes the Positive Orthant Method (De Leeuw, 1970, 2018)
a.k.a the Pairwise Method (Johnson, 1973), or the Absolute Value
Principle (Guttman 1969, Hartmann 1979). (By the way I found out today that
De Gruyter reprinted Wolfgang's book in 2022.) For triads the loss function is similar to
Roskam, 1970, although the algorithm is quite different.